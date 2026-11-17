# pytest
- python 테스트 프레임워크
- `uv add --dev pytest`

## 테스트 파일
- 규칙에 맞는 파일을 알아서 찾아서 테스트를 실행하는데
- 규칙1: test_*.py / *_test.py 와같이 test로 이름이 시작하거나 끝나야한다
- 규칙2: 테스트 함수이름은 test_로 시작해야한다 
- 규칙3: .점으로시작하는 숨김폴더, 파이썬가상환경폴더(venv, env), 빌드 배포폴더는 탐색되지않는다
- 관례(규칙아님) : /tests 폴더를 생성하여 테스트파일을 분리시킨다
- main을 찾게하기위해 설정
    - pyproject.toml 파일에 설정 추가
    ```
    [tool.pytest.ini_options]
    pythonpath = ["."]
    ```

## 테스트코드
- `assert`
    - assert 뒤의 조건이 참이면 테스트성공,  거짓이면 실패
- `uv run pytest` 실행시 자동적으로 테스트파일들을 찾아 테스트진행
- `pytest -v` 성공실패 테스트함수명을 볼때 사용할 수있는 -v 옵션
- `pytest test_파일1.py` 특정테스트파일만 실행가능

### claude 를 이용한 테스트 생성 예시
- ❯ tests/test_photos.py 파일만들어서 테스트 만들어줘
  1. 사진을 올리면(POST /api/uploads) 201이고, image_url이 /media/로 시작한다
  2. 사진이 아닌 파일을 올리면 400
  3. 토큰 없이 올리면 401
  4. 올려서 받은 image_url로 글을 쓰면 201이고, 그 글의 image_url이 같은 주소다
     - 테스트로만든 데이터는 테스트끝나고 삭제되도록 작성
     - @tests/test_comments_likes.py 참고할것


# TDD
- 테스트주도개발
