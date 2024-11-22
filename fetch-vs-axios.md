<h1>fetch와 axios</h1>
<h2>fetch</h2>
<ul>
<li>웹 브라우저에서 사용할 수 있는 Web API</li>
<li>HTTP 통신으로 서버로부터 데이터를 가져올 수 있다.</li>
<li><strong>Promise 기반으로 비동기 통신</strong>을 지원한다.</li>
<li><strong>별도의 설치 없이</strong> 바로 사용할 수 있다.</li>
</ul>
<h2>axios</h2>
<ul>
<li>node.js와 브라우저를 위한 <strong>Promise 기반</strong> HTTP 클라이언트</li>
<li>각 웹 브라우저의 하위호환성(Cross-Browser Compatibility) 지원</li>
<li>자동 JSON 데이터 변환</li>
</ul>
<h2>fetch와 axios의 차이</h2>
<h3>설치 여부</h3>
<ul>
<li><strong><code>fetch</code></strong>: fetch는 자바스크립트에서 기본적으로 제공하는 웹 API이기 때문에 <strong>별도의 설치가 필요 없고</strong>, <strong>업데이트에 따른 오류 예방</strong>이 가능하다.</li>
<li><strong><code>axios</code></strong>: <strong>별도로 설치</strong>해야 하는 라이브러리라서 <strong>업데이트에 따라 불안정</strong>할 수 있다.</li>
</ul>
<h3>데이터 응답</h3>
<ul>
<li>
<p><strong><code>fetch</code></strong>: 가져온 데이터는 **<code>.json</code>을 통해 분석(Parsing)**해야 한다.</p>
<pre><code class="language-tsx">;(async () =&gt; {
  // const res = await fetch('&lt;https://api.heropy.dev/v0/users&gt;', { method: 'GET' })
  const res = await fetch('&lt;https://api.heropy.dev/v0/users&gt;')
  const data = await res.json()
  console.log(data)
})()
</code></pre>
</li>
<li>
<p><strong><code>axios</code></strong>: 응답 객체의 <strong><code>data</code> 속성을 통해 접근</strong>할 수 있다.</p>
<pre><code class="language-tsx">import axios from 'axios'

;(async () =&gt; {
  // const res = await axios({ url: '&lt;https://api.heropy.dev/v0/users&gt;', method: 'GET' })
  // const res = await axios.get('&lt;https://api.heropy.dev/v0/users&gt;')
  const res = await axios('&lt;https://api.heropy.dev/v0/users&gt;')
  console.log(res.data)
})()
</code></pre>
</li>
</ul>
<h3>GET 쿼리</h3>
<ul>
<li>
<p><strong><code>fetch</code></strong></p>
<ul>
<li>
<p>URL에 직접 쿼리스트링 포함</p>
<pre><code class="language-tsx">;(async () =&gt; {
  const res = await fetch('&lt;https://omdbapi.com/?apikey=7035c60c&amp;s=avengers&gt;', {
    method: 'GET'
  })
  const data = await res.json()
  console.log(data)
})()
</code></pre>
</li>
<li>
<p>쿼리 정보를 객체 형식으로 가진 경우에는 <code>URLSearchParams</code> 클래스를 사용할 수도 있음</p>
<pre><code class="language-tsx">const queries = new URLSearchParams({
  apikey: '7035c60c',
  s: 'avengers'
})
console.log(queries.toString()) // 'apikey=7035c60c&amp;s=avengers'

