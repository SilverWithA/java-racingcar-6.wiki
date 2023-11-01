

***

### ✔️ 의문점: String형인가?

프리코스 1주차에서 `Scanner` 객체가 아닌 우테코에서 제공하는 `camp.nextstep.edu.missionutils.Console`의 readLine() 매서드를 통해 입력을 받았다!


이렇게 받은 입력값은 당연히 `String`으로 받겠거니~ 아리송한채로 1주차를 진행했는데

프리코스 2주차에서는 **쉼표로 이름을 분리하여** 입력값을 나눠야하므로 진짜 `String` 형이 맞나? 짚고 넘어가야 할 것 같았다!



***


### 👀 데이터 타입 확인 방법

평소에 하던대로 전통적인(?) 방법을 사용했다.
바로 `System.out.println(Console.readLine().getClass().getName());`을 통해 확인해보았다 



결과는 `String`이 맞았다! 그렇다면 여기서 더 나아가서 `camp.nextstep.edu.missionutils.Console` 내부는 어떻게 정의되어있는지 확인하고 싶었다


2주차까지는 괜찮지만 앞으로 남은 프리코스 기간을 생각하며 `Console`의 `readLine()`이 **어떤 구조** 로 되어있는지 확인하고 

또 **어떤 과정** 을 거쳐서 입력값을 String으로 반환하는 걸까?

***


### 🚀 camp.nextstep.edu.missionutils.Console 을 뜯어보자!

뜯어보기에 앞서 뭘 찾아봐야하는지 막막했다. 덮어놓고 구글링해보기도 했는데 코드를 찾을 수가 없어서

처음에 이 readLine()을 사용하기 위해서는 어떻게 `camp.nextstep.edu.missionutils.Console`를 불러왔는지 되짚어보았다.




파이썬의 경우 `pip install`을 사용해서 라이브러리를 받았는데 자바의 경우에는 `gradle`로 라이브러리를 install하는 구조였다는게 떠오르자마자



바로 `build.gradle`부터 살펴보았다.

```
dependencies {
    implementation 'com.github.woowacourse-projects:mission-utils:1.1.0'
}
```
[잡았다요놈](https://github.com/woowacourse-projects/mission-utils)

살펴보면 Consloe은 일단 Scanner 객체를 사용하는 클래스였다.
특이한 점이 있다면 `getInstance` 와 `isClosed` 였는데  

간단히 살펴보면 scanner객체가 null이고 닫혀있으면(?) scanner객체를 만들어 값을 받을 수 있도록 작동하는 것 같다.

(+) 여기서 `isClosed` 매서드 부분이 이해가 안되는 부분이 있는데 회고과정에서 더 뜯어보고 싶은 마음이


***

### 🚀 그래서 결론은
Scanner 객체를 사용하는 Console은 Scanner의 nextLine()을 받아 사용하는 것을 확인해볼 수 있었다.
nextLine()은 입력값을 String으로 받으니 Console 또한 그렇겠지!

이렇게 감에 의존하지 않고 파고들어가는 과정이 지난하면서도 뭔가 이뤄냈구나 하는 마음이 들어 성취감이 드는 것 같다.
물론 모르는 거 찾아봐야 할 것들이 차곡차곡 늘어가서 어깨가 더 무거워지지만 그것 또한 즐기면 그만 
