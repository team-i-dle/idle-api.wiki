# 공통

- 공통 항목이 필요없는 API들이 있음

### 1. RequestQuery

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


### 3. 요청 URL : http://118.67.135.177:8080


# 1. 회원

## 1. 회원 가입

## 2. 로그인

## 3. 회원 정보 출력

- 회원 정보를 출력한다.

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
     "success": true,
     "response": {
        "id": 1,
        "email": "namjimin@idle.com",
        "nick_name": "남지민",
        "role": "USER"
     },
     "error": null
   }
   ```

   ```json
   {
      "success": false,
      "response": null,
      "error": {
        "status": 404,
        "message": "멤버 ID(5)는 존재하지 않습니다."
      }
   }
   ```

1. URL : GET /api/v1/member/{number:member_id}/keyword

## 4. 회원 키워드 출력 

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
        {
            "weight": 8,
            "member_criteria_id": 24,
            "criteria_name": "사내문화"
        },
        {
            "weight": 7,
            "member_criteria_id": 23,
            "criteria_name": "복지"
        },
        {
            "weight": 6,
            "member_criteria_id": 22,
            "criteria_name": "워라밸"
        },
        {
            "weight": 5,
            "member_criteria_id": 21,
            "criteria_name": "위치(거리)"
        },
        {
            "weight": 4,
            "member_criteria_id": 20,
            "criteria_name": "네임밸류"
        },
        {
            "weight": 3,
            "member_criteria_id": 19,
            "criteria_name": "연봉"
        },
        {
            "weight": 2,
            "member_criteria_id": 18,
            "criteria_name": "산업군"
        },
        {
            "weight": 1,
            "member_criteria_id": 17,
            "criteria_name": "(회사)성장 가능성"
        }
    ],
    "error": null
   }
   ```

## 5. 키워드 순서 변경 < 개발 소스 검토 중 >

- MVP 버전에서는 키워드 삭제 기능이 없으므로 used필드는 모두 true로 설정한다.
- 사용자가 변경한 키워드만 RequestBody에 포함시켜 보내도 되지만, API는 우선 모든 키워드 정보를 보내는 것으로 정한다. (프론트와 상의하여 변경 가능)

1. URL : POST /api/v1/member/{number:member_id}/keyword

2. RequestParam

   | 이름               | 타입    | 필수 | 설명             | 비고                     |
   | ------------------ | :------ | ---- | ---------------- | ------------------------ |
   | member_criteria_id | number  | O    | 회원별 키워드 ID |                          |
   | criteria_name      | string  | O    | 키워드명         |                          |
   | weight             | number  | O    | 가중치           |                          |
   | used               | boolean | O    | 사용여부         | MVP 버전에서는 모두 true |

   ```json
   {
       "member_criteria": [
           {
               "member_criteria_id": 3,
               "criteria_name": "연봉",
               "weight": 2,
               "used": true
           },
           {
               "member_criteria_id": 2,
               "criteria_name": "산업군",
               "weight": 1,
               "used": true
           },
           {
               "member_criteria_id": 5,
               "criteria_name": "위치(거리)",
               "weight": 4,
               "used": true
           },
           {
               "member_criteria_id": 6,
               "criteria_name": "워라밸",
               "weight": 3,
               "used": true
           },
           {
               "member_criteria_id": 4,
               "criteria_name": "네임밸류",
               "weight": 6,
               "used": true
           },
           {
               "member_criteria_id": 1,
               "criteria_name": "(회사)성장 가능성",
               "weight": 5,
               "used": true
           },
           {
               "member_criteria_id": 8,
               "criteria_name": "사내문화",
               "weight": 7,
               "used": true
           },
           {
               "member_criteria_id": 7,
               "criteria_name": "복지",
               "weight": 8,
               "used": true
           }
       ]
   }
   ```

4. ResponseBody

   ```JSON
   {
       "success": true,
       "response": [
           {
               "criteria_name": "연봉",
               "member_criteria_id": 3
           },
           {
               "criteria_name": "산업군",
               "member_criteria_id": 2
           },
           {
               "criteria_name": "워라밸",
               "member_criteria_id": 6
           },
           {
               "criteria_name": "위치(거리)",
               "member_criteria_id": 5
           },
           {
               "criteria_name": "(회사)성장 가능성",
               "member_criteria_id": 1
           },
           {
               "criteria_name": "네임밸류",
               "member_criteria_id": 4
           },
           {
               "criteria_name": "사내문화",
               "member_criteria_id": 8
           },
           {
               "criteria_name": "복지",
               "member_criteria_id": 7
           }
       ],
       "error": null
   }
   ```

   

