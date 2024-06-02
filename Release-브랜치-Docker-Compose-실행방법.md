1. release 브랜치 전환 후, docker-compose.yml과 같은 레벨에 .env 파일 생성
2. Jira Confluence `실팽 파일 모음` 페이지에 있는 .env 파일 내용 복사
 - `application.properties`도 해당 페이지에 있는 속성 값들을 추가해줘야 함!
3. 최초 실행 or 코드 수정 후 실행 : `docker compose up -d --build`
4. 3번이 아닐 경우 : `docker compose up -d`
5. 종료할 경우 : `docker compose down`


> 도커 컴포즈 실행 전에 `도커 엔진` 또는 `도커 데스크탑(Windows)`이 실행되어 있는지 확인!