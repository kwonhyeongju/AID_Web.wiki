**1.프로젝트 디렉터리 만들고 패키지 설치**
_python3 -m venv venv_  # 파이썬 가상환경 만들기

'''source ./venv/bin/activate_ ''' # 가상환경 활성화

_pip install fastapi==0.74.1_  # fastapi 설치

_pip install "uvicorn[standard]"_  # uvicorn 설치

**2.cmd 경로 변경**

_cd '경로'_ # 경로이동

_dir_  # 목록 확인

**2.파이썬 패키지 설치**

_pip install fastapi_

_pip install uvicorn_

**2.서버 실행**

_uvicorn main:app --reload_

[ http://127.0.0.1:8000/items/5?q=test]( http://127.0.0.1:8000/items/5?q=test) 에 접속 시
아래와 같이 JSON 응답이 오면 성공

_{
  "item_id": 5,
  "q": "test"
}_

**ps
[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
