<h1>1️⃣ OAuth란?</h1>
<blockquote>
<p>사용자의 비밀번호를 직접 공유하지 않고도 구글, 페이스북, 트위터와 같은 제3자 애플리케이션에 접근 권한을 부여할 수 있게 하는 개방형 표준 프로토콜</p>
</blockquote>
<ul>
<li>우리가 만드는 서비스가 우리 서비스를 사용하는 유저의 타사 플랫폼 정보에 접근하기 위해 권한을 타사 플랫폼으로 부터 위임받는 것</li>
</ul>
<h1>2️⃣ OAuth 용어</h1>
<h3><strong>Resource Owner (리소스 소유자)</strong></h3>
<ul>
<li>일반적으로 <code>사용자</code>를 지칭한다. 우리 서비스를 이용하면서, 타사 플랫폼(구글, 깃헙 등등)에서 리소스를 소유하고 있는 사람이 된다. 즉, 우리서비스와 타사 플랫폼을 동시에 이용중인 일반적인 서비스 사용자를 일컫는다.</li>
</ul>
<h3><strong>Resource Server (리소스 서버)</strong></h3>
<ul>
<li>보호된 <code>리소스를 가지고있는 서버</code>이다. API 서버로 작동하며, 권한이 유효한 요청만 처리한다.</li>
</ul>
<h3><strong>Client (클라이언트)</strong></h3>
<ul>
<li>사용자의 데이터를 사용하려는 애플리케이션입니다. <code>우리가 개발하려는 서비스</code>가 Client가 된다.</li>
</ul>
<h3><strong>Authorization Server (권한 부여 서버)</strong></h3>
<ul>
<li>클라이언트의 인증 요청을 처리하고, 엑세스 토큰(Access Token)을 발급하는 역할을 한다. 리소스 서버와 통신하여 권한을 확인한다.</li>
</ul>
<h3><strong>Access Token (액세스 토큰)</strong></h3>
<ul>
<li>클라이언트가 리소스 서버에 접근하기 위해 사용하는 단기 인증 키입니다.</li>
</ul>
<h1>3️⃣ OAuth의 권한 부여 방식</h1>
<p>OAuth는 다양한 시나리오 처리를 위해 <code>네가지 주요 권한 부여 방식</code>을 제공한다.</p>
<ol>
<li>Authorization Code Grant (인가 코드 방식)</li>
<li>Implicit Grant (암시적 방식)</li>
<li>Client Credentials Grant (클라이언트 자격 증명 방식)</li>
<li>Resource Owner Password Credentials Grant (리소스 소유자 비밀번호 방식)</li>
</ol>
<h3>Authorizaition Code Grant (인가 코드 방식)</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant RO as Resource Owner
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    C -&gt;&gt; RO: (A) 인증 요청
    RO -&gt;&gt; C: (B) 인증 승인
    C -&gt;&gt; AS: (C) 권한 부여 코드 요청
    AS -&gt;&gt; C: (D) 권한 부여 코드
    C -&gt;&gt; AS: (E) 토큰 요청
    AS -&gt;&gt; C: (F) 액세스 토큰
    C -&gt;&gt; RS: (G) 리소스 요청
    RS -&gt;&gt; C: (H) 리소스 응답
