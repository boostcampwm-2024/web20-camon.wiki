<div align="center">
    <h1>Camon</h1>
    <img src="https://github.com/user-attachments/assets/5dbc8d2a-8819-43bf-9d5e-9fd9237c971d" width="750">
</div>

<div align="center">
<br>
    <p>
        <b>Cam’ON</b>은 캠퍼들이 네트워킹과 출석 관리를 한 번에 할 수 있는 실시간 스트리밍 기반 플랫폼입니다.<br>
        편리한 UI/UX를 통해 캠퍼들의 학습 경험을 업그레이드하세요!<br>
        방송 송출, 녹화, 채팅 등 다양한 기능으로 새로운 온라인 학습 환경을 경험할 수 있습니다.<br>
        <br>
        함께 나누는 학습과 이야기로 더 나은 커뮤니티를 만들어보세요! 🎯
    </p>
</div>

<div align="center">
    <h3>👩‍💻 누가 사용하면 좋을까요?</h3>
    <div>출석을 체계적으로 관리하고 싶은 캠퍼 🙋‍♂️</div>
    <div>학습 경험을 공유하고 싶은 캠퍼 🙋‍♀️</div>
    <div>온라인에서 동료와 소통하고 싶은 캠퍼 🌐</div>
</div>

<div align="center">
    <h3>👍 우리 서비스의 장점</h3>
    <div>💻 <b>실시간 출석 관리</b>: 캠퍼의 출석 정보를 자동으로 기록하고 확인 가능</div>
    <div>🎥 <b>스트리밍 기능</b>: 방송 송출부터 녹화까지 한 번에!</div>
    <div>💬 <b>자유로운 소통</b>: 채팅을 통한 실시간 교류 지원</div>
</div>
<br>

## 주요 기능
### 📡 실시간 방송 송출
> 캠퍼들이 실시간으로 방송을 시작하고 소통할 수 있습니다. 화면 공유, 캠/마이크 설정 등 방송 관련 설정이 가능합니다
### 🔴 방송 녹화
> 방송 중 녹화 기능을 사용하여 학습 기록을 저장하고, 출석 데이터를 확인할 수 있습니다
### 💬 채팅
> 캠퍼 간 실시간 채팅으로 원활한 의사소통 및 학습 교류가 가능합니다
### 📊 출석 관리
> 체크인/체크아웃 데이터를 자동으로 기록하여 출석 정보를 확인할 수 있습니다
### 📂 학습 자료 관리
> 학습 중 필요한 링크나 자료를 한 곳에 저장하고 관리할 수 있는 기능을 제공합니다
<br>

## 🛠️핵심 개발 일지 
### **방송 송출 및 시청 구현**  
- WebRTC와 Mediasoup을 활용해 실시간 송출 및 시청 환경을 구축  
- 브라우저에서 간편하게 방송을 시작하고 종료할 수 있도록 UI/UX 개선  
  [[방송 송출 및 시청 구현]]

### **화질 조정 기능 구현**  
- WebRTC 스트림의 화질을 상황에 따라 조정하여 최적의 사용자 경험을 제공  
- 해상도, 비트레이트, 프레임레이트를 유동적으로 설정해 화질 변경   
  [[화질 조정 기능 구현]]

### **실시간 썸네일과 녹화 기능 구현**  
- Mediasoup과 FFmpeg을 활용하여 실시간 스트리밍 중 썸네일을 생성하고, 녹화본을 저장  
- 녹화된 자료는 Object Storage에 저장하고, 스트리밍 종료 후에도 확인 가능  
  [[실시간 썸네일과 녹화 기능 구현]]
<br>

## 💥트러블 슈팅
### ❌ Mediasoup 포트 매핑 문제
- **문제**: Mediasoup의 포트가 올바르게 매핑되지 않아 스트림 연결이 실패
- **해결**: ACG와 Docker Compose 설정에서 포트를 명시적으로 매핑하여 문제 해결  
  [[mediasoup 포트 매핑 문제]]

### ❌ Chrome 자동 재생 문제
- **문제**: Chrome의 정책상 음소거되지 않은 영상은 사용자 상호작용(클릭, 탭 등)이 없으면 자동으로 재생되지 않음
- **해결**: muted 속성을 사용해 초기에 음소거 상태로 비디오를 자동 재생하고, 사용자에게 음소거 해제 버튼을 제공하여 수동으로 소리를 켤 수 있도록 구현.   
  [[Chrome 자동 재생이 안되는 문제]]

### ❌ Git Action에서 도커 이미지 빌드 시간 단축
- **문제**: GitHub Actions에서 Docker 이미지를 빌드하는 데 시간이 과도하게 소요됨
- **해결**: BuildKit을 활성화하고 type=gha로 Docker 레이어 캐시를 저장 및 재사용하여 빌드 시간 단축  
  [[Git action에서 도커 이미지 빌드 시간을 단축시켜보자]]
<br>

## 👨‍👩‍👧‍👦 팀원 소개
<div align="center">
    <table>
        <tr>
            <td align="center">
                <img src="https://github.com/g00hyun.png" width="120" height="120"><br>
                <b>김광현</b><br>
                [<a href="https://github.com/g00hyun">@g00hyun</a>]<br>
                BE
            </td>
            <td align="center">
                <img src="https://github.com/zero0205.png" width="120" height="120"><br>
                <b>백지연</b><br>
                [<a href="https://github.com/zero0205">@zero0205</a>]<br>
                FE
            </td>
            <td align="center">
                <img src="https://github.com/huiseon37.png" width="120" height="120"><br>
                <b>전희선</b><br>
                [<a href="https://github.com/huiseon37">@huiseon37</a>]<br>
                BE
            </td>
            <td align="center">
                <img src="https://github.com/seungheon123.png" width="120" height="120"><br>
                <b>한승헌</b><br>
                [<a href="https://github.com/seungheon123">@seungheon123</a>]<br>
                BE
            </td>
        </tr>
    </table>
</div>