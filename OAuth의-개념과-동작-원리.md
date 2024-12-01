# 1️⃣ OAuth란?

> 사용자의 비밀번호를 직접 공유하지 않고도 구글, 페이스북, 트위터와 같은 제3자 애플리케이션에 접근 권한을 부여할 수 있게 하는 개방형 표준 프로토콜
> 
- 우리가 만드는 서비스가 우리 서비스를 사용하는 유저의 타사 플랫폼 정보에 접근하기 위해 권한을 타사 플랫폼으로 부터 위임받는 것

# 2️⃣ OAuth 용어

### **Resource Owner (리소스 소유자)**

- 일반적으로 `사용자`를 지칭한다. 우리 서비스를 이용하면서, 타사 플랫폼(구글, 깃헙 등등)에서 리소스를 소유하고 있는 사람이 된다. 즉, 우리서비스와 타사 플랫폼을 동시에 이용중인 일반적인 서비스 사용자를 일컫는다.

### **Resource Server (리소스 서버)**

- 보호된 `리소스를 가지고있는 서버`이다. API 서버로 작동하며, 권한이 유효한 요청만 처리한다.

### **Client (클라이언트)**

- 사용자의 데이터를 사용하려는 애플리케이션입니다. `우리가 개발하려는 서비스`가 Client가 된다.

### **Authorization Server (권한 부여 서버)**

- 클라이언트의 인증 요청을 처리하고, 엑세스 토큰(Access Token)을 발급하는 역할을 한다. 리소스 서버와 통신하여 권한을 확인한다.

### **Access Token (액세스 토큰)**

- 클라이언트가 리소스 서버에 접근하기 위해 사용하는 단기 인증 키입니다.

# 3️⃣ OAuth의 권한 부여 방식

OAuth는 다양한 시나리오 처리를 위해 `네가지 주요 권한 부여 방식`을 제공한다.

1. Authorization Code Grant (인가 코드 방식)
2. Implicit Grant (암시적 방식)
3. Client Credentials Grant (클라이언트 자격 증명 방식)
4. Resource Owner Password Credentials Grant (리소스 소유자 비밀번호 방식)

### Authorizaition Code Grant (인가 코드 방식)

```mermaid
sequenceDiagram
    participant RO as Resource Owner
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    C ->> RO: (A) 인증 요청
    RO ->> C: (B) 인증 승인
    C ->> AS: (C) 권한 부여 코드 요청
    AS ->> C: (D) 권한 부여 코드
    C ->> AS: (E) 토큰 요청
    AS ->> C: (F) 액세스 토큰
    C ->> RS: (G) 리소스 요청
    RS ->> C: (H) 리소스 응답
```

**A, B, C. 사용자 인증 및 권한 부여 요청**

- 클라이언트는 사용자를 권한 부여 서버로 리디렉션한다. 이때 `클라이언트 ID`, `리디렉션 URI`, `응답 유형(authorization_code)` 등이 포함된 `요청 URL`을 보낸다.
- 사용자는 권한 부여 서버에서 로그인하거나 권한 요청을 승인한다.

**D. 인가 코드 발급**

- 사용자가 인증을 마치면 권한 부여 서버는 클라이언트에게 `인가 코드(Authorization Code)`를 발급한다.
- 이 코드는 클라이언트가 Access Token을 요청할 때 사용할 임시 코드이며, 보통 짧은 유효 기간을 가진다.

**E. Access Token 요청**

- 클라이언트는 인가 코드를 가지고 권한 부여 서버로 Access Token을 요청한다.
- 요청 시 `클라이언트 ID`, `클라이언트 시크릿`, `인가 코드`, `리디렉션 URI` 등을 포함한다.

**F. Access Token 발급**

- 권한 부여 서버는 요청을 확인한 후 Access Token을 클라이언트에게 발급한다.

**G, H. 리소스 서버 접근**

- 클라이언트는 Access Token을 사용해 리소스 서버에 데이터를 요청한다.
- 리소스 서버는 토큰의 유효성을 검증한 후 요청을 처리한다.

### Implicit Grant (암시적 방식)

```mermaid
sequenceDiagram
    participant RO as Resource Owner
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    C ->> RO: (A) 인증 요청
    RO ->> C: (B) 인증 승인
    C ->> AS: (C) 리다이렉션
    AS ->> C: (D) 액세스 토큰
    C ->> RS: (E) 리소스 요청 with 액세스 토큰
    RS ->> C: (F) 리소스 응답
```

