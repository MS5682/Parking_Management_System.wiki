## Parking API
|Method|URL|Description|
|------|---|---|
|GET|/parking/:floor|[층수에 따른 주차장 현황](https://github.com/MS5682/Parking_Management_System/wiki/ParkingAPI#층수에-따른-주차장-현황)|
|POST|/parking/info|[주차장 현황 업데이트](https://github.com/MS5682/Parking_Management_System/wiki/ParkingAPI#주차장-현황-업데이트)|

---
### 층수에 따른 주차장 현황
층수에 따른 주차장의 섹션별 현황과 남은 주차 자리수를 가져옵니다.

#### Request
|메서드|URL|
|---|---|
|GET|/parking/:floor|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|floor|필수|층수|

---
### 주차장 현황 업데이트
주차장에서 온 데이터를 받아 주차장 현황을 업데이트합니다.

#### Request
|메서드|URL|
|---|---|
|POST|/parking/info|

#### Request Elements
|파라미터|필수여부|설명|
|---|---|---|
|section|필수|구역|
|sectionNumber|필수|구역 내 번호|
|floor|필수|층수|
|carNumber|필수|차 번호|


