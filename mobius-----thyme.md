Mobius Yellow Turtle과 Thyme간 제어 관련된 질문에 답변드립니다.

과정을 살펴보면 다음과 같습니다.
1. Thyme이 최초 Mobius로 제어용 container를 생성합니다.
2. Thyme이 제어용 container 하부에 구독요청을 합니다. (subscription 생성)
3. POSTMAN을 활용 Mobius에 등록되어있는 제어용 container에 POST로 메시지를 보냅니다.
4. Mobius가 POST로 메시지 수신 시 해당 container를 구독하고 있는 &Cube가 있는지 확인합니다. (subscription 이 존재하는 지)
5. Mobius가 &Cube로 메시지를 전송합니다. (이때 전송하는 곳은 subscription의 nu(notification uri) 를 확인)
위와 같은 단계로 제어가 되는 형태입니다.

내부적으로 HTTP와 MQTT에 따라 매커니즘이 다르게 동작하나 과정은 위와 같습니다.


안녕하세요.
윈도우7 PC에 Mobius Yellow Turtle을 설치하고,
라즈베리 파이에 Thyme와 Thyme-tas를 배치하여 
Developer Guide와 Installation Guide를 Walk-through 하는 와중에 
Mobius-Thyme 간 명령 전송 과정에서 의문이 생겨 문의 드립니다.
POSTMAN을 사용하여 Mobius Yellow Turtle에 리소스 생성 요청(POST 방식)을 전송하면
Mobius Yellow Turtle 서버로부터 2001, 201 상태를 가진 반응이 돌아오지만
실제로 Raspberry Pi에서 실행중인 Thyme과 Thyme-tas에는 소켓이 연결되는 반응이 없으므로 명령(혹은 제어)이 실행되지 않는 것으로 보입니다.
네트워크와 기기간 통신은 문제가 없는 것을 확인하였기 때문에 원인을 파악하고자
Mobius Yellow Turtle의 소스코드에서 resource.create 하는 일련의 과정을 분석하였습니다.
POSTMAN에서 보낸 POST 방식 요청에 따라 다음과 같은 함수들이 응답을 위해서 일련의 과정으로 시행되는 것을 파악했습니다.
(app.js)lookup_create, check_http
(resource.js) create, create_action, create_action_cni,
(responder.js) response_result
그러나 request에 response하는 과정에서 위 함수 내에서 어떠한 방식으로 Thyme을 실행한 디바이스에 명령 전송을 위해 네트워크에 접속하는지 파악할 수 없었습니다.
Thyme이 구체적으로 어떤 방식, 혹은 어느 부분에서 Mobius에 생성한 명령을 전달 받는지요?
답변에 앞서 감사드립니다.