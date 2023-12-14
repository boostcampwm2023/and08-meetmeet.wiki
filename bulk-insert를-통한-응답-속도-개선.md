### 결론

TypeORM에서 bulk insert를 하려면 `save`가 아닌 `insert`를 사용하자..!!

### 개요

반복 일정을 생성하고 삭제하는 API의 느린 응답 속도에 대해서 문제점을 분석하고 이를 해결하기 위한 방법에 대해서 고민해봤다.

API를 만들고 응답 속도에 대해서는 따로 측정해보지 않았었는데, 안드로이드와 연결 후 앱으로 테스트를 해보며 일정을 생성하고 삭제하는데 응답 속도가 굉장히 느리다는 것을 깨달았다. 또한 1970년부터 2038년 1월까지 `TIMESTAMP`가 지원하는 범위 내에서 하루 반복 일정을 추가했을 때 서버가 다운되는 현상이 발생했었다. 🥲

사용자의 입장에서 눈에 띄게 느린 속도로 불편함을 줄 수 있어 긴 응답 속도의 원인과 개선 방안을 찾아보려 한다.

### 문제 상황

- 로컬에서 한달 간 매일 반복되는 일정을 추가했을 때 응답 속도 : **2.29s**
    - 약 30개의 일정을 추가하는데에도 2초 이상의 시간이 소요되었다.

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/a39fc4c2-c649-47e5-86b0-58530a813d05)

### 원인

```tsx
// createRepeatEvent 중 일부

const events = [];

while (endDateCursor < endDate) {
  const event = this.eventRepository.create({
    ...createScheduleDto,
    calendar,
    repeatPolicy,
    startDate: new Date(startDateCursor),
    endDate: new Date(endDateCursor),
  });

  events.push(event);

  if (
    createScheduleDto.repeatTerm &&
    createScheduleDto.repeatFrequency != null
  ) {
    startDateCursor = this.incrementDate(
      startDateCursor,
      createScheduleDto.repeatTerm,
      createScheduleDto.repeatFrequency,
    );
    endDateCursor = this.incrementDate(
      endDateCursor,
      createScheduleDto.repeatTerm,
      createScheduleDto.repeatFrequency,
    );
  }
}

return await this.eventRepository.save(events);
```

```tsx
async createDetailBulk(createScheduleDto: CreateScheduleDto, count: number) {
  const detailArray = [];
  for (let i = 0; i < count; i++) {
    const detail = this.detailRepository.create({
      ...createScheduleDto,
    });
    detailArray.push(detail);
  }
  return await this.detailRepository.save(detailArray);
}
```

여러 엔티티를 삽입할 때 위와 같이 엔티티 배열을 만들어 `save`해줬다.

이 때 우리가 기대했던 쿼리는 아래와 같이 하나의 쿼리에서 여러 엔티티들을 한 번에 삽입하는 것이었다.

```sql
INSERT INTO event VALUES (), (), (), ...
```

그러나 TypeORM의 `logging: true` 옵션으로 실제 쿼리를 확인해본 결과 그냥 `for`문에서 하나씩 `save`하는 것과 마찬가지로 엔티티의 수만큼 `insert`, `select`를 반복했다.

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/8133edcd-5e00-4538-89fe-16ae6a6de7d0)

> `save` 시 `reload: false` 옵션을 통해 불필요한 select 쿼리를 없앨 수 있다.
> 

### 해결 방안

우리가 원했던 것처럼 bulk insert를 하기 위해서는 TypeORM의 `insert()`를 사용하면 된다.

`insert()`에서는 `save()`와 달리 삽입한 엔티티를 반환하지 않고 `InsertResult`를 반환하기에 삽입된 결과가 필요할 경우에는 추가적으로 `InsertResult`의 `identifiers`를 통해 다시 `select`하도록 했다.

결과적으로 수정된 코드는 아래와 같다.

```tsx
// createRepeatEvent 중 일부
const events: Event[] = [];
let startDateCursor = new Date(createScheduleDto.startDate);
let endDateCursor = new Date(createScheduleDto.endDate);

while (endDateCursor <= repeatEndDate) {
  const event = this.eventRepository.create({
    ...createScheduleDto,
    calendar,
    repeatPolicy,
    startDate: new Date(startDateCursor), // 새로운 Date 객체 생성
    endDate: new Date(endDateCursor),
  });

  events.push(event);

  startDateCursor = this.incrementDate(
    startDateCursor,
    repeatTerm,
    repeatFrequency,
  );
  endDateCursor = this.incrementDate(
    endDateCursor,
    repeatTerm,
    repeatFrequency,
  );
}

// 수정된 부분
const result = await this.eventRepository.insert(events);

return await this.eventRepository.find({
  where: { id: In(result.identifiers.map((identifier) => identifier.id)) },
});
```

```tsx
async createDetailBulk(createScheduleDto: CreateScheduleDto, count: number) {
	const detailArray = [...new Array(count)].map(() =>
	  this.detailRepository.create({
	    ...createScheduleDto,
	  }),
	);
	
  // 수정된 부분
	const result = await this.detailRepository.insert(detailArray);
	return await this.detailRepository.find({
	  where: { id: In(result.identifiers.map((identifier) => identifier.id)) },
	});
}
```

- 로컬에서 한달 간 매일 반복되는 일정을 추가했을 때 응답 속도 : **2.29s → 431ms**

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/2f465a94-f4d3-4118-a57d-3a9754f887eb)

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/aa1c855a-18a5-4318-82ba-4f549bed11f3)

- **save, promise.all, insert 비교 (30개의 엔티티를 생성하는 경우)**
    
    ### save
    
    ```tsx
    await this.eventRepository.save(events);
    ```
    
    <img src="https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/aac4a056-efb3-410f-b09e-84bc6b4de4c4" width=500>
    
    ### Promise.all
    
    ```tsx
    await Promise.all(
      events.map(
        async((event) => {
          await this.eventRepository.save(event);
        }),
      ),
    );
    ```
    
    
    <img src="https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/7cde9e93-c164-4b3b-8c6f-b3b06f57e5a5" width=500>

    
    ### insert
    
    - save를 할 경우에는 저장된 엔티티를 반환해주지만 insert는 InsertResult를 반환하여 다시 select를 통해 엔티티를 조회
    
    ```tsx
    const result = await this.eventRepository.insert(events);
    
    await this.eventRepository.find({
      where: { id: In(result.identifiers.map((identifier) => identifier.id)) },
    });
    ```
    
    <img src="https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/a737843a-c4ae-49be-a004-12df45d2e9e3" width=500>
    
    ### 결과
    
    save (962ms) < Promise.all (569ms) < insert (71ms)
    

### 응답 속도 비교

- 1년간 매일 반복되는 이벤트를 추가할 때 응답 시간 : **25s → 600ms**
    - 추가하려는 일정이 많아질수록 응답 속도 차이가 많이 난다.
    - bulk insert를 하는 것만으로도 응답 시간이 훨씬 단축되었다.

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/e72a2f12-d6cf-47e8-8d1f-a6befd355d64)

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/79151181/ea2026cf-d5c8-4a8f-9a7c-54cfd4337d5b)