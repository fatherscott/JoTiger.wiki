모든 Queue Server가 Thread를 돌린다.
-------------
* 운영툴에서 RPM을 변경 했을 수도 있으므로 턴 마다 숫자를 확인한다.
* 게임 서버가 올린 rps를 확인하여 평균을 구한다.
* 만약 오래된 서버라면 대상에 넣지 않는다.
  * 중간에 스케일 아웃을 해도 잘 돌아야 하므로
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
* 만약 여유 양이 있다면 회사 게임에 맞게 적절하게 인원수를 추가 한다. (1:1, 1:2, 1:3 정도)
* 여유 양이 있다면 모든 서버가 같은 시간에 같은 키로 Set을 Redis에 한다
  * 싱글 Thread라 한 서버만 성공하는데 그 아이가 입장 가능 숫자를 변경한다.
* 이걸 3개월 만들었다 ㅋ.