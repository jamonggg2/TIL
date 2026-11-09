# pythin functions

## funchtion 기본구조
```
def fun_name (parameter):
    code
    return a
```

## 1급객체
- 함수는 객체이고, 1급객체이다
- 1급객체 : 변수나 자료구조에 담아짐, 다른함수의 인수로 전달가능, 다른함수의 return 값이 될수있음

## 매개변수 parameter
### 가변인자인 경우
| | 설명 | 예시 |
| --- | --- | --- | 
|`*args` | 들어오는 다수개 인수를 튜플로 받아냄 | func(a, b, c) |
| `**kwargs` | 인수를 딕셔너리로 받음 | func(a=1, b=2, c=3) |
인수 튜플, 딕셔너리를 인수로 넣는다는 의미가아니라, 위의 형태로 넣는경우 안에서 해당 자료구조로 받는다는 뜻

### 키=워드 전용 인수
- * 기호 뒤에 오는 매개변수들은 함수호출시 키=워드 형태로 전달되어야한다
- 예 `def func (abc, * , name, age)` -> `func(a, name=b, age=c)`
- 코드의 의도를 정확히 알수있어 실수를 하는 경우를 줄임

### mutable 가변 객체 기본값 함정
- `def func(list=[]):`와 같이 기본값으로 빈리스트를 지정해놓는경우, 함수를 호출하면 이전 호출시 만든 리스트가 재사용되어 값이 남아있다 
- 이유 : 파이썬은 함수정의시점에 기본값 객체를 만들고 이후 해당객체를 재사용함
- 해결법 : `def func(list=None):` None 을 기본값으로 두고 
            -> `if list is None : list = []` 와 같이 새로운 빈 리스트를 함수안에서 생성하게한다


## docstring 독스트링
```
def func_name(parm):
    """ infomation """
    code
```
- 함수 첫줄에 세번 큰따옴표로 함수의 설명(무엇을하는지 등)을 적어두는것을 독스트링이라 한다
- `help(함수명)` 으로 독스트링을 볼수있다
    내장함수들도 help를 사용할수있다


## type hint 타입힌트
```
def func_name (a : int , b : str) -> str:
    code
```
- 매개변수와 리턴값의 종류를 적어둘수있다
- list[int] : 정수가 든 리스트 와 같이도 작성가능하다
- dict[str, int] : 키는 문자열 값은 정수인 딕셔너리 같이도 작성가능
- str | None : 문자열이거나 None 과 같이도 가능
- FastAPI는 타입힌트를 보고 들어온값을 검사해준다

## lambda 람다
### lambda 기본문법
`lambda 매개변수: 돌려줄 값(반환식)`
 - 이름없는 한줄짜리 익명함수 

### sorted
`sorted(리스트, key=lambda 매개변수: 기준값)`
- 리스트를 기준값에따라 정렬한다.
- 예. `sorted(words, key=lambda w:len(w))` -> 문자리스트를 문자길이에 따라 정렬
- 마지막 인수로 reverse=True 값을 추가하면 내림차순, 기본 오름차순

### filter
- `filter(lambda 매개변수: 조건, 리스트)`
- 조건 (참거짓식)에 맞는 요소만 걸러냄
- 결과는 리스트가 아니라 필터객체(iterator)로 반환되므로, list()로 감싸줄것
- 예. `ist(filter(lambda n: n%2==0, numbers))` -> 리스트안의 숫자들중 짝수인것만
