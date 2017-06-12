## 목차
* 1. Bug Fix
* 2. Upward Commenting

***
## Bug Fix
![](https://github.com/17-1-SKKU-OSS/032A/blob/master/OSSS%20nerd/issue.png?raw=true)    

이 활동은 원 프로젝트에서 Issue에 올라온 버그를 고치기 위해 시작되었습니다.  
이 버그에 대한 내용은 다음과 같습니다.  

![](https://github.com/17-1-SKKU-OSS/032A/blob/master/OSSS%20nerd/cs.png?raw=true)  

C에서 Sexy comment라는 기능을 사용하면 위와 같이 주석처리를 합니다.  

![](https://github.com/17-1-SKKU-OSS/032A/blob/master/OSSS%20nerd/bug%20basic.png?raw=true)  

그런데 위와 같은 코드에서 Sexy Comment를 사용하면 다음과 같은 현상이 발생합니다.  

![](https://github.com/17-1-SKKU-OSS/032A/blob/master/OSSS%20nerd/prebugfix.png?raw=true)  

3번째 줄에서 *와 //이 충돌을 일으켜서 주석이 의도한 곳과 다른곳에서 닫히고 의도한 부분의 코드가 변형되는 현상이 발생합니다.  

이것을 해결하기 위해 다음과 같이 기존에 //으로 시작하는 줄이 있는 곳에 Sexy Comment 기능을 사용하는 경우 한칸을 띄었습니다.  

![](https://github.com/17-1-SKKU-OSS/032A/blob/master/OSSS%20nerd/bugfix.png?raw=true)  

![](https://github.com/17-1-SKKU-OSS/032A/blob/master/OSSS%20nerd/bugfix%20pull.png?raw=true)  

해당 내용 또한 현재 Pull request 중에 있으며 아직 이에 대한 응답이 없습니다.
***
## Upward Commenting
일반적으로 NERD_Commenter를 이용하여 Commenting을 하게 되면 현재 커서에서 아랫 방향으로 줄 수를 계산하여 하게 됩니다.  
그렇다면 현재 커서 위치에서 위로 Commenting을 할 수 있는 기능을 추가하는 것이 어떤가라는 의견에 따라 해당 기능을 추가하게 되었습니다.  

![](https://github.com/17-1-SKKU-OSS/032A/blob/master/OSSS%20nerd/above%20pull.png?raw=true)  

해당 내용 또한 현재 Pull request 중에 있으며 아직 이에 대한 응답이 없습니다.