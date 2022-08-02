# 공통

### 1. RequestQuery

- 회원 키워드 출력 API는 제외

| 이름 | 타입   | 필수 | 설명                           | 비고                                               |
| ---- | ------ | ---- | ------------------------------ | -------------------------------------------------- |
| page | number | X    | page 기반 페이징 처리 파라미터 | 최소값 : 0, 최대값 : Integer.MAX_VALUE, 기본값 : 0 |
| size | number | X    | 출력할 아이템 개수             | 최소값 : 1, 최대값 5, 기본값 : 5                   |

### 2. Response Body

| 이름     | 타입    | 필수 | 설명           | 비고 |
| -------- | ------- | ---- | -------------- | ---- |
| success  | boolean | O    | 성공 여부      |      |
| response | object  | O    | 성공 응답 내용 |      |
| error    | object  | O    | 에러 응답 내용 |      |



# 1. 회원

## 1. 회원 가입

## 2. 로그인

## 3. 회원 키워드 출력 v1

- 회원별로 저장되어 있는 키워드를 출력한다.
- MVP버전은 default로 제공되는 키워드를 사용자들이 수정할 수 없기 때문에 해당 API는 모든 사용자들에 대해서 같은 데이터를 반환한다.
- 해당 API는 `채용공고 신규` 버튼(?)을 눌렀을 때 호출되고, 클라이언트는 응답으로 받은 해당 회원의 키워드를 채용공고 페이지에 보여줄 때 사용한다.
- 가중치를 기준으로 정렬하여 반환한다.



1. URL : GET /api/v1/member/{number:member_id}/keyword

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": [
           "연봉",
           "산업군",
           "위치(거리)",
           "워라밸",
           "네임밸류",
           "(회사)성장 가능성",
           "사내문화",
           "복지"
       ],
       "error": null
   }
   ```

   ```json
   {
     "success": false,
     "response": null,
     "error": {
       "status": 404,
       "message": "멤버 ID(2)는 존재하지 않습니다."
     }
   }
   ```

   

   

---

# 2. 채용 공고

## 1. 채용공고 신규 생성

- 채용공고 신규 생성 API는 회원 ID, 제목, 채용 공고 url과 키워드별 점수, 설명 리스트를 포함하여 요청한다.
- `score` 는 상(3), 중(2), 하(1)로 변환하여 전달한다.

1. URL : POST /api/v1/notice

2. RequestBody

   | 이름          | 타입   | 필수 | 설명         | 비고 |
   | ------------- | :----- | ---- | ------------ | ---- |
   | member_id     | number | O    | 회원 ID      |      |
   | title         | string | O    | 제목         |      |
   | url           | string |      | 채용공고 url |      |
   | criteria_name | string | O    | 키워드명     |      |
   | scroe         | number | O    | 점수         |      |
   | description   | string |      | 설명         |      |

   ```json
   {
     "member_id": 1,
     "title" : "현대 오토에버 연구개발 부문 프로젝트 수행 경력 채용",
     "url" : "https://hyundai-autoever.recruiter.co.kr/app/jobnotice/view?systemKindCode=MRS2&jobnoticeSn=109274",
     "criteria": [
       {
         "criteria_name": "연봉",
         "score": 2,
         "description": "5000"
       },
       {
         "criteria_name": "산업군",
         "score": 3,
         "description": ""
       },
       {
         "criteria_name": "위치(거리)",
         "score": 3,
         "description": ""
       },
       {
         "criteria_name": "워라밸",
         "score": 1,
         "description": ""
       },
       {
         "criteria_name": "네임밸류",
         "score": 2,
         "description": "네임밸류 중요함"
       },
       {
         "criteria_name": "(회사)성장 가능성",
         "score": 1,
         "description": "회사 성장성은 낮음"
       },
       {
         "criteria_name": "사내문화",
         "score": 3,
         "description": "자유로운 문화"
       },
       {
         "criteria_name": "복지",
         "score": 1,
         "description": "복지 없음"
       }
     ]
   }
   ```

3. ResponseBody

   ```json
   미정
   ```

## 2. 채용공고 수정

## 3. 채용공고 삭제

## 4. 채용공고 리스트

