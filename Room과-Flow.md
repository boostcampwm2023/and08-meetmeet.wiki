현재 프로젝트에선 오프라인을 지원하기 위해 달력을 넘길때마다 서버에서 한달치 일정을 받아와 room db를 업데이트 하고 있다. 업데이트는 해당 날짜의 로컬 데이터를 전부 삭제한 후 서버 데이터를 전부 삽입하는 방식으로 이루어진다. 

데이터를 가져오는 데 실패하더라도 로컬 데이터를 리턴해주고자 했기 때문에 코드는 아래와 같다.

```kotlin
suspend fun getEvents(start: Long, end: Long): Flow<List<Event>> {
    try {
        syncEvents(start, end)
    } finally {
        return localCalendarDataSource.getEvents(start, end)
    }
}
```

위 메서드가 리턴하는 flow를 뷰모델에서 수집해 사용하고 있는데 다음과 같은 문제가 나타났다.

일정을 삭제한 후 해당 화면으로 돌아오는 경우를 고려해서, 해당 날짜의 일정을 저장한 stateFlow를 수집해 일정 갯수가 0이라면 bottom sheet dialog를 dismiss하도록 로직을 작성했다.

그런데 분명히 해당 날짜에 일정이 있는데도 bottom sheet dialog가 dismiss되는 문제가 발생했다.. 어느 날짜를 선택하든 마찬가지 였다.

아무래도 플로우를 collect하는 부분에서 문제가 있을 것 같아 뷰모델에서 로그를 찍어 확인해 본 결과 다음과 같이 출력되었다.

![img](https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/ef3968bb-842c-4801-8ac7-7c0f96ab251f)

fetch 한번에 flow가 3번 collect 되고 있는것이다..~ events 크기가 0인 값이 collect되는 바람에 계속해서 원치 않는 결과를 내고 있었다.

collect결과로 보았을 때, room dao에서 flow를 가져올 때 함수가 호출되었을 때만 값을 방출하지 않고 동기화 작업에 의해 데이터를 삭제할 때, 삽입할 때, 가져올 때 각각 새로운 값을 방출하는 것 같다는 의심이 들었다..! 

이 추론을 바탕으로 안드로이드 room 공식문서를 다시 살펴본 결과 링크되어 있는 블로그 글에서 아래와 같은 내용을 찾을 수 있다.

> *Let’s say that you want to get a user based on the user id in an observable query:
You’ll get a new emission of the `User` object whenever that user updates. 
But you will also get the same object when other changes (deletes, updates or inserts) occur on the `Users` table that have nothing to do with the `User` you’re interested in, resulting in false positive notifications. Even more, if your query involves multiple tables, you’ll get a new emission whenever something changed in any of them.*
> 

해석하자면 관찰가능한 데이터를 쿼리할 경우, 쿼리되는 데이터와 무관하게 테이블의(쿼리에 여러 테이블이 엮여있다면 해당하는 모든 테이블들의) 변화에 의해 오브젝트가 새롭게 방출되기 때문에 이것들을 distinct하게 걸러줄 필요가 있다는 내용이었다.

원인은 다음과 같다고 한다.

1. SQLite는 테이블에 `DELETE`, `UPDATE` , `INSERT` 가 발생할 경우 촉발되는 triggers를 지원한다.
2. Room은 관찰되는 테이블의 변화를 추적하는 `Observers` 를 가지고 있는 `InvalidationTracker` 를 생성한다.
3. Flow를 반환하는 쿼리는  `InvalidationTracker.Observer#onInvalidated` 의 알림에 의존하고, 알림이 수신될 경우 re-query를 촉발한다

이러한 내용은 androidx/room/CoroutinesRoom 의 createFlow() 코드를 통해서도 확인할 수 있다.

```kotlin
...
withContext(queryContext) {
    db.invalidationTracker.addObserver(observer)
    try {
        for (signal in observerChannel) {
	    val result = callable.call()
	    withContext(flowContext) { emit(result) }
	}
    } finally {
        db.invalidationTracker.removeObserver(observer)
    }
}
...
```

의문은 풀렸지만, 문제는 여전하다. 지금 겪고 있는 문제는 flow가 같은 값을 방출해서가 아니라 동기화 작업에 의한 변화까지 불필요하게 관찰하고 있다는 점이다.. flow가 데이터가 요청된 시점의 최신값 하나만을 방출하도록 코드를 개선할 필요가 있었다.

해결책은 단순하다.. room dao에서 flow로 데이터를 받지 않으면 되는 것이다!

```kotlin
//Dao
@Query("SELECT * FROM Event WHERE end >= :start AND start <= :end")
suspend fun getEvents(start: Long, end: Long): List<Event>

//LocalDataSource
fun getEvents(start: Long, end: Long): Flow<List<Event>> {
    return flow { dao.getEvents(start, end) }
}
```

room 에서는 그냥 list를 가져오고, data source에서 flow를 생성할 경우 필요하지 않은 데이터가 방출되는 것을 막을 수 있고, 해당 쿼리가 데이터 변화를 observing 하는 비용도 없어질 것이다..

++

기존에는 서버 데이터 flow를 collect 해서 동기화 작업을 한 후 로컬 데이터를 가져오고 있었는데, 

catch 문 내에서 flow에 값을 방출할 수 있다는 것을 알게 되어 아래와 같이 싱크를 거쳐 로컬에서 데이터를 가져오는 로직을 하나의 flow로 해결할 수 있었당..

```kotlin
fun getEvents(start: Long, end: Long): Flow<List<Event>> {
    return remoteCalendarDataSource
        .getEvents(start, end)
	.onEach {
	    //sync
	    localCalendarDataSource.deleteEvents(start, end)
	    localCalendarDataSource.insertEvents(it.map(EventResponse::toEvent))
	}.map {
	    localCalendarDataSource.getEvents(start, end).first()
	}.catch {
	    //서버 오류가 날 경우 저장된 local 데이터를 방출한다
	    emit(localCalendarDataSource.getEvents(start, end).first())
	}
}
```

야호~