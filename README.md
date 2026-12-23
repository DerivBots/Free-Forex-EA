# Free Forex EA: Install and Test One on MT5

A forex EA (Expert Advisor) is a robot that trades for you inside MetaTrader. This guide shows you where to get a free forex EA, how to install it on MT5, and how to test it on a demo account with virtual money.

<a href="https://provenbinarybot.com/Bot"><img src="images/create-free-deriv-account.svg" alt="Create a free Deriv account" width="340"></a> <a href="https://provenbinarybot.com/ZeroSpread"><img src="images/open-ic-markets-account.svg" alt="Open an IC Markets account" width="340"></a>

<a href="https://provenbinarybot.com/Bot"><img src="images/free-forex-ea.svg" alt="Drawing of a forex EA placing trades on a price chart, next to its settings"></a>

## How to start

1. Open an account with a broker that has MT5: **[Deriv](https://provenbinarybot.com/Bot)** or **[IC Markets](https://provenbinarybot.com/ZeroSpread)**.
2. In your broker account, add a **demo** MT5 account and choose a password for it.
3. Install MetaTrader 5 on your computer and log in with the account number, password and server name from your broker.
4. Add a free EA to a chart and test it with virtual money.

## Free EAs to start with

These come with MetaTrader 5, so you have nothing to download. In MT5, open **Navigator > Expert Advisors**.

| EA | Where to find it | What it does |
|---|---|---|
| **MACD Sample** | Examples > MACD | Trades when the MACD line crosses its signal line |
| **Moving Average** | Examples > Moving Average | Trades when the price crosses its moving average |
| **ExpertMACD** | Advisors | A simple MACD robot with a fixed stop loss and take profit |
| **ExpertMAPSAR** | Advisors | Follows a moving average and moves the stop loss with Parabolic SAR |

They are examples for learning, not ready-made ways to make money.

Want more? The [MQL5 Code Base](https://www.mql5.com/en/code/mt5/experts) has free EAs with open code, so you can see what each one does.

## How to install a forex EA on MT5

1. In MT5, open **File > Open Data Folder**.
2. Open **MQL5 > Experts** and copy your EA file there. MT5 uses files that end in **.ex5** or **.mq5**.
3. In the Navigator, right-click **Expert Advisors** and choose **Refresh**.
4. Drag the EA onto a chart and check its settings.
5. Tick **Allow Algo Trading**, press **OK**, then turn on the **Algo Trading** button at the top.

## Test it before you trust it

- **Use the Strategy Tester first.** Press **Ctrl+R** in MT5 to run the EA on past prices.
- **Then use a demo account** for a few weeks, in quiet and busy markets.
- **Start with the smallest lot size** and always set a stop loss.
- **Be careful with grid and martingale EAs.** They add more trades or bigger trades when the price goes the wrong way, so one bad move can empty an account.
- **Keep "Allow DLL imports" off** unless you know and trust the maker. A DLL file can harm your computer.

Good results in the past do not mean good results later.

## Risk warning

The products offered on the Deriv website are complex derivative products that carry a significant risk of potential loss. CFDs are complex instruments with a high risk of losing money rapidly due to leverage. You should consider whether you understand how these products work and whether you can afford to take the high risk of losing your money.

For adults of legal trading age only. Profit is never guaranteed, and EAs can lose money. Test every EA on a demo account first.

The Deriv and IC Markets links on this page are affiliate links. We may earn money when you sign up or trade. Trading services are offered by these brokers, not by us.
