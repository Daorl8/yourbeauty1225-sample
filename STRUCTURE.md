# STRUCTURE — yourbeauty1225-sample (예쁜너뷰티)

배포: https://yourbeauty1225-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · 방향성 A 「Arch Atelier」 | ✅ |
| yb-hero.webp | 히어로 아치 사진 780×975 (img 670678719… x40–820 · y100–1075 크롭) | ✅ |
| yb-r1.webp | About 사진 900×1200 (img 673240604…) | ✅ |
| yb-r2.webp | About 사진 720×1000 (img 703844526… x660– 크롭) | ✅ |
| yb-gilda-v01.woff2 | Gilda Display 영문 서브셋(ASCII + · – — ’) | ✅ |
| yb-pretendard-v01.woff2 | Pretendard 400–700 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-yb-v01.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-yb-v01.png | 파비콘 180×180 (로즈 바탕 Y) | ✅ |
| wrangler.toml | name = yourbeauty1225-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky · Your Beauty 워드마크 · 네이버 플레이스 버튼) → 히어로(문구 + 아치 사진) → #about → #care(비교 카드 2 · 피부관리 · 맞춤 원칙) → #price(2박스) → #visit(정보표 · 구글 지도) → 푸터 → 모바일 하단 바(네이버 플레이스 · 카톡 · 문자)

## 토큰
paper #F7F6F5 · white · blush #F6ECEC · rose #CF8086(장식) · berry #A2525B(글자 · 버튼) · ink #2E2A2B · soft #5F5859 · 모서리 2px(아치만 예외)
