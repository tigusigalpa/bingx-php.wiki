Move money around. Deposits, withdrawals, transfers between accounts. Let's keep your funds organized.

---

## 🎯 Overview

The Wallet Service handles:
- **Deposits** — Get deposit addresses, check deposit history
- **Withdrawals** — Withdraw to external wallets
- **Transfers** — Move funds between accounts (Spot ↔ Futures)
- **Balance** — Check wallet balances across accounts

---

## 💰 Check Balances

### Futures Account Balance

```php
$balance = Bingx::account()->getBalance();

echo "Total Balance: {$balance['balance']['balance']}\n";
echo "Available Margin: {$balance['balance']['availableMargin']}\n";
echo "Used Margin: {$balance['balance']['usedMargin']}\n";
echo "Unrealized P&L: {$balance['balance']['unrealizedProfit']}\n";
```

### Spot Account Balance

```php
$spotBalance = Bingx::spotAccount()->getBalance();

foreach ($spotBalance['balances'] as $asset) {
    if ((float) $asset['free'] > 0 || (float) $asset['locked'] > 0) {
        echo "{$asset['asset']}: ";
        echo "Free: {$asset['free']}, ";
        echo "Locked: {$asset['locked']}\n";
    }
}
```

### All Account Balances

```php
$allBalances = Bingx::wallet()->getAccountBalance();

foreach ($allBalances as $account) {
    echo "{$account['accountType']}: {$account['balance']} USDT\n";
}
```

---

## 📥 Deposits

### Get Deposit Address

```php
// Get USDT deposit address (TRC20)
$address = Bingx::wallet()->getDepositAddress('USDT', 'TRC20');

echo "Address: {$address['address']}\n";
echo "Network: {$address['network']}\n";

if (isset($address['tag'])) {
    echo "Memo/Tag: {$address['tag']}\n";  // Required for some coins
}
```

### Supported Networks

```php
// Get available networks for a coin
$networks = Bingx::wallet()->getCoinNetworks('USDT');

foreach ($networks as $network) {
    echo "{$network['network']}: ";
    echo "Min deposit: {$network['minDeposit']}, ";
    echo "Confirmations: {$network['minConfirm']}\n";
}
```

### Deposit History

```php
// Get recent deposits
$deposits = Bingx::wallet()->getDepositHistory(
    coin: 'USDT',
    limit: 50
);

foreach ($deposits as $deposit) {
    $status = match($deposit['status']) {
        0 => '⏳ Pending',
        1 => '✅ Success',
        6 => '❌ Failed',
        default => '❓ Unknown'
    };
    
    echo "{$status} {$deposit['amount']} {$deposit['coin']} ";
    echo "({$deposit['network']})\n";
    echo "  TxID: {$deposit['txId']}\n";
}
```

### Check Specific Deposit

```php
// Check if a deposit has arrived
function checkDeposit(string $txId): ?array
{
    $deposits = Bingx::wallet()->getDepositHistory(limit: 100);
    
    foreach ($deposits as $deposit) {
        if ($deposit['txId'] === $txId) {
            return $deposit;
        }
    }
    
    return null;
}

$deposit = checkDeposit('0x123...');
if ($deposit && $deposit['status'] === 1) {
    echo "Deposit confirmed!\n";
}
```

---

## 📤 Withdrawals

### Withdraw Funds

```php
// Withdraw USDT via TRC20
$withdrawal = Bingx::wallet()->withdraw(
    coin: 'USDT',
    address: 'TRC20_ADDRESS_HERE',
    amount: 100.0,
    network: 'TRC20'
);

echo "Withdrawal ID: {$withdrawal['id']}\n";
```

### With Memo/Tag

Some coins (XRP, XLM, etc.) require a memo or tag:

```php
$withdrawal = Bingx::wallet()->withdraw(
    coin: 'XRP',
    address: 'rXRP_ADDRESS_HERE',
    amount: 50.0,
    network: 'XRP',
    tag: '12345678'  // Required for XRP
);
```

### Withdrawal Limits

```php
// Check withdrawal limits and fees
$info = Bingx::wallet()->getWithdrawInfo('USDT', 'TRC20');

echo "Min withdrawal: {$info['minWithdraw']}\n";
echo "Max withdrawal: {$info['maxWithdraw']}\n";
echo "Fee: {$info['withdrawFee']}\n";
echo "Available: {$info['available']}\n";
```