**A,B,C. 사용자 인증 및 권한 부여 요청**

- 클라이언트는 사용자를 권한 부여 서버로 리디렉션하며, 응답 유형(response_type)을 `token`으로 설정합니다.

**D. Access Token 직접 발급**

- 사용자가 권한 부여를 승인하면 권한 부여 서버는 Access Token을 클라이언트의 리디렉션 URI에 포함하여 직접 전달합니다.
- 이 방식에서는 인가 코드 단계가 생략됩니다.

**E, F. 리소스 서버 접근**

- 클라이언트는 받은 Access Token으로 리소스 서버에 요청을 보냅니다.

### Client Credentials Grant (클라이언트 자격 증명 방식)

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    C ->> AS: (A) 클라이언트 인증 (client_id & client_secret)
    AS ->> C: (B) 액세스 토큰
    C ->> RS: (C) 리소스 요청 with 액세스 토큰
    RS ->> C: (D) 리소스 응답
```

**A. Access Token 요청**

- 클라이언트는 권한 부여 서버에 자신의 클라이언트 ID와 클라이언트 시크릿을 포함하여 Access Token을 요청합니다.
- 이 요청은 클라이언트의 서버에서 이루어지며, 사용자 인증 과정이 없습니다.

**B. Access Token 발급**

- 권한 부여 서버는 클라이언트의 자격 증명을 검증하고 **Access Token**을 발급합니다.

**C, D. 리소스 서버 접근**

- 클라이언트는 Access Token을 사용해 리소스 서버에 요청합니다.

### Resource Owner Password Credentials Grant (리소스 소유자 비밀번호 방식)

```mermaid
sequenceDiagram
    participant RO as Resource Owner
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    RO ->> C: (A) 사용자명/비밀번호
    C ->> AS: (B) 사용자명/비밀번호 + client_credentials
    AS ->> C: (C) 액세스 토큰
    C ->> RS: (D) 리소스 요청 with 액세스 토큰
    RS ->> C: (E) 리소스 응답
```

**A. 사용자 인증 정보 입력**

- 사용자는 클라이언트 애플리케이션에 자신의 사용자명과 비밀번호를 입력합니다.

**B. Access Token 요청**

- 클라이언트는 사용자의 인증 정보를 권한 부여 서버에 전달하여 Access Token을 요청합니다.

**C. Access Token 발급**

- 권한 부여 서버는 사용자 자격 증명을 검증한 후 Access Token을 클라이언트에게 발급합니다.

**D, E. 리소스 서버 접근**

- 클라이언트는 받은 Access Token으로 리소스 서버에 접근합니다.

### 비교

| **Grant Type** | **특징** | **사용 사례** |
| --- | --- | --- |
| **Authorization Code Grant** | 보안성이 높고 서버 기반 애플리케이션에 적합 | 소셜 로그인, 서버-서버 통신 |
| **Implicit Grant** | 간단하지만 보안 위험 존재. 브라우저 클라이언트에 적합 | SPA(Single Page Application) |
| **Client Credentials Grant** | 클라이언트 자격 증명을 통해 사용자 없이 작동 | 서버 간 API 통신 |
| **Resource Owner Password** | 비밀번호를 직접 입력받아야 하므로 보안에 취약. 신뢰 환경에서 사용 | 자체 애플리케이션에서의 인증 |

# 4️⃣ Refresh 토큰 이란?

> Access Token은 탈취당할 위험이 큰 토큰이다. 탈취 당한다면 인증을 쉽게 통과할 수 있는데 그것을 위해 유효기간을 짧게 두자니 사용성 측면에서 좋지 않고 유효기간을 길게 두자니 보안이 저하된다. 이러한 OAuth의 AccessToken 방식을 어느정도 보안하기 위해 고안된 방식이 Refresh Token의 사용이다.
> 

### 특징

- Access Token을 새로 발급받기 위한 자격 증명이다.
- Access Token이 만료되었을 때 사용한다.
- Access Token은 유효기간이 짧고, Refresh Token은 유효기간이 길다.
- 사용자가 매번 재인증할 필요가 없다.
- 주로 Authorizaition Code Grant 방식에서 사용한다.

### Refresh Token을 사용한 인증 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    Note over C,RS: Access Token 만료됨
    C ->> AS: (A) Refresh Token으로 갱신 요청
    AS ->> C: (B) 새로운 Access Token
    Note over AS,C: (선택적) 새로운 Refresh Token
    C ->> RS: (C) 새 Access Token으로 리소스 요청
    RS ->> C: (D) 리소스 응답
```

