### 웹 기반 게임 서버는 대게 대기열 서버가 존재 하지 않는다. 
#### Web-based game servers usually do not have queue servers.
<br/>

### 그런데 
#### by the way
<br/>

### 막 일본 애플 게임 차트에서 1등 정도 하면은 
#### If we get first place on the Apple Game Chart in Japan
<br/>

### 업데이트날 기존 트래픽의 10배 정도가 들어온다. 
#### On the day of the update, about 10 times the existing traffic comes in.
<br/>

### 그 트래픽은 대게 4시간에 사라지며 
#### The traffic usually disappears in four hours
<br/>

### 개발사나 퍼블리셔는 그 10배를 처리하기 위해 
#### Developers and publishers can handle 10 times that amount
<br/>

### 서버를 스케일 업 하거나 
#### Scaling up a server or
<br/>

### 대기열 서버로 막아야 한다.
#### It should be blocked with a queue server.
<br/>

### 이 프로젝트에서는 대기열 서버로 막는 방법을 기술 한다.
#### This project describes how to stop it with a queue server.
<br/>

대기열 서버의 선택
=============
* 처음 선택해야 하는 것은 Tcp Or Http의 선택이다
  * Tcp 서버와 Http 서버 중 Scale Out 편한 것은 Http이다
  * Http를 선택하는 것이 좋다
* 다음은 언어의 선택이다
  * 2024년 가장 핫한 서버 언어는 c#(net core)일 거 같다
  * C#을 강추한다
* 다음은 기능으로 대기 서버는 아래 기능이 가능해야 한다
  *  클라이언트 버전 체크
  *  퍼블리셔 로그인
  *  대기 번호 발급
  *  대기 완료 체크
  *  게임 서버 연계
  *  게임 서버 상태 체크
  *  운영툴을 통해 입력한 유저 유지 시키기

NetCore 서버
=============
* 기본적으로 미들웨어를 통해서 패킷을 처리하는 것이 좋다
  * [Write custom ASP.NET Core middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/write?view=aspnetcore-8.0)
* 미들웨어로 기본 파싱 로직 작성이 완료 되었다면 상태 체크 로직을 우선 만든다.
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
* 실제 로직을 작성한다.
* 처음은 Pool 서비스를 작성하는 것이 좋다.
  * 나중에 넣으려면 못 넣는다.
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
* 다음 아래와 같은 함수가 나올 듯 싶다
 ```cs
[HttpPost("Go")]
public async Task<IActionResult> GoPost()
{
	response = _memoryPool.ResponsePool.Get();
	response.DefaultSettings();

	return await GoGameServer(_memoryPool, request, response);
}
    
private async Task<IActionResult> GoGameServer(_memoryPool, request, response) 
{
}
 ```

* 함수 내부는 아래와 같은 기능이 들어 가야 한다.
  * 클라이언트 버전 체크
  * 전에 왔던 방문자가 들어 갈 수 있는지 묻는 처리
  * 퍼블리셔 인증 체크
  * 강제 종료되어 전에 대기를 한 유무 체크
  * Admin 유/무 
  * 완료 유무