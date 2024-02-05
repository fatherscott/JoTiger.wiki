대기열 서버의 선택
=============
* 처음 선택해야 하는 것은 Tcp Or Http의 선택이다
  * Tcp 서버와 Http 서버 중 Scale Out 편한 것은 Http이다
  * 대부분의 게임 대기열 서버는 tcp로 되어 있다.
  * 연결되어 있는 편이 인원수 계산이 편해서가 아닐까 싶다.
  * 하지만 이 문서에서는 http 기반을 설명한다.
* 다음은 언어의 선택이다
  * 2024년 가장 핫한 서버 언어는 c#(net core)일 거 같다.
  * Unity 덕분으로 C#이 많이 대중화 된 거 같다
* 제가 작성한 서버는 4xl 사이즈 서버로 1,600 RPS정도 처리합니다.
  * 참고하세요

Queue 서버의 프레임
=============
* 기본적으로 미들웨어를 통해서 패킷을 처리하는 것이 좋다
  * [Write custom ASP.NET Core middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/write?view=aspnetcore-8.0)

서버 자체 상태 체크 로직을 작성한다
-------------
  ```cs
  [HttpGet("Ping")]
  public IActionResult Ping()
  {
      try
      {
          //Redis Check 로직
      }
      catch (Exception)
      {
          return NotFound();
      }
      return Ok("Pong");
  }
  ```
  * 위 작성한 api를 alb등에 연결 시켜주고 문제 있을 때 마다 호출해서 확인한다.

처음부터 Pool 서비스를 작성하는 것이 좋다.
-------------
* 나중에 넣으려면 귀찮다.
 ```cs
  public class MemoryPoolService
  {
      public ObjectPool<Response> ResponsePool;
      public ObjectPool<Log> LogPool;
      
      public MemoryPoolService()
      {
          ResponsePool = ObjectPool.Create<Response>();
          LogPool = ObjectPool.Create<Log>();
      }
  }
 ```
함수 본문을 작성한다.
-------------
 ```cs
[HttpPost("Go")]
public async Task<IActionResult> GoPost()
{
	response = _memoryPool.ResponsePool.Get().DefaultSettings();
	return await GoGameServer(_memoryPool, request, response);
}
    
private async Task<IActionResult> GoGameServer(_memoryPool, request, response) 
{
}
 ```
클라이언트 버전 체크
=============
* 버전은 s3 같이 여러 클라가 접근하기 좋은 곳에 두는 게 좋으며
* 아래 처럼 redis를 이용해서 reload이 용의하게 구성하면 좋다
```cs
_subscriber = Redis.Subscriber;
var channel = _subscriber.Subscribe("name");

channel.OnMessage(async message =>
{
 _ = await reload();
});
```

전에 왔던 방문자가 들어 갈 수 있는지 묻는 처리
=============
* 서버가 발급한 키는 unique 해야 한다.
* 키는 순서를 가지며 서버는 입장 가능한 숫자를 갖는다
* 내가 만약 기준 보다 작은 숫자의 입장권을 가지면 입장 가능하다
* 서버는 한번 사용한 키는 RDB에서 다시 못 쓰게 막는다 
  * pk라 성능은 문제 없다

퍼블리셔 인증 체크
=============
* 아마도 httpClient를 이용한 인증일 듯 하고
* 컨트롤러 생성자에서 매번 생성해서 썼는데 문제 없었음
```cs
  HttpClient = new HttpClient();
  HttpClient.Timeout = TimeSpan.FromSeconds(5);
  HttpClient.DefaultRequestHeaders.Add("User-Agent", "QueueServer");
  HttpClient.DefaultRequestHeaders.Add("Accept-Charset", "UTF-8");
```

강제 종료되어 전에 대기를 한 유무 체크
=============
* 서버가 일정 시간 퍼블리셔 Uid로 캐시를 잡는다
* 이렇게 되면 클라가 완전 강제 종료 된 경우라도 서버 캐시를 이용해서 입장권을 복구 시켜줄 수 있다

Admin 유/무 
=============
* 입장 하시죠!!

티켓 카운트 올리기
=============
* 티켓의 카운트가 입장 가능 카운트이면 바로 입장
* 아니면 티켓을 주고 재 방문하게 만든다