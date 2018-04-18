# API Reference

`header의user agent는 반드시 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'로 설정.`

`symbol 규칙: 기초 코인+가격표시코인. 예)BTC/USDT，symbol은 btcusdt；ETH/BTC， symbol은 ethbtc。이러한 방식을 사용한다.`

## 시세 API

**GET /market/history/kline 은 k라인 데이터 획득.**

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ------------ | ----- | ------ | ----- | ----- | ------- |
| symbol       | true  | string | 거래쌍  |  | btcusdt, bchbtc, rcneth ...   |
| period       | true  | string | K라인유형|    | 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1year |
| size | false | integer | 얻은 수량 | 150 | [1,2000] |

응답데이터：

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ------ | ---- | ------ | ----------- | ------ |
| status | true | string | 처리 결과 요구    | "ok" , "error" |
| ts     | true | number | 응답 생성 시점, 단위: 1/1000sec  |    |
| tick   | true | object | KLine 데이터   |      |
| ch     | true | string | 데이터가 속한 channel，형식： market.$symbol.kline.$period |    |

data 설명:

    "data": [
        {
            "id": K라인id,
            "amount": 거래 완료 량,
            "count": 거래 완료 수,
            "open": 시가,
        "close": 종가, K라인이 제일 늦은 시간일 때, 최신 거래 완료 가격.
        "low": 최저가,
            "high": 최고가,
            "vol": 거래 완료 액, 즉 sum(매 거래 완료 가격 * 해당 거래 완료 량)
          }
    ]

응답 요구 예시:

    /* GET /market/history/kline?period=1day&size=200&symbol=btcusdt */

    {
      "status": "ok",
      "ch": "market.btcusdt.kline.1day",
      "ts": 1499223904680,
      "data": [{
            "id": 1499184000,
            "amount": 37593.0266,
            "count": 0,
            "open": 1935.2000,
            "close": 1879.0000,
            "low": 1856.0000,
            "high": 1940.0000,
            "vol": 71031537.97866500
          },
    // more data here
        ]
    }


    /* GET /market/history/kline?period=not-exist&size=200&symbol=ethusdt */

    {

      "ts": 1490758171271,
      "status": "error",
      "err-code": "invalid-parameter",
      "err-msg": "invalid period"

    }

    /* GET /market/history/kline?period=1day&size=not-exist&symbol=ethusdt */

    {
      "ts": 1490758221221,
      "status": "error",
      "err-code": "bad-request",
      "err-msg": "invalid size, valid range: [1,2000]"
    }

    /* GET /market/history/kline?period=1day&size=200&symbol=not-exist */

    {
      "ts": 1490758171271,
      "status": "error",
      "err-code": "invalid-parameter",
      "err-msg": "invalid symbol"
    }

**GET /market/detail/merged취합 시세 획득. (Ticker)**

요구 parameter:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ------------ | ----- | ------ | -----  |  ----------- |
| symbol    | true  | string | 거래쌍    | btcusdt, bchbtc, rcneth ...|

응답 데이터：

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ------ | ---- | ------ | -------  | ----  |
| status | true | string | 처리 결과 요구  | "ok" , "error" |
| ts     | true | number | 응답 생성 시점, 단위: 1/1000sec    |     |
| tick   | true | object | K라인데이터    |      |
| ch     | true | string | 데이터가 속한 channel，형식： market.$symbol.detail.merged |     |

tick 설명:

    "tick": {
        "id": K라인id,
        "amount": 거래 완료양,
        "count": 거래 완료수,
        "open": 시가,
        "close": 종가, K라인이 제일 늦은 시간일 때, 최신 거래 완료 가격.
        "low": 최저가,
        "high": 최고가,
        "vol": 거래 완료액, 즉 sum(매 거래 완료 가격 * 해당 거래 완료 량)
        "bid": [1매수가, 1매수량],
        "ask": [1 매도가, 1매도량]
    }

응답 요구 예시:

    /* GET /market/detail/merged?symbol=ethusdt */

    {
        "status":"ok",
        "ch":"market.ethusdt.detail.merged",
        "ts":1499225276950,
        "tick":{
            "id":1499225271,
            "ts":1499225271000,
            "close":1885.0000,
            "open":1960.0000,
            "high":1985.0000,
            "low":1856.0000,
            "amount":81486.2926,
            "count":42122,
            "vol":157052744.85708200,
            "ask":[1885.0000,21.8804],
            "bid":[1884.0000,1.6702]
        }
    }

    /* GET /market/detail/merged?symbol=not-exist */

    {
        "ts": 1490758171271,
        "status": "error",
        "err-code": "invalid-parameter",
        "err-msg": "invalid symbol"
    }

**GET /market/depth가 Market Depth 데이터 획득.**

요구 parameter:

 | parameter명칭 | 필수여부 | 데이터유형 | 설명 |  | 값의 범위 |
 | ------  | ----- | ------ | ------  | ----- | ----- | 
 | symbol     | true  | string | 거래쌍    |       | btcusdt, bchbtc, rcneth ... |
 | type    | true  | string | Depth 유형     |       | step0, step1, step2, step3, step4, step5（merge depth 0-5）；step0时，not merge depth |

