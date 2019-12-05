## Chrome Web Driver  
* 이 프로젝트에서는 Chrome 브라우저를 이용해서 웹 크롤링을 진행할 것이기 떄문에 크롬 웹 드라이버가 필요합니다.(http://chromedriver.chromium.org/downloads)

* Latest Release version 을 다운받아서 임의의 폴더에 저장해주세요. 필자의 경우 C:\ChromeDriver란 경로를 만들어 저장해두었습니다.


## Selenium
* 이제 selenium이 필요합니다. python이 깔려 있다는 전제하에 pip명령어를 이용해 selenium도 설치해주세요.
  
<pre><code> $ pip install selenium
</code></pre>
  


## Code Update
* Sport 폴더의 대부분으 .py파일들은 webdriver의 위치를 수정해야 실행됩니다.
* 각자 chromedriver가 있는 directory를 입력해주세요.
<pre><code> $ driver = webdriver.Chrome('C:\ChromeDriver\chromedriver.exe')
 # 윈도우의 경우 예시
 $ driver = webdriver.Chrome('usr\home\ChromeDriver\chromedriver') 
 # 리눅스의 경우 예시
</code></pre>
  