### Withdrawal History

```php
$withdrawals = Bingx::wallet()->getWithdrawHistory(
    coin: 'USDT',
    limit: 50
);

foreach ($withdrawals as $w) {
    $status = match($w['status']) {
        0 => '⏳ Email sent',
        1 => '⏳ Cancelled',
        2 => '⏳ Awaiting approval',
        3 => '❌ Rejected',
        4 => '⏳ Processing',
        5 => '❌ Failed',
        6 => '✅ Completed',
        default => '❓ Unknown'
    };
    
    echo "{$status} {$w['amount']} {$w['coin']} → {$w['address']}\n";
}
```

---

## 🔄 Internal Transfers

Move funds between your BingX accounts instantly and for free.

### Spot → Futures

```php
// Transfer 1000 USDT from Spot to Futures
$transfer = Bingx::wallet()->transfer(
    asset: 'USDT',
    amount: 1000.0,
    fromAccount: 'SPOT',
    toAccount: 'USDT_FUTURES'
);

echo "Transfer ID: {$transfer['tranId']}\n";
```

### Futures → Spot

```php
// Transfer profits back to Spot
$transfer = Bingx::wallet()->transfer(
    asset: 'USDT',
    amount: 500.0,
    fromAccount: 'USDT_FUTURES',
    toAccount: 'SPOT'
);
```

### Account Types

| Type | Description |
|------|-------------|
| `SPOT` | Spot trading account |
| `USDT_FUTURES` | USDT-M Futures account |
| `COIN_FUTURES` | Coin-M Futures account |
| `FUNDING` | Funding/Wallet account |

### Transfer History

```php
$transfers = Bingx::wallet()->getTransferHistory(
    startTime: strtotime('-7 days') * 1000,
    limit: 100
);

foreach ($transfers as $t) {
    echo "{$t['amount']} {$t['asset']}: ";
    echo "{$t['fromAccount']} → {$t['toAccount']}\n";
}
```

### Auto-Transfer on Low Balance

```php
function ensureFuturesBalance(float $minBalance): void
{
    $futuresBalance = Bingx::account()->getBalance();
    $available = (float) $futuresBalance['balance']['availableMargin'];
    
    if ($available < $minBalance) {
        $needed = $minBalance - $available + 100;  // Extra buffer
        
        // Check spot balance
        $spotBalance = Bingx::spotAccount()->getBalance();
        $spotUsdt = 0;
        
        foreach ($spotBalance['balances'] as $asset) {
            if ($asset['asset'] === 'USDT') {
                $spotUsdt = (float) $asset['free'];
                break;
            }
        }
        
        if ($spotUsdt >= $needed) {
            Bingx::wallet()->transfer(
                asset: 'USDT',
                amount: $needed,
                fromAccount: 'SPOT',
                toAccount: 'USDT_FUTURES'
            );
            
            echo "Transferred {$needed} USDT to Futures\n";
        } else {
            echo "Insufficient Spot balance for transfer\n";
        }
    }
}

// Ensure at least $500 in Futures
ensureFuturesBalance(500);
```

---

## 📊 Asset Overview

### Get All Assets

```php
$assets = Bingx::wallet()->getAllAssets();

foreach ($assets as $asset) {
    echo "{$asset['coin']}: ";
    echo "Total: {$asset['total']}, ";
    echo "Available: {$asset['available']}, ";
    echo "In Order: {$asset['inOrder']}\n";
}
```

### Portfolio Summary

```php
function getPortfolioSummary(): array
{
    $summary = [
        'spot' => 0,
        'futures' => 0,
        'total' => 0,
        'assets' => []
    ];
    
    // Spot balance
    $spotBalance = Bingx::spotAccount()->getBalance();
    foreach ($spotBalance['balances'] as $asset) {
        $value = (float) $asset['free'] + (float) $asset['locked'];
        if ($value > 0) {
            $summary['assets'][$asset['asset']] = [
                'spot' => $value,
                'futures' => 0
            ];
            // Convert to USDT (simplified - you'd need price data)
            if ($asset['asset'] === 'USDT') {
                $summary['spot'] += $value;
            }
        }
    }
    
    // Futures balance
    $futuresBalance = Bingx::account()->getBalance();
    $summary['futures'] = (float) $futuresBalance['balance']['balance'];
    
    $summary['total'] = $summary['spot'] + $summary['futures'];
    
    return $summary;
}

$portfolio = getPortfolioSummary();
echo "Spot: \${$portfolio['spot']}\n";
echo "Futures: \${$portfolio['futures']}\n";
echo "Total: \${$portfolio['total']}\n";
```

