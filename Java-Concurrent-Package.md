
<p>동시성 프로그래밍에 유용한 유틸리티 클래스들을 포함하고 있는 패키지이다. Java 1.5부터 지원한다. 주요한 구성 요소는 다음과 같다.</p>
<h2>Executor</h2>
<p>인터페이스로서, 스레드 풀, 비동기 입출력, 경량화된 작업과 같은 사용자 스레드 하위 시스템을 정의한다. 쉽게 말해서, 스레드 풀이나 입출력을 구현하기 위한 인터페이스가 바로 `Executor` 인터페이스이다. 실제로 `Executor` 인터페이스에는 `Runnable` 객체를 실행하기 위한 메소드인 `execute()` 밖에 선언되어있지 않다.</p>
<img width="704" alt="스크린샷 2023-07-16 오전 2 43 19" src="https://github.com/bumstead-bumstead/be-was/assets/91039622/6b28f8eb-8b55-4193-8a92-bd6109c6c390">

<h2>ExecutorService</h2>
<p>Executor를 구현하는 하위 인터페이스로, 조금 더 완성된 비동기적 작업 실행을 지원한다. 단순한 실행 뿐 아니라 queueing, scheduling과 작업의 종료와 관련된 메소드들을 정의하고 있다. 스레드 풀은 기본적으로 이 인터페이스를 구현해서 작업들 (Runnable, Callable)을 관리한다.</p>


Modifier and Type | Method and Description
-- | --
boolean | `awaitTermination`(long timeout, TimeUnit unit)Blocks until all tasks have completed execution after a shutdown request, or the timeout occurs, or the current thread is interrupted, whichever happens first.
<T> List<Future<T>> | `invokeAll`(Collection<? extends Callable<T>> tasks)Executes the given tasks, returning a list of Futures holding their status and results when all complete.
<T> List<Future<T>> | `invokeAll`(Collection<? extends Callable<T>> tasks, long timeout, TimeUnit unit)Executes the given tasks, returning a list of Futures holding their status and results when all complete or the timeout expires, whichever happens first.
<T> T | `invokeAny`(Collection<? extends Callable<T>> tasks)Executes the given tasks, returning the result of one that has completed successfully (i.e., without throwing an exception), if any do.
<T> T | `invokeAny`(Collection<? extends Callable<T>> tasks, long timeout, TimeUnit unit)Executes the given tasks, returning the result of one that has completed successfully (i.e., without throwing an exception), if any do before the given timeout elapses.
boolean | `isShutdown()`Returns true if this executor has been shut down.
boolean | `isTerminated()`Returns true if all tasks have completed following shut down.
void | shutdown()Initiates an orderly shutdown in which previously submitted tasks are executed, but no new tasks will be accepted.
List<Runnable> | `shutdownNow()`Attempts to stop all actively executing tasks, halts the processing of waiting tasks, and returns a list of the tasks that were awaiting execution.
<T> Future<T> | `submit(Callable<T> task)`Submits a value-returning task for execution and returns a Future representing the pending results of the task.
Future<?> | `submit(Runnable task)`Submits a Runnable task for execution and returns a Future representing that task.
<T> Future<T> | `submit(Runnable task, T result)`Submits a Runnable task for execution and returns a Future representing that task.

정의된 메소드들은 Executor의 라이프사이클을 관리하거나, 이를 종료하는 목적을 갖고 있는 것을 볼 수 있다. 이중에서 submit(), invokeAll(), invokeAny() 메소드는 비동기 작업을 처리한다. 실행된 작업의 결과를 비동기적으로, Future 객체로 받는다. 

이 인터페이스를 구현하는 구현체는 `AbstractExecutorService`, `SheduledExceutorService`(인터페이스임)가 존재한다. `AbstractExecutorService`는 `ExecutorService`의 기본적인 구현 형태이고, `SheduledExceutorService`는 주기적으로 발생하는 작업에 대한 관리 기능을 포함하고 있다. 

## Executors

Executors 클래스는 스레드 풀을 쉽게 생성하기 위한 팩토리 메소드 클래스이다. 앞서 확인한 인터페이스들은 모두 스레드 풀 내에서 작업들을 관리하기 위한 인터페이스들이다. 물론 이들을 구현하고 직접 스레드를 관리할 수 있겠지만 매우 복잡한 일이다. Executors 클래스는 위 인터페이스들을 구현한 다양한 스레드 풀을 생성하게 해준다. 

