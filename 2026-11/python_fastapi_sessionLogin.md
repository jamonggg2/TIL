# python 세션 로그인 구현
- fastapi, sqlAlchemy, alembic 사용

## basic steps
1. 회원가입을 위한 유저테이블, 세션저장을 위한 세션테이블 생성
2. 회원가입 : 기존유저검증, 비밀번호암호화
3. 로그인 : db정보와 입력된 정보비교하여 토큰생성->유저세션테이블저장, 쿠키로 클라이언트에 전달
4. 로그인 정보 활용 : 기능접근권한, 정보 화면출력, 권한에따른 예외처리발생
5. 로그아웃 : 토큰값과 db존재정보 비교후 삭제, 쿠키에서 삭제
6. 유저(1):게시글(N) 구현 : 각 테이블에 신규컬럼생성하고 FK연결

## UserSession 테이블
`컬럼명 : Mapped['연결모델명'] = relationship()`
- 단방향 관계 정의 : sqlAlchemy를 통해 a모델에서 b모델로 접근하게 하기위해 연결

## secrets, pwdlib 라이브러리 : 비밀번호 암호화
### pwdlib 
- 설치 `uv add "pwdlib[argon2]"`
- import `from pwdlib import PasswordHash`
- 파이썬 프레임워크에서 비밀번호 해싱을 위해 자주쓰이는 라이브러리
- (주로)Argon2 또는 Bcrypt 알고리즘을 감싸서 안전한 비밀번호 저장(hash)와 검증(verify) 기능하게함

### secrets 
- import `import secrets`
- 파이썬 표준라이브러리로 추가설치 불필요
- 암호화로 강력한 난수 생성
- `secrets.token_urlsafe(n)` : 랜덤 토큰 문자열 생성. n바이트수를 지정하며, 기본 32바이트
- 일반토큰, 세션id 16바이트, api키나 비밀번호설정링크 32바이트 이상 권장

## 회원가입 steps
1. 이미 존재하는 유저명인지 검증
    - `exists = db.scalar(select(유저모델).where(유저모델.유저명 == 입력받은값))`
    - 만약 위의 값이 존재하는경우, 이미 존재하는 유저로 판단하여 처리
2. 비밀번호 해싱
3. db에 유저명, 해싱된 비밀번호 저장

## 비밀번호 처리 (해싱, 검증)
- 해싱 라이브러리 `from pwdlib import PasswordHash`
- 해싱 객체는 전역으로 생성시켜 놓는다 `password_hash = PasswordHash.recommended()`
- 비밀번호 해싱 `해싱된값 = password_hash.hash(입력받은비밀번호)`
- 비밀번호 검증 
    1. 입력된 아이디에 해당하는 유저객체를 db에서 찾음 
    2. 유저가 존재하는 경우, 비밀번호 검증
        - `password_hash.verify(입력받은비밀번호, 유저객체.password_hash)`
    3. 검증값은 bool으로 리턴됨 

## 로그인 steps
1. 입력된 아이디에 해당하는 유저 찾기
2. 비밀번호검증
3. 세션아이디값으로 토큰발행시켜 정의
4. 유저세션테이블에 저장
5. 쿠키에 세션아이디저장하여 보냄

### 토큰생성과 사용
- 라이브러리 `import secrets`
- 토큰생성 `session_id = secrets.token_urlsafe(32)`
- 토큰, 유저객체를 유저세션 테이블에 저장
- 토큰 쿠키에 저장 
    1. RedirectResponse를 가진 response변수 생성
    2. 쿠키 저장 `response.set_cookie('session_id', session_id, httponly=True, samesite='lax')`
        - set_cookie 옵션 : 
            - httponly : js로 접근불가하며 http로만 접근
            - samesite : 다른사이트 쿠키전송 허용정도옵션 (lax - 일반적인정도로 get요청에만허용, strict - 절대차단, none - 크로스사이트에 모두 쿠키전송허용 secure=True 필수)
    3. response를 리턴


## 로그아웃 steps
1. 쿠키에서 유저 세션아이디 가져와서 db에서 값꺼냄
2. 위의 값 테이블에서 삭제
3. 쿠키에서 삭제

## 쿠키삭제
1. RedirectResponse를 가진 response변수 생성
2. `response.delete_cookie('session_id')`
3. response를 리턴
