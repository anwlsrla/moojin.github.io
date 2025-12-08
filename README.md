# moojin.github.io
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>김 무 진</title>
  <style>
    /* 전체 흰 배경, 화면 중앙에 이름 배치 */
    html,body {
      height: 100%;
      margin: 0;
      background: #ffffff;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI",
                   Roboto, "Noto Sans KR", "Apple SD Gothic Neo",
                   "Malgun Gothic", "맑은 고딕", sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    .wrap {
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .name {
      font-size: clamp(36px, 10vw, 120px); /* 반응형 폰트 크기 */
      letter-spacing: 0.35em;             /* 글자 사이 간격 (김 무 진처럼 보이게) */
      font-weight: 600;
      color: #111111;
      transform: translateY(-4px);        /* 시각적 중앙 보정 */
    }

    /* 모바일에서 약간 더 타이트하게 보이게 */
    @media (max-width: 450px) {
      .name { letter-spacing: 0.28em; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="name">김 무 진</div>
  </div>
</body>
</html>
