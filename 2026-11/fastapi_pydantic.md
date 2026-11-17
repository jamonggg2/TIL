# Pydantic
- fastApi 내장 라이브러리로, 데이터 규격을 만들어서 사용하게 한다
- 사용예
    ```
    from pydantic import BaseModel, Field

    class UserOut(BaseModel):
        id : int
        username : str
    ```
- 데이터 규격 작성 클래스를 작성하는 방법 
    1. BaseModel을 상속받는 클래스 생성
    2. 클래스에 입출력 하고자하는 데이터 컬럼명과 그 타입을 작성한다
        - 테이블에 여러데이터컬럼이 존재하는경우, 미작성을 통해 원하는 데이터만 내보낼 수있다
    3. 필요시에  규칙을 지정하기위해 Field()를 작성한다
        - 최소 최대길이 등
    4. 다른 객체와 모델로 연결되어있는 값의경우, 타입에 이와 관련된 클래스자체를 지정할 수있다
        ``` 
        class UserOut(BaseModel):
            id : int
            username : str

        class PostOut(BaseModel):
             id : int
            user : UserOut
        ```

- 클래스를 사용하는 방법
    1. 라우터의 response_model 에 사용
        - 해당 라우터의 리턴값이 될 데이터 형태를 지정한다
        - `@router.get('',response_model=list[PostOut])`
    2. 인수로 사용
        - 해당 메서드의 인수 타입으로 작성하여 받게될 데이터 형태를 지정한다
        - `def post_create(data: PostCreate, db: SessionDep):pass`