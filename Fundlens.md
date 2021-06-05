## How to use fundlens for fundamental analysis?

<br />

```py
from empyrial import fundlens, Engine

portfolio = Engine(    
                  start_date= "2020-06-09", #optional
                  portfolio= portfolio = ['AAPL', 'TSLA', 'AMD', 'DIS'],
                  weights = [0.3, 0.2, 0.3, 0.2], #optional
                  benchmark = ["SPY"] #optional
)

fundlens(portfolio)
```


- ```start_date``` (optional): the date when you start the analysis

- ```end_date``` (optional): By default ```end_date``` is equal to today's date. You can also set it manually.

- ```portfolio```: define your portfolio by adding tickers in a single list

- ```weights``` (optional): allocation of your portfolio for each asset (e.g: 30% of the capital is on BABA, 20% on RELIANCE.NS...)

- ```benchmark``` (optional): set a benchmark for the analysis

Output:

<div align="center">

  <img src="https://i.ibb.co/QHbY1n3/2021-06-06-01h18-48.png"/>

 </div>