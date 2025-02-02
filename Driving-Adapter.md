# 🚀 Driving Adapter 소개   

Hexagonal Architecture(헥사고날 아키텍처)의 Driving Adapter는 사용자의 입력을 받아 Application Core로 전달하는 역할을 합니다.

이를 통해 외부 계층(사용자, 시스템, 이벤트 소스 등)과 Application의 도메인 로직을 분리하여 유연성과 유지보수성을 향상시킬 수 있었습니다.

또한, Application의 UseCase를 포트로 할당 받아 입출력을 정의하였습니다. 그로 인해 의존도 또한 Application으로 향할 수 있었습니다. 

이번 [backend-sample-hexagonal-simple-crud](https://github.com/nettee-space/backend-sample-hexagonal-simple-crud)의 Driving Adapter는 **Rest API를 처리하는 Web Adapter**를 구현하였습니다. 

CQRS 패턴을 도입하여 Board(게시판) 도메인의 조회와 명령을 각각 분리하여 진행하였습니다.


<table border="3">
  <thead>
    <tr>
      <th>항목</th>
      <th>작업자</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>QueryApi</td>
      <td>shin-jingyu</td>
    </tr>
    <tr>
      <td>CommandApi</td>
      <td>silberbullet</td>
    </tr>
  </tbody>
</table>

## 🕸️ Web Adapter


## 🦖 테스트 코드



# 회고

<details>
  <summary>@username</summary>

  > ## abc  

</details>