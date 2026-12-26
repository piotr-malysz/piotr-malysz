# Piotr Małysz

Questions that a commodity portfolio manager has to answer, each tested on public data. The most useful ones come
first. Where an idea failed, the answer says so.

## Start here

| Question | Short answer | Project |
|---|---|---|
| Should a Polish 60/40 portfolio hold commodities? | Yes: 10-20% in trend following, or in a mix of trend and a long-only index. With 10% in trend the worst fall since 2002 was 41.1%, not 46.5%. | [commodity-sleeve-pl](https://github.com/piotr-malysz/commodity-sleeve-pl) |
| Does a better volatility forecast make a better trend portfolio? | No. GARCH forecasts volatility better but reacts too fast: a Sharpe ratio of 0.60 after costs, against 0.66 with a slow 60-day average. | [commodity-vol-targeting](https://github.com/piotr-malysz/commodity-vol-targeting) |
| Can ORLEN's refining margin be known before the company reports it? | Roughly, yes: free US fuel prices give it with half the error of the last published number. | [refining-margins](https://github.com/piotr-malysz/refining-margins) |
| How large can a position be before a bad day costs more than the budget? | Smaller on report days than the usual 60-day rule says. The rule fails on 12.6% of USDA Grain Stocks days instead of 2.5%; a GARCH that knows the calendar fails on 3.1%. | [egarch-x-skewt](https://github.com/piotr-malysz/egarch-x-skewt) |
| When do breakouts in commodity futures work? | Only in the direction of the 12-month trend, and then they add nothing to plain momentum, which had a Sharpe ratio of 0.87 to 2021 and 0.70 since. | [commodity-momentum-analysis](https://github.com/piotr-malysz/commodity-momentum-analysis) |

## More on commodities

| Question | Short answer | Project |
|---|---|---|
| Is anything left to trade after an EIA inventory report? | Almost nothing: prices move on the day and stop. The number itself can be forecast 2-21% better than by the five-year average that every report quotes. | [eia-inventory-news](https://github.com/piotr-malysz/eia-inventory-news) |
| Is hedging copper worth it for KGHM? | Yes. Hedging half of next year's output bought more protection than it cost with all five structures, and puts were the cheapest. | [kghm-copper-hedging](https://github.com/piotr-malysz/kghm-copper-hedging) |
| Do losing positions keep losing? | Yes, but less and less: the month after a large loss cost another 1.27% in the 1970s and 0.15% in the 2010s. | [commodity-loss-fatigue](https://github.com/piotr-malysz/commodity-loss-fatigue) |
| What is the volatility implied by oil and gold options good for? | Forecasting risk and sizing positions: its forecasts beat a model on past prices by 12-19%. Puts bought at that price rarely earned it back. | [commodity-implied-vol](https://github.com/piotr-malysz/commodity-implied-vol) |
| Should a portfolio lean against crowded positions? | No. Crowded markets lost until 2019 and have gained since, so leaning against the crowd hurt momentum. | [ising-commodity-crowding](https://github.com/piotr-malysz/ising-commodity-crowding) |
| Should a book wait until its signals agree, or add them up? | Add them up, but expect little: the gain is not proven in the years kept for the test. Seasonal rules earned nothing there. | [commodity-signal-score](https://github.com/piotr-malysz/commodity-signal-score) |
| Can tomorrow's high and low be forecast? | Yes, as a range: the 90% interval held on 89.5-91.4% of days in every market. Headlines known at the close add nothing. | [commodity-range-forecast](https://github.com/piotr-malysz/commodity-range-forecast) |
| Do extreme price moves leave aftershocks, like earthquakes? | Yes, but about a third weaker than GARCH says. Treating the largest moves as jumps forecasts a little better. | [commodity-aftershocks](https://github.com/piotr-malysz/commodity-aftershocks) |
| Do wars make tungsten and antimony dearer? | Not in a way a buyer could use. The largest moves came with China's export controls. | [military-metals-geopolitics](https://github.com/piotr-malysz/military-metals-geopolitics) |

## Beyond commodity futures

| Question | Short answer | Project |
|---|---|---|
| Does a home battery pay at Poland's quarter-hour power prices? | Not at 2026 prices: it saves 836 PLN a year and ages by 1,251 PLN. | [rce-home-battery](https://github.com/piotr-malysz/rce-home-battery) |
| Do currency pegs wear out before they break? | No. Past swings add nothing to the current state of the peg. | [fx-peg-breaks](https://github.com/piotr-malysz/fx-peg-breaks) |
| Does default risk jump once a company passes some level of debt? | No threshold, but it rises ever faster: 0.9% at a leverage of 0.5-0.6 and 10.3% above 0.9. | [nonlinear-credit-risk](https://github.com/piotr-malysz/nonlinear-credit-risk) |

I build these projects with the help of Claude, an AI model. The data are public and the code is under the MIT licence.
Nothing here is investment advice.
