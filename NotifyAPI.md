## Notify API
|Method|URL|Description|
|------|---|---|
|GET|/notify|[알림 조회](https://github.com/MS5682/Parking_Management_System/wiki/NotifyAPI#알림-조회)|
|POST|/notify/:notify_id|[알림 삭제](https://github.com/MS5682/Parking_Management_System/wiki/NotifyAPI#알림-조회)|

---
### 알림 조회
알림을 조회합니다.

#### Request
|메서드|URL|
|---|---|
|GET|/notify|

---
### 알림 삭제
선택한 알림을 삭제합니다.

#### Request
|메서드|URL|
|---|---|
|POST|/notify/:notify_id|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|notify_id|필수|삭제할 알림의 아이디|



