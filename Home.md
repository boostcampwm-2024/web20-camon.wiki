<div align="center">
    <h1>Camon</h1>
</div>

## 우리 팀만의 강점, 팀 문화
> 6주 간의 우리 팀만의 협업 방식을 한 눈에 보고 싶다면, **[[팀 문화 view All]]**

<br>

## 🛠️핵심 개발 일지 
### **방송 송출 및 시청 구현**  
- WebRTC와 Mediasoup을 활용해 실시간 송출 및 시청 환경을 구축  
- 브라우저에서 간편하게 방송을 시작하고 종료할 수 있도록 UI/UX 개선  
  [[방송 송출 및 시청 구현]]

### **Canvas Api를 사용한 방송 송출 화면 구성**  
- Canvas API를 활용해 방송 화면을 실시간으로 커스터마이징
- 두 개의 스트림을 합친 Canvas를 캡처한 스트림을 송출하는 방식<br>
  [[Canvas Api를 사용한 방송 송출 화면 구성]]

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

## 고민
## 고민
### **Release 브랜치? 필요한가?**
- **고민 이유**: 기존 Git Flow 전략에서 Release 브랜치를 사용하는 것이 효율적인지 의문. CI/CD 자동화 과정에서 불필요한 브랜치 관리로 복잡성이 증가할 우려.  
- **결론**: Release 브랜치를 생략하고 `develop` 브랜치에서 주요 검증 후 `main`에 직접 배포하도록 결정.  
  [[Release 브랜치? 너 필요해?]]

### **로딩이 너무 짧아…!**
- **고민 이유**: UI에서 로딩 애니메이션이 너무 짧아 사용자 경험이 부자연스러움.  
- **결론**: 최소 로딩 시간(예: 500ms)을 설정하여 로딩 상태를 시각적으로 제공하기로 결정.  
  [[로딩이 너무 짧아…!]]

### **NestJS ORM으로 무엇을 사용해야 할까?**
- **고민 이유**: 프로젝트에 TypeORM과 Prisma 중 어떤 ORM이 더 적합할지 고민.  
- **결론**: NestJS와의 통합성과 팀원의 경험을 고려해 TypeORM을 선택.  
  [[NestJS ORM으로 무엇을 사용해야 할까?]]

### **WebRTC를 이용한 1:N 스트리밍 서비스에서 시그널링 서버가 필요할까?**
- **고민 이유**: WebRTC 연결 초기화를 위해 시그널링 서버를 꼭 사용해야 하는지 고민.  
- **결론**: WebRTC 연결 초기화 및 관리 목적으로 시그널링 서버를 구현하기로 결정.  
  [[WebRTC를 이용한 1:N 스트리밍 서비스에서 시그널링 서버가 필요할까?]]

### **실시간 채팅 구현: 인메모리 방식을 선택한 이유**
- **고민 이유**: Redis와 같은 영구 저장소 대신 인메모리를 사용하는 것이 적절한지 논의.  
- **결론**: 성능 최적화와 낮은 지연 시간을 위해 인메모리 방식을 채택.  
  [[실시간 채팅 구현: 인메모리 방식을 선택한 이유]]

<br>

## 학습 정리
> 팀원 별 학습한 내용이 궁금하시다면, 아래 팀원 별 링크를 클릭하여 확인하세요.
### J023_김광현
- [[광현's 학습 정리 view All]]
### J126_백지연
- [[지연's 학습 정리 view All]]
### J219_전희선
- [[희선's 학습 정리 view All]]
### J273_한승헌
- [[승헌's 학습 정리 view All]]

<br>

## 6주를 보내며...
> 팀원 별 6주간 어떤 성장이 있었는지 궁금하시다면, 아래 팀원 별 링크를 클릭하여 확인하세요.
### J023_김광현
- [[광현's 6주 회고]]
### J126_백지연
- [[지연's 6주 회고]]
### J219_전희선
- [[희선's 6주 회고]]
### J273_한승헌
- [[승헌's 6주 회고]]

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