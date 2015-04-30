> Welcome to the time-series-models-ARIMA wiki!

> The autoregressive (AR) model represents that current situation of time series is a multiple regression of past data correlated with itself as explanatory variable. It is used to predict the economic phenomena greatly influenced by its own historical factors such as yield of natural resources. Similarly, the Moving-average (MA) model is a linear regression of current series with current and past errors as the explanatory variables. The errors have zero mean and constant variances over time which called “White noise”. The autoregressive moving-average (ARMA) model is an integration of AR and MA models with separate parameters. Further, Box and Jenkins (1970) name autoregressive integrated moving average model which is just like an upgraded version of ARMA model by adding the differencing terms.

> There is an automatic ARIMA algorithm in R package.
> By running auto.arima() function in forecast package, we can fit the best ARIMA model.
> However, I found that auto.arima was not always the best model because sometimes its estimates of parameters were not significant, which suggested that we could not use the model to fit the data. 

> Therefore, I try other alternative methods to fit ARIMA model.
 