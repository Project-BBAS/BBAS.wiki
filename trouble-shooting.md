<details>
  <summary>403 forbidden 발생</summary>

  <br>

  **문제사항** <br>
  1. 회원가입 로직을 간단히 구현 후 테스트를 위해 postman으로 json 값을 post 요청<br>
  2. 비밀번호를 encode 하는 부분에서 raw password가 null 이라는 에러메시지와 함께 postman 응답 쪽에서 403 발생 <br>

  <br>

  **해결** <br>
  실수로 dto를 넘겨주는 파라미터에 @RequestBody를 붙여주지 않아 생긴 오류 <br>
  Spring의 경우 @RequestBody를 통해 HttpMessageConverter로 json 형식의 데이터를 java 객체로 변환해서 넘겨줌 <br>

  <br>

  추가로 경로별 인가 작업 시 엔드포인트 명시 <br>

  ```
http.authorizeHttpRequests((auth) -> auth <br>
                        .requestMatchers("api/login", "/","/api/signUp").permitAll()
```

</details>