</code></pre>
<p><strong>A, B, C. 사용자 인증 및 권한 부여 요청</strong></p>
<ul>
<li>클라이언트는 사용자를 권한 부여 서버로 리디렉션한다. 이때 <code>클라이언트 ID</code>, <code>리디렉션 URI</code>, <code>응답 유형(authorization_code)</code> 등이 포함된 <code>요청 URL</code>을 보낸다.</li>
<li>사용자는 권한 부여 서버에서 로그인하거나 권한 요청을 승인한다.</li>
</ul>
<p><strong>D. 인가 코드 발급</strong></p>
<ul>
<li>사용자가 인증을 마치면 권한 부여 서버는 클라이언트에게 <code>인가 코드(Authorization Code)</code>를 발급한다.</li>
<li>이 코드는 클라이언트가 Access Token을 요청할 때 사용할 임시 코드이며, 보통 짧은 유효 기간을 가진다.</li>
</ul>
<p><strong>E. Access Token 요청</strong></p>
<ul>
<li>클라이언트는 인가 코드를 가지고 권한 부여 서버로 Access Token을 요청한다.</li>
<li>요청 시 <code>클라이언트 ID</code>, <code>클라이언트 시크릿</code>, <code>인가 코드</code>, <code>리디렉션 URI</code> 등을 포함한다.</li>
</ul>
<p><strong>F. Access Token 발급</strong></p>
<ul>
<li>권한 부여 서버는 요청을 확인한 후 Access Token을 클라이언트에게 발급한다.</li>
</ul>
<p><strong>G, H. 리소스 서버 접근</strong></p>
<ul>
<li>클라이언트는 Access Token을 사용해 리소스 서버에 데이터를 요청한다.</li>
<li>리소스 서버는 토큰의 유효성을 검증한 후 요청을 처리한다.</li>
</ul>
<h3>Implicit Grant (암시적 방식)</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant RO as Resource Owner
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    C -&gt;&gt; RO: (A) 인증 요청
    RO -&gt;&gt; C: (B) 인증 승인
    C -&gt;&gt; AS: (C) 리다이렉션
    AS -&gt;&gt; C: (D) 액세스 토큰
    C -&gt;&gt; RS: (E) 리소스 요청 with 액세스 토큰
    RS -&gt;&gt; C: (F) 리소스 응답
</code></pre>
<p><strong>A,B,C. 사용자 인증 및 권한 부여 요청</strong></p>
<ul>
<li>클라이언트는 사용자를 권한 부여 서버로 리디렉션하며, 응답 유형(response_type)을 <code>token</code>으로 설정합니다.</li>
</ul>
<p><strong>D. Access Token 직접 발급</strong></p>
<ul>
<li>사용자가 권한 부여를 승인하면 권한 부여 서버는 Access Token을 클라이언트의 리디렉션 URI에 포함하여 직접 전달합니다.</li>
<li>이 방식에서는 인가 코드 단계가 생략됩니다.</li>
</ul>
<p><strong>E, F. 리소스 서버 접근</strong></p>
<ul>
<li>클라이언트는 받은 Access Token으로 리소스 서버에 요청을 보냅니다.</li>
</ul>
<h3>Client Credentials Grant (클라이언트 자격 증명 방식)</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    C -&gt;&gt; AS: (A) 클라이언트 인증 (client_id &amp; client_secret)
    AS -&gt;&gt; C: (B) 액세스 토큰
    C -&gt;&gt; RS: (C) 리소스 요청 with 액세스 토큰
    RS -&gt;&gt; C: (D) 리소스 응답
</code></pre>
<p><strong>A. Access Token 요청</strong></p>
<ul>
<li>클라이언트는 권한 부여 서버에 자신의 클라이언트 ID와 클라이언트 시크릿을 포함하여 Access Token을 요청합니다.</li>
<li>이 요청은 클라이언트의 서버에서 이루어지며, 사용자 인증 과정이 없습니다.</li>
</ul>
<p><strong>B. Access Token 발급</strong></p>
<ul>
<li>권한 부여 서버는 클라이언트의 자격 증명을 검증하고 <strong>Access Token</strong>을 발급합니다.</li>
</ul>
<p><strong>C, D. 리소스 서버 접근</strong></p>
<ul>
<li>클라이언트는 Access Token을 사용해 리소스 서버에 요청합니다.</li>
</ul>
<h3>Resource Owner Password Credentials Grant (리소스 소유자 비밀번호 방식)</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant RO as Resource Owner
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    RO -&gt;&gt; C: (A) 사용자명/비밀번호
    C -&gt;&gt; AS: (B) 사용자명/비밀번호 + client_credentials
    AS -&gt;&gt; C: (C) 액세스 토큰
    C -&gt;&gt; RS: (D) 리소스 요청 with 액세스 토큰
    RS -&gt;&gt; C: (E) 리소스 응답
