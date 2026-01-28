이 프로젝트는 포트폴리오 자동 생성(프론트/백) 샘플을 로컬에서 실행하고 검증하기 위한 리포지토리입니다.

### 프론트엔드 준비
#### Node.js 20.9 이상
```
nvm install 20.11.1
nvm use 20.11.1
node -v
```

### 프론트엔드 실행
```
cd .\nextjs-template
npm install
npm run dev
```

### 백엔드 실행
```
cd .\fastapi-api-template
# venv 없으면 삭제
# Remove-Item -Recurse -Force .\.venv

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools wheel

pip install -r requirements.win.txt
# 설치 상태 확인
# pip check

uvicorn app.main:app
# uvicorn app.main:app --reload

# venv 끄기
deactivate
```

### AI 생성 테스트
http://localhost:3000/jobs/jd_d67c8e1628db492b92c2b1646592084b/review

### profile.json 템플릿
`docs/profile.json.ex`는 템플릿입니다. 개인 정보 입력 후 `docs/profile.json`로 파일을 만들어 사용하세요.
