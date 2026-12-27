# kscommons.co.kr — 창간 준비 중 안내 페이지

사단법인 기업과공동체가 발행 예정인 인터넷신문 **KS커먼즈 (Korea Social Commons)** 의 창간 준비 중 안내 페이지입니다.

- 인터넷신문 등록(부산광역시청) 절차 완료 전까지는 이 안내 페이지 1쪽만 공개합니다. 기사·시안·기타 페이지는 올리지 않습니다.
- robots.txt(`Disallow: /`)와 `<meta name="robots" content="noindex, nofollow">`로 검색 노출을 막아 두었습니다.
- GitHub Pages(`main` / `root`) + Custom domain `kscommons.co.kr` 로 배포합니다.
- 2026-12-27: KS커먼즈 브랜드 가이드(확정 태극 리본 로고 · `[KS로고]커먼즈` · Noto Sans KR 고딕 · 흰 배경 일간지 톤)로 대문·파비콘·OG 이미지를 통일했습니다.
- 2026-12-27(밤): 최종 확정 마크(`kscommons_logo_s_v2a_taller_tips.png` → 벡터 `kscommons_logo_vector.svg` 716×522)로 대문 로고·파비콘(벡터 SVG)·애플 터치 아이콘·OG 이미지를 일괄 교체했습니다. 로고 자산은 `downloads/kscommons_logo_pack/` v2 패키지·`work/ks-logo-pack-v2/` 빌더에서 생성합니다.

| 파일 | 내용 |
| --- | --- |
| `index.html` | 창간 준비 중 안내 1쪽 (정적 HTML) |
| `ks-logo.png` | 최종 확정 마크(K 딥그린 `#0A624A`, S 버건디 `#7A1E2D`, 투명 배경) 198×144 — 벡터 SVG 3× 렌더 |
| `favicon.png` · `favicon.svg` · `apple-touch-icon.png` | 최종 확정 마크 파비콘 (64×64 · 64×64 벡터 SVG · 180×180) |
| `og-default.png` | 카톡·SNS 공유 썸네일 1200×630 (새 로고 + Noto Sans KR + 일간지 톤) |
| `fonts.css` · `NotoSansKR-VF-subset.woff2` | Noto Sans KR 자체 호스팅(외부 요청 0) |
| `CNAME` | `kscommons.co.kr` |
| `robots.txt` | 전체 크롤링 비허용 |