사용자가"合并深度" 선택 시, 반드시 호가 최소 단위 내의 시장 주문을 해야 合并표시됨. 合并深度는 표시 형식만 변경할 뿐, 실제 거래 완료 가격은 변하지 않음.

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ------ | ---- | ------ | -------  | ---  |
| status | true | string |       | "ok" or  "error" |
| ts     | true | number |응답 생성 시점, 단위: 1/1000sec    |     |
| tick   | true | object | Depth 데이터    |     |
| ch     | true | string | 데이터가 속한 channel，형식： market.$symbol.depth.$type |  |

    tick 설명:
      "tick": {
        "id": 메시지id,
        "ts": 메시지 생성 시간, 단위:1/1000sec,
        "bids": 매수창,[price(거래 완료 가격), amount(거래 완료 량)], price에 따라 내림차순 정렬,
        "asks": 매도창,[price(거래 완료 가격), amount(거래 완료 량)], price에 따라 오름차순 정렬
    }

응답 요구 예시:

    /* GET /market/depth?symbol=ethusdt&type=step1 */

    {
      "status": "ok",
      "ch": "market.btcusdt.depth.step1",
      "ts": 1489472598812,
      "tick": {
        "id": 1489464585407,
        "ts": 1489464585407,
        "bids": [
          [7964, 0.0678], // [price, amount]
          [7963, 0.9162],
          [7961, 0.1],
          [7960, 12.8898],
          [7958, 1.2],
          [7955, 2.1009],
          [7954, 0.4708],
          [7953, 0.0564],
          [7951, 2.8031],
          [7950, 13.7785],
          [7949, 0.125],
          [7948, 4],
          [7942, 0.4337],
          [7940, 6.1612],
          [7936, 0.02],
          [7935, 1.3575],
          [7933, 2.002],
          [7932, 1.3449],
          [7930, 10.2974],
          [7929, 3.2226]
        ],
        "asks": [
          [7979, 0.0736],
          [7980, 1.0292],
          [7981, 5.5652],
          [7986, 0.2416],
          [7990, 1.9970],
          [7995, 0.88],
          [7996, 0.0212],
          [8000, 9.2609],
          [8002, 0.02],
          [8008, 1],
          [8010, 0.8735],
          [8011, 2.36],
          [8012, 0.02],
          [8014, 0.1067],
          [8015, 12.9118],
          [8016, 2.5206],
          [8017, 0.0166],
          [8018, 1.3218],
          [8019, 0.01],
          [8020, 13.6584]
        ]
      }
    }

    /* GET /market/depth?symbol=ethusdt&type=not-exist */

    {
      "ts": 1490759358099,
      "status": "error",
      "err-code": "invalid-parameter",
      "err-msg": "invalid type"
    }

**GET /market/trade가 Trade Detail 데이터 획득.**

요구 parameter:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | | 값의 범위   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | 거래쌍    |       | btcusdt, bchbtc, rcneth ... |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ------ | ---- | ------ | -------  | ---  |
| status | true | string |       | "ok" or  "error" |
| ts     | true | number |응답 생성 시점, 단위: 1/1000sec    |     |
| tick   | true | object | Depth 데이터    |     |
| ch     | true | string | 데이터가 속한 channel，형식： market.$symbol.depth.$type |  |

tick 설명：

    "tick": {
    "id": 메시지id,
    "ts": 최신 거래 완료 시간,
    "data": [{
            "id": 거래 완료id,
            "price": 거래 완료 가격 라인,
            "amount": 거래 완료 량,
            "direction": 주동적인 거래 완료 방향,
            "ts": 거래 완료 시간
            }
        ]
    }

응답 요구 예시:

    /* GET /market/trade?symbol=ethusdt */

    {
      "status": "ok",
      "ch": "market.btcusdt.trade.detail",
      "ts": 1489473346905,
      "tick": {
        "id": 600848670,
        "ts": 1489464451000,
        "data": [
          {
            "id": 600848670,
            "price": 7962.62,
            "amount": 0.0122,
            "direction": "buy",
            "ts": 1489464451000
          }
        ]
      }
    }

    /* GET /market/trade?symbol=not-exist */

    {
      "ts": 1490759506429,
      "status": "error",
      "err-code": "invalid-parameter",
      "err-msg": "invalid symbol"
    }

**GET /market/history/trade가 최근 거래 기록 대량 획득**

요구 parameter:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   |  | 값의 범위   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | 거래쌍    |       | btcusdt, bchbtc, rcneth ... |
| size  | false  |integer| 거래 기록의 수량 획득    |  1   | [1, 2000]    |


응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | | 값의 범위   |
| -------- | ----- | ------ | --------  | ----- | ----  |
| status   | true  | string |    |    | ok, error   |
| ch     | true | string | 데이터가 속한 channel，형식 ： market.$symbol.trade.detail  |    |
| ts    | true  |integer| 발송 시간  |    |      |
| data  | true  | object | 거래 완료 기록    |    |    |

