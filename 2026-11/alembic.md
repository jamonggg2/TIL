# alembic
- 데이터베이스 마이그레이션 라이브러리 
- sqlAlchemy 에서 만든것
- db자체의 생성은 할수없음
- 테이블변경사항 기록관리, 테이블생성 및 조작 작업도 파이썬코드로 진행할수있게함

## 기본세팅
1. 라이브러리 설치
    `uv add alembic`
2. init
    `uv run alembic init alembic`
    - alembic 폴더를 생성하여 init한다는 명령어
    - 다른 폴더명 설정 가능하나 권장하지않음
3. alembic/env.py 파일설정
    - 모델의 메타데이터 객체 입력위치에서 작성
    - `from 모델파일경로 import Base, DB_URL`
    - `target_metadata = Base.metadata`
    - `config.set_main_option('sqlalchemy.url', DB_URL)`

## Revision 생성
- `uv run alembic revision --autogenerate -m "메세지"`
- 개정을 위한 성사진을 작성하게함.
- 개정내용의 바탕은 모델에서 작성한 테이블클래스의 내용이된다
- 모델 테이블이 존재하지않는경우 -> 테이블생성
- 명령 이후 versions에 생성된 리비전파일을 확인하면, upgrade, downgrade 내용확인가능

## Revision 적용 upgrade
- `uv run alembic upgrade head` : 가장 마지막 리비전내용으로 업그레이드진행
- 만약 alembiv_version 테이블이 없다면 자동생성되며, 해당테이블의 데이터는 리비전 버전에대한 정보를 가진다
- 업데이트가 실패한경우, 실패한 리비전을 삭제->신규리비전재생성->업데이트실행

## Revision downgrade
- `uv run alembic downgrade -1`
    : 뒤로1번째 리비전으로 다운그레이드

## 상태확인 명령어
- `uv run alembic current` 
    : 현재상태보기 
    마지막 리비전번호 등 확인가능
- `uv run alembic history`
    : 변경기록보기

## 컬럼추가 조작
- 모델의 파이썬코드로 신규 컬럼내용을 작성후 리비전생성
- 다른 옵션없이 진행한경우, 리비전에 nullable=False 옵션이 자동생성되어있음
- 기존데이터가있고, nullable=False 옵션상태인경우 그로인한 에러가 발생하며
    1. 데이터 전체 삭제후 컬럼생성
    2. nullable한 컬럼으로 만들기
    3. 기본값설정
    등의 방법을 사용할 수있다
- 기본값설정: 모델에서 신규컬럼에 `= mapped_column(server_default=기본값)`