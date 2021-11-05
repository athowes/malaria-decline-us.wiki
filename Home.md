## Links

* https://www.who.int/news/item/23-08-2019-malaria-eradication

## Challenges

Challenges with this data include:

* Combination of categorical and numeric data
  * Quickest option is to convert numeric data into categorical, but this results in loss of information (and maybe loss of signal)
  * Desire to squeeze as much useful information from the data as possible
* Irregularly distributed data over time
  * Data is available for some years (and some runs of years) but not others
* Small (often very small) outcome numbers (e.g. 0 or 1 total deaths)

## Notes

* Cyclical patterns in malaria mortality
* Mortality categories used by Alex are: 0-20, 20.1-50, 50.1-100, 100.1-200 and >200.1
* Malaria ends in the 1950s, but stays longer in some places than others (there is spatial heterogeneity)
* The primary interest in this analysis is the effect of the covariates, not the mortality numbers themselves per say
* The above point is quite helpful since prediction of the mortality from multinomial probabilities doesn't seem obvious. For example suppose we have probabilities of being in the five categories above, then would that represent a kind of discretised posterior? From that, the midpoint of each category could be taken and multiplied by the probabilities to get an expectation
* The report `src/numeric-categorical-example` gives an example of the "correct" (I think) way to model a combination of numeric and categorical data: use a parameter for the true value of the categorical data, which you place a (uniform?) prior on to constrain it to the category it is in. This adds quite a lot of parameters though (but they are quite constrained hopefully)

## Resources

* [Model building and assessment of the impact of covariates for disease prevalence mapping in low-resource
settings: to explain and to predict](https://royalsocietypublishing.org/doi/pdf/10.1098/rsif.2021.0104)
* https://becarioprecario.bitbucket.io/inla-gitbook/ch-mixed.html#clinear-fixed-effect
* [Nonparametric Causal Feature Selection for Spatiotemporal Risk Mapping of Malaria Incidence in Madagascar](https://arxiv.org/abs/2001.07745)
* [Gaussian Processes for Independence Tests with Non-iid Data in Causal Inference](https://dl.acm.org/doi/10.1145/2806892)
* [Causal Inference Using Graphical Models with the R Package `pcalg`](https://www.jstatsoft.org/article/view/v047i11)