data 설명：

    "data": {
        "id": 메시지id,
        "ts": 최신 거래 완료 시간,
        "data": [
          {
            "id": 거래 완료id,
            "price": 거래 완료 가격,
            "amount": 거래 완료 량,
            "direction": 주동적인 거래 완료 방향,
            "ts": 거래 완료 시간
          }
        ]
    }

응답 요구 예시:

    /* GET /market/history/trade?symbol=ethusdt */

    {
    "status": "ok",
    "ch": "market.ethusdt.trade.detail",
    "ts": 1502448925216,
    "data": [
        {
            "id": 31459998,
            "ts": 1502448920106,
            "data": [
                {
                    "id": 17592256642623,
                    "amount": 0.04,
                    "price": 1997,
                    "direction": "buy",
                    "ts": 1502448920106
                }
            ]
        }
    ]
    }

**GET /market/detail가 Market Detail 24시간 거래 완료 량 데이터 획득.**

요구 parameter:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   |  | 값의 범위   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | 거래쌍    |       | btcusdt, bchbtc, rcneth ... |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   |  값의 범위   |
| ------ | ---- | ------ | -------  | ---  |
| status | true | string |       | "ok" or  "error" |
| ts     | true | number |응답 생성 시점, 단위: 1/1000sec    |     |
| tick   | true | object | Depth 데이터    |     |
| ch     | true | string | 데이터가 속한 channel，형식： market.$symbol.depth.$type |  |

tick 설명:

    "tick": {
        "id": 메시지id,
        "ts": 24시간 통계 시간,
        "amount": 24시간 거래 완료 량,
        "open": 앞으로의 24시간 거래 완료 가격,
        "close": 현재 거래 완료 가격,
        "high": 최근 24시간 최고가,
        "low": 최근 24시간 최저가,
        "count": 최근 24시간 누적 거래 완료 수,
        "vol": 최근24시간 누적 거래 완료 액, 즉 sum(매 거래 완료 가격 * 해당 거래 완료 량)
    }

응답 요구 예시

    /* GET /market/detail?symbol=ethusdt */

    {
          "status": "ok",
          "ch": "market.btcusdt.detail",
          "ts": 1489473538996,
          "tick": {
            "amount": 4316.4346,
            "open": 8090.54,
            "close": 7962.62,
            "high": 8119.00,
            "ts": 1489464451000,
            "id": 1489464451,
            "count": 9595,
            "low": 7875.00,
            "vol": 34497276.905760
          }
    }
    
    /* GET /market/detail?symbol=not-exists */

    {
      "ts": 1490759594752,
      "status": "error",
      "err-code": "invalid-parameter",
      "err-msg": "invalid symbol"
    }

**# 공공 API**

**GET /v1/common/symbols Pro 홈페이지에서 지원하는 모든 페어거래 및 최소 단위 조회**

**GET /v1/hadax/common/symbols HADAX홈페이지에서 지원하는 모든 거래쌍 및 최소 단위 조회**

요구 parameter: (무)

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| -------------- | ---- | ------ | ----- | ---- |
| base-currency  | true | string | 기초 코인  |      |
| quote-currency | true | string | 가격표시코인  |      |
| price-precision | true | string | 가격 최소 단위 자리수（0은 한 자리 수） |      |
| amount-precision | true | string | 수량 최소 단위 자리수（0은 한 자리 수） |      |
| symbol-partition | true | string | 거래 구역 | Main，innovation(New)，bifurcation 포크 구역  |

응답 요구 예시:

/* GET /v1/common/symbols */

    {
          "status": "ok",
          "data": [
            {
              "base-currency": "eth",
              "quote-currency": "usdt",
              "symbol": "ethusdt"
            }
            {
              "base-currency": "etc",
              "quote-currency": "usdt",
              "symbol": "etcusdt"
            }
          ]
    }

GET /v1/common/currencys Pro홈페이지에서 지원하는 모든 코인 조회

GET /v1/hadax/common/currencys HADAX 홈페이지에서 지원하는 모든 코인 조회

요구 parameter:

(무)
응답데이터:

currency list

응답 요구 예시:

/* GET /v1/common/currencys */
    {
      "status": "ok",
      "data": [
        "usdt",
        "eth",
        "etc"
      ]
    }

GET /v1/common/timestamp 시스템 현재 시간 조회

요구 parameter:

(무)
응답데이터:
시스템 시간
응답 요구 예시

/* GET /v1/common/timestamp */

    {
      "status": "ok",
      "data": 1494900087029
    }

# 사용자 자산API

GET /v1/account/accounts 현재 사용자의 모든 계정 조회 (즉, account-id)，Pro홈페이지와 HADAX account-id 통용

요구 parameter:
무
응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ----- | ---- | ------ | ----- | ----  |
| id    | true | long   | account-id |    |
| state | true | string | 계정 상태  | working：정상, lock：계정 잠김 |
| type  | true | string | 계정유형  | spot：현물 계정    |