</code></pre>
<p><strong>A. 사용자 인증 정보 입력</strong></p>
<ul>
<li>사용자는 클라이언트 애플리케이션에 자신의 사용자명과 비밀번호를 입력합니다.</li>
</ul>
<p><strong>B. Access Token 요청</strong></p>
<ul>
<li>클라이언트는 사용자의 인증 정보를 권한 부여 서버에 전달하여 Access Token을 요청합니다.</li>
</ul>
<p><strong>C. Access Token 발급</strong></p>
<ul>
<li>권한 부여 서버는 사용자 자격 증명을 검증한 후 Access Token을 클라이언트에게 발급합니다.</li>
</ul>
<p><strong>D, E. 리소스 서버 접근</strong></p>
<ul>
<li>클라이언트는 받은 Access Token으로 리소스 서버에 접근합니다.</li>
</ul>
<h3>비교</h3>

Grant Type | 특징 | 사용 사례
-- | -- | --
Authorization Code Grant | 보안성이 높고 서버 기반 애플리케이션에 적합 | 소셜 로그인, 서버-서버 통신
Implicit Grant | 간단하지만 보안 위험 존재. 브라우저 클라이언트에 적합 | SPA(Single Page Application)
Client Credentials Grant | 클라이언트 자격 증명을 통해 사용자 없이 작동 | 서버 간 API 통신
Resource Owner Password | 비밀번호를 직접 입력받아야 하므로 보안에 취약. 신뢰 환경에서 사용 | 자체 애플리케이션에서의 인증


<h1>4️⃣ Refresh 토큰 이란?</h1>
<blockquote>
<p>Access Token은 탈취당할 위험이 큰 토큰이다. 탈취 당한다면 인증을 쉽게 통과할 수 있는데 그것을 위해 유효기간을 짧게 두자니 사용성 측면에서 좋지 않고 유효기간을 길게 두자니 보안이 저하된다. 이러한 OAuth의 AccessToken 방식을 어느정도 보안하기 위해 고안된 방식이 Refresh Token의 사용이다.</p>
</blockquote>
<h3>특징</h3>
<ul>
<li>Access Token을 새로 발급받기 위한 자격 증명이다.</li>
<li>Access Token이 만료되었을 때 사용한다.</li>
<li>Access Token은 유효기간이 짧고, Refresh Token은 유효기간이 길다.</li>
<li>사용자가 매번 재인증할 필요가 없다.</li>
<li>주로 Authorizaition Code Grant 방식에서 사용한다.</li>
</ul>
<h3>Refresh Token을 사용한 인증 흐름</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    Note over C,RS: Access Token 만료됨
    C -&gt;&gt; AS: (A) Refresh Token으로 갱신 요청
    AS -&gt;&gt; C: (B) 새로운 Access Token
    Note over AS,C: (선택적) 새로운 Refresh Token
    C -&gt;&gt; RS: (C) 새 Access Token으로 리소스 요청
    RS -&gt;&gt; C: (D) 리소스 응답
