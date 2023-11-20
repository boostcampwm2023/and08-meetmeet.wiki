### 자동 로그인 로직은 어떻게 할 것?

1. splash 화면에서 accessToken의 만료를 확인 할 것인가?
2. splash 화면에서는 accessToken과 refreshToken의 존재 여부만 확인하고 Main화면으로 이동할 것인가?

---

- 1번의 경우
    - accessToken이 사용 가능한지 판별하고 Main 화면으로 이동해야 자연스럽고, Main 화면으로 이동했다가 만료 되었을 경우 다시 돌아오는 것은 부자연스럽다.
    - accessToken이 사용 가능한지 판별하기 위해서 splash 화면이 존재하는 것 아닌가.
- 2번의 경우
    - 어차피 Main에 진입한 후 API를 호출 할 때, accessToken의 만료와 refreshToken의 만료를 확인할 것인데 중복된 로직이 존재한다면 그냥 하나의 로직으로 구현해도 괜찮지 않나.

---

- 1번의 경우로 구현
- splash 화면에서 accessToken의 만료와 refreshToken의 만료를 확인하고 이동하는 것으로 구현한다.
- API를 하나 추가하고, token의 만료를 확인하는 API가 있다면 더 자연스러운 로직으로 구현할 수 있을 것 같다.