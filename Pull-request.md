## 목차
* 1. Bug Fix
* 2. Upward Commenting

***
## Bug Fix
<Sexy comment 예시>  
C에서 Sexy comment라는 기능을 사용하면 위와 같이 주석처리를 합니다.  
<기존 코드 사진>  
그런데 위와 같은 코드에서 Sexy Comment를 사용하면 다음과 같은 현상이 발생합니다.  
<Bug 사진>  
기존의 주석과 새로 Sexy Comment를 사용하는 것이 충돌을 일으킨 상황입니다.  
이것을 해결하기 위해 다음과 같이 기존에 //으로 시작하는 줄이 있는 곳에 Sexy Comment 기능을 사용하는 경우 한칸을 띄었습니다.  
<Bug fix>  

해당 내용을 현재 Pull request 중에 있으며 아직은 반응이 없습니다. 

***

## Upward Commenting
일반적으로 NERD_Commenter를 이용하여 Commenting을 하게 되면 현재 커서에서 아랫 방향으로 줄 수를 계산하여 하게 됩니다.  
그렇다면 현재 커서 위치에서 위로 Commenting을 할 수 있는 기능을 추가하는 것이 어떤가라는 의견에 따라 해당 기능을 추가하게 되었습니다.  

해당 내용 또한 현재 Pull request 중에 있으며 아직 반응이 없습니다.