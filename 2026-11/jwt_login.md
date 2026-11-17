# jwt
- json 웹 토큰
- 유저(클라이언트) 접속시 서버에서 해당 유저 인증의 의미로 토큰을 부여한다
- 부여된 토큰은 서버에 다른 요청을 하는경우 제시하며, 서버는 토큰의 유효성을 확인하여 인증과정을 처리한다

## jwt 구조
- 값이있는 json이 '.'점 으로 구분되어 3덩어리로 구성된다
- Header, Payload, Signature

| 구성 | 담긴것 |
| :--- | :--- |
| header | 해시 알고리즘, 타입|
| Payload | 사용자권한, 데이터 |
| Signature | 헤더+페이로드+지정한키값 을 알고리즘으로 암호화 |


## 세션로그인과 차이점
- 세션인증은 서버가 db에 세션정보를 가지고있어야하고, 이를 조회하는 과정도 필요하다
- 토큰인증은 정보가 클라이언트에 저장되는 것이므로 서버와 데이터조회의 부담이 줄어든다 
- 토큰에는 클라이언트에 대한 정보가 일부 존재하게 할 수있으므로, db조회없이 유저의 정보를 토큰만 가지고 파악이 가능한 측면이있다
- 토큰 탈취시 대처가 어렵기에, 사용시간 제한등을 설정하여 사용해야한다

## 사용 예시
1. 설치 `uv add pyjwt`

2. 인코딩/디코딩
```
import jwt
from datetime import datetime, timedelta, timezone

SECRET_KEY = 'dev_secret'

exp = datetime.now(timezone.utc) + timedelta(minutes=30) #만료시간
token = jwt.encode({'sub':'1', 'exp':exp}, SECRET_KEY, algorithm='HS256')

decoded_data = jwt.decode(token, SECRET_KEY, algorithms=['HS256'])
```
- 인코딩시에는 : 넣을값, 시그니처생성을위한 키, 알고리즘
- 디코딩시에는 : 토큰, 키, 알고리즘
값을 넣어야 한다 


## 토큰 pydantic
```
class Token(BaseModel):
    access_token : str
    token_type : str 
```
- 토큰은 엑세스토큰, 리프레쉬 토큰등 여러 종류가 있을 수 잇다
    - 엑세스토큰이 지정시간에따라 만료된 후, 리프레쉬토큰으로 엑세스토큰을 다시 발급받게하는 등의 구성을 할 수있다
- 토큰에는 여러 타입이있으며, jwt토큰타입이 실습되고있다


## 로그인 구현
1. OAuth2PasswordRequestForm
- Form 데이터(userId, userPW)를 받기위해 사용하는 도구
- fastapi에서 OAuth2표준을 구현하게 제공하는 것 중 하나 
    - OAuth2: 사용자 비밀번호를 직접 노출하지않고 권한부여하는 표준 프로토콜
- 역할 : 로그인요청시의 전송하는 데이터를 받아온다
- 특징 : json body 형태가 아니라 x-www-form-urlencoded 형식 데이터 파싱함

2. 유저 검증
3. 토큰 생성
4. 토큰 전달
    - 전송될 토큰의 데이터 형태를 pydantic 클래스로 지정해놓았기때문에, 해당 형태를 갖추게함

사용 예시
```
from fastapi.security import OAuth2PasswordRequestForm
from typing import Annotated

@router.post('/login', response_model=Token)
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()] , db: SessionDep):
  user = db.scalar(select(User).where(User.username == form.username))

  # 유저가 없거나 비밀번호가 일치하지 않는다면
  if user is None or not password_hash.verify(form.password, user.password_hash):
    raise HTTPException(status_code=401, detail='아이디 또는 비밀번호가 틀렸습니다.')

  token = create_access_token(user.id)

  return {'access_token': token, 'token_type': 'bearer'}
```