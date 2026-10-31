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

nonce: "number used once" = 한 번만 쓰는 랜덤값. id_token 재사용(끼워 넣기) 방지.
       RP가 로그인할 때마다 새로 만들어 쿠키에 저장하고 authorize URL에 실어 보낸다.
       IdP는 code와 같이 DB에 저장해 뒀다가, id_token 안에 그대로 넣어 준다.
       RP가 id_token을 받으면 안의 nonce와 쿠키의 nonce를 비교해서 다르면 거부한다.
       *state는 callback URL(7번)을, nonce는 id_token(10번)을 지킨다.

client_id: RP를 처음 idp에 등록할 때 딱 한번 생성후 idp db에 저장, RP는 이 값을 .env에 등록해서 씀

client_secret: client_id와 함께 발급되는 RP의 비밀번호. URL에 안 넣고 /token 요청 때만 씀.
               IdP는 해시로만 저장해서 처음 발급할 때만 볼 수 있음

• 주요 엔드포인트:
  - Authorization Endpoint: 사용자를 로그인·동의 화면으로 보내고,끝나면 code를 발급해서 redirect_uri로 돌려보내는 곳 (브라우저 경유)
  - Token Endpoint: 인가 코드를 ID 토큰 및 액세스 토큰으로 교환하는 서버 간 통신 지점
  - UserInfo Endpoint: 발급받은 액세스 토큰을 이용해 추가적인 사용자 정보를 조회하는 엔드포인트
```

## 로그인 흐름 정리

**[🧭 OIDC Flow Lab — 클릭하며 로그인 흐름 따라가기](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/)**

브라우저 · RP · IdP 사이의 화살표를 클릭하면 각 단계의 요청·응답과 저장 데이터를 확인할 수 있습니다.

- [전체 흐름 1~11번](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#flow/1/all)
- [nonce가 이동하고 저장되는 과정](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#flow/5/nonce)
- [PKCE: challenge와 verifier 따라가기](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#flow/8/pkce)
- [헷갈렸던 개념 연결](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#concepts)
- [검증 실험실: 값이 틀리면 어디서 막힐까?](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#lab)

> 2026.10.31 `feature/oidc` 기준으로 정리했습니다. 현재 code 만료는 **5분(300초)**이며, PKCE S256의 정확한 계산은 `BASE64URL(SHA256(code_verifier))`입니다. 사이트에서 현재 구현과 예정 흐름을 구분합니다. 아래 1~11번은 기존 학습 기록입니다.

1. 사용자가 RP 페이지에서 로그인 버튼 클릭 <br/>
   → 브라우저가 RP 서버로 GET shop.com/login

2. RP 서버 안에서: <br/>
      state= 랜덤 생성('a1b2') <br/>
      nonce= 랜덤 생성('n9Qz') <br/>
      code_verifier= 랜덤 생성('v3Rm') → code_challenge = sha256('v3Rm') <br/>
      쿠키에 state·nonce·code_verifier 저장 (나중에 비교하려고 기억해둠) <br/>
      URL 조립: client_id는 .env에서 꺼냄

3. RP 서버 -> 브라우저: <br/>
      302 Location: idp.com/authorize?client_id=shop&redirect_uri=shop.com/ <br/>
                    callback&state=a1b2&response_type=code&scope=openid <br/>
                    &nonce=n9Qz&code_challenge=sha256(v3Rm)&code_challenge_method=S256

4. 브라우저 -> idp: <br/>
      302를 받았으니 그 주소로 자동 이동

5. IdP 안에서: <br/>
      사용자가 아이디·비밀번호 입력 → IdP가 확인 <br/>
      (처음 쓰는 RP면 "shop이 이메일을 보려고 합니다. 허용?" 동의 화면) <br/>
      code 랜덤 생성('x7Kp') → IdP DB에 원문 말고 code_hash로 저장 <br/>
      (누구 것, 어느 RP 것, redirect_uri, nonce, code_challenge, 1분 뒤 만료) = oidc_authorization_code 테이블

6. IdP -> 브라우저: <br/>
      302 Location: shop.com/callback?code=x7Kp&state=a1b2

7. 브라우저 -> RP 서버: <br/>
      GET shop.com/callback?code=x7Kp&state=a1b2   (Cookie: state=a1b2) <br/>
      RP: URL의 state와 쿠키의 state 비교 → 다르면 거부

8. RP 서버 -> IdP:   ← 여기부터 브라우저 안 거침 (서버끼리 직접) <br/>
      POST idp.com/token <br/>
      code=x7Kp + client_id + client_secret + code_verifier(v3Rm) + redirect_uri

9. IdP -> RP 서버: <br/>
      IdP: code_hash로 찾기, 만료 안 됐나, 이미 썼나, shop에게 준 code가 맞나, secret 맞나 <br/>
           redirect_uri 같나, sha256(v3Rm) = code_challenge 인가 → code 사용 처리 <br/>
           id_token 안에 sub·nonce(n9Qz) 넣고 서명 <br/>
      응답 { id_token, access_token }

10. RP 서버 안에서: <br/>
      id_token 검증 (/jwks 공개키로 서명 확인, iss·aud·exp 확인) <br/>
      id_token 안 nonce와 쿠키의 nonce 비교 → 다르면 거부 <br/>
      sub로 RP DB에서 사용자 찾기 (없으면 새로 만들기) <br/>
      RP 자체 세션 생성

11. RP 서버 -> 브라우저: <br/>
      Set-Cookie: 세션  +  302 → shop.com/ (메인 화면) <br/>
      → 로그인 끝!

## QnA

### Q1. client_id 값은 처음에 idp에서 등록하는건데 공개되어도 상관없다고? 그럼 남이 내 client_id를 가져다 쓰면?

- 공개되어도 상관 없고, 막아주는 장치가있다.
- redirect_uri 화이트리스트: IdP는 등록된 redirect_uri로만 code를 보낸다. 공격자가 client_id를 베껴도 code는
     공격자 서버가 아니라 진짜 shop으로 간다.
- client_secret: code를 토큰으로 바꾸는 /token 요청은 서버끼리 하고, 여기서 client_secret이 필요한데, code를 훔쳐도 secret이 없으면 토큰을 못 받음
- PKCE: code를 받은 그 클라이언트만 교환할 수 있게 한 번 더 묶어 줌

← [기록으로 돌아가기](기록)
