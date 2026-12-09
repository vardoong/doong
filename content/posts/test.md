---
title: "md 파일 테스트 용."
date: 2025-05-04T01:29:049+09:00
draft: true
---


 ```json
                                                   {
                                                     "code": "BusinessCode 에 작성된 code 값을 따릅니다.",
                                                     "message": "BusinessCode 에 작성된 message 값을 따릅니다.",
                                                     "data": { 각 요청에 알맞는 응답 형태 }
                                                   }
                                                   ```
                                                   
                                                   data { 각 요청에 알맞는 응답 형태 } 에 해당하는 상세 구조는 응답=200 인 경우에 보여줍니다.
                                                   
                                                   ### 실패시 공통 응답 구조:
                                                   ```json
                                                   {
                                                     "code": "BusinessCode 에 작성된 code 값을 따릅니다.",
                                                     "message": "BusinessCode 에 작성된 message 값을 따릅니다.",
                                                     "timestamp": 발생시간,
                                                     "errors": {
                                                       "field": "에러가 발생한 필드명",
                                                       "reason": "에러 발생 사유"
                                                     }
                                                   }
                                                   ```