# 모듈화
- 코드들을 기능별(라우터, 모델, 컨트롤러 등) 독립된 파일/폴더 단위로 쪼개는 행위

## basic steps
1. DB접속, 의존성함수, 모델, 라우터 파일로 나누게됩니다
2. DB접속파일 : DB_URL, 엔진, Base클래스
3. 의존성함수 : Jimja템플릿, 암호화, db접속 등
4. 라우터 : 세분화된 기능에따른 라우터 폴더와 파일들
5. 모델 : 테이블관련 모델 클래스들
6. main.py : 라우터파일들과 연결이 이루어짐
7. alembic/.env 파일수정 : alembic 사용시 모델들과 DB접속정보 수정필요

## 라우터 모듈화
1. 루트폴더에 routers 폴더생성후 하위에 기능에따른 py파일 생성
2. routers폴더(라우터파일이 묶인폴더)에 `__init__.py` 파일생성
    -> 해당 폴더가 라우터폴더임을 인식하게함
3. 모델파일에서 각각의 라우터에서 필요한 모델들 import
4. 의존성함수파일에서 필요한 함수 import
5. `from fastapi import APIRouter`
    -> `router = APIRouter()` : 라우터객체를 생성하여 main.py에서 @app과 동일하게 사용
        예. @router.get('/')
6. main.py 파일 수정
    - `app = FastAPI()` 유지
    - 라우터폴더의 라우터파일들 import
    - `app.include_router(라우터파일명1.router)` 작성

## alembic/.env 파일수정
1. config.set_main_option를 설정한 위치에 데이터베이스파일에서 Base, DB_URL import
2. import 모델


## 라우터 옵션속성 설정
### APIRouter 객체를 생성시
1. prefix 
    - 라우터코드의 url을 간략하게 작성할 수있다
    - 해당 라우터객체를 사용하는 주소들의 맨 앞에 붙을 주소를 설정한다
2. tags
    - fastapi가 자동으로 생성해주는 docs 정리를 위한 묶음으로 사용된다
    - []안에 str로 작성한다
    ```
    # 사용 예시
    router = APIRouter(prefix='/api/auth', tags=['auth'])
    ```

### 라우터 사용시
1. response_model
    - 응답으로 나올 형태를 지정한다
    - pydantic 클래스를 사용하여 형태를 지정한다
2. status_code
    - 정상적인 응답시에 나올 http응답코드를 사전설정해놓는다

    ```
    # 사용 예시
    @router.post('/signup', response_model=UserOut, status_code=201)
    ```