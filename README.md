# Futures Size Box

**How many contracts should I trade?** This free TradingView indicator answers that on your chart, before you place the order.

You choose how many dollars you are ready to lose on one trade. You mark your stop and target. The box shows the number of contracts.

**Example:** risk $500, stop 50 points away on MNQ ($2 per point). One contract can lose $100, so the box shows **5 MNQ**.

## Which version do I need?

| Version | Use it when | You click | Get it on TradingView |
|---|---|---|---|
| **2-Point** | you enter now, at the current price | stop, target | [Open 2-Point](https://www.tradingview.com/script/M5xp1B0q-Futures-Size-Box-2-Point/) |
| **3-Point** | you plan an entry at a price you choose | entry, stop, target | [Open 3-Point](https://www.tradingview.com/script/wSEVrBgO-Futures-Size-Box-3-Point/) |

### 2-Point (example on ES)
![2-Point demo: the entry follows the current price](media/Size_Box_2_Point_ES.gif)

### 3-Point (example on NQ)
![3-Point demo: the entry stays where you put it](media/Size_Box_3_Point_NQ.gif)

## How to use
1. Open a TradingView link above and add the indicator to a futures chart. (Or copy a `.pine` file from here into TradingView's Pine Editor and click **Add to chart**.)
2. Click the points it asks for.
3. In the settings, change **Risk $ per trade** to your own amount. The default of 500 is only an example.
4. To adjust, click the indicator once, then drag the stop or target (3-Point: the entry too).
5. For a new trade, open the indicator menu **More (…)** and choose **Reset points**.

## How to read the box
`12 MES / 1 ES · risk $500 · stop 32 ticks · 2.6R`

- **12 MES / 1 ES:** trade 12 micro contracts **or** 1 mini contract, not both.
- **risk $500:** your chosen maximum loss.
- **stop 32 ticks:** distance from entry to stop. A tick is the smallest price move.
- **2.6R:** the target pays 2.6 times what the stop would lose.
- Grey area = risk. Teal area = target.
- `1 MNQ = $640 > risk $500` means even one contract is too big for your risk.

## Good to know
- The number is always rounded down, so the planned loss at your stop stays within your setting.
- Fees and slippage are not included, so a real loss can be larger.
- Built-in contract values: NQ/MNQ, ES/MES, YM/MYM, RTY/M2K, CL/MCL, NG/QG, RB, HO, GC/MGC, SI/SIL, HG/MHG. Other futures use TradingView's own value.
- If you see `CHECK $/pt`, check the contract value with your broker before trading.
- It only calculates size. It does not place orders, connect to your account or give buy and sell signals. Not financial advice.

## Questions or ideas
Send me a private message on TradingView: open [my profile](https://www.tradingview.com/u/yngawz/) and click **Message** (you need to be signed in to TradingView). Please never send passwords, login codes or account numbers.

## License
Free and open source under the [Mozilla Public License 2.0](LICENSE).
