<div align="center">
    <h1>Camon</h1>
</div>

## 우리 팀만의 강점, 팀 문화
> 6주 간의 우리 팀만의 협업 방식을 한 눈에 보고 싶다면, **[[팀 문화 view All]]**

<br>

## 🛠️핵심 개발 일지 
> 핵심 개발 일지를 한 눈에 보고 싶다면, **[[핵심 개발 일지 view All]]**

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
> 고민 과정을 한 눈에 보고 싶다면, **[[고민 view All]]**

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