</code></pre>
<ol>
<li>로그인 인증에 성공한 클라이언트는 <code>Refresh Token</code>과 <code>Access Token</code> 두 개를 서버로 부터 받는다.</li>
<li>클라이언트는 <code>Refresh Token</code>과 <code>Access Token</code>을 ****로컬에 저장해놓는다.</li>
<li>클라이언트는 헤더에 Access Token을 넣고 API 통신을 한다.</li>
<li>일정 기간이 지나 <code>Access Token</code>의 유효기간이 만료된다.
<ol>
<li>Access Token은 이제 유효하지 않으므로 권한이 없는 사용자가 된다.</li>
<li>클라이언트로부터 유효기간이 지난 Access Token을 받은 서버는 401 에러 코드로 응답한다.</li>
<li>401를 통해 클라이언트는 유효기간이 만료되었음을 알 수 있다.</li>
</ol>
</li>
<li><strong>헤더</strong>에 Access Token 대신 <code>Refresh Token</code>을 넣어 API를 재요청한다.</li>
<li><code>Refresh Token</code>으로 사용자의 권한을 확인한 서버는 <strong>새로운</strong> Access Token을 응답한다.</li>
<li>만약 <code>Refresh Token</code>도 만료되었다면 서버는 동일하게 401 error code를 보내고, 클라이언트는 재로그인해야한다.</li>
</ol>
<h1>5️⃣ Authorizaition Code Grant (인가 코드 방식)을 사용한 소셜 로그인 구현 과정</h1>
<blockquote>
<p>대부분의 OAuth 로그인 구현 방식은 보안적 측면 덕분에 가장 권장되는 인가 코드 방식을 사용한다. 우리가 흔히 사용하는 구글, 깃헙, 카카오 소셜 로그인을 인가 코드 방식을 사용하여 구현할 수 있다. 앞서 학습한 OAuth 개념을 토대로 실제 애플리케이션에서 어떻게 구현되는지 알아보자</p>
</blockquote>
<h3>애플리케이션 등록</h3>
<ul>
<li><strong>OAuth 2.0 서비스를 이용하기 위한 선행 작업</strong>
<ul>
<li>클라이언트(개발하는 서비스)를 리소스 서버에 등록하여 <code>Client ID</code>와 <code>Client Secret</code> 발급.</li>
<li>Redirect URI 등록: 사용자가 인증 후 리디렉션될 URI. (권한 부여 서버에서 주는 Access Token이 담겨있다)</li>
</ul>
</li>
</ul>
<h3>로그인 요청</h3>
<ul>
<li>사용자(Resource Owner)가 소셜 로그인 버튼을 클릭하면 Client(개발하는 서비스)가 OAuth 프로세스를 시작한다.</li>
<li>Authorization URL에 아래 매개변수를 쿼리 스트링으로 포함하여 사용자(Resource Owner)의 브라우저를 권한 부여 서버로 이동시킨다.
<ul>
<li><code>response_type=code</code>: 인가 코드를 요청.</li>
<li><code>client_id</code>: 클라이언트 애플리케이션의 ID.</li>
<li><code>redirect_uri</code>: 사전에 등록된 URI.</li>
<li><code>scope</code>: 리소스 접근 권한 요청.</li>
</ul>
</li>
<li><strong>스코프란?</strong>
<ul>
<li>Access Token이 접근할 수 있는 리소스와 권한을 정의</li>
<li>email에만 접근 가능하게 할건지, profile에도 접근 가능하게 할건지 같은것.</li>
</ul>
</li>
</ul>
<h3>사용자 인증 및 인가코드 발급</h3>
<ul>
<li>사용자(Resource Owner)는 권한 부여 서버에서 로그인(ID/PW 입력)과 권한 요청 승인을 수행한다.</li>
<li>인증이 완료되면, 권한 부여 서버는 등록된 Redirect URI로 리디렉션하며 <strong>Authorization Code</strong>를 전달한다.</li>
</ul>
<h3>AccessToken 발급</h3>
<ul>
<li>Client(개발하는 서비스)는 받은 <strong>Authorization Code</strong>를 사용해 권한 부여 서버에 아래의 매개변수를 전달하여 Access Token을 요청 한 후 발급받는다.
<ul>
<li><code>grant_type=authorization_code</code></li>
<li><code>code</code>: 받은 Authorization Code.</li>
<li><code>redirect_uri</code>: 인증에 사용한 Redirect URI.</li>
<li><code>client_id</code>, <code>client_secret</code>.</li>
</ul>
</li>
</ul>
<h3>리소스 접근</h3>
<ul>
<li>Client(개발하는 서비스)는 저장된 Access Token을 사용해 리소스 서버에 접근한다.</li>
<li>리소스 서버는 Access Token의 유효성을 검증하고 제한된 리소스를 제공한다.</li>
</ul>
<!-- notionvc: a42c1303-d804-4c76-860e-1abf4c6ff858 -->