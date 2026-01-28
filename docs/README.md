



## 프론트 코드
### Node.js를 20.9  이상으로 써야함
nvm install 20.11.1
nvm use 20.11.1
node -v


## 프론트 코드 실행
cd D:\soloproject\mini_suji_001\nextjs-template
npm install
npm run dev



## 백 실행

cd D:\soloproject\mini_suji_001\fastapi-api-template
# venv 안되면 삭제하셈
# Remove-Item -Recurse -Force .\.venv

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools wheel

pip install -r requirements.win.txt
# 설치 잘됬는지 확인
# pip check

uvicorn app.main:app
# uvicorn app.main:app --reload

# venv 나가기 
deactivate



# ai 생성 테스트 -> 생성시작 버튼 선택
http://localhost:3000/jobs/jd_d67c8e1628db492b92c2b1646592084b/review


## profile.json 템플릿
docs/profile.json.ex 는 템플릿입니다. 개인 정보 입력 후 docs/profile.json 로 파일을 만들어 사용하세요.
