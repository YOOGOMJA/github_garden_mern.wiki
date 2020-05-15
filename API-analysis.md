## API/analysis 

기본 항목들이 아닌 연산,분석된 정보가 필요한 경우 사용됩니다.   
[관련 파일](https://github.com/YOOGOMJA/github_garden_mern/blob/master/routes/analysis.js)

### GET 

- /api/analysis/languages  
: 현재 저장된 저장소들의 언어 분포를 가져옵니다.

- /api/analysis/repo/featured  
: 본 프로젝트가 인증하는 저장소 정보를 가져옵니다. *반드시 미리 설정되어있어야 합니다.*

- /api/analysis/repo/popular  
: 가장 활발한 활동을 보이는 저장소의 정보를 가져옵니다. 커밋이 가장 많은 것을 기준으로 합니다. 

- /api/analysis/summary   
: 메인화면에 활용되는 요약 정보입니다. 현재 프로젝트 남은 기간, 사용자 수 , 커밋 수 , 저장소 수, 모든 프로젝트 진행 기간을 보여줍니다.  

- /api/analysis/attendances  
: 최신 도전 기간에서 모든 사용자들의 출석률을 가져옵니다. (추후 변경될 수 있습니다.)

- /api/analysis/attendances/latest/users/:user_name  
: 최신 도전 기간에서 `user_name`을 가진 사용자의 출석률을 가져옵니다.

- /api/analysis/attendances/date   
: 최신 도전 기간에서 모든 사용자들의 출석률을 일자별로 정리해 가져옵니다. (추후 변경될 수 있습니다.)

- /api/analysis/attendances/:challenge_id/users/:user_name    
: 특정 도전 기간(`challenge_id`)에서 특정 사용자(`user_name`)의 출석률을 가져옵니다.

- /api/analysis/commits  
: 현재 저장된 모든 커밋



 





