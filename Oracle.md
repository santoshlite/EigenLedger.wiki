# How to use Oracle to generate predictions

_Disclaimer: Before starting, you can find the code used on this page [here](https://colab.research.google.com/drive/11rMpQqW9Om82wzh71cr5k3vDQSNMZ4V1?usp=sharing#scrollTo=uzdeJrqDBKV7)_

## What is Oracle?

Oracle is a function that can predict the return of all assets in your portfolio and the return of your portfolio for better risk management.

For that, it uses several prediction models:
- [Exponential smoothing](https://en.wikipedia.org/wiki/Exponential_smoothing#:~:text=Exponential%20smoothing%20is%20a%20rule,exponentially%20decreasing%20weights%20over%20time.)  
- [Prophet](https://facebook.github.io/prophet/)
- [Auto-ARIMA](https://www.google.com/search?q=arima&oq=arima&aqs=chrome.0.69i59j0l9.914j0j7&sourceid=chrome&ie=UTF-8) (Autoregressive integrated moving average)  
- [Theta](https://www.statsmodels.org/stable/examples/notebooks/generated/theta-model.html#:~:text=The%20Theta%20model%20of%20Assimakopoulos,to%20produce%20the%20final%20forecast.)     
- [FFT](https://en.wikipedia.org/wiki/Fast_Fourier_transform) (Fast Fourier Transform)
- [Four Theta](https://www.e3s-conferences.org/articles/e3sconf/pdf/2019/10/e3sconf_pe2019_01004.pdf)
- [Naive Drift](https://otexts.com/fpp2/simple-methods.html) 
- [Naive Mean](https://otexts.com/fpp2/simple-methods.html)
- [Naive Seasonal](https://otexts.com/fpp2/simple-methods.html)

Several other models are expected to be added such as Linear Regression, Recurrent Neural Networks...

## How does it work?

1. Define a portfolio through ```Engine()```

```py
from empyrial import oracle, Engine

portfolio = Engine(    
                  start_date= "2020-06-09", 
                  portfolio= ["BABA", "RELIANCE.NS", "KO", "^DJI","^IXIC"], 
                  weights = [0.2, 0.2, 0.2, 0.2, 0.2], 
                  benchmark = ["SPY"] 
)

```

<br />

2. Pass the ```portfolio``` you just defined through the ```oracle function```

```
oracle(portfolio)
```
<br />

Output:

<img src="https://i.ibb.co/WP8nk1m/2021-06-02-22h17-08.png"/>

<br />

## How to read this output?

First, look at the "Assets MAPE" dataframe.

The mean absolute percentage error (MAPE) is the mean or average of the absolute percentage errors of forecasts. So it's an accuracy score that shows how well a model predicted during a given period of time.

Here

<img src="https://i.ibb.co/HpPhT0g/2021-06-02-22h35-31.png"/>







