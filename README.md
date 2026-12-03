# webAI

웹 브라우저를 조작하는 코딩 에이전트의 화면(HTML)과 Kaggle 서버 노트북.

- `index.html` — 웹 화면. Cloudflare Pages 등에 그대로 올리면 됩니다. 처음 열면 "터널 주소" 입력창이 뜹니다.
- `kaggle/browser_agent_kaggle.ipynb` — Kaggle(T4 x2)에서 "Save & Run All"로 실행. 로그에 나온 `https://xxx.trycloudflare.com/?token=...` 주소를 웹 화면에 붙여 넣으세요.

토큰은 주소의 일부이며 비밀번호 역할을 하니 공유하지 마세요. Kaggle Secrets(FIREBASE_KEY, WEB_TOKEN 등)는 저장소에 넣지 않습니다.
