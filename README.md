| Question | Short answer | Project |
|---|---|---|
| Do commodities help a Polish 60/40 portfolio? | Yes: 10% in trend following cut max drawdown from 46.5% to 41.1%. | [commodity-sleeve-pl](https://github.com/piotr-malysz/commodity-sleeve-pl) |
| Does a better volatility forecast help trend following? | No: Sharpe 0.60 with GARCH, 0.66 with a slow 60-day average. | [commodity-vol-targeting](https://github.com/piotr-malysz/commodity-vol-targeting) |
| Can ORLEN's refining margin be estimated early? | Yes: US fuel prices give it with half the error of the last published number. | [refining-margins](https://github.com/piotr-malysz/refining-margins) |
| How large can a position be on a report day? | Smaller than the usual rule says: it fails on 12.6% of USDA Grain Stocks days, not 2.5%. | [egarch-x-skewt](https://github.com/piotr-malysz/egarch-x-skewt) |
| When do breakouts in commodity futures work? | Only with the 12-month trend, and they add nothing to momentum. | [commodity-momentum-analysis](https://github.com/piotr-malysz/commodity-momentum-analysis) |
| Is anything left to trade after an EIA report? | Almost nothing: prices move on the day and stop. | [eia-inventory-news](https://github.com/piotr-malysz/eia-inventory-news) |
| Is hedging copper worth it for KGHM? | Yes, and puts gave the cheapest protection of five hedges tested. | [kghm-copper-hedging](https://github.com/piotr-malysz/kghm-copper-hedging) |
| Do losing positions keep losing? | Yes, but less and less: the next month cost another 1.27% in the 1970s, 0.15% in the 2010s. | [commodity-loss-fatigue](https://github.com/piotr-malysz/commodity-loss-fatigue) |
| What is implied volatility in oil and gold good for? | For risk forecasts and position sizes, not for buying puts. | [commodity-implied-vol](https://github.com/piotr-malysz/commodity-implied-vol) |
| Should you lean against crowded positions? | No: it hurt momentum, as crowded markets have gained since 2020. | [ising-commodity-crowding](https://github.com/piotr-malysz/ising-commodity-crowding) |
| Wait until signals agree, or add them up? | Add them up, but the gain is not proven out of sample. | [commodity-signal-score](https://github.com/piotr-malysz/commodity-signal-score) |
| Can tomorrow's high and low be forecast? | Yes, as a range: the 90% interval held on 89.5-91.4% of days. | [commodity-range-forecast](https://github.com/piotr-malysz/commodity-range-forecast) |
| Do price shocks have aftershocks? | Yes, but about a third weaker than GARCH says. | [commodity-aftershocks](https://github.com/piotr-malysz/commodity-aftershocks) |
| Do wars lift tungsten and antimony prices? | Hardly: the largest moves came with China's export controls. | [military-metals-geopolitics](https://github.com/piotr-malysz/military-metals-geopolitics) |
| Does a home battery pay in Poland? | Not at 2026 prices: 836 PLN saved a year, 1,251 PLN lost to ageing. | [rce-home-battery](https://github.com/piotr-malysz/rce-home-battery) |
| Do currency pegs wear out before they break? | No: past swings say nothing that the peg's current state does not. | [fx-peg-breaks](https://github.com/piotr-malysz/fx-peg-breaks) |
| Does default risk jump at some level of debt? | No, but it rises ever faster: 0.9% at leverage 0.5-0.6, 10.3% above 0.9. | [nonlinear-credit-risk](https://github.com/piotr-malysz/nonlinear-credit-risk) |

I build these projects with the help of Claude, an AI model. The data are public and the code is under the MIT licence.
Nothing here is investment advice.
