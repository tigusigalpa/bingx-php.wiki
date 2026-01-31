# Trade Service

The `TradeService` is used for all trading-related operations, such as creating, canceling, and querying orders. It also provides methods for managing your positions and calculating fees.

## Creating Orders

The `TradeService` provides several ways to create orders, from simple market orders to complex batch orders.

**Method:** `createOrder()`

```php
$order = Bingx::trade()->createOrder([
    "symbol" => "BTC-USDT",
    "side" => "BUY",
    "type" => "MARKET",
    "quantity" => 0.001
]);
```

**Method:** `createBatchOrders()`

```php
$orders = Bingx::trade()->createBatchOrders([
    [
        "symbol" => "BTC-USDT",
        "side" => "BUY",
        "type" => "LIMIT",
        "quantity" => 0.001,
        "price" => 50000
    ],
    [
        "symbol" => "ETH-USDT",
        "side" => "SELL",
        "type" => "LIMIT",
        "quantity" => 0.01,
        "price" => 3000
    ]
]);
```

## Canceling Orders

You can cancel a single order, all orders for a symbol, or a batch of orders.

**Method:** `cancelOrder()`

```php
$result = Bingx::trade()->cancelOrder("BTC-USDT", "order-id-123");
```

**Method:** `cancelAllOrders()`

```php
$result = Bingx::trade()->cancelAllOrders("BTC-USDT");
```

## Querying Orders

The `TradeService` provides methods for fetching information about your orders.

**Method:** `getOrder()`

```php
$order = Bingx::trade()->getOrder("BTC-USDT", "order-id-123");
```

**Method:** `getOpenOrders()`

```php
$openOrders = Bingx::trade()->getOpenOrders("BTC-USDT");
```

**Method:** `getOrderHistory()`

```php
$history = Bingx::trade()->getOrderHistory("BTC-USDT", 100);
```

## Get User Trades

Fetches your trade history.

**Method:** `getUserTrades()`

```php
$trades = Bingx::trade()->getUserTrades("BTC-USDT", 100);
```
