Things will go wrong. Here's how to handle it gracefully.

---

## 🎯 Exception Types

The SDK provides specific exception classes for different error scenarios:

```php
use Tigusigalpa\BingX\Exceptions\{
    BingxException,           // Base exception
    ApiException,             // General API errors
    AuthenticationException,  // Invalid API key/signature
    RateLimitException,       // Too many requests
    InsufficientBalanceException  // Not enough margin
};
```

---

## 📋 Basic Error Handling

### The Simple Way

```php
try {
    $order = Bingx::trade()->createOrder([
        'symbol' => 'BTC-USDT',
        'side' => 'BUY',
        'type' => 'MARKET',
        'quantity' => 0.001
    ]);
    
    echo "Order placed: {$order['orderId']}\n";
    
} catch (\Exception $e) {
    echo "Something went wrong: {$e->getMessage()}\n";
}
```

### The Proper Way

```php
use Tigusigalpa\BingX\Exceptions\{
    ApiException,
    AuthenticationException,
    RateLimitException,
    InsufficientBalanceException
};

try {
    $order = Bingx::trade()->createOrder([...]);
    
} catch (AuthenticationException $e) {
    // API key or signature problem
    $this->logError('Auth failed', $e);
    $this->notifyAdmin('Check API credentials!');
    
} catch (RateLimitException $e) {
    // Too many requests - wait and retry
    $this->logWarning('Rate limited', $e);
    sleep(1);
    // Retry logic here
    
} catch (InsufficientBalanceException $e) {
    // Not enough money
    $this->logWarning('Insufficient balance', $e);
    $this->notifyUser('Add funds to continue trading');
    
} catch (ApiException $e) {
    // Other API errors
    $this->logError("API error: {$e->getCode()}", $e);
    
} catch (\Exception $e) {
    // Unexpected errors
    $this->logError('Unexpected error', $e);
}
```

---

## 🔍 Exception Details

All BingX exceptions provide extra context:

```php
try {
    $order = Bingx::trade()->createOrder([...]);
} catch (ApiException $e) {
    echo "Message: {$e->getMessage()}\n";
    echo "Code: {$e->getCode()}\n";
    
    // Get the raw API response
    $response = $e->getResponse();
    print_r($response);
}
```

---

## 🚨 Common Errors & Solutions

### Authentication Errors (100001-100004)

**Error:** `Invalid API key` or `Signature verification failed`

**Causes:**
- Typo in API key or secret
- Wrong signature encoding
- Clock out of sync

**Solutions:**

```php
// 1. Check your credentials
echo "Key length: " . strlen(config('bingx.api_key')) . "\n";
echo "Secret length: " . strlen(config('bingx.api_secret')) . "\n";

// 2. Test with server time
$serverTime = Bingx::market()->getServerTime();
$localTime = time() * 1000;
$diff = abs($serverTime['serverTime'] - $localTime);
echo "Time diff: {$diff}ms\n";  // Should be < 5000ms

// 3. Try different signature encoding
// In .env: BINGX_SIGNATURE_ENCODING=hex (or base64)
```

### Rate Limit Errors (100005)

**Error:** `Request rate limit exceeded`

**Solution:** Implement retry with backoff

```php
function executeWithRetry(callable $operation, int $maxRetries = 3): mixed
{
    $attempt = 0;
    
    while ($attempt < $maxRetries) {
        try {
            return $operation();
        } catch (RateLimitException $e) {
            $attempt++;
            $waitTime = pow(2, $attempt);  // Exponential backoff
            
            echo "Rate limited. Waiting {$waitTime}s...\n";
            sleep($waitTime);
        }
    }
    
    throw new \Exception("Max retries exceeded");
}

// Usage
$result = executeWithRetry(function() {
    return Bingx::trade()->createOrder([...]);
});
```

### Insufficient Balance (200001)

**Error:** `Insufficient balance`

**Solution:** Check balance before trading

```php
function canAffordTrade(float $marginNeeded): bool
{
    $balance = Bingx::account()->getBalance();
    $available = (float) $balance['balance']['availableMargin'];
    
    return $available >= $marginNeeded;
}

// Usage
$marginNeeded = 100;

if (!canAffordTrade($marginNeeded)) {
    echo "Not enough margin. Need: {$marginNeeded}\n";
    return;
}

$order = Bingx::trade()->order()
    ->margin($marginNeeded)
    ->execute();
```

### Invalid Parameter Errors

**Error:** `Invalid symbol` or `Invalid quantity`

**Solution:** Validate before sending

