- Gradle
  - 튜토리얼을 따라하는 도중 `./gradlew generateProto` 명령어가 실행이 완료되지 않음.
    - 좀 찾아보니까 해당 명령을 쓰기 위한 build.gradle 설정이 있음.
    - [google/protobuf-gradle-plugin readme에서 examples](https://github.com/google/protobuf-gradle-plugin/blob/master/examples/exampleProject/build.gradle)에 예시가 있는데 버전이 좀 옛날 버전임.
    - 같은 예시로 [grpc-java](https://github.com/grpc/grpc-java) README에 훨씬 자세한 예시가 나와있고 버전도 최신 버전으로 쓰여있음.
    - PR을 날려볼까 하다가 버전을 최신 버전으로 항시 유지할 수 없기에 어렵다고 판단하여 포기
  - [gradle 7 버전 문법 변경](https://velog.io/@g0709-19/Gradle-Could-not-find-method-compile-%ED%95%B4%EA%B2%B0-%EB%B0%A9%EB%B2%95)
    - compile, runtime, testCompile, testRuntime -> implementation, runtimeOnly, testImplementation, testRuntimeOnly
- PR
  - `implementation "com.linecorp.armeria:armeria-grpc:1.21.0"` 이게 빠져있음.
  - [REST tutorial](https://armeria.dev/tutorials/grpc/blog/run-service#1-declare-an-empty-service) 에는 있는 logger 생성 코드가 없음.
  - [write-client](https://armeria.dev/tutorials/grpc/blog/run-service#4-write-a-client) 3번 코드블록 blogService -> client 로 변경 필요.
  - [create](https://armeria.dev/tutorials/grpc/blog/implement-create#1-implement-server-side) 1번 코드 블록에 logger 관련 import 빠져있음. 근데 솔직히 애매해서 이건 굳이...?
  - [Test Run](https://armeria.dev/tutorials/grpc/blog/implement-create#3-test-run) 3번 서버 로그 출력하는 코드가 빠져있음. BlogService.java에 다음 코드 추가 `logger.info("Created at {} - {}", updated.getId(), updated.getTitle());`
  - [update](https://armeria.dev/tutorials/grpc/blog/implement-update#1-implement-server-side) 4번에 package가 빠져있음.
  - [delete](https://armeria.dev/tutorials/grpc/blog/implement-delete#1-implement-server-side) 1번에 throw 빠져야 하고 괄호도 하나 없음. 또한 IllegalArgumentException이 아닌 BlogNotFoundException을 사용해야 함.
- 공부하고 싶은 것
  - 내가 모르는 문법
    ```java
    blogPosts = this.blogPosts.entrySet()
        .stream()
        .sorted(Collections.reverseOrder(Comparator.comparingInt(Entry::getKey)))
        .map(Entry::getValue).collect(Collectors.toList());
    ```
  - useBlockingTaskExecutor => Blocking Task에 대해 어떤 동작을 하고 효과가 있는 걸까?