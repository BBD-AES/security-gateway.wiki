[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/back.svg)](https://github.com/BBD-AES/security-gateway)

# API 명세

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/home.svg)](https://github.com/BBD-AES/security-gateway/wiki/Home) ![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/api-selected.svg) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/architecture.svg)](https://github.com/BBD-AES/security-gateway/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/core.svg)](https://github.com/BBD-AES/security-gateway/wiki/Core-Implementation)

<br>

## Gateway 직접 제공 API

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /api/auth/me` | 현재 인증 사용자 확인 |
| `GET /api/auth/token` | 웹 세션의 토큰 확인 경로. 설정에 따라 노출 제한 |
| `POST /api/auth/mobile/logout` | 모바일 로그인 세션 해제 |
| `GET /api/csrf` | 웹 요청에 사용할 CSRF 토큰 조회 |
| `GET /health` | 서비스 상태 확인 |

## 서비스 라우팅

| 경로 패턴 | 대상 | 처리 |
| --- | --- | --- |
| `/user/scim/**` | User Service | SCIM 보안 체인에서 JWT와 클라이언트 확인 |
| `/user/**`, `/item/**`, `/inventory/**` | User, Item, Inventory | 서비스별 라우팅과 TokenRelay 설정 |
| `/procurement/**`, `/sales/**` | Procurement, Sales | 서비스별 라우팅과 TokenRelay 설정 |

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/security-gateway/assets/back.svg)](https://github.com/BBD-AES/security-gateway)