```php
function validateOrder(string $symbol, float $quantity): void
{
    // Get contract info
    $info = Bingx::market()->getContractInfo($symbol);
    
    if (!$info) {
        throw new \InvalidArgumentException("Invalid symbol: {$symbol}");
    }
    
    $minQty = (float) $info['minQty'];
    $maxQty = (float) $info['maxQty'];
    $stepSize = (float) $info['stepSize'];
    
    if ($quantity < $minQty) {
        throw new \InvalidArgumentException("Quantity too small. Min: {$minQty}");
    }
    
    if ($quantity > $maxQty) {
        throw new \InvalidArgumentException("Quantity too large. Max: {$maxQty}");
    }
    
    // Check step size
    $remainder = fmod($quantity, $stepSize);
    if ($remainder > 0.00000001) {
        throw new \InvalidArgumentException("Invalid step size. Use multiples of {$stepSize}");
    }
}
```

### Order Rejected

**Error:** `Order would trigger immediately` or `Position side does not match`

**Solutions:**

```php
// 1. Check position mode
$mode = Bingx::account()->getPositionMode();
echo "Hedge mode: " . ($mode['dualSidePosition'] ? 'Yes' : 'No') . "\n";

// 2. For stop orders, ensure price is valid
$currentPrice = Bingx::market()->getLatestPrice('BTC-USDT')['price'];

// Stop loss for LONG must be BELOW current price
$stopPrice = $currentPrice * 0.95;  // 5% below

// Take profit for LONG must be ABOVE current price
$takeProfitPrice = $currentPrice * 1.10;  // 10% above
```

---

## 🔄 Retry Strategies

### Simple Retry

```php
function retry(callable $fn, int $times = 3, int $sleep = 1): mixed
{
    $lastException = null;
    
    for ($i = 0; $i < $times; $i++) {
        try {
            return $fn();
        } catch (\Exception $e) {
            $lastException = $e;
            sleep($sleep);
        }
    }
    
    throw $lastException;
}

$order = retry(fn() => Bingx::trade()->createOrder([...]));
```

### Exponential Backoff

```php
function retryWithBackoff(
    callable $fn,
    int $maxAttempts = 5,
    int $baseDelay = 1
): mixed {
    $attempt = 0;
    
    while (true) {
        try {
            return $fn();
        } catch (RateLimitException $e) {
            $attempt++;
            
            if ($attempt >= $maxAttempts) {
                throw $e;
            }
            
            $delay = $baseDelay * pow(2, $attempt - 1);
            $delay = min($delay, 60);  // Max 60 seconds
            
            sleep($delay);
        }
    }
}
```

### Selective Retry

```php
function smartRetry(callable $fn, int $maxAttempts = 3): mixed
{
    $attempt = 0;
    
    while (true) {
        try {
            return $fn();
            
        } catch (RateLimitException $e) {
            // Retry rate limits
            $attempt++;
            if ($attempt >= $maxAttempts) throw $e;
            sleep(pow(2, $attempt));
            
        } catch (AuthenticationException $e) {
            // Don't retry auth errors
            throw $e;
            
        } catch (InsufficientBalanceException $e) {
            // Don't retry balance errors
            throw $e;
            
        } catch (ApiException $e) {
            // Retry other API errors once
            $attempt++;
            if ($attempt >= 2) throw $e;
            sleep(1);
        }
    }
}
```

---

## 📝 Logging Best Practices

### Structured Logging

```php
use Illuminate\Support\Facades\Log;

try {
    $order = Bingx::trade()->createOrder([
        'symbol' => $symbol,
        'side' => $side,
        'type' => $type,
        'quantity' => $quantity
    ]);
    
    Log::info('Order placed', [
        'order_id' => $order['orderId'],
        'symbol' => $symbol,
        'side' => $side,
        'quantity' => $quantity
    ]);
    
} catch (ApiException $e) {
    Log::error('Order failed', [
        'symbol' => $symbol,
        'side' => $side,
        'quantity' => $quantity,
        'error_code' => $e->getCode(),
        'error_message' => $e->getMessage(),
        'response' => $e->getResponse()
    ]);
}
```

### Error Context

```php
class TradingService
{
    private function logError(string $action, \Exception $e, array $context = []): void
    {
        Log::error("Trading error: {$action}", array_merge([
            'exception' => get_class($e),
            'message' => $e->getMessage(),
            'code' => $e->getCode(),
            'file' => $e->getFile(),
            'line' => $e->getLine(),
        ], $context));
    }
    
    public function placeOrder(array $params): ?array
    {
        try {
            return Bingx::trade()->createOrder($params);
        } catch (\Exception $e) {
            $this->logError('placeOrder', $e, ['params' => $params]);
            return null;
        }
    }
}
```

---

## 🚀 Production Error Handling

### Complete Example

