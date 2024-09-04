# 📌 코드 스타일

### 1. 불필요한 임포트 제거 
- `cmd(ctrl) + option(alt) + o` **커밋 전 꼭!**
### 2. 코드 포맷팅 
- `cmd(ctrl) + option(alt) + L` **커밋 전 꼭!**
- 단축키 안 되면 아래 설정 확인!
<p align="center">
<img src="https://github.com/user-attachments/assets/46cff48b-0036-4031-bd60-848873a7ac10" width="600" height="250"/>
</p>
        
### 3. 메서드 주석 및 코드 주석
- `메서드 주석`은 메서드 윗 라인에서 `/**` 입력 - `Enter` 입력 후 설명 작성  
- `코드 주석`은 문장 끝 `Tab`키 1번 후 입력 또는 문장 윗 라인 입력
```java
/**
 * 로그인 폼 HTML 페이지를 반환하는 메서드
 * @return 유저 로그인 폼 HTML 페이지
 */
@GetMapping("/loginform")
public String loginForm() {
    // 로그인 폼 리턴
    return "users/login";   // 로그인 폼 리턴
}
```

<br/>

# 📌 네이밍 규칙
### 1. `Class` - PascalCase
### 2. `Field` - camelCase
### 3. `Method` - camelCase
### 4. `Package` - lowercase
### 5. `DB table` - snake_case
### 6. `DB Attribute` - snake_case

<br/>