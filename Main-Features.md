# IPC 방식
Shared Memory 방식
Thread library 사용 제한 조건에 따라 단일 Thread, 단일 Message로 구현함.
역할을 하는 shared memory 일부 영역을 Mutex 용도로 사용해 동기화 문제 해결함.

# Design Pattern
Singleton, Builder Pattern 사용

# Multi Client 구현
