# Quick Start

This guide provides a quick overview of how to start using the `bingx-php` SDK. We will cover making your first API call in both a standalone PHP project and a Laravel application.

## Standalone PHP Usage

In a non-Laravel project, you can use the SDK by instantiating the `BingxClient` directly.

```php
<?php

require_once __DIR__ . 

use Tigusigalpa\BingX\BingxClient;

$apiKey = 
$apiSecret = 

$bingx = new BingxClient($apiKey, $apiSecret);

// Get the latest price of BTC-USDT
$priceData = $bingx->market()->getLatestPrice(
);

if (isset($priceData[
])) {
    echo "The latest price of BTC-USDT is: " . $priceData[
];
} else {
    echo "Could not retrieve the price.";
}
```

## Laravel Usage

In a Laravel application, you can use the `Bingx` facade or dependency injection for a more convenient and testable approach.

### Using the Facade

The facade provides a simple, static-like interface to the `BingxClient`.

```php
use Tigusigalpa\BingX\Facades\Bingx;

// Get the account balance
$balance = Bingx::account()->getBalance();

// Create a market buy order for BTC-USDT
$order = Bingx::trade()->futuresLongMarket(
    symbol: 
    margin: 100, // 100 USDT
    leverage: 10
);
```

### Using Dependency Injection

For better code organization and testability, you can inject the `BingxClient` into your controllers or services.

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Tigusigalpa\BingX\BingxClient;

class TradingController extends Controller
{
    private BingxClient $bingx;

    public function __construct(BingxClient $bingx)
    {
        $this->bingx = $bingx;
    }

    public function getBalance()
    {
        $balance = $this->bingx->account()->getBalance();
        return response()->json($balance);
    }
}
```

## Next Steps

Now that you have made your first API call, you are ready to explore the full capabilities of the SDK. Dive into the **[API Reference](https://github.com/tigusigalpa/bingx-php/wiki/API-Reference)** for a complete overview of all available services and methods.
