# 1. Builder Pattern
class Request 에 Builder Pattern이 사용되었다.
명세서에 정확하게 기술되어있지는 않지만 모든 request 가 data의 모든 field가 필수는 아닐 것이라고 예상된다.
예를 들어 특정 Operation은 subCode가 필요하지 않을 수 있으며, state1, state2, state3 의 경우도 모든 request에서 사용되지는 않는다고 가졍했다.
필수 attribute를 opeation code와 target module로 가정해서 두 개의 argument만으로 instance를 생성할 수 있도록 구현하고 그 외의 member 변수는 builder pattern을 이용해 채울 수 있도록 구현했다.


# 2. Singleton Pattern
class SharedMem 에 Singleton Pattern이 사용되었다.
IPC에 사용되는 공유메모리 영역은 결국 같은 주소를 가리키게 되므로 해당 class가 코드의 여러 위치에서 사용된다 하더라도 하나의 instance를 생성하는 것이 바람직하다 판단했다. 
