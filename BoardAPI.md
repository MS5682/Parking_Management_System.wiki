## Board API
|Method|URL|Description|
|------|---|---|
|GET|/boards|게시판 목록 조회|
|POST|/borads|게시판 생성|
|DELETE|/borads/:boardCode|게시판 삭제|
---
### 게시판 목록 조회
게시판들을 조회 합니다.

#### Request
|메서드|URL|
|---|---|
|GET|/boards|

---
### 게시판 생성
새로운 게시판을 생성합니다.

#### Request
|메서드|URL|
|---|---|
|POST|/borads|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|board_name|필수|생성할 게시판 이름|

---
### 게시판 삭제
해당하는 게시판을 삭제합니다.

#### Request
|메서드|URL|
|---|---|
|DELETE|/borads/:boardCode|게시판 삭제

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|삭제할 게시판 코드|

