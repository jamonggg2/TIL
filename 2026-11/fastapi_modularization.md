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


## 의존성주입
- Dependency Injection
- 코드중복제거
- 자동실행 및 주입 : Depends(함수명) 형태로 지정하여 FastApi가 라우터 함수 실행전 의존성 함수 선실행후 결과를 파라미터로 넣어줌
- 자원정리 : yield 사용하여 요청끝난 db세션 닫거나, 파일후처리등을 자동실행시킬 수 있음

### Annotated
- 의존성주입과, 메타데이터등을 깔끔하게 재사용하기위한 표준 권장 방식

| 구분 | 기존 방식 | Annotated 방식 |
| :--- | :--- | :--- |
| 작동 방식 | 파라미터 기본값 자리에 `Depends` 사용 | 의존성 타입을 미리 선설정 후 파라미터 선언 단순화 |
| 코드 예시 | `def read(db: Session = Depends(get_db)): pass` | `SessionDep = Annotated[Session, Depends(get_db)]`<br>`def read(db: SessionDep): pass` |
| 주요 장점 | - | • 유지보수 용이함<br>• 표준 파이썬 지향<br>• 검증 규칙과 결합 용이 |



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

## 보안 키(문자열) 분리저장
1. /.env 파일 생성
2. 토큰생성키, DB_URL 등 노출을 막아야하는 문자열값을 파일에 저장
    ```
    SECRET_KEY= : uv run python -c "import secrets; print(secrets.token_hex(32))"로 만든 시크릿키값
    DB_URL=postgresql+psycopg://sd4:sd4@localhost:5432/insta_api
    ```
3. /.env.example 파일을 생성하여 .env파일에 있는 변수들에 대해 설명문서작성(이는 git관리됩니다)
    ```
    SECRET_KEY=<secrets.token_hex 실행결과>
    DB_URL=<데이터베이스주소>
    ```
4. 불러올수 있도록 세팅
    1. config.py 파일 루트경로에 생성 
    2.  cinfig.py파일 작성
        ```
        from pydantic_settings import BaseSettings, SettingsConfigDict
        # fastapi 설치시 같이설치된 도구들

        class Settings(BaseSettings):
            model_config = SettingsConfigDict(env_file='.env')

            DB_URL: str
            SECRET_KEY: str

            settings = Settings() # type: ignore
        ```
5. 필요할때 import하여 사용
    ```
    from config import settings
    SECRET_KEY = settings.SECRET_KEY
    ```