;(async () =&gt; {
  const res = await fetch(`https://omdbapi.com/?${queries}`, {
    method: 'GET'
  })
  const data = await res.json()
  console.log(data)
})()
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong><code>axios</code></strong></p>
<ul>
<li>
<p>URL에 직접 쿼리스트링 포함</p>
<pre><code class="language-tsx">;(async () =&gt; {
  const res = await axios.get(`https://omdbapi.com/?apikey=7035c60c&amp;s=avengers`)
  console.log(res.data)
})()
</code></pre>
</li>
<li>
<p><code>params</code> 옵션으로 객체 형식의 쿼리 정보 전달</p>
<pre><code class="language-tsx">;(async () =&gt; {
  const res = await axios({
    url: `https://omdbapi.com/`,
    method: 'GET',
    params: {
      apikey: '7035c60c',
      s: 'avengers'
    }
  })
  console.log(res.data)
})()
</code></pre>
</li>
</ul>
</li>
</ul>
<h3>데이터 전송</h3>
<p>POST, PUT 등 데이터를 보내야 하는 요청을 보낼 때는 요청에 데이터를 담아서 보내야 한다. 이때, fetch 함수와 axios가 데이터를 보내는 방식이 조금 다르다.</p>
<ul>
<li>
<p><strong><code>fetch</code></strong> : <strong><code>body</code> 옵션을 사용</strong>하여 데이터를 전송한다. 전송할 데이터의 타입을 <code>application/json</code>으로 지정 후, <strong><code>JSON.stringify</code> 메서드를 통해 직렬화해서 body에 담는다.</strong></p>
<pre><code class="language-tsx">const res = await fetch('&lt;https://api.heropy.dev/v0/users&gt;', {
	method: 'POST',
	headers: {
		'Content-Type': 'application/json',
  },
  body: JSON.stringify({
	  name: &quot;Boocam&quot;,
	  age: 9
  })
});

