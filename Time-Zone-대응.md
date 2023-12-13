우리 프로젝트는 현재 일정 추가, 수정, 검색 등 여러 화면에서 날짜 구간 선택하는 기능을 요구하고 있으며, 이를 위해 material design component의 material date picker 를 사용했다.

일정 검색화면의 경우 spinner로 2주, 2개월, 6개월의 구간을 선택할 수 있고 date picker를 통해 직접 구간을 설정할 수도 있다. 

사용자 편의를 위해 date picker가 현재 선택된 구간을 미리 선택한 상태로 켜지게 설정했다. 코드는 다음과 같다.

```kotlin
binding.searchEventTvDateRange.setOnClickListener {
    datePickerBuilder.build().apply {
        this.addOnPositiveButtonClickListener {
	    viewModel.setSearchDateRange(it)
	    binding.searchEventSpinner.setSelection(0)
	}
    }.show(supportFragmentManager, "datePicker")
}

lifecycleScope.launch {
    viewModel.searchDateRange.collectLatest {
	datePickerBuilder.setSelection(it)
    }
}
```

 그런데 생성된 date picker의 시작일이 원하는 날짜보다 계속 하루가 이른 문제가 발생했다..

<img width="300" alt="1" src="https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/69d8cbf9-e37e-4b3b-ade6-4d8ed7a4577b">
<br/>
<img width="300" alt="2" src="https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/c319bfb6-8de2-469e-ba1e-4bf2ad7770bb">

원하는 날짜는 12월 5일인데 12월 4일로 나타난다..

date picker로 선택한 날짜가 반영될 때도 마찬가지 였다.

<img width="300" alt="3" src="https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/07019c9e-88fd-417b-9a6b-c56aebc58d96">
<br/>
<img width="300" alt="4" src="https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/9f29ec84-5fed-46a2-8037-af7487d89b73">

date picker로 선택된 시간이 원하는 시간보다 9시간 느린 것이다.. 이건 왜일까?

MaterialDatePicker 에서 의존하는 RangeDateSelector.java의 코드를 보면 알 수 있다

```kotlin
@Override
public void setSelection(@NonNull Pair<Long, Long> selection) {
    if (selection.first != null && selection.second != null) {
      Preconditions.checkArgument(isValidRange(selection.first, selection.second));
    }
    selectedStartItem =
        selection.first == null ? null : UtcDates.canonicalYearMonthDay(selection.first);
    selectedEndItem =
        selection.second == null ? null : UtcDates.canonicalYearMonthDay(selection.second);
}
```

보다시피 material date picker의 시간은 영국(UTC)에서 흐르고 있기 때문에 UTC+9인 한국의 시간을 기준으로 값을 넣어선 안되는 것이다.. 

현재 날짜가 제대로 표시되는 이유는 시스템 날짜를 utc타임존으로 변경하여 추가하고 있기 때문이다

```kotlin
static Calendar getTodayCalendar() {
    Calendar today = getTimeSource().now();
    today.set(Calendar.HOUR_OF_DAY, 0);
    today.set(Calendar.MINUTE, 0);
    today.set(Calendar.SECOND, 0);
    today.set(Calendar.MILLISECOND, 0);
    today.setTimeZone(getTimeZone());
    return today;
} 
```

원인을 알았으니 해당 컴포넌트에 값을 설정하거나 가져올때 한국과 영국의 시차만큼 조정해서 가져온다면 해당 버그는 쉽게 해결할 수 있을 것이다 하지만…

### <span style="color:#fff5b1">단순히 9시간을 더하고 빼는 것으로 해결했다고 볼 수 있을까..?</span>

당장 눈 앞에 보이는 문제는 없어진 것으로 보인다. 그렇지만 우리는 사용자가 어떠한 환경에서 어플을 사용할 지 모른다. 한국인 사용자만을 대상으로 한다고 하더라도 해당 사용자가 외국에 거주하거나 여행을 떠나 다른 시간대에서 어플을 사용할 수도 있다. 혹은 한국에 살면서 유럽의 시간대로 생활하고자 하는 별종일지도 모른다. 