1. 로그인 인증에 성공한 클라이언트는 `Refresh Token`과 `Access Token` 두 개를 서버로 부터 받는다.
2. 클라이언트는 `Refresh Token`과 `Access Token`을 ****로컬에 저장해놓는다.
3. 클라이언트는 헤더에 Access Token을 넣고 API 통신을 한다.
4. 일정 기간이 지나 `Access Token`의 유효기간이 만료된다.
    1. Access Token은 이제 유효하지 않으므로 권한이 없는 사용자가 된다.
    2. 클라이언트로부터 유효기간이 지난 Access Token을 받은 서버는 401 에러 코드로 응답한다.
    3. 401를 통해 클라이언트는 유효기간이 만료되었음을 알 수 있다.
5. **헤더**에 Access Token 대신 `Refresh Token`을 넣어 API를 재요청한다.
6. `Refresh Token`으로 사용자의 권한을 확인한 서버는 **새로운** Access Token을 응답한다.
7. 만약 `Refresh Token`도 만료되었다면 서버는 동일하게 401 error code를 보내고, 클라이언트는 재로그인해야한다.

# 5️⃣ Authorizaition Code Grant (인가 코드 방식)을 사용한 소셜 로그인 구현 과정

> 대부분의 OAuth 로그인 구현 방식은 보안적 측면 덕분에 가장 권장되는 인가 코드 방식을 사용한다. 우리가 흔히 사용하는 구글, 깃헙, 카카오 소셜 로그인을 인가 코드 방식을 사용하여 구현할 수 있다. 앞서 학습한 OAuth 개념을 토대로 실제 애플리케이션에서 어떻게 구현되는지 알아보자
> 

### 애플리케이션 등록

- **OAuth 2.0 서비스를 이용하기 위한 선행 작업**
    - 클라이언트(개발하는 서비스)를 리소스 서버에 등록하여 `Client ID`와 `Client Secret` 발급.
    - Redirect URI 등록: 사용자가 인증 후 리디렉션될 URI. (권한 부여 서버에서 주는 Access Token이 담겨있다)

### 로그인 요청

- 사용자(Resource Owner)가 소셜 로그인 버튼을 클릭하면 Client(개발하는 서비스)가 OAuth 프로세스를 시작한다.
- Authorization URL에 아래 매개변수를 쿼리 스트링으로 포함하여 사용자(Resource Owner)의 브라우저를 권한 부여 서버로 이동시킨다.
    - `response_type=code`: 인가 코드를 요청.
    - `client_id`: 클라이언트 애플리케이션의 ID.
    - `redirect_uri`: 사전에 등록된 URI.
    - `scope`: 리소스 접근 권한 요청.
- **스코프란?**
    - Access Token이 접근할 수 있는 리소스와 권한을 정의
    - email에만 접근 가능하게 할건지, profile에도 접근 가능하게 할건지 같은것.

### 사용자 인증 및 인가코드 발급

- 사용자(Resource Owner)는 권한 부여 서버에서 로그인(ID/PW 입력)과 권한 요청 승인을 수행한다.
- 인증이 완료되면, 권한 부여 서버는 등록된 Redirect URI로 리디렉션하며 **Authorization Code**를 전달한다.

### AccessToken 발급

- Client(개발하는 서비스)는 받은 **Authorization Code**를 사용해 권한 부여 서버에 아래의 매개변수를 전달하여 Access Token을 요청 한 후 발급받는다.
    - `grant_type=authorization_code`
    - `code`: 받은 Authorization Code.
    - `redirect_uri`: 인증에 사용한 Redirect URI.
    - `client_id`, `client_secret`.

### 리소스 접근

- Client(개발하는 서비스)는 저장된 Access Token을 사용해 리소스 서버에 접근한다.
- 리소스 서버는 Access Token의 유효성을 검증하고 제한된 리소스를 제공한다.

# 참고자료

[[OAuth 2.0 개념과 동작원리](https://hudi.blog/oauth-2.0/)](https://hudi.blog/oauth-2.0/)