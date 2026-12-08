# 피클 PC 대화 창
`.env`에 `ANTHROPIC_API_KEY=` 입력 후 `npm start` → http://localhost:3000
성격·말투는 `server.js`의 `PERSONA`(또는 `.env`의 `PERSONA`)를 수정. 대화는 Firestore `chats/{uid}`에 저장.
