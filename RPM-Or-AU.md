Http Base 서버인데 동시 접속자는 어떻게 구하나?
-------------
* 개인적인 경험상 안 구하는 게 좋다
* aws를 쓴다면 걍 RPM을 이용하는 게 좋다
![](https://github.com/fatherscott/JoTiger/blob/main/image/CW_request.JPG)

목표 RPM
-------------
* 처음에는 동시 접속자 AU이야기가 나오지만 
* 서비스를 하다 보면 CloudWatch에 보이는 수치로 이야기하게 된다
* 목표를 RPM으로 잡는다

RPM 배분
-------------
* RPM이 나왔다면 이를 나눠서 RPS로 바꾼다
* RPS가 나왔다면 이를 다시 서버 숫자로 나눠서 서버 한 대당 받아야 하는 RPS를 설정한다
* 모든 장비의 부하는 80%과 최대이며 30% 미만으로 사용하면 단계를 낮춘다.