### 1) CRUD 함수들을 위한 헤더 파일 생성

CRUD 함수들을 위한 헤더 파일과 c파일을 생성하고, 컴파일링 (gcc -c)를 통해 object 파일을 생성하여 main 함수에서 불러와 사용 가능하게끔 추가하였습니다.

### 2) CRUD 함수 및 관련 함수 구현 - readDiary(), addDiary(), updateDiary(), deleteDiary(), selectNum(), listDiary()

> [diaryCRUD.h](https://github.com/OSSLTeamProjectNa/TeamProject/blob/main/diaryCRUD.h)

> [diaryCRUD.c](https://github.com/OSSLTeamProjectNa/TeamProject/blob/main/diaryCRUD.c)

**Create **

- addDiary(): 구조체 포인터를 불러와 날짜, 날씨, 제목(공백포함), 내용(공백포함), 인물(공백포함)을 입력 받아 구조체 포인터가 가리키는 구조체에 저장

**Read **

- readDiary(): 일기의 목록 하나를 만들기 위해 구조체 diary 하나를 받아와 북마크 여부, 날짜, 제목, 잠금여부를 출력

- viewDiary(): 구조체 포인터를 불러와 일기의 내용을 출력

**Update**

- selectNum(): 일기 목록에서 원하는 일기의 번호를 받아 리턴

- updateDiary(): 구조체 포인터를 불러와 해당 구조체의 내용을 수정 (새로 받아서 업데이트 하는 형식)

**Delete**

- deleteDiary(): 구조체 포인터를 불러와 해당 구조체가 확보한 메모리를 free 시켜 삭제

