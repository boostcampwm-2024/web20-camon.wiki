# 문제 상황

- 로컬 환경: 방송 송출/시청 정상 작동
- 배포 환경: 방송 송출/시청 불가능

# 추측 원인

<aside>
💡

로컬에서는 정상적으로 작동하는것을 보니 네트워크, 방화벽 문제일 것이라고 추정 

Docker 컨테이너가 닫힌 환경이기 때문에 외부 네트워크와 WebRTC 연결 문제가 있을것 같다고 추정

</aside>

# 원인

<aside>
💡

추측한것과 동일하게 도커 환경의 포트매핑 문제

도커 내부에서 mediasoup 라이브러리가 webRTC 통신을 위해 사용하는 포트들이 외부로 나가지 못하고 있었음

</aside>

# 해결 과정

### MediaSoup createTransport 옵션 변경

```tsx
listenInfos: [
  {
    protocol: 'udp',
    ip: '0.0.0.0',
    announcedAddress: this.configService.get('ANNOUNCED_IP') || '127.0.0.1',
    portRange: { min: 30000, max: 30100 },
  },
  {
    protocol: 'tcp',
    ip: '0.0.0.0',
    announcedAddress: this.configService.get('ANNOUNCED_IP') || '127.0.0.1',
    portRange: { min: 30000, max: 30100 },
  },
]
```

- mediasoup이 transport용으로 사용할 포트를 매핑해주기 위해서는 사용 가능한 port 범위를 지정해주어야 하는데 기존의 createTransport 옵션에 문제가 있었습니다.기존 listenIps 옵션은 portRange를 지정해주지 못하는 옵션이었습니다.
    - 사용 가능한 port 범위를 지정해줘야 하는 이유는 mediasoup은 포트범위를 지정해주지 않으면 사용하지 않는 포트 중 랜덤으로 사용하게 되는데, 그럴 경우 도커 환경의 포트 매핑을 전 범위를 지정해줘야 하기 때문입니다.
    - 도커 환경의 포트 매핑을 전 범위를 지정하게 되면 해당 포트들이 실제 연결이 없더라도 워커 프로세스가 생성되어 시스템 리소스를 점유하여 서버가 터지게 됩니다.
    - 실제로 처음에 포트 범위를 10000 단위로 지정해주었다가 cpu 사용량이 100으로 치솟아 서버가 다운되어 서버를 재실행 시켰습니다.
- mediasoup 라이브러리 코드를 확인한 결과 listenInfos 옵션은 portRange를 지정할 수 있는 옵션이었습니다.
- listenInfos 옵션으로 변경하여 portRange를 지정하여 mediasoup의 transport가 사용할 포트 범위를 지정해 줄 수 있었습니다.

### Docker Compose 포트 매핑 설정

- 도커는 갇힌 컨테이너 환경이기 때문에 내부의 mediasoup이 사용하는 port가 외부와 통신하지 못하고 있었습니다.
- 따라서, WebRTC 연결에 필요한 UDP/TCP 포트가 호스트 시스템에서 접근이 불가능했습니다.
- 앞서 mediasoup 코드에서 허용한 포트범위를 도커 환경에서 포트매핑 해주었습니다.
- gitactions에서 docker파일을 실행할때 포트 매핑을 하도록 스크립트를 변경해주었습니다.
    
    <aside>
    💡
    
    스크립트 실행코드 docker run 부분에 `-p 30000-30100:30000-30100` 추가
    
    </aside>
    

### nCloud 보안그룹 설정

- UDP/TCP 30000-30100 포트 범위에 대한 인바운드 규칙을 추가했습니다