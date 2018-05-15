Application Entity (AE): Application Entity is an entity in the application layer that implements an M2M application
service logic. Each application service logic can be resident in a number of M2M nodes and/or more than once on a
single M2M node. Each execution instance of an application service logic is termed an "Application Entity" (AE) and is
identified with a unique AE-ID (see clause 7.1.2). Examples of the AEs include an instance of a fleet tracking
application, a remote blood sugar monitoring application, a power metering application, or a controlling application.
 - 응용 프로그램 개체는 M2M 응용 프로그램 서비스 논리를 구현하는 응용 프로그램 계층의 엔터티입니다.
각 애플리케이션 서비스 로직은 다수의 M2M 노드 및 / 또는 단일 M2M 노드에 두 번 이상 상주 할 수 있습니다.
응용 서비스 논리의 각 실행 인스턴스는 "응용 프로그램 개체"(AE)라고하며 고유 한 AE-ID로 식별됩니다 (7.1.2 절 참조).
AE의 예로는 함대 추적 응용 프로그램, 원격 혈당 모니터링 응용 프로그램, 전력 계량 응용 프로그램 또는 제어 응용 프로그램의 인스턴스가 있습니다.

Common Services Entity (CSE): A Common Services Entity represents an instantiation of a set of "common service
functions" of the M2M environments. Such service functions are exposed to other entities through the Mca and Mcc
reference points. Reference point Mcn is used for accessing underlying Network Service Entities. Each Common
Service Entity is identified with a unique CSE-ID (see clause 7.1.4).
 Examples of service functions offered by CSE include: Data Management, Device Management, M2M Service
Subscription Management, and Location Services. Such "sub-functions" offered by a CSE may be logically
and informatively conceptualized as Common Services Functions (CSFs). The normative Resources which
implement the service functions in a CSE can be mandatory or optional.
 - Common Services Entity는 M2M 환경의 "공통 서비스 기능"세트의 인스턴스화를 나타냅니다.
이러한 서비스 기능은 Mca 및 Mcc 참조 점을 통해 다른 항목에 노출됩니다.
참조 점 Mcn은 기본 네트워크 서비스 엔티티에 액세스하는 데 사용됩니다. 각 공통 서비스 엔티티는 고유 한 CSE-ID로 식별됩니다 (7.1.4 절 참조).
CSE에서 제공하는 서비스 기능의 예로는 데이터 관리, 장치 관리, M2M 서비스 가입 관리 및 위치 서비스가 있습니다.
CSE가 제공하는 이러한 "하위 기능"은 공통 서비스 기능 (CSF)으로 논리적으로 그리고 정보에 입각하여 개념화 될 수 있습니다.
CSE에서 서비스 기능을 구현하는 표준 자원은 필수 또는 선택적 일 수 있습니다.

Underlying Network Services Entity (NSE): A Network Services Entity provides services from the underlying network to the CSEs. Examples of such services include device management, location services and device triggering.
No particular organization of the NSEs is assumed.
 - 네트워크 서비스 개체는 기본 네트워크에서 CSE 로의 서비스를 제공합니다.
이러한 서비스의 예로는 장치 관리, 위치 서비스 및 장치 트리거링이 있습니다.
NSE의 특정 조직은 가정하지 않습니다.

Node에는 ASN(Application Service Node), ADN(Application Dedicated Node), MN(Middle Node), Infrastructure Node(IN), Non-oneM2M Node(NoDN)

Mca는 AE와 CSE사이를 연결하는 reference point.
Mcc는 CSE끼리의 연결
Mcn은 CSE와 네트워크 사이의 연결
Mcc'는 IN과 CSE 사이의 연결

하나의 CSE가 지원하는 기능
![](https://github.com/YC-CHAE/CPL-20181-Team10/blob/master/cse%20service.JPG)