const data = await res.json();
console.log(data);
</code></pre>
</li>
<li>
<p><strong><code>axios</code></strong> : <code>body</code>가 아닌 <strong><code>data</code> 옵션을 사용</strong>한다. fetch와 다르게 별도의 문자화 작업이 필요하지 않고, <strong>자동으로 JSON으로 변환</strong>된다.</p>
<pre><code class="language-tsx">const res = await axios({
	url: '&lt;https://api.heropy.dev/v0/users&gt;',
	method: 'POST',
	headers: {
		'Content-Type': 'application/json',
  },
  data: {
	  name: &quot;Boocam&quot;,
	  age: 9
})

console.log(res.data);
</code></pre>
</li>
</ul>
<h3>에러 처리</h3>
<ul>
<li>
<p><strong><code>fetch</code></strong>: fetch 함수는 <strong>응답 상태에 대해 Promise를 거부(reject)하지 않는다</strong>. 오직 <strong>네트워크 실패나 요청이 완전히 불가능한 경우에만 거부</strong>한다.</p>
<p>예를 들어, 응답의 상태 코드가 401인 경우에도 Promise가 reject되지 않는다.</p>
<p>따라서 다음과 같이 응답 객체의 속성을 명세에 맞게 확인한 후, <strong>에러를 수동으로 처리</strong>해야 한다.</p>
<pre><code class="language-tsx">;(async () =&gt; {
  try {
    const res = await fetch('&lt;https://omdbapi.com/?apikey=&amp;s=avengers&gt;') // Error: 401 Unauthorized!
    const data = await res.json() // { Response: 'False', Error: 'No API key provided.' }
    if (data.Response === 'False') {
      return console.error(data.Error) // 'No API key provided.'
    }
    console.log(data)
  } catch (err) {
    console.error('Error:', err)
  }
})()
</code></pre>
</li>
<li>
<p><strong><code>axios</code></strong>: **정상 처리(2xx)가 아닌 응답 상태 코드에 대해 자동으로 Promise를 거부(Reject)**하기 때문에 사용이 편리하다.</p>
<pre><code class="language-tsx">;(async () =&gt; {
  try {
    const res = await axios('&lt;https://omdbapi.com/?apikey=&amp;s=avengers&gt;') // Error: 401 Unauthorized!
    console.log(res.data)
  } catch (err) {
    console.error('Error:', err) // { name: 'AxiosError', message: 'Request failed with status code 401', ... }
  }
})()
</code></pre>
</li>
</ul>
<h3>시간 초과</h3>
<p>&lt;aside&gt;
❗</p>
<p>네트워크 요청에서 특정 시간 내에 응답이 오지 않으면 요청을 중단할 수 있다. 이를 통해 무한 대기 현상을 방지하고, 불필요한 네트워크 트래픽을 줄이는 효과를 얻을 수 있다.</p>
<p>&lt;/aside&gt;</p>
<ul>
<li>
<p><strong><code>fetch</code></strong>: <strong>기본적으로 시간 초과 설정이 없기 때문에 별도의 작업이 필요하다</strong>. 다음과 같이 <code>Promise.race</code> 정적 메서드를 통해 먼저 처리되는 약속을 반환하도록 함수를 작성하고 사용할 수 있다.</p>
<pre><code class="language-tsx">function fetchWithTimeout(url, options, timeout = 1000) {
  return Promise.race([
    fetch(url, options),
    new Promise((_, reject) =&gt;
      setTimeout(() =&gt; reject(new Error('Request timed out!')), timeout)
    )
  ])
}

;(async () =&gt; {
  try {
    await fetchWithTimeout('&lt;https://api.heropy.dev/v0/delay?t=3000&gt;', {
      method: 'GET'
    }, 2000)
  } catch (err) {
    console.log('Error:', err)
  }
})()
</code></pre>
</li>
<li>
<p><strong><code>axios</code></strong>: <strong><code>timeout</code></strong> 옵션을 통해 시간 초과 설정을 쉽게 추가할 수 있다.</p>
<pre><code class="language-tsx">;(async () =&gt; {
  try {
    await axios({
      url: '&lt;https://api.heropy.dev/v0/delay?t=3000&gt;',
      method: 'GET',
      timeout: 2000 // 2초
    })
  } catch (err) {
    console.log('Error:', err)
  }
})()
</code></pre>
</li>
</ul>
<h3>차이 요약</h3>

  | fetch | axios
-- | -- | --
설치 | 브라우저 내장 API, 설치 불필요 | 외부 라이브러리, 설치 필요
데이터 처리 | .json() 으로 직접 변환 필요 | response.data로 바로 접근
쿼리 파라미터 | - URL에 직접 작성 <br> - URLSearchParams 사용 |  - URL에 직접 작성 <br> - params 옵션으로 객체 전달
| <strong>데이터 전송</strong> | body에 <code>JSON.stringify()</code> 필요 | data 옵션에 객체 직접 전달 |
| <strong>에러 처리</strong> | 네트워크 에러만 reject, 나머지 수동 처리 | HTTP 에러 상태 자동 reject |
| <strong>타임아웃</strong> | 별도 구현 필요 (<code>Promise.race</code> 활용) | timeout 옵션으로 간단 설정 |</li>
</ul>
<!-- notionvc: bb01d4dd-022a-4c23-82b2-396804a1a3be -->


<h1>무엇을 쓸까?</h1>
<p><strong>axios</strong>를 사용하기로 결정했다.</p>
<ul>
<li><strong>데이터를 보내고 받을 때 변환을 하지 않아도 된다</strong></li>
<li><strong>에러 처리 시에 응답의 status code로도 Promise를 reject해준다</strong></li>
<li><strong>타임아웃 처리가 쉽다</strong></li>
</ul>
<p>이러한 장점들로 인해 <strong>axios</strong>를 사용하기로 결정했다.</p>
<h1>참고 자료</h1>
<ul>
<li><a href="https://www.heropy.dev/p/QOWqjV">https://www.heropy.dev/p/QOWqjV</a></li>
<li><a href="https://axios-http.com/kr/docs/intro">https://axios-http.com/kr/docs/intro</a></li>
<li><a href="https://velog.io/@keynene/JavaScript-Axios-VS-Fetch-%EB%AC%B4%EC%8A%A8-%EC%B0%A8%EC%9D%B4%EC%9D%BC%EA%B9%8C">https://velog.io/@keynene/JavaScript-Axios-VS-Fetch-무슨-차이일까</a></li>
<li><a href="https://velog.io/@sunkim/React-axios-%EC%99%80-fetch-%EC%B0%A8%EC%9D%B4%EC%A0%90">https://velog.io/@sunkim/React-axios-와-fetch-차이점</a></li>
</ul>
<!-- notionvc: 3158b239-f510-4d3e-a1ee-9a58470f446c -->