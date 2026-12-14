<!--
*** Official DUCO Exchange README
*** by revoxhere, 2021
-->

<a href="https://exchange.duinocoin.com">
  <img src="https://github.com/revoxhere/duco-exchange/blob/master/images/logo.png?raw=true" width="215px" align="right"/>
</a>


<a href="https://duinocoin.com">
  <img src="https://github.com/revoxhere/duino-coin/blob/master/Resources/ducobanner.png?raw=true" width="430px"/>
</a>

## DUCO Exchange source

This repository contains the code for the **fully static** DUCO Exchange located at [https://exchange.duinocoin.com](https://exchange.duinocoin.com).

## License

The DUCO Exchange is distributed under the MIT License. See the `LICENSE` file for more information.

## API Endpoints

- Exchange rates (per 1 DUCO)
  - URL: `https://exchange.duinocoin.com/api/v1/rates`
  - Example GET success response:
    ```json
    {
      "result": {
        "xno": {
          "name": "Nano",
          "listed": true,
          "buy": 0.00005,
          "sell": 0.00002,
          "min_sell": 500,
          "liquidity": "LOW",
          "quickexchange": false,
          "coingecko_id": "nano",
          "address": { "validator": "NANO" },
          "notice": ""
        },
        "rvn": {
          "name": "Ravencoin",
          "listed": true,
          "buy": 0.024,
          "sell": 0,
          "liquidity": "NO",
          "quickexchange": false,
          "coingecko_id": "ravencoin",
          "address": { "prefix": "R", "length": 34 },
          "notice": ""
        }
      },
      "success": true
    }
    ```
  - This file also drives the exchange page: each entry is a `<coin>/DUCO` pair, keyed by its
    lowercase ticker (letters and digits only), listed in the dropdown in file order.
    - `buy` / `sell`: price of 1 DUCO in the coin. `sell` of `0` makes the pair buy-only.
    - `min_sell`: fewest DUCO a user can sell for the coin (covers the payout's network fee);
      `0` or missing means no minimum.
    - `liquidity`: shown to the user (`NO`, `LOW`, `MEDIUM`, `HIGH`).
    - `name`: name shown in the dropdown.
    - `listed`: `false` keeps the rates but hides the pair from the page.
    - `coingecko_id`: CoinGecko id for the USD estimate, or `null` to show none.
    - `address`: wallet address check, either `{ "validator": "<currency>" }` for
      `wallet-address-validator`, or `{ "prefix": "...", "length": n }` (either part optional).
      `null` accepts any non-empty address.
    - `notice`: plain text shown under the dropdown when the pair is selected, or `""`.
  - Adding a pair: add its entry here and its icon as `images/<coin>.png`
    (`images/question_mark.png` is shown until then). The master server's
    `exchange_request` endpoint must also accept the coin.
- Exchange request
  - URL: `https://server.duinocoin.com/exchange_request/?username=<username>&password=<password>&email=<email>&type=<ex_type>&amount=<amount>&coin=<coin>&address=<address>`
  - Example GET success response:
    ```json
    {
      "result": "Your exchange request has been successfully submited",
      "success": true
    }
    ```
    
<hr>

Website Link: [https://wallet.duinocoin.com](https://wallet.duinocoin.com)
