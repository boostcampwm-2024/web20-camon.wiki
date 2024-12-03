![image](https://github.com/user-attachments/assets/a3da27d4-b978-465b-8b06-f183d61e680a)

# 구성 요소

## Host

- 전체 시스템이 실행되는 호스트 컴퓨터 또는 서버를 나타낸다. 이 호스트는 여러 Worker 인스턴스를 포함하고 있다

## Worker

- Mediasoup의 주요 프로세스 단위로, 각각의 Worker는 별도의 프로세스로 실행된다.
- Worker는 여러 개의 Router를 포함할 수 있고, 각 Router는 미디어 스트림을 전송하고 수신하는 네트워크 장치이다.

## Router

- Router는 Mediasoup의 중심 기능을 담당하며, Producer로부터 받은 미디어 스트림을 Consumer로 전송한다.
- Router는 서로 PipeTransport를 통해 연결되어 여러 Worker 간의 스트림을 전달할 수 있다

## Producer

- Producer는 클라이언트(참여자)가 보낸 미디어 스트림(오디오/비디오)을 수신하는 역할을 한다.
- 예를 들어, 참가자가 자신의 마이크와 카메라를 켠 상태로 입장하면, Producer가 생성되어 해당 미디어 스트림을 Router에 전달한다.

## Consumer

- Consumer는 Producer가 생성한 미디어 스트림을 수신하여 다른 클라이언트(참여자)에게 전달하는 역할을 한다.
- 예를 들어, 시청자(뷰어)는 Consumer를 통해 다른 참여자가 송출한 오디오/비디오 스트림을 수신할 수 있다.

## Transport

- Transport는 Mediasoup에서 미디어 데이터를 전송하기 위한 연결 방식이다. 위 다이어그램에서는 다양한 종류의 Transport가 사용되고 있다.
    - WebRtcTransport: WebRTC 프로토콜을 사용하여 SRTP 기반의 전송을 담당한다. 일반적으로 브라우저와의 연결에 사용된다.
    - PlainTransport: 기본 RTP 전송을 위해 사용되며, SRTP와 일반 RTP를 모두 지원한다. 예를 들어, GStreamer나 FFmpeg 같은 외부 도구와의 통신에 사용된다.
    - PipeTransport: 다른 Router 간에 미디어 스트림을 전달하기 위해 사용된다.