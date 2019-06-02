## mongodb atlas url
- https://cloud.mongodb.com/v2/5cb343949ccf64cf2414c064#clusters
https://github.com/freshpotatoteam/DocsCare/issues/new
## Schema
### 1. user collection schema
```json
"_id": ObjectId("5asd"),
"user_Id": "123456789",
"nickname": "pury",
"profile_image_path": "http://profile_image_path",
"thumbnail_image_path" : "http://thumbnail_image_path",
```

### 2. userImages collection schema
```json
"_id": ObjectId("asdasd"),
"user_id": "123456789",
"image_thumbnail_url": "http://s3....",
"image_url": "http://s3....",
"image_text": "건강보험증명서(by 보안처리된 text)",
"image_name": "건강보험증명서.jpg",
"category_id": 'C9',
"insert_datetime": "2019-01-01",
"update_datetime": "2019-01-02"
```

### 3. defaultCategory collection schema
```json
"_id": ObjectId("asdaa"),
"category_name":  "금융"
"category_id": C1,
```
---


### 4. userCategories collection schema
```json
"_id": ObjectId("asdaa"),
"user_id": "user_id"
"categories": [{
   "category_name": "금융",
   "cateogry_id": "C1"}
]
```

### 고민 1 user 전용 userCategory collection을 따로 둬야할까..
- [x] 따로 두기로 결정 
### 고민 2 user collection의 최신 문서에 대한 정보도 넣을지.. 
- 그렇게 되면 이미지 저장 및 수정이 일어날시 마다 user collection 변경이 필요함.
   - 데이터 변경 잦은 스키마 설계 지양
- image collection에서 user id기반으로 image_update_datetime으로 sorting에서 보여주는것으로 결정
### 고민 3. 최대한 관계를 지양하자
### 고민 4. user, userCategories document에도 insert_datetime, update_datetime을 넣을지..
- [x] 적용 완료