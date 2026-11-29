# AI 1 - 공고 분석 서버

## 실행 방법 (가짜 데이터 모드) >> 출력 형식 확인 가능
cd ai1
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env     (파일 안에서 AI_MOCK=true 로 두기)
uvicorn main:app --port 8001

http://localhost:8001/docs 에서 POST /analyze 확인 가능


## 실제 분석 모드 (LLM 호출)
1. Google AI Studio(aistudio.google.com)에서 본인 API 키를 발급받으세요.
2. ai1/.env 를 이렇게 수정하세요.
     AI_MOCK=false
     GEMINI_API_KEY=발급받은키
     GEMINI_MODEL=gemini-3.5-flash-lite
3. 서버를 껐다 켜세요. (.env 는 서버를 켤 때만 읽혀요)
4. http://localhost:8001/health 에서 "mock": false 인지 확인하세요.

or 직접 만나서 같은 네트워크 연결해서 AI1이 서버 열어주기
or AI1이 ngrok에 연결해서  서버 켜주는 동안 접속

## 요청과 응답
- 요청: {"text": "공고 본문"} 또는 {"url": "공고 주소"}
- 응답: 공고 JSON (필드는 /docs 의 Schema 참고)
- 오류: 400 입력 없음 / 422 본문을 읽을 수 없음 / 503 잠시 후 재시도 / 500 분석 실패