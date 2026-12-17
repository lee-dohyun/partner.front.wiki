# partner.front 위키

`partner.front`는 PosSelect 의 **외부 판매자(파트너)용 상품 등록·수정·검수 포털(PosSelect 파트너센터)** Next.js(`16.4.1`) App Router BFF 애플리케이션입니다(`partner.posselect.com`).

## 핵심 역할

- **Keycloak `partner` realm 인증 및 토큰 갱신**: 외부 사용자를 대상으로 하므로 `proxy.ts` 에서 액세스 토큰(5분) 검증 및 refresh 토큰 자동 갱신을 처리하고, `x-partner-verified-token` 헤더를 덮어써 BFF 로 전달합니다.
- **판매자 상품 등록 · 검수 흐름**: 상품 초안 작성, 옵션/변형/판매 정책/카테고리 고시 속성 입력, MinIO 이미지 업로드, 검수 제출 및 자동검사 폴링
- **용어 구분**: 도메인 엔티티는 `SELLER`, 포털/인증 영역은 `partner`, JWT 클레임은 `seller_id` 입니다.

## 페이지

- [아키텍처 · 라우팅 · 보안 경계](Architecture-and-Routing) — `proxy.ts` matcher, `lib/proxy-rules.ts` allow-list 중계, 바이트 시그니처 업로드 검증
- [주요 기능 · 검수 흐름](Features-and-Integration) — 상품 등록/검수 상태 전이, `product.api` 파트너 API 연동, 사용자 설명서
- [로컬 개발 · 배포 가이드](Local-Development-and-Deployment) — Vitest/TypeScript/ESLint, `next.config.mjs` 주의사항, `verify.sh`, CI/CD

## 관련 링크

- 도메인 표준 용어(판매자·파트너·상품 판매 정책): [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
- 상품 등록 사용자 설명서: [product-registration.md](https://github.com/lee-dohyun/partner.front/blob/main/docs/user-guide/product-registration.md)
