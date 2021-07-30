**이미지 해상도 저하로 인해 깨지는 경우 해당 PDF로 참조해주시면 감사하겠습니다.**[패키지다이어그램v4.pdf](https://open.oss.navercorp.com/SE3/SE-Admin-Intern/files/164/v4.pdf)

Admin 도구 패키지 다이어그램 입니다.

[https://open.oss.navercorp.com/storage/user/223/files/d96a9c80-b70e-11eb-97f9-4e2b97faf203](https://open.oss.navercorp.com/storage/user/223/files/d96a9c80-b70e-11eb-97f9-4e2b97faf203)

패키지 다이어그램에서 현재 Domain 하위 패키지에 해당하는 5개의 패키지가 존재합니다.

- servicemasterconfig
ServiceMaster와 관련된 패키지입니다. 관련 정보를 저장하고, 생성될때와 수정 삭제될때 Event를 발행합니다.
master_config를 생성할 수 있는 유저 역할은 ADMIN 또는 SERVICE_USER 입니다.
- serviceconfig
ServiceConfig와 관련된 패키지입니다. Service Config는 생성될때 앱 코드를 생성하고 설정JSON의 유효성을 검사합니다. 또한 생성, 수정, 삭제 될 때는 Event를 발행합니다. service_config를 생성할 수 있는 유저는 Admin 또는 Authority가 있어야 합니다.
- user
User와 관련된 패키지입니다. User는 3가지 타입이 있습니다.
    - ADMIN : 모든 ServiceMasterConfig을 생성하고 수정, 삭제할 수 있습니다.
    - SERVICE_USER : 자신이 생성한 ServiceMasterConfig만 수정, 삭제할 수 있습니다.
    - GUEST : 조회만 가능합니다.
- authority
권한과 관련된 패키지입니다. 여기서 말하는 권한은 Service Config 생성, 조회와 관련된 권한입니다.
이때 권한은 SERVICE_USER 와 GUEST에게만 주어집니다. ADMIN은 권한이 없어도 Service Config를 생성, 수정, 삭제할 수 있습니다.
SERVICE_USER는 자신이 만든 ServiceMasterConfig에 대한 ServiceConfig를 생성할 수 있는 권한을 자동으로 얻습니다. GUEST는 ADMIN 또는 SERVICE_USER에게 읽기, 쓰기 권한을 얻어야만, Service Config를 조회, 생성, 수정, 삭제할 수 있습니다.
- history
ServiceMasterConfig 또는 ServiceConfig가 생성, 수정, 삭제 되면 Event가 발생하고, 해당 Event를 구독하면서 History Table에 데이터를 저장합니다.