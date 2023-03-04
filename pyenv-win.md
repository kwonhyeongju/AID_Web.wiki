**1. cmd 창에서 pyenv-win 설치**

```pip install pyenv-win --target %USERPROFILE%\.pyenv```

**2. 해당 path를 환경변수에 추가**

win -> 설정 -> 고급시스템 설정 -> 환경 변수

![image](https://user-images.githubusercontent.com/112923172/222881466-b4167487-ab5c-4d16-a2b2-64d585004b98.png)

새로만들기를 클릭 후 두가지를 추가해준다.

 
변수 이름 : PYENV
변수 값 : C:\Users\사용자id\.pyenv\pyenv-win\bin

변수 이름 : PYENV_HOME
변수 값 : C:\Users\사용자id\.pyenv\pyenv-win\

**3. 설치 후 cmd 에서 pyenv 입력 확인**
![image](https://user-images.githubusercontent.com/112923172/222881496-805f3bf1-2bd7-41b4-b6ee-2e7ec7d4322e.png)

**4. global/local python set**

```pyenv global 3.7.4```

```pyenv local 3.7.4```