응답 요구 예시:

    /* GET /v1/account/accounts */

    {
      "status": "ok",
      "data": [
        {
          "id": 100009,
          "type": "spot",
          "state": "working",
          "user-id": 1000
        }
      ]
    }

GET /v1/account/accounts/{account-id}/balance Pro홈페이지 지정 계정의 잔액 조회

GET /v1/hadax/account/accounts/{account-id}/balance HADAX홈페이지 지정 계정의 잔액 조회

요구 parameter

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | | 값의 범위   |
| ---------- | ---- | ------ | --------------- | ---- | ---- |
| account-id | true | string | account-id，path기입,가용GET /v1/account/accounts 획득 |      |      |

만약 자신의 계정 ID를 모른다면, GET /v1/account/accounts를 사용해 조회.

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ----- | ----- | ------ | ----- | ----- |
| id    | true  | long   | 계정 ID |      |
| state | true  | string | 계정상태  | working：정상 lock：계정 잠김 |
| type  | true  | string | 계정유형  | spot：현물 계정             |
| list  | false | Array  | 자계정 배열 |     |

list필드 설명

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| -------- | ---- | ------ | ---- |  ------ |
| balance  | true | string | 잔액   |    |
| currency | true | string | 코인   |    |
| type     | true | string | 유형   | trade: 거래 잔액，frozen: 동결 잔액 |

응답 요구 예시:

    /* GET /v1/account/accounts/{account-id}/balance */

    {
      "status": "ok",
      "data": {
        "id": 100009,
        "type": "spot",
        "state": "working",
        "list": [
          {
            "currency": "usdt",
            "type": "trade",
            "balance": "500009195917.4362872650"
          },
          {
            "currency": "usdt",
            "type": "frozen",
            "balance": "328048.1199920000"
          },
         {
            "currency": "etc",
            "type": "trade",
            "balance": "499999894616.1302471000"
          },
          {
            "currency": "etc",
            "type": "frozen",
            "balance": "9786.6783000000"
          }
         {
            "currency": "eth",
            "type": "trade",
            "balance": "499999894616.1302471000"
          },
          {
            "currency": "eth",
            "type": "frozen",
            "balance": "9786.6783000000"
          }
        ],
        "user-id": 1000
      }
    }

# 거래API

POST /v1/order/orders/place Pro홈페이지에서 주문

POST /v1/hadax/order/orders/place HADAX홈페이지에서 주문

요구 parameter

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----- | ----- | ------ | --------  | ---- | -------  |
| account-id | true  | string | 계정 ID，accounts사용 방법으로 획득. 페어 거래 사용 'spot'계정의accountid；차대 자산 거래，'margin'계정의accountid 사용해  |      |     |
| amount     | true  | string | 지정가 단일 테이블 주문 수량, 시장가 매수할 때 얼마를 매수했다고 표시하는지, 시장가 매도할 때 얼마의 코인을 매도했다고 표시하는지 |   |   |
| price      | false | string | 주문 가격, 시장가 테이블 해당 parameter전달 하지 않는다.   |      |       |
| source     | false | string | 주문서 출처    | api，만약 차대 자산을 사용해 거래하면, 'margin-api'을 기입해 주세요 |    |
| symbol     | true  | string | 페어거래 심볼   |      | btcusdt, bchbtc, rcneth ...   |
| type       | true  | string | 주문서 유형    |    | buy-market：시장가로 매수, sell-market：시장가 매도, buy-limit：지정가 매수, sell-limit지정가 매도 |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ----- | ----- | ------ | ----- | ----- |
| data   | true  | String   | 주문서 ID |      |

응답 요구 예시:

    /* POST /v1/order/orders/{order-id}/submitcancel */
    {
    "status": "ok",//주의,OK를 반환하면 취소 요청이 성공적 임을 나타냄.
    주문서의 취소 성공 여부는 주문서 조회 인터페이스를 호출하여 주문 상태를 확인.
      "data": "59378"
    }

POST /v1/order/orders/batchcancel 주문서 대량 취소

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ---- | ---- | ---- | ----  | ---- | ---- |
| order-ids | true | list | 취소 주문서ID 리스트 |  |1회당 50개 주문서id를 초과하지 않음|

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ----- | ----- | ------ | ----- | ----- |
| data   | false  | map   | 주문 취소 결과 |      |

응답 요구 예시:

     /* POST /v1/order/orders/batchcancel */

    {
      "order-ids": [
        "1", "2", "3"
      ]
    }

    -----

    {
      "status": "ok",
      "data": {
        "success": [
          "1",
          "3"
        ],
        "failed": [
          {
            "err-msg": "기록 무효",
            "order-id": "2",
            "err-code": "base-record-invalid"
          }
        ]
      }
    }

