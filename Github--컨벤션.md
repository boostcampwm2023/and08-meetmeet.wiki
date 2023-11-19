## 1. Issue

1. Feat
    
    ```markdown
    ---
    name: Feat
    about: 프로젝트에 개발 기능 이슈
    title: "Feat"
    labels: "\U0001F4BB Feat"
    ---
    
    ## 💎 개발할 기능
    
    <!-- 어떤 기능을 구현할지 말씀해주세요. -->
    
    - [ ] feat-1
    
    ## 📖 참고 사항
    
    <!-- 레퍼런스, 스크린샷 등을 넣어 주세요. -->
    ```
    
2. Bug
    
    ```markdown
    ---
    name: Bug
    about: 프로젝트 버그 발생 이슈
    title: "Bug"
    labels: "\U0001F4BB Bug"
    ---
    
    ## 💎 문제 사항
    
    <!-- 어떤 문제가 발생했는지 말씀해주세요. -->
    
    - [ ] feat-1
    
    ## 📖 참고 사항
    
    <!-- 레퍼런스, 스크린샷 등을 넣어 주세요. -->
    ```
    
3. Enhancement
    
    ```markdown
    ---
    name: Enhancement
    about: 프로젝트 개선 사항
    title: "Enhancement"
    labels: "\U0001F4BB Bug"
    ---
    
    ## 💎 개선할 내용
    
    <!-- 어떤 것을 개선할지 명시해주세요. -->
    
    - [ ] feat-1
    
    ## 📖 참고 사항
    
    <!-- 레퍼런스, 스크린샷 등을 넣어 주세요. -->
    ```
    

## 2. Branch

1. 브랜치는 배포용 브랜치인 `main` 브랜치와 개발용 브랜치인 `dev` 브랜치로 나누어 관리한다.
2. 기능 단위로 feature branch를 생성하고, 아래의 이슈 단위로 branch를 생성하여 관리한다.
3. 브랜치 생성 규칙은 `{prefix}/{android/back}/#{issue number}-{feature name}` 에 맞춰서 작성한다.
    1. **`feature/android/#10-sign-in` `feature/backend/#12-sign-up` `refactor/android/#12-sign-up`**

## 3. Commit

1. 커밋 메세지 규칙은 유다 시티 컨벤션을 사용한다.

```markdown
feat: commit 핵심 내용 (이슈넘버)

---
body -> 해결 내용(필요한 경우 이유 설명)

---
<!-- 필요 시 --> 
Closes: #이슈 번호
See also: #이슈 번호
Co-authored-by: p-chanmin <pc_m111@naver.com>
Co-authored-by: agfalcon <agfalcon12@gmail.com>
Co-authored-by: LeeHaiLim <hailim1997@gmail.com>
Co-authored-by: chani1209 <01077590592@hanmail.net> --> 왜 저만 색이..
Co-authored-by: cdj2073 <daioww60@gamil.com>
```

- `Resolves`: 문의나, 요청에 의한 이슈에 해당하는 경우 이슈 번호
- `Closes`: 일반적인 개발과 관련된 이슈에 해당하는 경우 이슈 번호
- `Fixes`: 버그 픽스, 핫 픽스 관련 이슈에 해당하는 경우 이슈 번호
- `See also`: 커밋의 이슈와 연관되어 있는 이슈들이 존재 하는 경우, 또는 관련된 이슈들이 있는 경우 이슈 번호
- commit prefix:
    - bug : 버그 수정
    - docs : 문서 작업
    - refactor : 어디에도 해당하지 않는 코드 수정
    - enhancement : 개선, 리뷰 반영 등
    - !HOTFIX : 급한 수정
    - test : 테스팅 관련
    - chore : 어디에도 해당하지 않는 것들
    - style : 라인 포맷팅 등
    - build : 라이브러리 추가 등
    - ui/ux : ui 요소

## 4. Pull Request

1. PR 템플릿에 맞춰서 작성한다.
2. PR 제목은 `브랜치명 : PR에 대한 간단한 요약`으로 작성한다.
3. 리뷰이는 리뷰어를 배려해 최대한 자세히 상세히 열심히 작성한다.

```markdown
## 개요

<!-- 

- 이슈번호
- 한줄 설명
 
-->

## 설명

<!-- 

- 현재 Pr 설명 

-->

## 고민거리 (Optional) - 의견 받고싶은 부분 있으면 적어두기

<!-- 

### Q. ui 이벤트 처리를 어디서 해야할 지 모르겠어요...

-->

## 구현사진(Optional)
```

1. 리뷰어와 리뷰이는 모두 상대를 존중하는 태도로 작성한다.🙏

## 5. Merge

- 각 분야 별로 자신을 제외한 다른 사람들이 PR에 대해 리뷰를 진행 후 merge
- 코어 타임 내에 올리는 걸 권장
    - 코어 타임 내에 PR을 올릴 시 1시간 내로 리뷰 작성 해주기.
        - 코어 타임 외에 PR을 올릴 시 다음 날 오전까지 리뷰 작성 해주기.(`빨리 안해준다고 보채지 않기`)
    

## 6. Labels

1. feat
2. bug
3. docs
4. android
5. backend
6. refactor
7. enhancement
8. review
9. !HOTFIX
10. test
11. ui/ux