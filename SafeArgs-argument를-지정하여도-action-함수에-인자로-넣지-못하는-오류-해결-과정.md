Jetpack Navigation을 통해 화면을 전환할 때 SafeArgs를 통해 화면을 전환하고 argument를 추가하여 화면 전환 간에 인자를 안전하게 전달할 수 있다고 공식문서에 나온다.

하지만, 이상하게 argument를 추가하고 navigate를 할 때 인자를 넣으면 알 수 없는 오류가 발생한다.

```kotlin
private fun navigateToProfileSettingFragment() {
        findNavController().navigate(EntranceFragmentDirections.actionEntranceFragmentToSettingProfileFragment(true))
    }
```

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/59364681/81f06f05-43b8-4420-9441-15921a441b68)

분명, argument를 추가하고 값을 넣는데 오류가 떠서 구글링을 해보았지만 별다른 해결책을 찾지 못함… 너무 답답해서 공식 문서를 다시 한번 정독을 하던 중에 아래와 같은 글을 보았다.

> 단일 메서드(`actionSpecifyAmountFragmentToConfirmationFragment()`)를 가진 `SpecifyAmountFragmentDirections` 클래스와 내부 클래스(`ActionSpecifyAmountFragmentToConfirmationFragment`)를 생성합니다. 내부 클래스는 `NavDirections`에서 파생된 클래스이며 연결된 작업 ID와 `float` 매개변수를 저장합니다. 그런 다음 아래 예와 같이 반환된 `NavDirections` 객체를 직접 `navigate()`에 전달하면 됩니다.
> 

그렇다면, 빌드 시에 `EntracneFragmentDirections` 클래스가 생성될 것이고 `Build` 파일을 뒤지다 보면 이에 따라 `actionEntranceFragmentToSettingProfileFragment` 에 인자를 넣을 수 있는 지 확인할 수 있을 것이다.

파일의 위치를 찾다보니 safe-args로 생성된 클래스들은 아래의 경로에 모여 있었다.

![image](https://github.com/boostcampwm2023/and08-meetmeet/assets/59364681/d6118ac5-954e-492b-a61b-f362ccd29635)


```kotlin
@NonNull
    @SuppressWarnings("unchecked")
    public ActionEntranceFragmentToSettingProfileFragment setIsFirstSignIn(boolean isFirstSignIn) {
      this.arguments.put("isFirstSignIn", isFirstSignIn);
      return this;
    }

    @Override
    @SuppressWarnings("unchecked")
    @NonNull
    public Bundle getArguments() {
      Bundle __result = new Bundle();
      if (arguments.containsKey("isFirstSignIn")) {
        boolean isFirstSignIn = (boolean) arguments.get("isFirstSignIn");
        __result.putBoolean("isFirstSignIn", isFirstSignIn);
      } else {
        __result.putBoolean("isFirstSignIn", false);
      }
      return __result;
    }

    @Override
    public int getActionId() {
      return R.id.action_entrance_fragment_to_setting_profile_fragment;
    }

    @SuppressWarnings("unchecked")
    public boolean getIsFirstSignIn() {
      return (boolean) arguments.get("isFirstSignIn");
    }

    @Override
    public boolean equals(Object object) {
      if (this == object) {
          return true;
      }
      if (object == null || getClass() != object.getClass()) {
          return false;
      }
      ActionEntranceFragmentToSettingProfileFragment that = (ActionEntranceFragmentToSettingProfileFragment) object;
      if (arguments.containsKey("isFirstSignIn") != that.arguments.containsKey("isFirstSignIn")) {
        return false;
      }
      if (getIsFirstSignIn() != that.getIsFirstSignIn()) {
        return false;
      }
      if (getActionId() != that.getActionId()) {
        return false;
      }
      return true;
    }

    @Override
    public int hashCode() {
      int result = 1;
      result = 31 * result + (getIsFirstSignIn() ? 1 : 0);
      result = 31 * result + getActionId();
      return result;
    }

    @Override
    public String toString() {
      return "ActionEntranceFragmentToSettingProfileFragment(actionId=" + getActionId() + "){"
          + "isFirstSignIn=" + getIsFirstSignIn()
          + "}";
    }
  }
```

코드를 보니 인자로 지정한 `getFirstSignIn` 이 존재하고 있다. `getFirstSignIn` 에 대한 `getter` 와 `setter` 함수도 존재한다.
가만 보니 이상한게 arguments를 HashMap으로 관리하는데 클래스가 생성될 때 arguments를 삽입하는 부분이 없다….  생성자에 분명 있어야할 것 같은데… 그런 코드는 없다… 

```kotlin
@NonNull
  public static ActionEntranceFragmentToSettingProfileFragment actionEntranceFragmentToSettingProfileFragment(
      ) {
    return new ActionEntranceFragmentToSettingProfileFragment();
  } 
```

- `actionEntranceFragmentToSettingProfileFragment` 을 호출하여 `navigate` 를 하는데 이 부분을 수정해보기로 했다.
- 다행히 `ActionEntranceFragmentToSettingProfileFragment` 클래스 안에 `argument` 를 `HashMap` 에 넣는 함수는 `public` 으로 지정이 되어있다.

```kotlin
@NonNull
    @SuppressWarnings("unchecked")
    public ActionEntranceFragmentToSettingProfileFragment setIsFirstSignIn(boolean isFirstSignIn) {
      this.arguments.put("isFirstSignIn", isFirstSignIn);
      return this;
    }
```

- 그래서 navigate 하는 부분의 코드를 아래와 같이 수정.

```kotlin
private fun navigateToProfileSettingFragment() {
        findNavController().navigate(EntranceFragmentDirections.actionEntranceFragmentToSettingProfileFragment().setIsFirstSignIn(true))
    }
```

- 무사히 빌드가 되고 테스트 결과 !!! 성공적으로 화면 전환이 되고 인자도 잘 전달된다!!

### 추가사항
확인해 본 결과 전달 인자에 default Value를 넣으면 위의 방법을 사용해야 하고 default Value를 빼야하면 바로 넣을 수 있다.