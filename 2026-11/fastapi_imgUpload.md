# 이미지_사진 업로드 및 출력
- 사진은 폴더 저장->DB에는 경로저장

## steps
1. html 화면단설정
2. 테이블, 모델설정
3. File()
4. pillow 라이브러리를 이용해 사진조작

## 사진 업로드를 위한 html 화면
- input 태그
    - type = "file"
    - accept 속성 : 파일타입 사용시 속성을 추가하여 받을 파일을 지정해놓을 수 있다
       - 예. `image/*` 와 같은 형태로 지정하는경우 이미지와 관련된 다양한 확장자값을 한번에 설정 가능
- form 태그
    - enctype = "multipart/form-data” 
    - 파일 input은 다른것과 다르게 Form()데이터로 들어오지않고 File()로 들어오므로 이를위한 설정

## 사진 출력을 위한 html 화면
- img 태그
    - src 속성으로 이미지 경로를 지정

## 테이블, 모델 설정
- 이미지 파일 저장이 필요한 모델에 Url 저장을 위한 컬럼을 추가작성한다
    - Mappped[ str | None ] 
    - 경로이므로 str값으로 들어오며, 값이 없는경우를 상정하여 None
- 마이그레이션 작업을통해 실제 디비를 변경시킨다

## (이미지)파일업로드를 위한 py작성 
### UploadFile
- 클라이언트가 업로드한 파일데이터, 메타데이터를 담는 파이썬 객체
- 타입힌드 지정시 사용한다

### File()
- FastAPI 의존성주입함수 -> 해당 매개변수가 멀티파트/폼데이터로 전송된 파일데이터임을 알려주는 함수
- 인자로 선택적으로 받기위해서 기본값을 설정할수있다 - File(default=None)

### 사진 업로드 기능 구현
1. 사진 폴더를 생성하여 폴더에 사진을 저장하고, 그경로를 리턴하게한다
    - 연습을 위한 서비스는 사진폴더1개 구조를 가지나 서비스내용에따라 날짜별 폴더가 생성되게 하는 등의 차이가 있을 수 있다.
    - 폴더생성 경로와 확장자추출을 위해 Path를 불러와서 사용 `from pathlib import Path`
        - 확장자가 필요한경우 `확장자 = Path(photo.filename).suffix` 이때 photo는 UploadFile 인수로 받은것
    - 폴더생성코드에서 `exist_ok=True` 옵션
    - 이러한 미디어폴더는 git으로 관리되지 않도록 .gitigmore 파일에 `mdeia/` 와같이 폴더를 제외처리한다 
2. 사진들의 이름이 중복될 가능성이 있으므로, 이름을 난수생성을통해 변경한후 저장한다
    - `import uuid` 를 통해 난수생성
        - `새이름= f'{uuid.uuid4().hex}{확장자}`
3. shutill로 파일작성하게하기
    - with절로 wb모드로 파일열기시작 : wb모드는 바이트로쓰기 모드
    - 열리는 파일은 2에서 이름변경한 파일로 `f'media/{위에서만든이름}'`
    - `shutil.copyfileobj(인자로받은사진.file, 연파일)`
4. 저장된 url 리턴한다
    - `return f'/media/{새사진이름}’`
5. url이 db에 저장되도록한다
    - 해당 컬럼은 필요에따라 `image_url : Mapped[str | None]` 과 같이 빈값도 상정한다

#### Pillow 라이브러리로 사진조작후 사진 업로드
- pillow 라이브러리 : 사진조작을 위한
    - `uv add pillow ` -> `from PIL import Image, ImageOps` 로 사용
- 이미지를 필로우 객체로 열어서 조작한다
    - 사이즈변경
    ```
    # pillow로 사이즈변경크롭
    image = Image.open(photo.file)
    image = ImageOps.fit(image,(1080,1080))
    
    # 사이즈변경된 이미지를 저장 ver
    name = f'{uuid.uuid4().hex}.jpg' #pillow쓰면 jpg가됩니다 
    image.save(f'media/{name}')

    return f'/media/{name}'
    ```

    - 휴대폰이미지 회전
    - `image = ImageOps.exif_transpose(image)`
    - 휴대폰 사진은 exif라는 태그가잇어 가로-세로 사진저장에대한 정보를 가지고있다
- pillow를 사용하면 이미지확장자는 jpg로 변경/고정 된다


### 게시글 작성시 이미지도 포함하기 
1. 게시글정보가 넘어오는 메서드의 인수로 `photo :  UploadFile=File()` 추가 (photo는 매개변수명)
    - `photo : UploadFile | None = File(default=None)` 으로 지정하면 사진이 필수가 아니게 된다
    - 인자를 필수로 받게 설정한 경우 파일이 넘어오지않으면 422에러발생

2. 게시글 객체를 만들때 url도 저장하게 한다

## 저장된 사진 출력
- main.py에 month 설정
    - `from fastapi.staticfiles import StaticFiles`
    - `app.mount('/media', StaticFiles(directory='media'))`
    - 위의 코드예시와같이 main.py에 사진이 존재하는 경로에대해 설정해준다
- 출력 라우트
