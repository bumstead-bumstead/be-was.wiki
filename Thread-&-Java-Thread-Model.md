---

# User Level Thread vs Kernel Thread
![](https://examradar.com/wp-content/uploads/2019/02/threads-types.png)

## User level thread

User level thread는 사용자에 의해서 생성, 구현된다. 프로세스 내부적으로 생성되고 프로세스에 의해서 관리된다.

User level thread의 존재를 OS와 하드웨어는 아예 모른다. OS와 communicate하지 않는다. 그렇기 때문에 프로세스 내부적으로 만들어진 스레드의 개수와 관계 없이, 코어는 하나만 점유할 수 있다.

## Kernel thread

OS에 의해서 구현되고, OS가 직접적으로 관리한다. kernel space에서 context 정보를 모두 관리하고, 그렇기 때문에 각각의 스레드가 더욱 독립적으로 동작한다. 스레드의 정의를 생각했을 때 kernel thread가 진정한 의미의 스레드에 가깝다. 

만약 user level thread로 동작한다면, 프로세스 내부에서 OS와의 많은 소통 없이 자체적으로 thread pool을 유지하면서 이들을 자체적으로 스케줄링하고, 주고 공간을 관리할 것이다. 반면에 Kernel thread인 경우에는 운영체제가 지원하는 스레드 기능을 통해서 생성되고, 각각의 상태를 OS와 하드웨어가 알게 된다.

## 비교

관리와 구현의 주체가 다르기 때문에 많은 차이점이 존재한다. 이런 이유로 발생하는, kernel thread에 비한 User level thread의 특징은 다음과 같다. 

- 스레드가 block된다면, 그 프로세스의 모든 스레드가 실행될 수 없다.
    
    → user level thread들은 kernel에게는 감춰져있기 때문이다. 특정 스레드에서 발생한 인터럽트라고 하더라도 인터럽트가 처리되기 전까지 프로세스 내의 다른 스레드가 CPU를 잡을 순 없다.
    
- 구현과 제어가 비교적 쉽고, 빠르게 생성, 동작한다.
    
    → kernel space의 관여가 비교적 덜 필요하고, OS와의 연관성이 적기 때문이다. CPU에 대해서 프로세스를 관리할 필요 없이 내부의 스레드만을 고려하기 때문이다. 
    
    스레드 간의 context switching에 있어서도, user level thread 간에는 내부적으로 일어나므로 하드웨어의 지원이 필요하지도 않고 속도도 빠르다. 
    
- 멀티 프로세서에 대한 utilization이 비교적 떨어진다.
    
    → 하나의 프로세스 내부의 스레드들이 병렬적으로 실행될 수 없기 때문이다. 
    

## 어떤 상황에서 어떤 방법을?

장점과 단점이 명확한 만큼 그 쓰임도 크게 다를 것으로 보인다. 어떤 경우에 user level thread로, 어떤 경우엔 kernel thread를 적용해야할 지에 대한 생각이 필요할 것 같다. 가장 간단하게 생각할 수 있는 결정 요소는 작업의 시간, 수명이다. 

만약 스레드의 작업이 매우 긴 시간 동안 일어난다면 kernel thread가 적합하겠지만, 작업의 특성이 그렇지 않다면 스레드를 시작/종료하는 비용이나 유연성의 측면에서 user level thread가 훨씬 유리할 것으로 보인다. 다시 말해, 기술 적용을 둘러싼 수 많은 요소들을 고려하고 적절히 선택하는 것이 중요할 것 같다.

# Java Thread Model

## Native Thread

현재 JVM에서 멀티 스레딩을 관리하는 표준 방식으로, Kernel thread의 확장된 형태로 보인다. OS 단에서 스레드를 관리한다. OS 단에서 스레드를 관리하는 Kernel Thread는 애플리케이션 단의 스레딩에서는 할 수 없는 작업을 많이 할 수 있다는 장점을 갖고 있다. 하드웨어와 훨씬 가깝기 때문에 발생하는 장점이다. native thread model은 프로세스 내부의 스레드들이 실제 kernel level에서의 스레드에 다대다로 매핑되는 방식으로 동작한다.

Java 1.2 이전에는 green thread라고 불리는, user level thread를, 그 이후로는 Native thread를 적용하고 있다. 즉, 어떤 운영체제든지 자바 내에서 스레드를 이용하면 우리는 native thread를 이용하는 것이다.

## Java 19 - Virtual Thread

Java 19부터는 Virtual Thread를 지원한다. virtual thread는 운영체제와 애플리케이션 사이의 추상화 계층을 만들어서, 이 둘 사이를 조율한다. kernel thread는 OS 프로세스에 스레드가 직접 매핑되기 때문에 사용 가능한 스레드 수가 제한적이고, user level thread의 스레드는 OS와 관련을 갖지 않기 때문에 문제가 발생한다고 했다. 그렇기 때문에 발생하는 이 둘의 단점들을 상쇄하기 위해 하나의 추상화 계층을 추가하는 셈이다. JVM 내부에서 스레드를 스케줄링하고 동기화한다.

## 왜 native thread? 왜 Virtual Thread?

- 하드웨어 성능의 발전?
    
    green thread의 문제는 그 원형과 같이 동시성 처리 부분에서의 부족한 범용성, 부족한 멀티 프로세싱 능력이다. 반면에 자원 공유나 context switch에서 발생하는 비용이 적다는 장점을 갖고 있다. 하지만 하드웨어 성능의 발전에 따라서 문제들의 비용이 많이 줄어들었고, 비용 절감의 이점도 감소했을 것이라고 생각한다. 따라서 멀티 프로세싱의 이점과 범용성을 모두 가질 수 있는 방식을 택한 것.
    
- kernel thread, process thread 장점을 모두 취한다.
    
    앞서 많이 이야기한, 두 종류의 프로세스의 trade off → 둘의 장점을 적절히 취할 수 있는 virtual thread를 제공한다. 
    
    > 가상 스레드에 동일한 동기 API를 사용할 경우 저렴한 스레드는 차단(block)합니다. (우리의 귀중한 OS 스레드를 블록하지 않은 상태로). 이렇게 되면 하드웨어 활용도는 최적화가 되고 높은 수준의 동시성과 높은 처리량을 허용하는 동시에 스레드 기반의 Java 플랫폼 및 해당 도구의 설계와 조화를 유지합니다. - Virtual Thread motivation 중 일부 발췌
    > 

전반적인 성능과 사용성을 증가를 지향한다.

## Reference

[[Thread Concept in Java - Javatpoint](https://www.javatpoint.com/thread-concept-in-java)](https://www.javatpoint.com/thread-concept-in-java)

[[[Java] JVM 알아보기 - (6) Thread, Java Thread Model](https://e-una.tistory.com/70#3.%20Green%20Thread%20vs.%20Native%20Thread)](https://e-una.tistory.com/70#3.%20Green%20Thread%20vs.%20Native%20Thread)

[[Green vs Native Threads and Deprecated Methods in Java - GeeksforGeeks](https://www.geeksforgeeks.org/green-vs-native-threads-and-deprecated-methods-in-java/)](https://www.geeksforgeeks.org/green-vs-native-threads-and-deprecated-methods-in-java/)

[[Threading Models in Java | Baeldung](https://www.baeldung.com/java-threading-models)](https://www.baeldung.com/java-threading-models)

[[Difference between User Level thread and Kernel Level thread - GeeksforGeeks](https://www.geeksforgeeks.org/difference-between-user-level-thread-and-kernel-level-thread/)](https://www.geeksforgeeks.org/difference-between-user-level-thread-and-kernel-level-thread/)

[[[Java] JVM 알아보기 - (6) Thread, Java Thread Model](https://e-una.tistory.com/70)](https://e-una.tistory.com/70)