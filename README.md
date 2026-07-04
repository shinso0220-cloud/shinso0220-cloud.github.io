# 🎒 즐거운 공부방 (학습 플랫폼)

여러 학습 프로그램을 골라서 할 수 있는 공부 플랫폼입니다. GitHub Pages 유저 사이트로 배포합니다.

**주소:** https://shinso0220-cloud.github.io/

## 구조

```
/index.html            허브(상위) 페이지 — 프로그램 카드 선택
/fraction/index.html   분수 그리기 (모눈종이 분수)
```

## 프로그램 추가하는 법

1. `/<프로그램이름>/index.html` 폴더와 파일을 추가 (단일 HTML로 자체 동작).
2. 루트 `index.html`의 카드 그리드에 `<a class="card ready" href="<프로그램이름>/">` 카드 한 개 추가.
3. commit & push 하면 `https://shinso0220-cloud.github.io/<프로그램이름>/` 로 열립니다.

각 앱은 빌드/서버 없이 브라우저에서 바로 실행되는 단일 HTML 파일입니다.
