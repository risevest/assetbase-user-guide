---
description: >-
  Understand what "Estimated Amount" means when placing trades on the Assetbase
  Secondary Market.
---

# 📈 What does "Estimated Amount" mean on the Trading page?

{% hint style="info" %}
**Who this is for**\
For users who want to understand the difference between the Estimated Amount shown and the final settled amount when trading.
{% endhint %}

***

## What is the Estimated Amount?

When you enter a quantity to buy or sell in the **Secondary Market**, Assetbase displays an **Estimated Amount** — the approximate total cost (for a buy) or proceeds (for a sell) based on the current market price at the time you fill in the form.

This estimate is calculated from the current pool price and the quantity you entered.

## Why might the final amount differ?

Assetbase uses an **Automated Market Maker (AMM)** model for secondary market trading. The price is determined by the ratio of assets in the liquidity pool — and this ratio can shift between the moment you enter your quantity and the moment your trade executes.

As a result:

* The **Estimated Amount** shown is an approximation, not a guarantee.
* The actual amount deducted or received is settled at the **real pool price at execution time**.
* For larger trades, the price impact may be more noticeable because buying a larger quantity moves the pool ratio further.

## What about Limit orders?

For **Limit orders**, you set your own price per share. A Limit order is only executed when the market reaches that price, so the settled amount is exactly the price × quantity you specified.

The Estimated Amount concept primarily applies to **Market orders**.

## Summary

| | Market Order | Limit Order |
|---|---|---|
| **Price** | Current pool price at execution | Your specified price |
| **Estimated Amount** | Approximate — may vary slightly | Exact — price × quantity |
| **Execution** | Immediate | When market reaches your price |

{% hint style="warning" %}
For large Market orders, consider splitting into smaller trades to reduce price impact on the pool.
{% endhint %}