대표적인 팩토리 메소드로 `newScheduledThreadPool()`, `newCachedThreadPool()`, `newWorkStealingPool()`, `newFixedThreadPool()`를 제공한다.

## Queues

`ConcurrentLinkedQueue` , `ConcurrentLinkedDeque` 와 같은 thread-safe한, non-block 방식의 큐들을 제공한다. 

## Concurrent Collections

멀티 스레드 환경에서의 사용을 목적으로 구현된 Concurrent Collections도 제공한다. `ConcurrentHashMap`, `ConcurrentSkipListMap`, `ConcurrentSkipListSet`, `CopyOnWriteArrayList`, `CopyOnWriteArraySet` 클래스가 여기에 포함된다. 각각 `HashMap`, `TreeMap`, `ArrayList`에 동기적인 특성을 포함시킨 형태이다. 

하지만 `Synchronized Collections`와는 그 특성이 다르다. `Synchronized`와 `concurrent`의 차이이다. 예를 들어 전자의 컬렉션 객체에 접근한다면 객체 자체에 lock이 걸려, 말 그대로 동기적으로 처리되지만, 후자는 병렬적인 실행이며, 동시적으로 접근할 수 있다. 하나의 exclusive lock에 의해서 관리되지 않기 때문이다. 즉, 한번에 여러 스레드가 한 객체에 동시에 접근할 수 있는 지 여부에서 차이가 있다.

## concurrent.locks

`locks` 패키지에는 locking을 위한 API들이 존재한다. `synchronized`와 같은 매커니즘으로 동작하지만, 조금 더 유연한 방식의 상호 배제를 위해 사용할 수 있다. 또한 fairness의 측면에서 더 뛰어난 성능을 보인다. 

Lock 인터페이스는 다음과 같은 메소드들을 정의한다.


Modifier and Type | Method and Description
-- | --
void | `lock()`Acquires the lock.
void | `lockInterruptibly()`Acquires the lock unless the current thread is interrupted.
Condition | `newCondition()`Returns a new Condition instance that is bound to this Lock instance.
boolean | `tryLock()`Acquires the lock only if it is free at the time of invocation.
boolean | `tryLock(long time, TimeUnit unit)`Acquires the lock if it is free within the given waiting time and the current thread has not been interrupted.
void | `unlock()`Releases the lock.

## concurrent.atomic

`atomic` 패키지는 이름대로 변수의 manipulation에 원자성을 보장하는 타입들을 제공한다. `Atomic Type` 클래스들을 포함하고 있으며, 이들은 기존의 원시 타입에 대한 wrapper class의 일종이다. 
제공하는 Type class들은 다음과 같다.


Class | Description
-- | --
AtomicBoolean | A boolean value that may be updated atomically.
AtomicInteger | An int value that may be updated atomically.
AtomicIntegerArray | An int array in which elements may be updated atomically.
AtomicIntegerFieldUpdater<T> | A reflection-based utility that enables atomic updates to designated volatile int fields of designated classes.
AtomicLong | A long value that may be updated atomically.
AtomicLongArray | A long array in which elements may be updated atomically.

각각의 래퍼 클래스는 `getAndSet()`이나, `compareAndSet()`과 같이 수정과 확인을 원자적으로 처리하는 메소드들을 포함하고 있다.

## 기존의 Thread 사용과의 비교

기존의 방식에서는 직접적인 스레드 생성이 필요하고, 이를 관리하는 것이 매우 어려웠다. 비교적 low level의 API들을 애플리케이션 개발자들이 사용해야하는 것이다. `concurrent pacakge`는 이러한 페인포인트를 해결하기 위한 패키지이다. 스레드 생성/관리와 관련된 인터페이스와 다양한 유틸리티(`concurrent collections` 등)를 제공해서, 매번 스레드를 생성하고 종료하는 비용과 추가적인 리소스 투입 비용을 크게 줄일 수 있다. 

또한 `concurrent package`에서 사용하는 `Callable` 클래스는 결과 반환이 불가능했던 `Runnable`의 한계를 해결한다. 

## References

[[Java의 concurrent 패키지 알아보기 (1) Lock을 사용한 동기화](https://zion830.tistory.com/57)](https://zion830.tistory.com/57)

[[java.util.concurrent (Java Platform SE 8 )](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html)

[[[Java] Callable, Future 및 Executors, Executor, ExecutorService, ScheduledExecutorService에 대한 이해 및 사용법](https://mangkyu.tistory.com/259)](https://mangkyu.tistory.com/259)
