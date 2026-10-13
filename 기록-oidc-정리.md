# oidc 헷갈렸던 부분들 정리

> 26.10.13

```
idp(Identity Provider): 사용자를 인증하고, 동의를 관리하며, 신원 정보가 담긴 토큰을 발급하는 권위 있는 주체

RP (Relying Party): IdP에 사용자 인증을 위임하여 로그인을 처리하는 애플리케이션 및 서비스

ID Token:  JWT(JSON Web Token) 형태로 발급되며, 사용자의 고유 식별자(sub)와 기본 프로필 정보(이름, 이메일 등)를 포함

state: CSRF 방지. RP가 랜덤으로 만들어 쿠키에 저장하고 authorize URL에 실어 보낸다.
       IdP는 손대지 않고 callback으로 그대로 돌려준다.
       callback이 RP 서버에 도착했을 때 쿠키에 저장한 값과 비교해서 다르면 RP가 거부한다.
       *쿠기가 RP 것이기 때문에 RP가 거부한다.

client_id: RP를 처음 idp에 등록할 때 딱 한번 생성후 idp db에 저장, RP는 이 값을 .env에 등록해서 씀

client_secret: client_id와 함께 발급되는 RP의 비밀번호. URL에 안 넣고 /token 요청 때만 씀.
               IdP는 해시로만 저장해서 처음 발급할 때만 볼 수 있음

• 주요 엔드포인트:
  - Authorization Endpoint: 사용자를 로그인·동의 화면으로 보내고,끝나면 code를 발급해서 redirect_uri로 돌려보내는 곳 (브라우저 경유)
  - Token Endpoint: 인가 코드를 ID 토큰 및 액세스 토큰으로 교환하는 서버 간 통신 지점
  - UserInfo Endpoint: 발급받은 액세스 토큰을 이용해 추가적인 사용자 정보를 조회하는 엔드포인트
```

## 로그인 흐름 정리

```mermaid
sequenceDiagram
    actor U as 사용자
    participant B as 브라우저
    participant RP as RP 서버 (shop.com)
    participant IdP as IdP (idp.com)

    U->>B: 로그인 버튼 클릭
    B->>RP: ① GET shop.com/login
    Note over RP: ② state 랜덤 생성 (a1b2)<br/>쿠키에 state 저장<br/>.env에서 client_id 꺼내 URL 조립
    RP-->>B: ③ 302 Location: idp.com/authorize?client_id=shop&state=a1b2...<br/>Set-Cookie: state=a1b2
    B->>IdP: ④ GET idp.com/authorize?client_id=shop&state=a1b2...<br/>(302를 받았으니 자동 이동)
    U->>IdP: ⑤ 아이디·비밀번호 입력 (처음이면 동의 화면)
    Note over IdP: ⑤ 사용자 확인<br/>code 랜덤 생성 (x7Kp)<br/>DB 저장: 누구 것, 어느 RP 것, 1분 뒤 만료
    IdP-->>B: ⑥ 302 Location: shop.com/callback?code=x7Kp&state=a1b2
    B->>RP: ⑦ GET shop.com/callback?code=x7Kp&state=a1b2<br/>Cookie: state=a1b2
    Note over RP: ⑦ URL의 state와 쿠키의 state 비교<br/>다르면 거부

    rect rgba(18, 124, 140, 0.12)
    Note over RP,IdP: 여기부터 브라우저 안 거침 (서버끼리 직접)
    RP->>IdP: ⑧ POST idp.com/token<br/>code=x7Kp + client_id + client_secret
    Note over IdP: ⑨ code 찾기, 만료 확인<br/>shop에게 준 code 맞나, secret 맞나<br/>code 사용 처리
    IdP-->>RP: ⑨ { id_token, access_token }
    end

    Note over RP: ⑩ id_token 검증 (jwks 공개키로 서명, iss·aud·exp)<br/>sub로 RP DB에서 사용자 찾기 (없으면 생성)<br/>RP 자체 세션 생성
    RP-->>B: ⑪ Set-Cookie: 세션 + 302 → shop.com/
    B-->>U: 로그인 끝!
```

1. 사용자가 RP 페이지에서 로그인 버튼 클릭
   → 브라우저가 RP 서버로 GET shop.com/login

2. RP 서버 안에서:
      state= 랜덤 생성('a1b2')
      쿠키에 state 저장 (나중에 비교하려고 기억해둠)
      URL 조립: client_id는 .env에서 꺼냄

3. RP 서버 -> 브라우저:
      302 Location: idp.com/authorize?client_id=shop&redirect_uri=shop.com/
                    callback&state=a1b2&response_type=code&scope=openid

4. 브라우저 -> idp:
      302를 받았으니 그 주소로 자동 이동

5. IdP 안에서:
      사용자가 아이디·비밀번호 입력 → IdP가 확인
      (처음 쓰는 RP면 "shop이 이메일을 보려고 합니다. 허용?" 동의 화면)
      code 랜덤 생성('x7Kp') → IdP DB에 저장 (누구 것, 어느 RP 것, 1분 뒤 만료)

6. IdP -> 브라우저:
      302 Location: shop.com/callback?code=x7Kp&state=a1b2

7. 브라우저 -> RP 서버:
      GET shop.com/callback?code=x7Kp&state=a1b2   (Cookie: state=a1b2)
      RP: URL의 state와 쿠키의 state 비교 → 다르면 거부

8. RP 서버 -> IdP:   ← 여기부터 브라우저 안 거침 (서버끼리 직접)
      POST idp.com/token
      code=x7Kp + client_id + client_secret

9. IdP -> RP 서버:
      IdP: code 찾기, 만료 안 됐나, shop에게 준 code가 맞나, secret 맞나 → code 사용 처리
      응답 { id_token, access_token }

10. RP 서버 안에서:
      id_token 검증 (/jwks 공개키로 서명 확인, iss·aud·exp 확인)
      sub로 RP DB에서 사용자 찾기 (없으면 새로 만들기)
      RP 자체 세션 생성

11. RP 서버 -> 브라우저:
      Set-Cookie: 세션  +  302 → shop.com/ (메인 화면)
      → 로그인 끝!

← [기록으로 돌아가기](기록)
