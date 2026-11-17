# 파일 다루기

## 경로
- 경로는 기본적으로 상대경로로, 코드를 실행하는 터미널위치가 루트경로가된다

```
`from pathlib import Path`
폴더경로 = Path('폴더/경로')
파일경로 = Path('폴더/경로') / '파일이름.확장자'
```
- 파이썬3 이후로는 운영체제와 상관없이 pathlib 을 사용하여 경로를 작성할 수 있다
- 폴더와 파일이름을 슬래시로 연결하여 하나의 경로객체가 된다

### 코드가 있는 파일 위치로 절대경로잡기
- `현재폴더 = Path(__file__).resolve().parent`
- 해당 코드가 적혀있는 파이썬 파일있는 폴더가 기준점으로 잡힌다
- `__file__` : 파이썬이 실행될 때 "현재 이 코드가 실행되고 있는 파일의 실제 절대 경로"를 자동으로 담음
- `.resolve().parent` : 그 파일 경로의 진짜 위치를 추적해서(resolve) 바로 위 부모 폴더(parent) 경로를 집음

### 폴더생성
- `Path('폴더명').mkdir(exist_ok=True)`
- .mkdir : 폴더생성
- exist_ok=True : 이미 폴더가 존재하면 아무것도 하지않는다
- parents=True : 폴더/폴더2/폴더3 과같은 폴더명(경로)일떄 중간에 부모폴더가 없는것 역시 새로 생성한다

### r(Row String)
- 윈도우의 절대경로에서는 역슬래시를 사용하기에, 만약 이러한 경로를 입출력하는경우 파이썬에서 줄바꿈등으로 오해하여 에러가 발생할수있어 이를 방지하기위해 r을 붙인다
- 예. r'C:\user\name'
- r을 붙인 문자열은 역슬래시를 특수문자가아닌 그냥 문자로 인식하게한다


## open() 내장함수
`변수 = open(”파일.확장자”, “모드명”, encoding=“인코딩내용”)`

- 인코딩 : 윈도우에서 한글작성시에는 'utf-8' 을 지정해야하며, macOs에서 생략가능하다

- with절로 사용이 권장된다
    - 예. `with open('file','r', encoding='utf-8') as f :`
    - with절 블록이 끝나면 close()없이도 자동으로 파일이 닫힌다

- 변수.write('내용') : 내용작성
- 변수.close() : 파일닫기

- 쓰기모드(w,a)가 아닌 모드에서 없는파일을 열려고 하는 경우 FileNotFoundError 발생한다
    - 열기전에 존재여부확인을하거나 try-except 에러처리가 필요하다

- `for r in 파일변수 r.strip() : `
    - 반복문이돌며 내용이 한줄씩 꺼내진다


### open() 함수 모드
| 형태 | 모드 | 상세설명 |
| --- | --- | --- |
| w | 쓰기 | 덮어쓰기가되어 기존내용이 사라진다 |
| a | 추가 | 추가해쓰기가 되어 기존내용 뒤에 덧붙여쓰인다 |
| r | 읽기 | 모드가 지정되지 않은 경우 자동적으로 읽기모드가된다 |
| wb | 바이트쓰기 | 덮어쓰기로 바이트쓰기 |
| ab | 바이트추가 | 추가해쓰기로 바이트쓰기 | 

## CSV 파일
- `import csv`
- open()함수를 사용하여 열수있다
- csv.writer(파일)을 사용하여 작성한다
    - 예.
    ```
    rows = [["이름", "점수"], ["민수", 80], ["지은", 95]]

    with open("scores.csv", "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerows(rows)
    ```

- csv.reader(파일)로 읽고 for반복문으로 한줄씩 출력가능하다
    - 예.
    ```
    with open("scores.csv", "r", encoding="utf-8", newline="") as f:
    for row in csv.reader(f):
        print(row)
    ```


## JSON 파일
- 딕셔너리, 리스트형태를 띄고있다
- `import json` 필요
- `json파일.json()` 으로 딕셔너리로 바꿀 수있다
- 예. 
```
import json

with open("파일.json", "w", encoding="utf-8") as f:
    json.dump(값, f, ensure_ascii=False, indent=2)

with open("파일.json", encoding="utf-8") as f:
    값 = json.load(f)
    # 값["키이름"] 하고 꺼낼수도있음. 딕셔너리로 들어오니께
```
- `ensure_ascii=False`  : 한글을 \ubbfc 같은 코드 대신 그대로 
- `dumps()`, `loads()` 등 끝에 s인 메서드들은 파일대신 문자열로 바꿔주는 기능들을 가지고있다
