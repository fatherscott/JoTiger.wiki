서버는 각자 독립적인 이름이 있어야 한다.
-------------
* 몰하던 이게 기본인 거 같다.
* 서버 각각은 대부분 독립전인 IP를 이용하니 이를 이용하는 것도 방법이다

미들웨어를 제작한다
-------------
* 패킷 들어오는 양을 확인한다.
  *  [Write custom ASP.NET Core middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/write?view=aspnetcore-8.0)

스레드를 하나 패킷의 양을 기록한다.
-------------
* 5초 정도 주기가 좋다
* 미들웨어서 측정한 패킷의 숫자를 조사한다.
* 조사한 RPS를 Redis에 5개 정도 남겨 둔다.
* Redis HashSet에 남겨서 조사를 쉽게 한다.

```cs
foreach (var it in info)
{
  var data = (string)it.Value; 
  var rows = data.Split("|");
  var time = DateTime.Parse(rows[1]);
  var avg = long.Parse(rows[0]);

  //60초 이내의 수신 값
  if (DateTime.Now - time < TimeSpan.FromSeconds(60))
  {
	//서버 별로 추가 가능한 양
	//음수의 경우 무시 하거나 다른 처리가 필요
	double append = (rpm/60/serverCount) - avg;
  } 
}
```

