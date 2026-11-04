[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/back.svg)](https://github.com/BBD-AES/security-gateway)

# Gateway 핵심 구현

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/home.svg)](https://github.com/BBD-AES/security-gateway/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/api.svg)](https://github.com/BBD-AES/security-gateway/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/architecture.svg)](https://github.com/BBD-AES/security-gateway/wiki/Architecture) ![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/core-selected.svg)

<br>

![요청 처리 흐름](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/request-sequence.svg)

<br>

## 웹과 모바일 인증

웹은 Gateway에서 Keycloak OIDC 로그인을 진행하고 서버 세션으로 인증 상태를 유지합니다. 업무 서비스로 보낼 때는 TokenRelay를 적용합니다. 모바일은 앱이 보낸 Bearer JWT를 검증한 뒤 Redis 세션 정책을 적용합니다.

<br><br>

## 모바일 동시 로그인 처리

Redis에서 사용자 `sub`에 연결된 `sid`가 없으면 등록하고, 동일하면 허용하며, 다르면 거절합니다. 조회와 조건부 저장을 Lua 스크립트로 묶어 동시에 들어온 두 세션이 모두 빈 값을 읽는 경쟁을 방지합니다.

<br><br>

## SCIM 요청 라우팅

외부 인사 시스템의 SCIM 요청은 별도 보안 체인에서 JWT와 허용된 클라이언트를 확인한 뒤 User Service로 전달합니다. 계정 저장과 Snapshot 삭제는 [User Service](https://github.com/BBD-AES/user/wiki/Architecture)가 담당합니다.

> [!NOTE]
> Gateway에서 인증과 라우팅을 처리한 뒤 업무 서비스의 경량 프레임워크가 현재 사용자 상태와 역할로 인가를 판단합니다.

<br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/back.svg)](https://github.com/BBD-AES/security-gateway)
