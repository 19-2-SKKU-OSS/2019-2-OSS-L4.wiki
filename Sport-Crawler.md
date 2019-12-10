## Football Ranking Crawler (담당 : 신승훈)  
* 네이버 해외축구 웹 사이트(https://sports.news.naver.com/wfootball/record/index.nhn?category=epl) 를 기반으로 만들어진 크롤러입니다. 
* 크롤링 가능한 리그는 총 6개 입니다. 
> 1. 프리미어리그
> 2. 프리메라리그
> 3. 분데스리가
> 4. 세리에 A
> 5. 리그 1
> 6. 에레디비시
* 사용한 프레임워크 & 라이브러리 : **Selenium** , **BeautifulSoup**
* 사용법은 **매우** 간단합니다..
  
<pre><code> $ python footballRanking.py
 $ 시즌 입력 : 2018
 $ 리그 입력 : 프리미어리그
</code></pre>
  
* 코드는 <a href="https://github.com/19-2-SKKU-OSS/2019-2-OSS-L4/blob/master/sports/footballRanking.py">이 링크</a>를 참조하세요. 

## Basketball Ranking Crawler (담당 : 신승훈)  
* 네이버 농구 웹 사이트(https://sports.news.naver.com/basketball/record/index.nhn?category=nba) 를 기반으로 만들어진 크롤러입니다. 
* 크롤링 가능한 리그는 총 2개 입니다. 
> 1. NBA 서부
> 2. NBA 동부
* 사용한 프레임워크 & 라이브러리 : **Selenium** , **BeautifulSoup**
* 사용법은 **매우** 간단합니다.. 똑같습니다..
  
<pre><code> $ python basketballRanking.py
 $ 시즌 입력 : 2018
 $ 리그 입력 : 동부
</code></pre>
  
* 코드는 <a href="https://github.com/19-2-SKKU-OSS/2019-2-OSS-L4/blob/master/sports/basketball.py">이 링크</a>를 참조하세요. 
  
  
## Baseball Ranking Crawler (담당 : 송일한)  
* 네이버 해외야구 웹 사이트(https://sports.news.naver.com/wbaseball/record/index.nhn) 를 기반으로 만들어진 크롤러입니다. 
* 크롤링 가능한 지구는 총 4개 입니다. 
> 1. 동부지구
> 2. 중부지구
> 3. 서부지구
> 4. 와일드카드
* 사용한 프레임워크 & 라이브러리 : **Selenium** , **BeautifulSoup**
* 사용법은 **매우** 간단합니다..
  
<pre><code> $ python  baseballRanking.py
 $ 시즌 입력 : 2018
 $ 리그 입력 : 동부지구
</code></pre>
  
* 코드는 <a href="https://github.com/19-2-SKKU-OSS/2019-2-OSS-L4/blob/master/sports/baseballRanking.py">이 링크</a>를 참조하세요. 

## Baseball Ranking Crawler (ALL) (담당 : 송일한)  
* 네이버 야구 웹 사이트(https://sports.news.naver.com/wbaseball/record/index.nhn) 를 기반으로 만들어진 크롤러입니다. 
* 크롤링 가능한 지구는 총 4개 입니다. 
> 1. 동부지구
> 2. 중부지구
> 3. 서부지구
> 4. 와일드카드
* 올해의 리그순위만 크롤링 합니다.
* 사용한 프레임워크 & 라이브러리 : **Selenium** , **BeautifulSoup**
* 사용법은 ..
  
<pre><code> $ python baseballRankingAll.py
</code></pre>
  
* 코드는 <a href="https://github.com/19-2-SKKU-OSS/2019-2-OSS-L4/blob/master/sports/baseballRankingAll.py">이 링크</a>를 참조하세요. 
  

## Football Player Ranking Crawler (담당 : 김승태)  
* 네이버 기록/순위, 해외축구 사이트(https://sports.news.naver.com/wfootball/record/index.nhn?category=epl&league=100&tab=player) 를 기반으로 만들어진 크롤러입니다. 
* 크롤링 가능한 리그는 총 5개 입니다. 
> epl, 라리가, 분데스리가, 세리에A, 리그1
* 크롤링 가능한 기록은 득점, 도움, 공격포인트, 슈팅 등등 사이트에 있는 12개 부문입니다.

* 사용한 프레임워크 & 라이브러리 : **Selenium**
* 사용법은 **매우** 간단합니다.. 
  
<pre><code> $ python footballPlayerRanking.py
 $ 시즌 입력 : 2018
 $ 리그 입력(epl, 분데스리가, 세리에A, 리그1, 라리가) : epl
 $ 부문 입력(득점, 도움, 공격포인트 etc) : 득점
</code></pre>
  