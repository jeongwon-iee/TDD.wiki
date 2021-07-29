# Smart Editor Admin 도구 개선 프로젝트 기능 명세서

## 목차

- [Service Master Config](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)
- [Service Config](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)
- [User](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)
- [Role](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)
- [Role Menu](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)
- [History](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)
- [Login](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)
- [Logging](https://www.notion.so/c12f82047f5b47829b3ee78b62b44d10)

## Service Master Config - 화면

- `GET ("/service/master-config")` : 모든 Service Master Config 정보
- `GET ("/service/master-config/{id}")` : 한개의 Service Master Config 정보
- `POST("/service/master-config/{id}")` : Service Master Config 생성

	ServiceMasterConfig 데이터 변경에 대한 모든 History를 저장할것. (생성)

### Request Body (FormData)

```
- Service ID
- In-House Service.
- 인프라 지역 코드
- 환경 Profile : (*)
- Google-Map-Channel Id
- Google-Place-App-Key
- Naver-AutoComplete-Host
- Naver-AutoComplete-Default-Query
- MassupSvc
- MashupApp
- Photo-exif-Host
- Photo-Uploader-Host
- Photo-Uploader-Api-Key
- Sticker-Caller
- Video-V2-Uploader-Service-Id
- Video-V2-Uploader-Service-key
- Audio-Infra-Service-Id
- Audio-Infra-Partner-Key
- Audio-Infra-Partner-Id
- File-Upload-Host
- File-Upload-Path
- File-Upload-Hmac-key
- Allow-Ombed-Proivders
- 사용 여부

```

- `PUT("/service/master-config/{id}")` : Service Master Config 수정

	ServiceMasterConfig 데이터 변경에 대한 모든 History를 저장할것. (수정)

- `DELETE("/service/master-config/{id}")` : Service Master Config 삭제

	ServiceMasterConfig 데이터 변경에 대한 모든 History를 저장할것. (삭제)

## Service Config - 화면

- `GET ("/service/config/")` : 모든 Service Config 조회
- `GET ("/service/config/{appCode}")` : 한개의 Service Config 조회
- `POST ("/service/config/{appCode}")` : Service Config 생성

	ServiceConfig 데이터 변경에 대한 모든 History 저장할것. (생성)

### Request Body (FormData)

```
- AppCode : 생성규칙에 맞게 자동으로 생성
- Service Id : 사용자에게 권한이 있는 서비스 마스터를 조회 후, Drop Down으로 선택 (Service Master 없을 시 Service 생성 불가)
- Service Config 번호 : 1부터 시작하여 생성시 마다 1씩 증가
- 타입 : 사용자에게 입력받는다.
- 서비스 도메인 : 사용자에게 입력받는다.
- 서버 Host : 사용자에게 입력받는다.
- 도메인 인증 여부 : 사용자에게 입력받는다.
- 사용 여부 : 사용자에게 입력받는다.
- 설정 JSON : 사용자에게 입력받는다.
- 토큰 만료 시간 : 사용자에게 입력받는다.

```

- `PUT ("/service/config/{appCode}")` : Service Config 수정

	ServiceConfig 데이터 변경에 대한 모든 History 저장할것. (수정)

```
    App Code, 서비스 ID 수정 불가, 나머지는 수정 가능, Service Config 번호는 소속된 Service Master 내에서 Unique 해야한다.

```

- `DELETE ("/service/config/{appCode}")` : Service Config 삭제

	ServiceConfig 데이터 변경에 대한 모든 History 저장할것. (삭제)

## BBS (게시판) - 화면

- `GET("/bbs/documents")` : 게시판 List (Paging 기능 제공)
- `GET("/bbs/documents/{type}/{appCode}/{id}?with_title=#")` : JSON or HTML 포맷으로 게시글 제공
- `POST("/bbs/documents")` : BBS Document 생성

### Request Body (ContentType : application/json)

```
- title
- content
- Notice (Boolean) : 공지사항 여부
- PublishMetaEntity
  - Notice (Boolean)
  - Category

```

- `PUT("/bbs/documents")` : BBS Document 수정

### Request Body (ContentType : application/json)

POST와 동일

- `DELETE("/bbs/documents/{id}")` : BBS Document 삭제

## User - API

UserAPI는 User를 생성, 수정, 삭제할 수 있는 API를 제공한다.

- `GET("/api/users")` : 모든 User 조회
- `POST("/api/users")` : User 생성

### Request Body (ContentType : application/json)

```
- User Name
- RoleId

```

- `PUT("/api/users/{userId}")` : User 수정

### Request Body (ContentType : application/json) => Post와 동일

- `DELETE("/api/users/{userId}")` : User 삭제

## Role - API

Role은 Menu와 API에 대한 접근 권한을 명시한다.

- `GET("/api/v1/roles")` : 모든 Role
- `POST("/api/v1/roles")` : Role 생성

### Request Body (ContentType : application/json)

```
- name
- desc
- aclMenu  ( allows : List<String>, denys : List<String>)
- aclApi (allows : List<String> , denys : List<String>)

```

- `PUT("/api/v1/roles/{id}")` : Role 수정

### Request Body (ContentType : application/json)

	POST와 동일

- `DELETE("/api/v1/roles/{id}")` : Role 삭제

## Role Menu - API

Role이 가지고있는 Menu를 반환한다. 이 때 Menu는 JSON Format이다.

- `GET("api/v1/role/{roleId}/menus")` : RoleId에 해당하는 Role Menu반환
- `PUT("/api/role/{roleId}/menus")` : Role Menu 수정

### Request Body (ContentType : application/json)

```
- Menu

```

## History - API

- `GET("/api/v1/history/service_config")` : 모든 Service Config History 조회
- `GET("/api/v1/history/service_config/{historyId}")` : 특정 Service Config History 조회
- `GET("/api/v1/history/service_master_config")` : 모든 Service Master Config History 조회
- `GET("/api/v1/history/service_master_config/{historyId}")` : 특정 Service Master Config History 조회

## Login

현재 Login방식은 AccessToken을 Get요청으로 받고, NSS를 통해 User정보를 얻은 뒤, 데이터베이스에서 해당 User를 조회 또는 생성 뒤에
User에 대한 JwtToken을 Reponse의 Authorization Header에 삽입한다.

Login은 NSS(SSO) 와 연동한다. 이때 인증은 nginx에서 Filter 모듈로 설치하여 Request에 대해 로그인 및 인증 절차를 수행한다. 이후에 추가적인 2차 인증이 필요하다면
NSS OAuth2.0 API를 이용한다.

## Logging - Interceptor

Admin도구 사용자가 Service Config와 Service Master Config API 또는 화면을 이용할때의 행동(POST, PUT, DELETE) 을 데이터베이스에 저장한다.

### Request Body

```
- AccessMenu : 접근하는 URI를 얻어서 저장
- USER ID : 사용자 ID
- UserName :  사용자 이름
- Role ID : 권한 ID
- IP Address : 접근 IP
- Referer :
- ActionEvent : 행동 (CUD)
- Action Desc : Request Method (POST, PUT, DELETE)

```