---

# 2. 채용 공고

## 1. 채용공고 신규 생성

- 채용공고 신규 생성 API는 회원 ID, 제목, 채용 공고 url과 키워드별 점수, 설명 리스트를 포함하여 요청한다.
- `score` 는 상(3), 중(2), 하(1)로 변환하여 전달한다.

1. URL : POST /api/v1/notice?memberId={number:memberId}

2. RequestParam

   | 이름      | 타입   | 필수 | 설명    | 비고 |
   | --------- | :----- | ---- | ------- | ---- |
   | member_id | number | O    | 회원 ID |      |

3. RequestBody

   | 이름          | 타입   | 필수 | 설명         | 비고 |
   | ------------- | :----- | ---- | ------------ | ---- |
   | title         | string | O    | 제목         |      |
   | url           | string |      | 채용공고 url |      |
   | salary        | number |      | 연봉         |      |
   | criteria_name | string | O    | 키워드명     |      |
   | scroe         | number | O    | 점수         |      |
   | description   | string |      | 설명         |      |

   ```json
   {
       "title": "8월 미원상사 및 관계사 각 부문 채용",
       "url": "http://recruit.mwc.co.kr/sub02.php?mode=detail&nidx=198",
       "salary": 3000,
       "notice_criteria": [
           {
               "member_criteria_id": 3,
               "criteria_name": "연봉",
               "score": 3,
               "description": "3000"
           },
           {
               "member_criteria_id": 2,
               "criteria_name": "산업군",
               "score": 1,
               "description": "종합상사"
           },
           {
               "member_criteria_id": 5,
               "criteria_name": "위치(거리)",
               "score": 1,
               "description": "반월"
           },
           {
               "member_criteria_id": 6,
               "criteria_name": "워라밸",
               "score": 3,
               "description": "칼퇴"
           },
           {
               "member_criteria_id": 4,
               "criteria_name": "네임밸류",
               "score": 1,
               "description": ""
           },
           {
               "member_criteria_id": 1,
               "criteria_name": "(회사)성장 가능성",
               "score": 1,
               "description": "없음"
           },
           {
               "member_criteria_id": 8,
               "criteria_name": "사내문화",
               "score": 1,
               "description": "보수적임"
           },
           {
               "member_criteria_id": 7,
               "criteria_name": "복지",
               "score": 1,
               "description": "없음"
           }
       ]
   }
   ```

4. ResponseBody

   | 이름               | 타입   | 필수 | 설명                      | 비고 |
   | ------------------ | :----- | ---- | ------------------------- | ---- |
   | notice_id          | number | O    | 저장된 채용공고 ID        |      |
   | title              | string | O    | 제목                      |      |
   | url                | string |      | 채용공고 url              |      |
   | salary             | number |      | 연봉                     |      |
   | notice_criteria_id | number | O    | 저장된 채용공고 키워드 ID |      |
   | criteria_name      | string | O    | 키워드명                  |      |
   | scroe              | number | O    | 점수                      |      |
   | description        | string |      | 설명                      |      |

   ```json
   {
    "success": true,
    "response": {
        "title": "8월 미원상사 및 관계사 각 부문 채용",
        "url": "http://recruit.mwc.co.kr/sub02.php?mode=detail&nidx=198",
        "salary": 3000,
        "notice_criteria": [
            {
                "criteria_name": "연봉",
                "score": 3,
                "description": "3000",
                "notice_criteria_id": 42
            },
            {
                "criteria_name": "산업군",
                "score": 1,
                "description": "종합상사",
                "notice_criteria_id": 43
            },
            {
                "criteria_name": "위치(거리)",
                "score": 1,
                "description": "반월",
                "notice_criteria_id": 44
            },
            {
                "criteria_name": "워라밸",
                "score": 3,
                "description": "칼퇴",
                "notice_criteria_id": 45
            },
            {
                "criteria_name": "네임밸류",
                "score": 1,
                "description": "",
                "notice_criteria_id": 46
            },
            {
                "criteria_name": "(회사)성장 가능성",
                "score": 1,
                "description": "없음",
                "notice_criteria_id": 47
            },
            {
                "criteria_name": "사내문화",
                "score": 1,
                "description": "보수적임",
                "notice_criteria_id": 48
            },
            {
                "criteria_name": "복지",
                "score": 1,
                "description": "없음",
                "notice_criteria_id": 49
            }
        ],
        "notice_id": 6
    },
    "error": null
   }
   ```

   ```json
   {
       "success": false,
       "response": null,
       "error": {
           "status": 409,
           "message": "같은 이름의 채용공고가 존재합니다."
       }
   }
   ```

   

