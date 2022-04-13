- 백엔드
    - 파일명: PascalCase (ex: UserRepository)
    - 패키지명: 소문자
    - 클래스: PascalCase (ex : ClassName)
    - 변수: camelCase (ex : getId, userPassword)
    - 메소드 : camelCase (ex : getId, userPassword)
    - 상수: snake_case (ex: FILE_NUMBER)

<br>

- 프론트엔드
    - 변수: camelCase
    - 함수: camelCase (ex. const functionName= function () {})
    - 상수: SNAKE_CASE
    - vue 파일명: PascalCase
    - js 파일명: kebab-case
    - template구조
        - router: PascalCase
    - style구조
        - css 클래스: kebab-case
        - css 스타일 가이드: [https://code-study.tistory.com/18](https://code-study.tistory.com/18)
            - 선택자, 속성 전부 알파벳 순서
    - script구조(이하 리스트 순서대로 작성)
        - name
        - components
        - props
        - data : 단일 데이터를 상위에 명시,  form 구조를 하위에 명시
        - methods
        - Life Cycle Hook 순서 (beforeCreate → created → beforeMount → mounted → beforeUpdate → updated → beforeDestroy → destroyed)