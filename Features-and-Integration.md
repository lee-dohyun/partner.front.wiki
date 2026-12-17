# 주요 기능 · 검수 흐름

## 1. 상품 등록 · 수정 · 검수 흐름

`lib/labels.ts` 의 `canEdit` 규칙과 `product.api` 검수 상태 머신을 맞춥니다.

```mermaid
stateDiagram-v2
    [*] --> DRAFT: 상품 초안 등록 (POST /api/partner/products)
    DRAFT --> SUBMITTED: 검수 제출 (POST .../submission, 202)
    SUBMITTED --> VALIDATING: 비동기 자동검사 (화면 폴링)
    VALIDATING --> IN_REVIEW: 관리자 검수 대기
    IN_REVIEW --> APPROVED: 승인 (판매 가능)
    IN_REVIEW --> FIX_REQUIRED: 수정 요청 (이슈 field 매핑)
    FIX_REQUIRED --> DRAFT: 수정 및 재제출
```

- **수정 제한**: 상품이 `DRAFT` 이고 최근 제출 상태가 `SUBMITTED` / `VALIDATING` / `IN_REVIEW` 가 아닐 때만 수정 및 제출을 허용합니다.
- **검수 이슈 표시 (`groupIssues`)**: 검수 피드백 `field` (`name`, `price`, `imageUrls`, 고시 항목 code 등)가 폼 입력칸에 매핑되며, UI 필드에 대응하지 않는 규칙 이슈는 폼 상단 공통 영역에 표시됩니다.
- **PUT 전체 교체 규약**: 상품 수정 시 이미지 목록(`imageUrls`)은 빈 배열이라도 항상 포함해 전송합니다.

## 2. 모듈 및 사용자 설명서

- `lib/options.ts`, `lib/policy.ts`, `lib/claims.ts`, `lib/backend.ts`, `lib/types.ts`
- [파트너 상품 등록 안내 (product-registration.md)](https://github.com/lee-dohyun/partner.front/blob/main/docs/user-guide/product-registration.md)
