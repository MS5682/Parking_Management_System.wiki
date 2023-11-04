## Board API
|Method|URL|Description|
|------|---|---|
|GET|/boards|[게시판 목록 조회](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시판-목록-조회)|
|POST|/borads|[게시판 생성](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시판-생성)|
|DELETE|/borads/:boardCode|[게시판 삭제](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시판-삭제)|
|POST|/borads/:boardCode/posts|[게시글 생성](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시판-생성)|
|GET|/borads/:boardCode/posts|[게시글 목록 조회](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시글-목록-조회)|
|GET|/borads/:boardCode/posts/:postCode|[게시글 조회](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시글-조회)|
|PUT|/borads/:boardCode/posts/:postCode/comments/:commentCode|[댓글 수정](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#댓글-수정)|
|DELETE|/borads/:boardCode/posts/:postCode/comments/:commentCode|[댓글 삭제](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#댓글-삭제)|
|POST|/borads/:boardCode/posts/:postCode/comments|[댓글 작성](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#댓글-작성)|
|GET|/borads/:boardCode/posts/:postCode/edit|[기존 게시글 내용 가져오기](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#기존-게시글-내용-가져오기)|
|PUT|/borads/:boardCode/posts/:postCode|[게시글 수정](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시글-수정)|
|DELETE|/borads/:boardCode/posts/:postCode|[게시글 삭제](https://github.com/MS5682/Parking_Management_System/wiki/BoardAPI#게시글-삭제)|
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
|DELETE|/borads/:boardCode|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|삭제할 게시판 코드|

---
### 게시글 생성
게시글을 생성합니다.

#### Request
|메서드|URL|
|---|---|
|POST|/borads/:boardCode/posts|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|board_code|필수|게시글을 생성할 게시판의 코드|
|title|필수|게시글 제목|
|contents|필수|게시글 내용|
|file|필수|게시글 파일|
|id|필수|게시글을 작성한 유저의 아이디|

---
### 게시글 목록 조회
해당 게시판의 게시글의 목록을 조회합니다.

#### Request
|메서드|URL|
|---|---|
|GET|/borads/:boardCode/posts|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|게시글을 조회할 게시판의 코드|

---
### 게시글 조회
해당 게시글의 내용과 해당 게시글의 댓글들을 조회합니다.

#### Request
|메서드|URL|
|---|---|
|GET|/borads/:boardCode/posts/:postCode|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|게시글을 조회할 게시판의 코드|
|postCode|필수|조회할 게시글의 코드|

---
### 댓글 수정
댓글을 수정합니다.

#### Request
|메서드|URL|
|---|---|
|PUT|/borads/:boardCode/posts/:postCode/comments/:commentCode|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|해당 댓글의 게시판 코드|
|postCode|필수|해당 댓글의 게시글 코드|
|commentCode|필수|해당 댓글의 코드|
|comment|필수|수정할 댓글 내용|

---
### 댓글 삭제
댓글을 삭제합니다.

#### Request
|메서드|URL|
|---|---|
|DELETE|/borads/:boardCode/posts/:postCode/comments/:commentCode|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|해당 댓글의 게시판 코드|
|postCode|필수|해당 댓글의 게시글 코드|
|commentCode|필수|해당 댓글의 코드|

---
### 댓글 작성
댓글을 작성합니다.

#### Request
|메서드|URL|
|---|---|
|POST|/borads/:boardCode/posts/:postCode/comments|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|작성할 댓글의 게시판 코드|
|postCode|필수|작성할 댓글의 게시글 코드|
|comment|필수|댓글 내용|
|id|필수|댓글을 작성한 유저의 아이디|

---
### 기존 게시글 내용 가져오기
게시글을 수정하기 위해 기존 게시글 내용을 가져옵니다.

#### Request
|메서드|URL|
|---|---|
|GET|/borads/:boardCode/posts/:postCode/edit|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|boardCode|필수|해당 게시글의 게시판 코드|
|postCode|필수|게시글 코드|

---
### 게시글 수정
게시글을 수정하기 위해 기존 게시글 내용을 가져옵니다.

#### Request
|메서드|URL|
|---|---|
|PUT|/borads/:boardCode/posts/:postCode|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|postCode|필수|게시글 코드|
|board_code|필수|수정할 게시글의 게시판의 코드|
|title|필수|수정할 게시글 제목|
|post_contents|필수|수정할 게시글 내용|
|file|필수|수정할 게시글 파일|
|id|필수|게시글을 작성한 유저의 아이디|

---
### 게시글 삭제
해당하는 게시글을 삭제하고 게시글안의 댓글을 모두 삭제합니다.

#### Request
|메서드|URL|
|---|---|
|DELETE|/borads/:boardCode/posts/:postCode|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|postCode|필수|삭제할 게시글 코드|
