# 심야오락실.kr → allnightarcade.com 리다이렉트

`심야오락실.kr`(`xn--pi2b79swa83x9xa.kr`)로 들어온 방문자를 `https://allnightarcade.com/`으로 넘기는 GitHub Pages 사이트입니다.

## 배포 방식 (중요)
- GitHub Pages는 **`gh-pages` 브랜치 루트**에서 배포됩니다. (`main`은 같은 내용을 둔 사본입니다)
- 이 저장소에서 내용을 고치려면 `gh-pages` 브랜치를 수정해야 사이트에 반영됩니다.
- `CNAME` 파일은 커스텀 도메인(`xn--pi2b79swa83x9xa.kr`)을 지정합니다. 지우면 도메인 연결이 끊깁니다.

## DNS (가비아)
- `A @` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (TTL 600)
- `CNAME www` → `jephyrus-svg.github.io.` (TTL 600)

## 동작
- `index.html`: `noindex`, canonical `https://allnightarcade.com/`, meta refresh 0초, JS `location.replace`로 검색어·해시 보존하며 이동, 안내 링크.
- `404.html`: 없는 경로로 들어와도 같은 리다이렉트.
