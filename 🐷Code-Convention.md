# 코드 컨벤션

✅ 세미콜론을 필수적으로 써준다. (Prettier로 관리)

✅ 프로토타입 메서드를 제외하고 함수는 화살표 함수로 작성한다.

✅ 테스트가 필요한 함수하면 arrow function을 지양한다.

✅ var 를 쓰지 않고, const 와 let 으로 구성한다.

     (단, const를 주로 쓰되 변수의 값이 변경이 필요한 경우 let을 사용한다)

✅ image , svg 는 단어와 단어 사이에 - 를 사용하여 네이밍한다.(ex. erase-check.svg)

✅ module 방식을 사용하여 import , export 한다.

✅ 이벤트 핸들러는 on + 메서드명 + Handler로 정의한다.(ex. onClickHandler)

✅ 서버요청 관련 코드에서는 무조건 status값을 받아 체크해주고 try catch문으로 묶어준다.

✅ 함수 이름은 동사+명사의 구조로 작성한다.

# 케이스 스타일 (Case Style)

🎨 변수, 함수, 인스턴스 → `Camel Case(카멜 케이스)`

🎨 Class, Constructor → `Camel Case(카멜 케이스)`

🎨 상수 → `Scream Snake Case(스크림 스네이크 케이스)`
    ex. SCREAM_SNAKE_CASE_EXAMPLE
