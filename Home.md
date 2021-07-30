SonarQube는 코드 정적 분석기입니다. 이때 정적이란, 코드를 실행하지 않고 작성된 코드만을 가지고 분석을 한다는 의미입니다.

SonarQube는 Best Practice를 기준으로, 팀이 작성한 코드의 취약점, 코드 스멜, 보안성, 테스트 커버리지를 분석하여 개발자에게 결과를 보고합니다.
BestPractice가 일반적으로 좋은 코드 작성 방식이겠지만, 어떤 방식은 팀내에서 적용하기 힘든 코드 규칙일 수 있습니다. 그런 방식은 해당 문서에 정리하고, SonarQube Code Rule에서 제외하는 방식으로 SonarQube를 이용합니다.

SonarQube는 크게 6가지의 평가 항목이 존재합니다.

- **Bugs**

    Bugs는 신뢰성을 의미하며, SonarQube에서 정의하는, 현재 Java 언어의 Bug를 의미하는 코드 방식은 155개가 존재합니다.

    [SonarQube Bug List](http://sonarqube-service.se-intern.svc.ad1.io.navercorp.com:9000/coding_rules?languages=java&types=BUG)

    Example)

    - Equals 메서드와 HashCode를 동시에 오버라이딩 하지 않은 경우
    - @SpringBootApplication, @ComponentScan이 Default Package에서 사용되지 않은 경우
    - private 메서드에 @Transactional Annotation을 사용하는 경우
- **Vulnerability**

    Vulnerability는 취약점을 의미하며, SonarQube에서 정의하는, 현재 Java 언어의 취약점은 42개가 존재합니다.

    [SonarQube Vulnerability List](http://sonarqube-service.se-intern.svc.ad1.io.navercorp.com:9000/coding_rules?languages=java&types=VULNERABILITY)

    Example)

    - 클래스의 동적 로딩은 취약점이 있습니다.
    - 사용자의 패스워드는 Plain-Text 또는 빠르게 해싱되는 알고리즘을 사용해서는 안됩니다.
- **Security Hotspots**

    Security Hotspots는 취약성이 존재할수도 있는 부분으로 빠르게 개발자가 해당 코드를 리뷰하고, 취약점이 존재하는지에 대한 여부를 Review로 작성해야 합니다. SonarQube에서 정의하는, 현재 Java의 Security Hotspots는 44개가 존재합니다.

    [SonarQube Security Hotspots List](http://sonarqube-service.se-intern.svc.ad1.io.navercorp.com:9000/coding_rules?languages=java&types=SECURITY_HOTSPOT)

    Example)

    - Username에 대한 Not Found를 예외 메시지로 작성하는것은 취약점이 될 수 있습니다.
    - HttpOnly 없이 만드는 Cookie는 취약점이 될 수 있습니다.
- **코드 스멜**

    Code Smell은 유지보수성과 연관된 부분으로, 불필요한 코드 또는 권장하지 않는 코드에 대한 평가항목입니다. SonarQube에서 정의하는, 현재 Java의 Code Smell은 398개가 존재합니다.

    [SonarQube Code Smell List](http://sonarqube-service.se-intern.svc.ad1.io.navercorp.com:9000/coding_rules?languages=java&types=CODE_SMELL)

    Example)

    - @Deprecated 된 코드의 사용
    - 불필요한 import 문 사용
    - 접근제어자가 public이 아닌 메서드에 @RequestMapping 사용
- **Test Coverage**

    Test Coverage는 테스트가 되야하는 전체 코드에서 몇프로가 테스트 되었는지에 대한 평가 지표입니다. 현재 TestCoverage를 평가하기 위해 Jacoco를 사용하고 있으며, 현재 작성 기준 테스트 커버리지는 51%입니다.

- **Code Duplications**

    Code Duplications는 코드가 얼마나 중복되었는지에 대한 평가 지표입니다. 현재 작성 기준 중복 지표는 1.1%입니다.

---

## Team에서 Code Quality를 향상시키기 위한 방안

1. **SonarLint Plugin 사용**
SonarLint는 코드를 빌드하지 않고도, 코드를 작성할때 SonarQube 기능을 이용할 수 있게 해주는 Plugin 입니다. Intellij > Preferences > Plugins 탭에서 쉽게 설치할 수 있습니다.
2. **CI/CD Pipeline, PR시 SonarQube 이용하기**
현재 CI/CD Pipeline과 PR시에 SonarQube에서 코드를 정적 분석하고 있습니다. 코드를 PR하거나, 코드가 빌드되면 SonarQube를 확인하여 새로 추가된 코드의 평가 항목들을 확인하고 수정해야할 부분은 수정합니다.
3. **Quality Gate를 통한, 일정 품질 이하의 코드일시 빌드 실패**
Quality Gate는 SonarQube에서 제공하는 기능으로, 평가항목에서 Condition이 만족하지 않을 경우, Pass Failed가 발생합니다. 이를 Jenkins와 연동하여, Pass Failed가 발생하는 경우 빌드를 실패시킬 수 있습니다.
Ex) Bugs (A), 취약점 (A), Hotspots Reviewed (A), 코드 스멜 (A), Test Coverage(80%), Code Duplications(3%) 를 만족하지 못하는 경우 빌드 실패
4. **팀에서 반영할 수 없는 Code Rule의 제거**
SonarQube는 존재하는 Best Practice Code Rule을 가지고, 저희 코드를 분석합니다. Java Code Rule은 총 639개가 존재하며, 일반적인 경우 이를 지키는것이 좋겠지만, 만약 반영할 수 없는 Code Rule이 발견될시 Peer Review를 하고, 이를 제거합니다.
5. **Security Hotspots이 발생하면 코드 수정 또는 팀 Review를 시도할것**
정적 코드 분석을 사용하는것은 좋지만, 한계도 분명히 존재합니다. 만약 Security Hotspots의 코드를 수정할 수 없는 경우, Peer Review를 통해 해당 취약점이 문제가 될만한 것인지 의논합니다.
6. **점진적으로 Test Coverage 향상 시키기**
현재 프로젝트 기준 Test Coverage는 50%입니다. 이후 Quality Gate에서 Test Coverage가 50%를 넘지 못하는 경우 빌드를 실패시킵니다. 또한 점차 테스트케이스를 만들면서 테스트 커버리지를 점진적으로 증가시키고, 이후 Quality Gate의 Test Coverage 기준 %를 증가시킵니다.

---

## SonarQube Server Access

[SonarQube Service](http://sonarqube-service.se-intern.svc.ad1.io.navercorp.com:9000/)

ID : admin

Password : se_intern

---

## SonarQube 서버 설치 및 Jenkins 연동 방법

[SonarQube 및 Jenkins 연동하기](https://open.oss.navercorp.com/SE3/SE-Admin-Intern/wiki/Sprint%233-SonarQube%EB%A1%9C-%EC%BD%94%EB%93%9C-%ED%80%84%EB%A6%AC%ED%8B%B0-%ED%96%A5%EC%83%81%EC%8B%9C%ED%82%A4%EA%B8%B0)