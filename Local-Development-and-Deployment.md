# 로컬 개발 · 배포 가이드

## 1. 스택 및 명령어 (`package.json`)

- **스택**: Next.js `16.4.1`, React `^19.0.0`, Tailwind CSS `^4`, TypeScript `^5`, Vitest `^4.1.11`, `jose` (`^5.9.6`), `@posselect/ui`
- **설정 파일 주의**: `next.config.mjs` 를 사용합니다(프로덕션 prune 이미지에서 TypeScript 설치를 피하기 위해 `.ts` 금지). Dockerfile 마지막 스테이지에 반드시 복사해야 합니다.

```bash
npm run dev           # 로컬 개발 서버 (:3000)
npm run typecheck     # tsc --noEmit
npm run lint          # eslint .
npm run test          # vitest run
npm run build         # 프로덕션 빌드
```

푸시 전 `scripts/verify.sh` 가 타입체크·린트·테스트를 검증합니다.

---

## 2. 디자인 토큰 및 배포 주의사항

1. **CSS 변수 확인**: `@posselect/ui` 에 정의되지 않은 변수(예: `--color-text-muted`)는 조용히 무시되므로 `--color-neutral-*` 등 정의된 토큰만 사용합니다.
2. **프록시 allow-list 갱신**: `product.api` 에 새 `/api/partner/**` 엔드포인트를 추가했을 때 `lib/proxy-rules.ts` 에 함께 등록하지 않으면 `404` 를 반환합니다.
3. **CI/CD**: `main` push -> Docker Buildx -> Trivy CRITICAL 취약점 게이트 -> self-hosted runner(`k3s-home`)가 `deployment/partner-front -n customer` 배포.
