> 서비스 배포를 위해 Github Action과 앞에 언급된 AWS Codedepoly, S3, RDS, HTTPS 등의 세팅을 진행했습니다. <br>
> 여기서는 Github Action과 관련된 설정을 주로 살펴보겠습니다.


## Local yml file setting

<img width="565" alt="Screenshot 2023-08-29 at 7 17 51 PM" src="https://github.com/dnd-side-project/dnd-9th-4-backend/assets/86146128/9ff4be63-96c1-4c8f-8be8-3b60eb953ea3">

- active 설정에 따라 미리 정의된 application-dev|stage|prod.yml 파일이 적용됩니다.

<br>

## .github/workflows/deploy.yml

운영 환경으로 배포 시 총 7개의 step을 통해 EC2 인스턴스로 반영됩니다.
 
![Screenshot 2023-08-29 at 7 23 00 PM](https://github.com/dnd-side-project/dnd-9th-4-backend/assets/86146128/e174d13f-11cc-4ee5-9240-8e2ae0d1c2ef)

![Screenshot 2023-08-29 at 7 23 17 PM](https://github.com/dnd-side-project/dnd-9th-4-backend/assets/86146128/5e7217b0-ad11-40b5-b7b2-4d84399588af)

