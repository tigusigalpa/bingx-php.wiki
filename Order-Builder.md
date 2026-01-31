# Order Builder

The `bingx-php` SDK includes a fluent and intuitive `OrderBuilder` that makes it easy to construct complex orders. The builder guides you through the process of creating an order, reducing the chances of errors and making your code more readable.

## Getting Started

To start building an order, you can call the `order()` method on the `TradeService`.

```php
$orderBuilder = Bingx::trade()->order();
```

## Building an Order

The `OrderBuilder` provides a chainable interface for setting the parameters of your order. Here is an example of how to build a limit buy order for futures:

```php
$order = Bingx::trade()->order()
    ->futures() // Specify that this is a futures order
    ->symbol("BTC-USDT")
    ->buy() // Set the side to BUY
    ->long() // Set the position side to LONG
    ->type("LIMIT")
    ->margin(100) // Set the margin to 100 USDT
    ->price(50000) // Set the limit price
    ->leverage(10)
    ->stopLossPercent(5) // Set a 5% stop loss
    ->takeProfitPercent(15) // Set a 15% take profit
    ->execute(); // Execute the order
```

## Available Methods

The `OrderBuilder` provides a wide range of methods for setting order parameters. Here are some of the most common ones:

*   `futures()`: Specifies a futures order.
*   `spot()`: Specifies a spot order.
*   `symbol(string $symbol)`: Sets the trading pair.
*   `buy()`: Sets the order side to BUY.
*   `sell()`: Sets the order side to SELL.
*   `long()`: Sets the position side to LONG (for futures).
*   `short()`: Sets the position side to SHORT (for futures).
*   `type(string $type)`: Sets the order type (e.g., `LIMIT`, `MARKET`, `STOP`).
*   `quantity(float $quantity)`: Sets the order quantity.
*   `margin(float $margin)`: Sets the margin for the order.
*   `price(float $price)`: Sets the limit price for LIMIT orders.
*   `leverage(int $leverage)`: Sets the leverage for the order.
*   `stopLoss(float $price)`: Sets a stop loss at a specific price.
*   `stopLossPercent(float $percent)`: Sets a stop loss as a percentage of the entry price.
*   `takeProfit(float $price)`: Sets a take profit at a specific price.
*   `takeProfitPercent(float $percent)`: Sets a take profit as a percentage of the entry price.
*   `execute()`: Executes the order.
*   `test()`: Tests the order without executing it.


## Example: Spot Market Sell Order

```php
$order = Bingx::trade()->order()
    ->spot()
    ->symbol("BTC-USDT")
    ->sell()
    ->quantity(0.001)
    ->execute();
```
