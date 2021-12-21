![CI/CD_flow](https://user-images.githubusercontent.com/52902010/146955932-c4a11bf7-444a-45aa-9b04-354e1b11d1a9.png)

프로젝트를 진행하며 빌드에 신경쓰기보다 서비스 개발에 집중하기 위해 빌드 프로세스 자동화가 필요했습니다.

Jenkins, circleCi, Travis CI 등 다양한 도구가 존재합니다만 저희는 Github Action을 선택했습니다.

처음엔 CI / CD 도구로 Jenkins 를 사용하려 했지만 배포 환경의 제약사항 (EC2 메모리 1GB)으로 인해 Github Actions로 변경하였다. 

많은 장점이 있었는데 저희 조는 형상관리도구로 Github를 사용하고 있고, 개발 방법으로 issue 및 project를 활용하고 있어서 계정이 따로 필요도 없었고 사양도 낮았기 때문에 사용했습니다.

Github Action에서 지원하는 다중 workflow 기능을 이용해 동작을 분리하여 배포 서버와 테스트 서버에 분리되게 사용했습니다.

