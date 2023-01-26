## ATM 시스템 소개
* ATM 시스템은 atm 입금과 출금을 담당하는 시스템입니다.
* ATM 시스템은 BankBook(통장)과 Record(거래 내역)을 의존합니다.
* ATM 시스템은 ATM 하드웨어 기기에 의존하는 시스템으로,
* 따로 권한을 매핑하거나 하지 않습니다.

## 상세요구사항
* ATM Api 모두 permitAll로 설정하여 ATM 하드웨어 기기를 의존하도록 한다.
* 입/출금시에 통장 번호체크와 정지여부, 비밀번호를 체크한다.
* 트랜잭션에 주의 하며, 하나의 트랜잭션으로 묶어서 모든 일을 수행한다.
* 입금시에는 입금 -> 입금 거래내역 저장
* 출금시에는 출금 -> 출금 거래내역 저장 순으로 동작하도록 한다.
* 거래내역 생성전략에 따라 dto를 set한다.

## API 설계
```
[POST] : /atm/deposit : atm 입금, AtmRequest 형식의 Json 필요
[POST] : /atm/withdraw : atm 출금, AtmRequest 형식의 Json 필요
```

## Json body 예시
```
[입금]
{
  "inputMoney": 10000,
  "bankBookNum": "7788620734330",
  "password": "1234"
}

[출금]
{
  "inputMoney": 20000,
  "bankBookNum": "6428599021134",
  "password": "1357"
}
```