서버에 시간을 시간 정보를 보낼때도 마찬가지다. 우리 어플은 `yyyy-MM-dd'T'HH:mm:ss.SSSXXX` 의 ISO date time format으로 서버와 시간 정보를 주고받는데, 명확한 기준이 없다면 동티모르의 9시와 대한민국의 9시가 서버에 동일하게 저장될 수도 있는 것이다. 

때문에 명확한 기준을 정해 시간과 관련한 데이터를 처리해야할 필요가 있다고 생각했다.

정한 기준은 아래와 같다.

- 서버 I/O는 UTC를 기준으로 한다(db 시간).
- 앱 내에서는 Long 형태의 Epoch milli(Unix time)를 사용한다.
    - Room에서는 TypeConverter를 사용해야 date 같이 복잡한 형태의 데이터를 저장할 수 있다.
    - Room에서 데이터를 가져올 때 날짜를 기준으로 select 하기 때문에 comparable한 타입을 사용해야 한다.
- 날짜 연산 및 파싱에는 Java time api의 LocalDateTime 라이브러리를 사용한다.
    - immutable 하기 때문에 안전하게 사용할 수 있다.

ZonedDateTime을 통해 타임존에 따른 datetime를 가져오고 타임존 간 datetime의 변경이 가능하다. DST(daylight saving time, 썸머타임)와 같은 예외사항에 대한 정보도 반영되기 때문에 더 광범위한 문제해결이 가능하다 최고..!

캘린더 어플이라 날짜 관련 처리가 필요한 곳이 많이 때문에, 앱 패키지 최상단에 관련 아래와 같은 utility 확장 함수들을 작성하여 필요에 따라 사용할 수 있도록 했다.

```kotlin
fun LocalDateTime.toLong(zoneId: ZoneId): Long {
    return atZone(zoneId).toInstant().toEpochMilli()
}

fun Long.toLocalDateTime(zoneId: ZoneId): LocalDateTime {
    return Instant.ofEpochMilli(this).atZone(zoneId).toLocalDateTime()
}

fun Long.toDateString(format: DateTimeFormat, zoneId: ZoneId): String {
    return Instant.ofEpochMilli(this).atZone(zoneId).format(format.formatter)
}

fun String.toTimeStampLong(format: DateTimeFormat, zoneId: ZoneId): Long {
    if (this.isEmpty()) return 0
    return try {
        LocalDateTime.parse(this, format.formatter).toLong(zoneId)
    } catch (e: DateTimeParseException) {
        LocalDate.parse(this, format.formatter).toStartLong(zoneId)
    }
}

fun String.toLocalDateTime(format: DateTimeFormat): LocalDateTime? {
    return try {
        LocalDateTime.parse(this, format.formatter)
    } catch (e: DateTimeParseException) {
        null
    }
}
```

아래와 같이 UI나 서버i/o에 사용하기 위한 포매터들을 미리 정의해 두었다.

<img width="600" alt="5" src="https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/bf068ca0-0e25-4333-8e44-1ebe3251047f">

이렇게 규칙을 정하고 관련 메서드들을 util로 구현해두니까 팀 내에서 날짜 및 시간 관련 이슈로 고민하는 일은 사라졌다..
팀원들이 내가 정의해둔 클래스와 메서드 덕에 편하게 코드를 작성할 수 있다는 칭찬을 해줘서 기분이 좋았당..

이제 우리 어플은 다양한 시간대를 지원하는 다국적 어플에 한발짝 가까워졌다..!!

|한국에서 어플을 켰을 때|뉴욕에서 어플을 켰을때|
|-----------------|-----------------|
|<img height=500 alt="6" src="https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/47d52190-824d-45c1-9dc0-0d17bbd51acc">|<img height=500 alt="7" src="https://github.com/boostcampwm2023/and08-meetmeet/assets/83488485/b5a18228-bd1e-4474-983b-b959b3b098a6">|

야호~