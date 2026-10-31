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

[OIDC 로그인 흐름 — 인터랙티브 다이어그램](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/)

브라우저 · RP · IdP 사이의 화살표를 클릭하면 각 단계의 요청·응답과 저장 데이터를 확인 가능하다.

- [전체 흐름 1~11번](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#flow/1/all)
- [nonce 이동 경로](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#flow/5/nonce)
- [PKCE: challenge와 verifier](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#flow/8/pkce)
- [개념 정리](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#concepts)
- [검증 실험](https://oidc-flow-lab-jungsik.lcnine-2787.chatgpt.site/#lab)

## QnA

### Q1. client_id 값은 처음에 idp에서 등록하는건데 공개되어도 상관없다고? 그럼 남이 내 client_id를 가져다 쓰면?

- 공개되어도 상관 없고, 막아주는 장치가있다.
- redirect_uri 화이트리스트: IdP는 등록된 redirect_uri로만 code를 보낸다. 공격자가 client_id를 베껴도 code는
     공격자 서버가 아니라 진짜 shop으로 간다.
- client_secret: code를 토큰으로 바꾸는 /token 요청은 서버끼리 하고, 여기서 client_secret이 필요한데, code를 훔쳐도 secret이 없으면 토큰을 못 받음
- PKCE: code를 받은 그 클라이언트만 교환할 수 있게 한 번 더 묶어 줌

← [기록으로 돌아가기](기록)