GET /v1/order/orders/{order-id} 어떤 주문서의 상세 정보 조회

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ---- | ---- | ---- | ----  | ---- | ---- |
| order-id | true | String | 취소 주문서ID 리스트 |  |주문서ID，path 기입|

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ----------------- | ----- | ------ | -------  | ----  |
| account-id        | true  | long   | 계정 ID    |       |
| amount            | true  | string | 주문서 수량              |    |
| canceled-at       | false | long   | 주문서 취소 시간    |     |
| created-at        | true  | long   | 주문서 생성 시간    |   |
| field-amount     | true  | string | 거래 완료 수량    |     |
| field-cash-amount | true  | string | 거래 완료 총 금액     |      |
| field-fees        | true  | string | 거래 완료 수수료 （코인으로 매수하고, 돈으로 매도 |     |
| finished-at       | false | long   | 마지막 거래 완료 시간    |     |
| id                | true  | long   | 주문서ID    |     |
| price             | true  | string | 주문서 가격       |     |
| source            | true  | string | 주문서 출처   | api |
| state             | true  | string | 주문서상태   | pre-submitted 제출 준비, submitting , submitted 제출 완료, partial-filled 부분 거래 완료, partial-canceled 부분 거래 완료 취소, filled 거래 완료 완성, canceled 취소 완료 |
| symbol            | true  | string | 페어거래 심볼   | btcusdt, bchbtc, rcneth ... |
| type              | true  | string | 주문서유형   | buy-market：시장가 매수, sell-market：시장가 매도, buy-limit：지정가 매수, sell-limit：지정가 매도 |

응답 요구 예시:

    /* GET /v1/order/orders/{order-id} */

    {
      "status": "ok",
      "data": {
        "id": 59378,
        "symbol": "ethusdt",
        "account-id": 100009,
        "amount": "10.1000000000",
        "price": "100.1000000000",
        "created-at": 1494901162595,
        "type": "buy-limit",
        "field-amount": "10.1000000000",
        "field-cash-amount": "1011.0100000000",
        "field-fees": "0.0202000000",
        "finished-at": 1494901400468,
        "user-id": 1000,
        "source": "api",
        "state": "filled",
        "canceled-at": 0,
        "exchange": "huobi",
        "batch": ""
      }
    }

GET /v1/order/orders/{order-id}/matchresults 어떤 주문서의 거래 완료 세부 내역 조회

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| -------- | ---- | ------ | -----  | ---- | ---- |
| order-id | true | string | 주문서ID，path 기입 |      |      |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ------------- | ---- | ------ | -------- | -------- |
| created-at    | true | long   | 거래 완료 시간     |    |
| filled-amount | true | string | 거래 완료 수량    |    |
| filled-fees   | true | string | 거래 완료 수수료    |     |
| id            | true | long   | 주문서거래 완료 기록ID |     |
| match-id      | true | long   | matchID    |     |
| order-id      | true | long   | 주문서 ID   |      |
| price         | true | string | 거래 완료 가격  |    |
| source        | true | string | 주문서출처  | api      |
| symbol        | true | string | 거래쌍   | btcusdt, bchbtc, rcneth ...  |
| type          | true | string | 주문서유형   | buy-market：시장가 매수, sell-market：시장가 매도, buy-limit：지정가 매수, sell-limit：지정가 매도 |

응답 요구 예시:

    /* GET /v1/order/orders/{order-id}/matchresults */

    {
      "status": "ok",
      "data": [
        {
          "id": 29553,
          "order-id": 59378,
          "match-id": 59335,
          "symbol": "ethusdt",
          "type": "buy-limit",
          "source": "api",
          "price": "100.1000000000",
          "filled-amount": "9.1155000000",
          "filled-fees": "0.0182310000",
          "created-at": 1494901400435
        }
      ]
    }

GET /v1/order/orders 현재 위탁, 위탁 내역 조회

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ---------- | ----- | ------ | ------  | ---- | ----  |
| symbol    | true  | string | 거래쌍      |      |btcusdt, bchbtc, rcneth ...  |
| types      | false | string | 조회한 주문서 유형 조합, ','을 사용해 분할한다.  |      | buy-market：시장가 매수, sell-market：시장가 매도, buy-limit：지정가 매수, sell-limit：지정가 매도 |
| start-date | false | string | 조회 시작 일자 형식은 yyyy-mm-dd |      |      |
| end-date   | false | string | 조회 종료 일자 형식은 yyyy-mm-dd |      |    |
| states     | true  | string | 조회한 주문서 유형 조합, ','을 사용해 분할한다. |      | pre-submitted 제출 준비, submitted 제출 완료, partial-filled 부분 거래 완료, partial-canceled 부분 거래 완료 취소, filled 거래 완료 완성, canceled 취소 완료 |
| from       | false | string | 시작ID 조회   |      |    |
| direct     | false | string | 방향 조회   |      | prev 앞으로，next 뒤로    |
| size       | false | string | 기록 크기 조회      |      |         |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ----------------- | ----- | ------ | ----------------- | ----  |
| account-id        | true  | long   | 계정 ID    |     |
| amount            | true  | string | 주문서 수량   |   |
| canceled-at       | false | long   | 주문서 취소 시간   |    |
| created-at        | true  | long   | 주문서 생성 시간   |    |
| field-amount     | true  | string | 거래 완료 수량   |    |
| field-cash-amount | true  | string | 거래 완료 총 금액    |    |
| field-fees        | true  | string | 거래 완료 수수료（코인으로 매도, 돈으로 매수） |       |
| finished-at       | false | long   | 마지막 거래 완료 시간   |   |
| id                | true  | long   | 주문서ID   |    |
| price             | true  | string | 주문서 가격  |    |
| source            | true  | string | 주문서출처  | api  |
| state             | true  | string | 주문서상태    | pre-submitted 제출 준비, submitting , submitted 제출 완료, partial-filled 부분 거래 완료, partial-canceled 부분 거래 완료 취소, filled 거래 완료 완성, canceled 취소 완료 |
| symbol            | true  | string | 거래쌍    | btcusdt, bchbtc, rcneth ... |
| type              | true  | string | 주문서유형  | submit-cancel： 취소 신청 제출 완료 ,buy-market：시장가 매수, sell-market：시장가 매도, buy-limit：지정가 매수, sell-limit：지정가 매도 |

