**1.프로젝트 디렉터리 만들고 패키지 설치**
_python3 -m venv venv_  # 파이썬 가상환경 만들기

```source ./venv/bin/activate``` # 가상환경 활성화

```pip install fastapi==0.74.1```  # fastapi 설치

```pip install "uvicorn[standard]"```  # uvicorn 설치

**2.cmd 경로 변경**

```cd '경로'``` # 경로이동

```dir```  # 목록 확인

**2.파이썬 패키지 설치**

```pip install fastapi```

```pip install uvicorn```

**2.서버 실행**

```uvicorn main:app --reload```

[ http://127.0.0.1:8000/items/5?q=test]( http://127.0.0.1:8000/items/5?q=test) 에 접속 시
아래와 같이 JSON 응답이 오면 성공

```
{
  "item_id": 5,
  "q": "test"
}
```
**ps
[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
