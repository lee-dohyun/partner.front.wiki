# 아키텍처 · 라우팅 · 보안 경계

## 1. 보안 경계 (`proxy.ts` + `lib/proxy-rules.ts`)

`partner.posselect.com` 은 게이트웨이 `protected-hosts` 에 속하지 않습니다. 게이트웨이는 비-API 쓰기 차단(`partner-front-block-write`)과 `/api/login` 레이트리밋만 적용하고 신원 헤더는 지우므로, **`proxy.ts` 와 `product.api` 가 보안 경계 전체**를 담당합니다.

1. **`matcher` 제한**: `proxy.ts` 는 `["/partner/:path*", "/api/partner/:path*"]` 만 보호합니다. 새 화면·API는 반드시 이 두 prefix 아래에 둡니다.
2. **토큰 검증 & 자동 갱신**: 5분 수명의 액세스 토큰이 만료되면 `REFRESH_COOKIE` 로 자동 갱신하여 입력 폼 작성 중 로그아웃을 방지합니다.
3. **헤더 위조 방지**: `proxy.ts` 는 들어온 `x-partner-verified-token` 헤더를 무조건 삭제한 뒤 검증된 토큰으로 새로 기록합니다.
4. **판매자 범위 강제**: `partner.front` 요청 본문/경로로 `sellerId` 를 지정하지 않으며, 최종 인가와 데이터 범위 격리는 `product.api` 가 `partner` realm JWKS 재검증 + `seller_id` 클레임으로 강제합니다.
5. **Allow-list 프록시 (`lib/proxy-rules.ts`)**: `app/api/partner/[...path]/route.ts` 는 allow-list 에 등록된 `product.api` `/api/partner/**` 경로만 중계합니다.
6. **바이트 시그니처 이미지 업로드 (`lib/upload.ts`)**: 확장자·`Content-Type` 이 아니라 파일 바이트 시그니처로 포맷을 판정(SVG 차단)하고, `cdn/products/partner/*` prefix 전용 MinIO 계정으로 업로드합니다.
7. **Keycloak 계정 API 제한**: `partner` realm 은 사용자가 자신의 `seller_id` 속성을 수정하지 못하도록 `manage-account` 기본 역할을 제거한 상태로 유지합니다.

---

## 2. 라우트 구성 (`app/`)

| 경로 | 설명 |
|---|---|
| `/` | 파트너센터 진입 페이지 |
| `/login` | 파트너 로그인 |
| `/partner/products` | 내 판매 상품 목록 |
| `/partner/products/new` | 신규 상품 등록 |
| `/partner/products/[id]` | 상품 상세 수정 · 옵션/정책/고시 · 검수 제출 |
| `POST /api/login`, `POST /api/logout` | 파트너 로그인 · 로그아웃 (GET 로그아웃 금지) |
| `/api/partner/[...path]` | `lib/proxy-rules.ts` 기반 `product.api` 프록시 |
| `/api/partner/categories`, `/api/partner/upload` | 카테고리 조회 · 이미지 업로드 |
