# 오류코드

### 거래 API 오류코드

| 오류 코드  |  설명 |
|-----|-----|
| bad-request | 요청 오류 |
| invalid-parameter | Parameter 오류 |
| invalid-command | 명령 오류 |
code 의 구체적인 설명은 해당 err-msg. 참고

### 거래 API 오류 코드

| 오류 코드  |  설명 |
|-----|-----|
| base-symbol-error |  거래쌍 없음 |
| base-currency-error |  코인 없음 |
| base-date-error | 날짜 형식 오류 |
| account-transfer-balance-insufficient-error | 잔액 부족으로 동결 불가 |
| bad-argument | 무효한Parameter |
| api-signature-not-valid | API 서명 오류 |
| gateway-internal-error | 시스템이 폭주하고 있으므로 잠시 후 다시 시도해 주세요|
|security-require-assets-password|자금 비밀번호를 입력해야 합니다|
|audit-failed| 주문 실패|
|ad-ethereum-addresss| 유효한 ETH주소를 입력해 주세요|
|order-accountbalance-error| 계정 잔액 부족|
| order-limitorder-price-error|지정가 주문 가격 한도 초과 |
|order-limitorder-amount-error|지정가 주문 수량 한도 초과 |
|order-orderprice-precision-error|주문 가격 최소 단위 한도 초과 |
|order-orderamount-precision-error|주문 수량 최소 단위 한도 초과과|
|order-marketorder-amount-error|주문 수량 한도 초과|
|order-queryorder-invalid|해당 주문서를 조회할 수 없음|
|order-orderstate-error|주문서 상태 오류|
|order-datelimit-error|시간 제한 초과 조회|
|order-update-error|주문서 업데이트 오류|