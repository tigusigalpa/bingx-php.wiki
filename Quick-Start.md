Let's get you trading in 5 minutes. No, really — 5 minutes. ☕

Grab a coffee, follow along, and you'll have your first API call working before it gets cold.

## What You'll Need

- **PHP 8.1+** — we use the good stuff
- **Composer** — you know the drill
- **BingX account** — with API keys (we'll show you how)

## Installation

### Step 1: Add to composer.json

```json
{
    "repositories": [
        {
            "type": "path",
            "url": "packages/bingx-php"
        }
    ]
}
```

### Step 2: Install

```bash
composer require tigusigalpa/bingx-php:*
```

### Step 3: Get Your API Keys

This is the important part. Pay attention!

1. Go to [BingX API Settings](https://bingx.com/en-US/accounts/api)
2. Click "Create API"
3. ⚠️ **STOP!** Save your Secret Key RIGHT NOW — you'll only see it once!
4. Set permissions (start with read-only if you're nervous, that's okay)

### Step 4: Configure (Laravel)

Publish config:
```bash
php artisan vendor:publish --tag=bingx-config
```

Add to `.env`:
```env
BINGX_API_KEY=your_api_key_here
BINGX_API_SECRET=your_secret_key_here
BINGX_BASE_URI=https://open-api.bingx.com
BINGX_SIGNATURE_ENCODING=base64
```

### Step 5: The Moment of Truth

```php
use Bingx;

// First, let's see if we can talk to BingX at all
$time = Bingx::market()->getServerTime();
echo "Server says: {$time['serverTime']}\n";
// If you see a timestamp, we're connected! 🎉

// Now let's check your balance (this needs your API keys)
$balance = Bingx::account()->getBalance();
print_r($balance);
// If you see your balance... congratulations! You're in! 🚀
```

**See your balance?** You're officially a BingX API developer. Tell your mom.

---

## Your First Trade

Okay, deep breath. Let's do this.

### First, What's the Price?

```php
$price = Bingx::market()->getLatestPrice('BTC-USDT');
echo "BTC price: {$price['price']}\n";
```

### Now Let's Actually Trade

```php
// Here we go! Your first real order.
$order = Bingx::trade()->order()
    ->futures()
    ->symbol('BTC-USDT')
    ->buy()              // We're buying
    ->long()             // Betting price goes up
    ->type('LIMIT')      // At a specific price
    ->margin(100)        // $100 on the line
    ->price(50000)       // Buy at $50k
    ->leverage(10)       // 10x leverage (careful!)
    ->stopLossPercent(5) // Always. Use. Stop-losses.
    ->execute();

echo "Order placed: {$order['orderId']}\n";
// You just placed your first order! How does it feel?
```

### How's It Going?

```php
$positions = Bingx::account()->getPositions('BTC-USDT');

foreach ($positions as $pos) {
    echo "You're {$pos['positionSide']}\n";           // LONG or SHORT
    echo "Size: {$pos['positionAmt']} BTC\n";        // How much
    echo "Got in at: {$pos['entryPrice']}\n";        // Your entry
    echo "P&L: {$pos['unrealizedProfit']}\n";        // The important number!
}
// Green number = good. Red number = less good. You'll learn.

### Time to Cash Out

```php
// Take your profits (or cut your losses — no shame in that)
$close = Bingx::trade()->order()
    ->futures()
    ->symbol('BTC-USDT')
    ->sell()             // Opposite of buy
    ->long()             // Closing our long
    ->type('MARKET')     // Get me out NOW
    ->closePosition(true)
    ->execute();

// Position closed. Check your balance. Smile (or learn).
```

---

## Common Tasks

### Get Account Balance

```php
$balance = Bingx::account()->getBalance();
echo "Available: {$balance['availableBalance']} USDT\n";
echo "Total: {$balance['balance']} USDT\n";
```

### Get Market Depth

```php
$depth = Bingx::market()->getDepth('BTC-USDT', 20);

echo "Best Bid: {$depth['bids'][0][0]}\n";
echo "Best Ask: {$depth['asks'][0][0]}\n";
```

### Get Candlesticks

```php
$klines = Bingx::market()->getKlines('BTC-USDT', '1h', 100);

foreach ($klines as $candle) {
    echo "Time: {$candle[0]}, ";
    echo "Open: {$candle[1]}, ";
    echo "High: {$candle[2]}, ";
    echo "Low: {$candle[3]}, ";
    echo "Close: {$candle[4]}\n";
}
```

### Set Leverage

```php
Bingx::trade()->changeLeverage(
    symbol: 'BTC-USDT',
    side: 'BOTH',      // or 'LONG', 'SHORT'
    leverage: 10
);
```

### Get Open Orders

```php
$orders = Bingx::trade()->getOpenOrders('BTC-USDT');

foreach ($orders as $order) {
    echo "Order {$order['orderId']}: ";
    echo "{$order['side']} {$order['origQty']} @ {$order['price']}\n";
}
```

### Cancel Order

```php
Bingx::trade()->cancelOrder(
    symbol: 'BTC-USDT',
    orderId: '123456789'
);
```

---

## API v3 Features

### TWAP Order

```php
// Execute 10 BTC over 1 hour
$twap = Bingx::twap()->buy(
    symbol: 'BTC-USDT',
    quantity: 10.0,
    duration: 3600,
    positionSide: 'LONG'
);
```

### Trailing Stop

```php
$order = Bingx::trade()->order()
    ->futures()
    ->symbol('BTC-USDT')
    ->sell()
    ->long()
    ->type('TRAILING_STOP_MARKET')
    ->activationPrice(52000.0)
    ->callbackRate(2.0)  // Trail 2% behind peak
    ->quantity(1.0)
    ->execute();
```

### Position Risk

```php
$risk = Bingx::account()->getPositionRisk('BTC-USDT');
echo "Liquidation: {$risk['liquidationPrice']}\n";
echo "Margin Ratio: {$risk['marginRatio']}%\n";
```

### Multi-Assets Margin

```php
// Enable portfolio margin
Bingx::trade()->switchMultiAssetsMode(true);

// Check margin
$margin = Bingx::trade()->getMultiAssetsMargin();
```

---

## Pure PHP (No Laravel)

```php
use Tigusigalpa\BingX\BingxClient;
use Tigusigalpa\BingX\Http\BaseHttpClient;

$http = new BaseHttpClient(
    apiKey: 'your_api_key',
    apiSecret: 'your_secret',
    baseUri: 'https://open-api.bingx.com'
);

$bingx = new BingxClient($http);

// Use it
$price = $bingx->market()->getLatestPrice('BTC-USDT');
$balance = $bingx->account()->getBalance();
```

---

## Error Handling

```php
use Tigusigalpa\BingX\Exceptions\{
    ApiException,
    AuthenticationException,
    InsufficientBalanceException,
    RateLimitException
};

try {
    $order = Bingx::trade()->order()
        ->futures()
        ->symbol('BTC-USDT')
        ->buy()
        ->long()
        ->type('MARKET')
        ->margin(1000)
        ->leverage(10)
        ->execute();
        
} catch (InsufficientBalanceException $e) {
    echo "Not enough balance: {$e->getMessage()}\n";
    
} catch (RateLimitException $e) {
    echo "Rate limit hit, wait a bit\n";
    sleep(60);
    
} catch (AuthenticationException $e) {
    echo "Auth failed: {$e->getMessage()}\n";
    
} catch (ApiException $e) {
    echo "API error: {$e->getMessage()}\n";
    echo "Code: {$e->getCode()}\n";
}
```

---

## Next Steps

- [Market Service](Market-Service.md) — All market data methods
- [Trade Service](Trade-Service.md) — Complete trading guide
- [Account Service](Account-Service.md) — Account management
- [API v3 Features](API-v3-Features.md) — New v3 capabilities
- [Examples](Examples.md) — Real-world code samples

---

## Real Talk for Beginners

1. **Start embarrassingly small** — $10 trades. Seriously. Your ego will survive.
2. **Use stop-losses** — Every. Single. Time. The market doesn't care about your hopes.
3. **Leverage is a double-edged sword** — 10x means 10x gains AND 10x losses. Start with 2-3x.
4. **Don't revenge trade** — Lost money? Walk away. Come back tomorrow.
5. **Fees are sneaky** — Trading fees + funding rates = death by a thousand cuts.
6. **Paper trade first** — If you can't make money with fake money, real money won't help.

---

**You made it!** 🎉

You've got the basics. Now go explore the [full documentation](Home.md) and build something awesome.

*Remember: Every pro trader was once a beginner who didn't quit. Keep learning.*