```php
<?php

namespace App\Services;

use Bingx;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Cache;
use App\Notifications\TradingAlert;
use Tigusigalpa\BingX\Exceptions\{
    ApiException,
    AuthenticationException,
    RateLimitException,
    InsufficientBalanceException
};

class TradingService
{
    private int $maxRetries = 3;
    private array $retryableErrors = [
        RateLimitException::class,
    ];
    
    public function executeOrder(array $params): ?array
    {
        $attempt = 0;
        $lastException = null;
        
        while ($attempt < $this->maxRetries) {
            try {
                $order = Bingx::trade()->createOrder($params);
                
                $this->logSuccess($order, $params);
                $this->cacheOrder($order);
                
                return $order;
                
            } catch (AuthenticationException $e) {
                $this->handleAuthError($e);
                throw $e;  // Don't retry
                
            } catch (InsufficientBalanceException $e) {
                $this->handleBalanceError($e, $params);
                throw $e;  // Don't retry
                
            } catch (RateLimitException $e) {
                $attempt++;
                $lastException = $e;
                $this->handleRateLimit($e, $attempt);
                
            } catch (ApiException $e) {
                $this->handleApiError($e, $params);
                throw $e;  // Don't retry unknown errors
                
            } catch (\Exception $e) {
                $this->handleUnexpectedError($e, $params);
                throw $e;
            }
        }
        
        throw $lastException ?? new \Exception('Max retries exceeded');
    }
    
    private function handleAuthError(AuthenticationException $e): void
    {
        Log::critical('Authentication failed', [
            'message' => $e->getMessage()
        ]);
        
        // Notify admin immediately
        $this->notifyAdmin('API authentication failed! Check credentials.');
        
        // Disable trading until fixed
        Cache::put('trading_disabled', true, now()->addHour());
    }
    
    private function handleBalanceError(InsufficientBalanceException $e, array $params): void
    {
        Log::warning('Insufficient balance', [
            'required' => $params['margin'] ?? 'unknown',
            'message' => $e->getMessage()
        ]);
        
        $this->notifyUser('Insufficient balance for trade. Please add funds.');
    }
    
    private function handleRateLimit(RateLimitException $e, int $attempt): void
    {
        $waitTime = pow(2, $attempt);
        
        Log::info('Rate limited, waiting', [
            'attempt' => $attempt,
            'wait_seconds' => $waitTime
        ]);
        
        sleep($waitTime);
    }
    
    private function handleApiError(ApiException $e, array $params): void
    {
        Log::error('API error', [
            'code' => $e->getCode(),
            'message' => $e->getMessage(),
            'params' => $params,
            'response' => $e->getResponse()
        ]);
    }
    
    private function handleUnexpectedError(\Exception $e, array $params): void
    {
        Log::critical('Unexpected trading error', [
            'exception' => get_class($e),
            'message' => $e->getMessage(),
            'params' => $params,
            'trace' => $e->getTraceAsString()
        ]);
        
        $this->notifyAdmin("Unexpected error: {$e->getMessage()}");
    }
    
    private function logSuccess(array $order, array $params): void
    {
        Log::info('Order executed', [
            'order_id' => $order['orderId'],
            'symbol' => $params['symbol'],
            'side' => $params['side'],
            'type' => $params['type']
        ]);
    }
    
    private function cacheOrder(array $order): void
    {
        $key = "order:{$order['orderId']}";
        Cache::put($key, $order, now()->addDay());
    }
    
    private function notifyAdmin(string $message): void
    {
        // Implement your notification logic
    }
    
    private function notifyUser(string $message): void
    {
        // Implement your notification logic
    }
}
```

---

## 🔧 Debugging Tips

### Enable Debug Mode

```php
// Log all API requests (development only!)
Bingx::setDebug(true);
```

### Check Raw Response

```php
try {
    $result = Bingx::trade()->createOrder([...]);
} catch (ApiException $e) {
    // See exactly what BingX returned
    print_r($e->getResponse());
}
```

### Validate Before Sending

```php
// Test order without executing
$testResult = Bingx::trade()->createTestOrder([
    'symbol' => 'BTC-USDT',
    'side' => 'BUY',
    'type' => 'MARKET',
    'quantity' => 0.001
]);

// If this succeeds, the real order should too
```

---

## 📚 Error Code Reference

| Code | Meaning | Action |
|------|---------|--------|
| 100001 | Invalid API key | Check credentials |
| 100002 | Signature failed | Check secret & encoding |
| 100003 | Timestamp invalid | Sync server time |
| 100004 | IP not whitelisted | Add IP to whitelist |
| 100005 | Rate limit | Wait and retry |
| 200001 | Insufficient balance | Add funds |
| 200002 | Invalid symbol | Check symbol format |
| 200003 | Invalid quantity | Check min/max/step |
| 200004 | Invalid price | Check price precision |

---

**Need help with a specific error?** [Open an issue](https://github.com/tigusigalpa/bingx-php/issues) with the error code and message.