---

## 🔐 Security Best Practices

### Whitelist Addresses

Always whitelist withdrawal addresses in your BingX account settings before using the API.

### Withdrawal Limits

Set daily withdrawal limits in your account settings as an extra safety measure.

### API Permissions

Only enable withdrawal permissions if absolutely necessary:

```php
// Check if withdrawal is enabled
// (You can't check this via API - check your API settings)
```

### Verify Before Withdraw

```php
function safeWithdraw(
    string $coin,
    string $address,
    float $amount,
    string $network
): array {
    // 1. Verify address format (basic check)
    if (strlen($address) < 20) {
        throw new \InvalidArgumentException('Invalid address');
    }
    
    // 2. Check balance
    $info = Bingx::wallet()->getWithdrawInfo($coin, $network);
    if ($amount > (float) $info['available']) {
        throw new \Exception('Insufficient balance');
    }
    
    // 3. Check limits
    if ($amount < (float) $info['minWithdraw']) {
        throw new \Exception("Min withdrawal: {$info['minWithdraw']}");
    }
    
    if ($amount > (float) $info['maxWithdraw']) {
        throw new \Exception("Max withdrawal: {$info['maxWithdraw']}");
    }
    
    // 4. Execute withdrawal
    return Bingx::wallet()->withdraw($coin, $address, $amount, $network);
}
```

---

## 🚨 Error Handling

```php
use Tigusigalpa\BingX\Exceptions\{
    ApiException,
    InsufficientBalanceException
};

try {
    $withdrawal = Bingx::wallet()->withdraw(
        coin: 'USDT',
        address: $address,
        amount: 100.0,
        network: 'TRC20'
    );
} catch (InsufficientBalanceException $e) {
    echo "Not enough balance\n";
} catch (ApiException $e) {
    $code = $e->getCode();
    
    switch ($code) {
        case 'WITHDRAW_DISABLED':
            echo "Withdrawals are disabled\n";
            break;
        case 'ADDRESS_NOT_WHITELISTED':
            echo "Address not in whitelist\n";
            break;
        case 'DAILY_LIMIT_EXCEEDED':
            echo "Daily withdrawal limit reached\n";
            break;
        default:
            echo "Error: {$e->getMessage()}\n";
    }
}
```

---

## ⚡ Quick Reference

### Balances
```php
Bingx::account()->getBalance();           // Futures
Bingx::spotAccount()->getBalance();       // Spot
Bingx::wallet()->getAccountBalance();     // All accounts
```

### Deposits
```php
Bingx::wallet()->getDepositAddress($coin, $network);
Bingx::wallet()->getDepositHistory();
Bingx::wallet()->getCoinNetworks($coin);
```

### Withdrawals
```php
Bingx::wallet()->withdraw($coin, $address, $amount, $network);
Bingx::wallet()->getWithdrawHistory();
Bingx::wallet()->getWithdrawInfo($coin, $network);
```

### Transfers
```php
Bingx::wallet()->transfer($asset, $amount, $from, $to);
Bingx::wallet()->getTransferHistory();
```

---

## ❓ FAQ

**Are internal transfers free?**
Yes! Transfers between your own accounts are instant and free.

**Why can't I withdraw?**
Check: API permissions, whitelist settings, daily limits, 2FA requirements.

**How long do withdrawals take?**
Depends on the network. TRC20 is usually fast (minutes). BTC can take longer.

**Can I cancel a withdrawal?**
Only if it's still in "Email sent" or "Awaiting approval" status.

**What's the difference between Funding and Spot?**
Funding is for deposits/withdrawals. Spot is for trading. Transfer between them as needed.

---

**Need help?** [Open an issue](https://github.com/tigusigalpa/bingx-php/issues)
