# 취득세 계산기

주택 매매(유상취득) 취득세·지방교육세·농어촌특별세 계산기.

- 배포: https://wooodykim.github.io/chwideukse/
- 임베드 대상: https://woodyland.tistory.com/64 (iframe)
- 원본 소스: `_workspace/output/chwideukse-calculator/index.html`

## 세율 변경 시
`index.html` 하단 `<script>`의 `baseRate()` / `rates()` 함수 구간·세율만 수정.

## 왜 iframe인가
티스토리는 본문의 `<script>`를 `x3Cscript>`로 이스케이프해 저장한다.
API로 되돌려 저장해도 다시 이스케이프되므로, 인라인 계산기는 동작하지 않는다.