## 2. 채용공고 상세 조회

1. URL : GET /api/v1/notice/{number:noticeId}

2. RequestBody

   - 없음

3. ResponseBody

   | 이름               | 타입   | 필수 | 설명               | 비고 |
   | ------------------ | :----- | ---- | ------------------ | ---- |
   | notice_id          | number | O    | 채용공고 ID        |      |
   | title              | string | O    | 제목               |      |
   | url                | string |      | 채용공고 url       |      |
   | notice_criteria_id | number | O    | 채용공고 키워드 ID |      |
   | criteria_name      | string | O    | 키워드명           |      |
   | scroe              | number | O    | 점수               |      |
   | description        | string |      | 설명               |      |

   ```json
   {
    "success": true,
    "response": {
        "title": "8월 미원상사 및 관계사 각 부문 채용",
        "url": "http://recruit.mwc.co.kr/sub02.php?mode=detail&nidx=198",
        "notice_criteria": [
            {
                "criteria_name": "연봉",
                "score": 3,
                "description": "3000",
                "notice_criteria_id": 42
            },
            {
                "criteria_name": "산업군",
                "score": 1,
                "description": "종합상사",
                "notice_criteria_id": 43
            },
            {
                "criteria_name": "위치(거리)",
                "score": 1,
                "description": "반월",
                "notice_criteria_id": 44
            },
            {
                "criteria_name": "워라밸",
                "score": 3,
                "description": "칼퇴",
                "notice_criteria_id": 45
            },
            {
                "criteria_name": "네임밸류",
                "score": 1,
                "description": "",
                "notice_criteria_id": 46
            },
            {
                "criteria_name": "(회사)성장 가능성",
                "score": 1,
                "description": "없음",
                "notice_criteria_id": 47
            },
            {
                "criteria_name": "사내문화",
                "score": 1,
                "description": "보수적임",
                "notice_criteria_id": 48
            },
            {
                "criteria_name": "복지",
                "score": 1,
                "description": "없음",
                "notice_criteria_id": 49
            }
        ],
        "notice_id": 6
    },
    "error": null
   }
   ```

   

## 3. 채용공고 삭제

1. URL : DELETE /api/v1/notice/{number:noticeId}

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": "(2) 삭제 완료 ",
       "error": null
   }
   ```

   ```json
   {
       "success": false,
       "response": null,
       "error": {
           "status": 404,
           "message": "채용공고 ID(1)는 존재하지 않습니다."
       }
   }
   ```

   

## 4. 채용공고 리스트

- 총점을 계산하여 내림차순으로 반환한다.
- 총점 계산 방식 => "(1 + (키워드 가중치 * 0.1)) * 키워드 별 점수" 의 총합으로 계산

1. URL : GET /api/v1/notice?memberId={number:memberId}
2. RequestBody
   - 없음
3. ResponseBody
   ```json
   {
    "success": true,
    "response": [
        {
            "title": "[신한은행] App서비스 기획/운영 경력직 채용",
            "url": "https://shinhan.recruiter.co.kr/appsite/company/index",
            "salary": 6500,
            "notice_id": 2,
            "total_score": 22.5
        },
        {
            "title": "(주)아이엠비씨 직원 채용 공고",
            "url": "https://www.imbc.com/notice/notice_2018/3671051_75022.html",
            "salary": 4500,
            "notice_id": 3,
            "total_score": 20.1
        },
        {
            "title": "K뱅크 규제시스템 담당자 채용",
            "url": "https://kbank.recruiter.co.kr/app/jobnotice/view?systemKindCode=MRS2&jobnoticeSn=109399",
            "salary": 4200,
            "notice_id": 4,
            "total_score": 16.8
        }
    ],
    "error": null
   }
   ```


## 5. 채용공고 메타 타이틀 검색 <개발중>

1. URL : GET /api/v1/notice/title/{string:url}
2. RequestBody
   - 없음
3. ResponseBody