응답 요구 예시:

    /* GET /v1/order/orders */
    {
      "status": "ok",
      "data": [
        {
          "id": 59378,
          "symbol": "ethusdt",
          "account-id": 100009,
          "amount": "10.1000000000",
          "price": "100.1000000000",
          "created-at": 1494901162595,
          "type": "buy-limit",
          "field-amount": "10.1000000000",
          "field-cash-amount": "1011.0100000000",
          "field-fees": "0.0202000000",
          "finished-at": 1494901400468,
          "user-id": 1000,
          "source": "api",
          "state": "filled",
          "canceled-at": 0,
          "exchange": "huobi",
          "batch": ""
        }
      ]
    }

GET /v1/order/matchresults 현재 거래 완료, 거래 완료 내역 조회

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ---------- | ----- | ------ | ------ | ---- | ----------- |
| symbol     | true  | string | 거래쌍  | btcusdt, bchbtc, rcneth ... |    |
| types      | false | string | 조회한 주문서 유형 조합, ','을 사용해 분할한다.   |      | buy-market：시장가 매수, sell-market：시장가 매도, buy-limit：지정가 매수, sell-limit：지정가 매도 |
| start-date | false | string | 조회 시작 일자 형식은 yyyy-mm-dd |      |   |
| end-date   | false | string | 조회 종료 일자 형식은 yyyy-mm-dd |      |     |
| from       | false | string | 시작 ID 조회    |      |     |
| direct     | false | string | 방향 조회    |      | prev 앞으로，next 뒤로   |
| size       | false | string | 기록 크기 조회    |      |      |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ------------- | ---- | ------ | -------- | ------- |
| created-at    | true | long   | 거래 완료 시간    |    |
| filled-amount | true | string | 거래 완료 수량     |    |
| filled-fees   | true | string | 거래 완료 수수료   |    |
| id            | true | long   | 주문서거래 완료 기록ID |    |
| match-id      | true | long   | matchID     |    |
| order-id      | true | long   | order ID    |    |
| price         | true | string | 거래 완료     |    |
| source        | true | string | 주문서출처     | api   |
| symbol        | true | string | 거래쌍     | btcusdt, bchbtc, rcneth ...  |
| type          | true | string | 주문서유형     | buy-market：시장가 매수, sell-market：시장가 매도, buy-limit：지정가 매수, sell-limit：지정가 매도 |

응답 요구 예시:

    /* GET /v1/orders/matchresults */

    {
      "status": "ok",
      "data": [
        {
          "id": 29555,
          "order-id": 59378,
          "match-id": 59335,
          "symbol": "ethusdt",
          "type": "buy-limit",
          "source": "api",
          "price": "100.1000000000",
          "filled-amount": "0.9845000000",
          "filled-fees": "0.0019690000",
          "created-at": 1494901400487
        }
      ]
    }
차대 거래API （중요：만약 차대 자산으로 거래를 했다면, 주문 인터페이스 /v1/order/orders/place에서 요구 parametersource 에 'margin-api' 기입）
현재는 USDT와 BTC만 페어거래를 지원

POST /v1/dw/transfer-in/margin 현물 계정을 차대 계정으로 받기

POST /v1/dw/transfer-out/margin 차대 계정을 현물 계정으로 보내기

요구 parameter

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----- | ----- | ------ | ----- | ---- | -------- |
| symbol | true  | string | 거래쌍   |      |      |
| currency  | true  | string | 코인 |      |    |
| amount      | true | string | 금액    |      |    |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ---- | ---- | ---- | ---- | ---- |
| data | true | long | 이체 ID  |      |

응답 요구 예시:

    /* POST /v1/dw/transfer-in/margin 

    {
      "symbol": "ethusdt",
      "currency": "eth",
      "amount": "1.0"
    } */
    {
      "status": "ok",
      "data": 1000
    }

