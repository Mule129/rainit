## Goal of Test
- 스토리 개연성을 해치지 않게 가이드라인을 작성하여 실제 게임에 적용 가능 여부 판단
- 적은 비용으로 서비스 가능할것
- 메모리 유지가 가능할것

### Primary Goal
- 가이드라인 기반 자동 스토리 생성
- 에이전트 기능으로 스토리 완성도 향상
- 스토리 분기점을 AI 스스로 생성

### Second Goal
- null

## Install and Setting
1. git clone https://github.com/Mule129/rainit.git
2. cd agent_test
3. pip install dotenv, google-generativeai
4. create .env file
5. add GEMINI_API_KEY="your_api_key" line in .env