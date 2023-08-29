> AWS EC2를 사용해 인스턴스를 구축했습니다.

## EC2 Instance

![Screenshot 2023-08-28 at 3 53 46 PM](https://github.com/dnd-side-project/dnd-9th-4-backend/assets/86146128/91bfa6ee-ed10-4d25-86f1-bf6f8fe1aedc)

안정적인 운영을 위해 배포 서버와 테스트 서버를 구분하여 모든 동작이 확인된 사항만 운영 서버에 반영하고자하였습니다.

<br><br>
## Github Action 그리고 Codedeploy와 S3

Github Action, S3, CodeDeploy를 이용해 EC2 Instance에 CI/CD를 구축하고 IAM Role 등 관련 설정을 추가적으로 진행했습니다.


<br>

### .github/workflows/deploy.yml 발췌
![Screenshot 2023-08-29 at 7 05 30 PM](https://github.com/dnd-side-project/dnd-9th-4-backend/assets/86146128/2f1b7ed3-0b00-49cc-99f1-d8e29aad2781)
