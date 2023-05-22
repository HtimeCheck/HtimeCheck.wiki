📍HtimeCheck 에 포함시킬 데이터 설명
+ 데이터 정의
    |번호|데이터 이름|타입|샘플 데이터|설명|
    |:---:|:---:|:---:|:---:|:---:|
    |1|name|string|홍길동|회사원 이름 (공백 없음)|
    |2|id|string|22200123|회사원의 고유 아이디 (공백 없음)|
    |3|department|char|M|부서 (한글자로 입력)|
    |4|timeArrived|string|0900|출근 시간 (공백 없음)|
    |5|workingHours|int|8|총 일하는 시간 (hour 단위로 받음)|
    |6|breakTime|int|1|쉬는 시간,점심시간(hour 단위로 받음)|
    |7|endTime|string|1800|퇴근 시간 (공백 없음)|

+ 추가 정보
        함수의 구현은 worker.h와 worker.cpp에 되어 있음
        HtimeCheck의 메인 프로그램 - company.cpp