# wiki

- Branch Rule
    - main : 최종적으로 합치는 브랜치
    - develop : 개발과정 동안 사용하는 브랜치
    - feature : 기능을 개발하는 브랜치
    
    ---
    
    - feature 브랜치는 이슈번호로 작성
    - feature/#(issue_number)
    ex) feature/#1
- Code Convention
    
    IntelliJ 사용할 때 
    MacOs: option + conmmend + L
    Window: CTRL + ALT + L
    
    로 자동정렬 후 PR
    
    ## Naming
    
    - 변수는 CamelCase → userName
    - 패키지명은 소문자만 사용
    - ENUM이나 상수는 대문자 → REQUEST_ERROR
    - 함수명은 소문자로 시작하고 동사 → getUserId()
    - 클래스명은 명사로 작성 UpperCamelCase → UserEmail
    - LocalDateTime → xxxAt, LocalDate → xxxDt로 네이밍
        
        ### Controller 내 함수명
        
        - 대상 + 기능
            
            ex) userList() - 유저 목록 조회, userModify - 유저 정보 수정
            
        
        ### Service 내 함수명
        
        - 기능 + 대상
            
            ex) findUser() - 유저 조회, addToilet - 화장실 등록
            
- Commit Convention
    
    ### Commit Type
    
    > type #이슈번호 subject
    > 
    
    ### EXAMPLE
    
    > FEAT #100 소셜로그인 기능 구현
    > 
    
    ### Type 정리
    
    - FIX : 버그 수정
    - FEAT : 새로운 기능 구현
    - DEL : 쓸모없는 코드 삭제
    - REMOVE : 파일 삭제
    - REFACTOR : 내부 로직은 변경 하지 않고 기존의 코드 개선하는 리팩토링 시, 세미콜론 줄바꿈 포함
    - CHORE : 빌드 업무 수정, 패키지 매니저 수정 등 잡일
    - COMMENT : 필요한 주석 추가 및 변경
- Issue
    
    [Commit Type] + 이슈 제목
    
    - Commit type label 과 각자의 label 추가
    - Body는 체크리스트로
    
    ex)
    
    - 제목: Feat: 소셜로그인 구현
    
    > 
    > 
    > 
    > ### 🦾만들고자 하는 기능
    > 
    > 소셜로그인 기능
    > 
    > ### 📚해야하는 일
    > 
    > - [x]  google
    > - [x]  kakao
    > - [ ]  naver
- Pull Request
    - 제목: Type: 핵심적인 부분만 간략히
    - 내용: 간결하게 리스트 방식으로
    - footer: 이슈 트래커
    
    이슈 트래커
    
    - Fixes: 이슈 수정중
    - Resolves: 이슈 해결
    - Ref: 참고할 이슈 있을 때
    - Related to: 해당 커밋에 관련된 이슈번호
    
    > Example
    > 
    > 
    > 제목: Feat: 소셜로그인 구현
    > 
    > ### 🪵Branch
    > 
    > feature/#100
    > 
    > ### 🔖작업내용
    > 
    > 1. 구글 로그인
    > 2. 카카오 로그인
    > 3. 네이버 로그인
    > 
    > ### 📨관련 이슈
    > 
    > - Resolved: #100