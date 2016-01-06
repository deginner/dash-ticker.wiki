## About

A ticker service that provides quotes for \<fiat\>/DASH pair(s). Initially only the USD/DASH pair will be supported by combining a ticker service that provides USD/BTC quotes and another that provides BTC/DASH quotes. Extending this to other \<fiat\>/DASH pairs would require a service to provide other \<fiat\>/BTC pairs.

## API

A single route must be implemented under `v1/ticker/USD_DASH` and return data in JSON format. The returned data must contain at a minimum the following fields:

* `bid` (integer representing USD cents)
* `ask` (integer representing USD cents)
* `updatetime` (unix timestamp regarding when this quote was defined)
* `market` set to `USD_DASH`.

In the future this may be extended to list `bid` and `ask` for different transaction sizes, which must then be implemented under `v2/ticker/USD_DASH`.