POST /v1/margin/orders 대차 신청

요구 parameter

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----- | ----- | ------ |  --------------- | ---- | -------- |
| symbol | true  | string | 페어거래 심볼   |      |      |
| currency  | true  | string | 코인 |      |    |
| amount  | true | string | 금액       |      |   |

응답 요구 예시:

    /* POST /v1/margin/orders 
    {
       "amount": "10.1",
       "symbol": "ethusdt",
       "currency": "eth"
    } */

    {
      "status": "ok",
      "data": 59378
    }

POST /v1/margin/orders/{order-id}/repay 대차 반환

요구 parameter

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----- | ----- | ------ | -----  | ---- | --------- |
| order-id | true  | long | 대차 주문서 ID，path에 기입  |      |      |
| amount   | true | string | 상환량   |      |       |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ---- | ---- | ---- | ---- | ---- |
| data | true | long | 주문서 번호  |      |

응답 요구 예시:

    /* POST /v1/margin/orders/59378/repay{"amount": "10.1"} */
    

    {
      "status": "ok",
      "data": 59378
    }

GET /v1/margin/loan-orders 차대 주문서

요구 parameter

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----- | ----- | ------ |  -------  | ---- |  ----  |
| symbol | true | string | 거래쌍  |  |  |
| start-date | false | string | 조회 시작 일자 형식은 yyyy-mm-dd  |     |    |
| end-date | false | string | 조회 종료 일자 형식은 yyyy-mm-dd  |    |    |
| states | false | string | 상태 |     |   |
| from   | false | string | 시작 ID 조회  |    |     |
| direct | false | string | 방향 조회     |    | prev 앞으로，next 뒤로 |
| size   | false | string | 기록 크기 조회  |    |     |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
|-----|-----|-----|-----|------|
|   id  |  true  |  long  |  주문서 번호 | |
|   user-id  |  true  |  long  | 사용자 ID | |
|   account-id  |  true  |  long  |  계정ID | |
|   symbol  |  true  |  string  |  거래쌍 | |
|   currency  |  true  |  string  |  코인 | |
| loan-amount | true |string | 차대 원금 총액 | |
| loan-balance | true | string | 원금 미 반환 | |
| interest-rate | true | string | 이율 | |
| interest-amount | true | string | 이자 총액 | |
| interest-balance | true | string | 미 반환 이자 | |
| created-at | true | long | 차대 발생 시작 시간 | |
| accrued-at | true | long | 최근 1회 이자 계산 시간 | |
| state | true | string | 주문서상태 |created 미대출，accrual 대출완료，cleared 청산완료，invalid 이상|

응답 요구 예시:

    /* GET /v1/margin/loan-orders?symbol=btcusdt */

    {
      "status": "ok",
      "data": [
        {
          "loan-balance": "0.100000000000000000",
          "interest-balance": "0.000200000000000000",
          "interest-rate": "0.002000000000000000",
          "loan-amount": "0.100000000000000000",
          "accrued-at": 1511169724531,
          "interest-amount": "0.000200000000000000",
          "symbol": "ethbtc",
          "currency": "btc",
          "id": 394,
          "state": "accrual",
          "account-id": 17747,
          "user-id": 119913,
          "created-at": 1511169724531
        }
      ]
    }

GET /v1/margin/accounts/balance 대차 계정 상세 정보

요구 parameter


| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----- | ----- | ------ |  -------  | ---- |  ----  |
| symbol | true | string | 거래쌍  |  |  |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
|-----|-----|-----|-----|------|
| symbol  |  true  |  string  |  거래쌍 | |
| state  |  true  |  string  |  계정상태 |working,fl-sys,fl-mgt,fl-end |
| risk-rate | true | object | 리스크율 | |
| fl-price | true | string | 적자 가격(爆仓价) | |
| list | true | array | 자계정 리스트 | |

응답 요구 예시:

    /* GET /v1/margin/accounts/balance?symbol=btcusdt*/ 
    {
        "status": "ok",
        "data": [
            {
                "id": 18264,
                "type": "margin",
                "state": "working",
                "symbol": "btcusdt",
                "fl-price": "0",
                "fl-type": "safe",
                "risk-rate": "475.952571086994250554",
                "list": [
                    {
                        "currency": "btc",
                        "type": "trade",
                        "balance": "1168.533000000000000000"
                    },
                    {
                        "currency": "btc",
                        "type": "frozen",
                        "balance": "0.000000000000000000"
                    },
                    {
                        "currency": "btc",
                        "type": "loan",
                        "balance": "-2.433000000000000000"
                    },
                    {
                        "currency": "btc",
                        "type": "interest",
                        "balance": "-0.000533000000000000"
                    },
                    {
                        "currency": "usdt",
                        "type": "trade",//차대계정 사용 가능
                        "balance": "1313.534000000000000000"
                    },
                    {
                        "currency": "usdt",
                        "type": "frozen",//차대계정 동결
                        "balance": "0.000000000000000000"
                    },
                    {
                        "currency": "usdt",
                        "type": "loan",//차대 완료
                        "balance": "-140.234099999999999920"
                    },
                    {
                        "currency": "usdt",
                        "type": "interest",//usdt이자 반환 대기
                        "balance": "-0.931206660000000000"
                    },
                    {
                        "currency": "btc",
                        "type": "transfer-out-available",//btc 전환 가능
                        "balance": "1163.872174670000000000"
                    },
                    { "currency": "usdt",
                        "type": "transfer-out-available",//usdt 전환 가능
                        "balance": "1313.534000000000000000"
                    },
                    {
                        "currency": "btc",
                        "type": "loan-available",//btc 빌리기 가능
                        "balance": "8161.876538350676000000"
                    },
                    {
                        "currency": "usdt",
                        "type": "loan-available",//usdt 빌리기 가능
                        "balance": "49859.765900000000000080"
                    }
                ]
            }
        ]
    }

