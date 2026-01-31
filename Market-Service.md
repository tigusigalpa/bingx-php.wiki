# Market Service

The `MarketService` provides access to a wide range of market data from the BingX API. This includes information about trading pairs, prices, order books, and historical data.

## Get All Symbols

Fetches a list of all available trading pairs for both spot and futures markets.

**Method:** `getAllSymbols()`

```php
$symbols = Bingx::market()->getAllSymbols();
// Returns: ["spot" => [...], "futures" => [...]]
```

## Get Latest Price

Fetches the latest price for a specific trading pair.

**Method:** `getLatestPrice()`

```php
$price = Bingx::market()->getLatestPrice("BTC-USDT");
// Returns: ["symbol" => "BTC-USDT", "price" => "68000.00"]
```

## Get 24-Hour Ticker

Fetches the 24-hour price change statistics for a trading pair.

**Method:** `get24hrTicker()`

```php
$ticker = Bingx::market()->get24hrTicker("BTC-USDT");
```

## Get Order Book Depth

Fetches the order book for a specific trading pair.

**Method:** `getDepth()`

```php
$depth = Bingx::market()->getDepth("BTC-USDT", 20); // Limit to 20 bids and asks
```

## Get Candlestick Data (K-lines)

Fetches historical candlestick data for a trading pair.

**Method:** `getKlines()`

```php
$klines = Bingx::market()->getKlines(
    symbol: "BTC-USDT",
    interval: "1h",
    limit: 100
);
```

## Get Funding Rate History

Fetches the historical funding rates for a perpetual futures contract.

**Method:** `getFundingRateHistory()`

```php
$fundingRates = Bingx::market()->getFundingRateHistory("BTC-USDT", 100);
```

## Get Mark Price

Fetches the current mark price for a perpetual futures contract.

**Method:** `getMarkPrice()`

```php
$markPrice = Bingx::market()->getMarkPrice("BTC-USDT");
```
