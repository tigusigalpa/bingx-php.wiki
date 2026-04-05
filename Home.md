# BingX PHP SDK Wiki

Hey there, trader! 👋

You've found the complete guide to the BingX PHP SDK. Whether you're automating your first trade or building a sophisticated trading system, you're in the right place.

This library is your bridge to BingX — clean, powerful, and Laravel-friendly. Let's get you making money.

## 🚀 What's New in v2.0

We've been busy! Version 2.0 brings **API v3 support** with features that used to be reserved for the big players:

- **TWAP Orders** — Buy 10 BTC without moving the market? Now you can.
- **Trailing Stops** — Lock in profits while letting winners run. Finally!
- **Multi-Assets Margin** — Your whole portfolio works for you, not just USDT.
- **Position Risk Monitoring** — Know your liquidation price *before* it's too late.
- **One-Click Reversal** — Market flipped? Flip with it. Instantly.
- **Enhanced Market Data** — See what the pros see: OI, funding, best bid/ask.

## 📚 Find What You Need

### Just Getting Started?
- [Installation Guide](Installation-Guide.md)
- [Quick Start](Quick-Start.md)
- [Configuration](Configuration.md)
- [Authentication](Authentication.md)

### The Essentials
- [Market Service](Market-Service.md) — Prices, candles, depth — everything the market tells you
- [Account Service](Account-Service.md) — Your money, your positions, your leverage
- [Trade Service](Trade-Service.md) — The fun part: actually trading
- [Wallet Service](Wallet-Service.md) — Moving money around

### The New Hotness ⭐
- [API v3 Overview](API-v3-Features.md) — Why you should care about v3
- [TWAP Service](TWAP-Service.md) — Trade like the institutions do
- [Advanced Order Types](Advanced-Order-Types.md) — Trailing stops that actually work
- [Multi-Assets Margin](Multi-Assets-Margin.md) — Use everything you've got
- [Risk Management](Risk-Management.md) — Stay in the game longer

### Level Up
- [OrderBuilder](OrderBuilder.md) — Build orders like poetry
- [WebSocket Streaming](WebSocket.md) — Real-time everything
- [Coin-M Futures](Coin-M-Futures.md) — Trade with crypto, not USDT
- [Copy Trading](Copy-Trading.md) — Let the pros do the work
- [Sub-Accounts](Sub-Accounts.md) — Manage multiple accounts like a boss

### When Things Go Wrong (or Right)
- [Migration from v1 to v2](Migration-Guide.md) — Upgrading? We've got you.
- [Error Handling](Error-Handling.md) — What went wrong and how to fix it
- [FAQ](FAQ.md) — Questions everyone asks
- [Examples](Examples.md) — Copy-paste your way to success

## 💡 See It In Action

### What's Bitcoin doing?
```php
$price = Bingx::market()->getLatestPrice('BTC-USDT');
echo "BTC: {$price['price']}";
```

### Let's make some money
```php
$order = Bingx::trade()->order()
    ->futures()
    ->symbol('BTC-USDT')
    ->buy()
    ->long()
    ->type('LIMIT')
    ->margin(100)
    ->price(50000)
    ->leverage(10)
    ->execute();
```

### Buy big without moving the market
```php
$twap = Bingx::twap()->buy(
    symbol: 'BTC-USDT',
    quantity: 10.0,
    duration: 3600,  // 1 hour
    positionSide: 'LONG'
);
```

### Am I about to get liquidated?
```php
$risk = Bingx::account()->getPositionRisk('BTC-USDT');
echo "Liquidation: {$risk['liquidationPrice']}\n";
echo "Margin Ratio: {$risk['marginRatio']}\n";
```

## 🔗 Useful Links

- [GitHub Repository](https://github.com/tigusigalpa/bingx-php)
- [BingX API Documentation](https://bingx-api.github.io/docs-v3/)
- [Report Issues](https://github.com/tigusigalpa/bingx-php/issues)
- [Changelog](https://github.com/tigusigalpa/bingx-php/blob/main/CHANGELOG.md)

## 📞 Stuck? We've Got You

1. **Search this Wiki first** — Seriously, most answers are here
2. **Check GitHub Issues** — You're probably not the first
3. **Start a Discussion** — The community is friendly
4. **Found a bug?** — Tell us! We fix things fast

## 🤝 Want to Help?

We love contributions! Seriously. Whether you:
- Found a bug and fixed it
- Built something cool
- Made the docs clearer
- Wrote an example that helped you

...we want to see it! Check the [Contributing Guide](Contributing.md) and join the party.

---

**Now go make some trades! 🚀**

*P.S. — Remember: the market doesn't care about your feelings. Use stop-losses.*
