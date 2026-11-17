# python errors 예외처리

- Traceback: 에러가 발생한경우, 로그의 맨밑이 문제의 core이므로 밑에부터 본다

## try - except 기본문법
```
try : 
    code
except 에러명 :
    code
```
1. `try :` 이후에 에러가 발생할 가능성이 있는 코드를 작성한다
2. `except 에러명 :` 명시된 에러가 발생한 경우에 진행될 코드를 작성한다


### 다수개 에러
- `except (에러1, 에러2) as e : ` 
- 소괄호안에 여러 에러종류를 명시해 놓을 수 있다

- `except Exception :` 
- 에러종류를 상관없이 잡게할 수있다

### else / finally
```
try : 
    code1
except 에러명 :
    code2
else : 
    code3
finally : 
    code4
```
- else 절 : except를 타지 않으면 진행된다
- finally : except를 타건 타지않건 상관없이 마지막에 무조건 진행된다.
    - 파일닫기, 디비연결해제, 임시파일삭제와 같은 목적으로 사용한다 
- 주의! finally에 return이 있다면 다른절 어디에 return이 있어도 마지막 리턴만 동작하게된다
    - 예를들어 code2/3에서 return을 만나서 함수가 종료되려고 할때 finally를 무조건 실행하게되어 code4의 리턴값으로 덮어씌워진다
    - finally절에서 리턴을 쓰지않는것이 기본

## riase 사용자 정의 예외 발생
`riase 에러종류('메세지')` 
- 계획된 에러를 발생시킨다
- 에러종류는 파이썬에 실존 내장 에러 클래스를 사용해야한다 (예. ValueError, TypeError, KeyError)
- 미리검사하기(if문) / 예외처리 중에 선택가능하다
    1. 일단 실행하고 수습하자 는 방식으로 파이썬에서 선호하는 철학(try-except)
        - 예측이 어렵거나, 환경에따른 에러(네트워크 불량, 파일권한 등)에 필수적
    2. 사전에 에러가 날만한 요소를 미리 검사하고 안전할때만 실행하게하는 방식(if)
        - 예상가능한 예외 (파일존재여부, 입력값범위 등)에 적합함