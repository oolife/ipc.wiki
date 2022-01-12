# Request Data Format
Request Data에는 예제로 제공된 내용외에 아래의 내용이 추가되었다.
* clientPid(4bytes) : multi client 를 지원하기 위해 request packet을 만들 때 자신의 pid를 추가함
* requestID(4bytes) : 대응되는 request를 찾기 위해 request packet을 만들 때 id를 추가함.

# Response Data Format
Response는 아래와 같이 구성했다.
* clientPid(4bytes) : multi client 를 지원하기 위해 response에 대응되는 request의 clientPid를 복사함
* requestID(4bytes) : 대응되는 request를 찾기 위해 request의 requestID를 복사함
* result (4bytes) : request 결과를 통지하기 위해 추가됨.