가상 화폐 현금 인출 API

[Pro 홈페이지의 출금 주소 리스트 중의 출금 주소]로만 출금 지원.

POST /v1/dw/withdraw/api/create 가상 화폐 출금 신청

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ---------- | ---- | ------ | ------ | ---- | ---- |
| address | true | string   | 출금 주소 |      |      |
| amount     | true | string | 출금 수량   |      |      |
| currency | true | string | 자산유형   |   |  btc, ltc, bch, eth, etc ...(후오비 Pro가 지원하는 코인) |
| fee     | false | string | 수수료 대체  |      |      |
| addr-tag|false | string | 가상 화폐 공유 주소tag，독특한 XRP |  | 형식, "123"류의 정수 문자열|

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ---- | ----- | ---- | ---- | ---- |
| data | false | long | 출금ID |      |

응답 요구 예시:

    /* POST /v1/dw/withdraw/api/create*/

    {
      "address": "0xde709f2102306220921060314715629080e2fb77",
      "amount": "0.05",
      "currency": "eth",
      "fee": "0.01"
    }

    {
      "status": "ok",
      "data": 700
    }

POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel 가상 화폐 출금 취소 신청

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| withdraw-id | true | long | 출금ID，path에 기입 |      |      |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
| ---- | ----- | ---- | ----- | ---- |
| data | false | long | 출금 ID |      |

응답 요구 예시:

    /* POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel */

    {
      "status": "ok",
      "data": 700
    }

GET /v1/query/deposit-withdraw 가상 화폐 입출금 기록 조회

요구 parameter:

| parameter명칭 | 필수여부  | 유형     | 설명  |기본값   | 값의 범위 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| currency | true | string | 코인  |  |  |
| type | true | string | 'deposit' or 'withdraw'  |     |    |
| from   | false | string | 시작 ID 조회  |    |     |
| size   | false | string | 기록 크기 조회  |    |     |

응답데이터:

| parameter명칭   | 필수여부 | 데이터유형   | 설명   | 값의 범위   |
|-----|-----|-----|-----|------|
|   id  |  true  |  long  |   | |
|   type  |  true  |  long  | 类型 | 'deposit' 'withdraw' |
|   currency  |  true  |  string  |  코인 | |
| tx-hash | true |string | 거래 해시 | |
| amount | true | long | 개수 | |
| address | true | string | 주소 | |
| address-tag | true | string | 주소 태그 | |
| fee | true | long | 수수료 | |
| state | true | string | 상태 | 상태는 아래 표 참조 |
| created-at | true | long | 시작 시간 | |
| updated-at | true | long | 마지막 업데이트시간 | |

가상 화폐출금상태정의：

| 상태 | 설명  |
|--|--|
| submitted | 제출 완료 |
| reexamine | 심사 중 |
| canceled  | 취소 완료 |
| pass    | 심사 통과 |
| reject  | 심사 거절 |
| pre-transfer | 처리 중 |
| wallet-transfer | 송금 완료 |
| wallet-reject   | 지갑 거절|
| confirmed      | 블록 확인 완료 |
| confirm-error  | 블록 확인 오류 |
| repealed       | 취소 완료 |

가상 화폐 충전 상태 정의：

|상태|설명|
|--|--|
|unknown|상태 알 수 없음|
|confirming|확인 중|
|confirmed|확인|
|safe|완료|
|orphan| 확인 대기|

요구 응답 예시:

    /* GET /v1/query/deposit-withdraw?currency=xrp&type=deposit&from=5&size=12 */

    {
        
        "status": "ok",
        "data": [
          {
            "id": 1171,
            "type": "deposit",
            "currency": "xrp",
            "tx-hash": "ed03094b84eafbe4bc16e7ef766ee959885ee5bcb265872baaa9c64e1cf86c2b",
            "amount": 7.457467,
            "address": "rae93V8d2mdoUQHwBDBdM4NHCMehRJAsbm",
            "address-tag": "100040",
            "fee": 0,
            "state": "safe",
            "created-at": 1510912472199,
            "updated-at": 1511145876575
          },
         ...
        ]
    }
