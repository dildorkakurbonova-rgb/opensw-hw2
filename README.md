# opensw-hw2
Homework #2 - Linux commands top, ps, jobs, kill
# Linux 명령어: top, ps, jobs, kill

## 1. top
top 명령어는 시스템에서 실행 중인 프로세스를 실시간(real-time)으로 보여주는 도구이다.  
CPU 사용량, 메모리 사용량, 실행 시간 등 시스템 상태를 모니터링할 때 많이 사용한다.

### 사용 예시:
- top : 전체 프로세스를 실시간으로 확인
- top -u 사용자명 : 특정 사용자 프로세스만 확인

---

## 2. ps
ps 명령어는 현재 실행 중인 프로세스 정보를 출력한다.  
top과 달리 실시간이 아니며 “현재 시점의 스냅샷”을 보여준다.

### 사용 예시:
- ps : 현재 셸에서 실행 중인 프로세스 확인
- ps aux : 모든 사용자 프로세스 전체 출력
- ps -ef : 전체 프로세스를 Full Format으로 출력

---

## 3. jobs
jobs 명령어는 백그라운드(background)에서 실행 중인 작업(job)을 보여주는 명령어이다.  
셸에서 & 기호를 사용해 실행한 작업을 관리할 때 사용한다.

### 사용 예시:
- jobs : 현재 셸의 백그라운드 작업 목록 보기
- jobs -l : PID 정보 포함한 작업 목록 보기

---

## 4. kill
kill 명령어는 프로세스 ID(PID)를 이용해 특정 프로세스를 종료시키는 명령어이다.

### 사용 예시:
- kill 1234 : PID가 1234인 프로세스 종료
- kill -9 1234 : 강제 종료(SIGKILL)

---

##  명령어 비교 표

| 명령어 | 기능 설명 | 대표 예시 |
|--------|-----------|------------|
| top    | 실시간 프로세스 모니터링 | top |
| ps     | 현재 실행 중인 프로세스 정보 출력 | ps aux |
| jobs   | 백그라운드 작업 목록 출력 | jobs |
| kill   | PID를 이용한 프로세스 종료 | kill PID |

---

## 📸 이미지 예시 (Markdown 이미지 기능)

![top screenshot](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5f/Unix_top.png/640px-Unix_top.png)

---

## 사용한 Markdown 기능
- 제목(Heading) #, ##, ###
- 목록(List)
- 표(Table)
- 이미지(Image)
