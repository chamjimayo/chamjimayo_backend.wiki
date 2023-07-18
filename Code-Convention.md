## Code Convention
https://055055.tistory.com/97
## 자동 정렬

IntelliJ
MacOs: option + conmmend + L
Window: CTRL + ALT + L

로 자동정렬 후 PR

---

### Naming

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