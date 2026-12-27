# Project guide: johnson.bayesrules

`johnson.bayesrules` is a learnr2 tutorial package with one tutorial per
chapter of *Bayes Rules! An Introduction to Applied Bayesian Modeling*
(1st edition, 2022) by Alicia A. Johnson, Miles Q. Ott, and Mine Dogucu,
covering conjugate priors, grid approximation and Metropolis-Hastings
MCMC, posterior prediction, Bayesian normal, Poisson, negative binomial,
and logistic regression, naive Bayes classification, and multilevel
hierarchical models with **bayesrules**, **rstanarm**, **bayesplot**,
**tidybayes**, and **broom.mixed**.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

## The source

**[*Bayes Rules! An Introduction to Applied Bayesian
Modeling*](https://www.bayesrulesbook.com/)** (1st edition, 2022) by
Alicia A. Johnson, Miles Q. Ott, and Mine Dogucu, accompanied by CRAN
package **[bayesrules](https://cran.r-project.org/package=bayesrules)**.

**License: [CC BY-NC-SA
4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**, as stated in
the online book’s Preface
(<https://www.bayesrulesbook.com/preface.html>). Acknowledge in the last
paragraph of each tutorial’s Summary with:
`Many sentences in this tutorial come from the chapter, used under the book's [CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/).`

Each chapter’s tutorial:

| \# | Directory | Chapter |
|----|----|----|
| 1 | `big-bayesian-picture` | [The Big (Bayesian) Picture](https://www.bayesrulesbook.com/chapter-1.html) |
| 2 | `bayes-rule` | [Bayes’ Rule](https://www.bayesrulesbook.com/chapter-2.html) |
| 3 | `beta-binomial-model` | [The Beta-Binomial Bayesian Model](https://www.bayesrulesbook.com/chapter-3.html) |
| 4 | `balance-and-sequentiality` | [Balance and Sequentiality in Bayesian Analyses](https://www.bayesrulesbook.com/chapter-4.html) |
| 5 | `conjugate-families` | [Conjugate Families](https://www.bayesrulesbook.com/chapter-5.html) |
| 6 | `approximating-posterior` | [Approximating the Posterior](https://www.bayesrulesbook.com/chapter-6.html) |
| 7 | `mcmc-under-the-hood` | [MCMC under the Hood](https://www.bayesrulesbook.com/chapter-7.html) |
| 8 | `posterior-inference` | [Posterior Inference and Prediction](https://www.bayesrulesbook.com/chapter-8.html) |
| 9 | `simple-normal-regression` | [Simple Normal Regression](https://www.bayesrulesbook.com/chapter-9.html) |
| 10 | `evaluating-regression` | [Evaluating Regression Models](https://www.bayesrulesbook.com/chapter-10.html) |
| 11 | `extending-normal-models` | [Extending the Normal Regression Model](https://www.bayesrulesbook.com/chapter-11.html) |
| 12 | `poisson-negbin-regression` | [Poisson and Negative Binomial Regression](https://www.bayesrulesbook.com/chapter-12.html) |
| 13 | `logistic-regression` | [Logistic Regression](https://www.bayesrulesbook.com/chapter-13.html) |
| 14 | `naive-bayes` | [Naive Bayes Classification](https://www.bayesrulesbook.com/chapter-14.html) |
| 15 | `hierarchical-models-intro` | [Hierarchical Models are Exciting](https://www.bayesrulesbook.com/chapter-15.html) |
| 16 | `normal-hierarchical` | [Normal Hierarchical Models without Predictors](https://www.bayesrulesbook.com/chapter-16.html) |
| 17 | `hierarchical-predictors` | [Normal Hierarchical Models with Predictors](https://www.bayesrulesbook.com/chapter-17.html) |
| 18 | `non-normal-hierarchical` | [Non-Normal Hierarchical Regression and Classification](https://www.bayesrulesbook.com/chapter-18.html) |
| 19 | `adding-more-layers` | [Adding More Layers](https://www.bayesrulesbook.com/chapter-19.html) |

## What this package sets

- **Package name:** `johnson.bayesrules` takes lead author Alicia A.
  Johnson’s surname and `bayesrules` from *Bayes Rules!*.
- **Fast MCMC without Stan compilation:** Use **rstanarm**
  (`stan_glm()`, `stan_glmer()`, which ships precompiled Stan models!)
  rather than `rstan` source compilation, with compact settings
  (`chains = 2, iter = 1000, refresh = 0, seed = 84735` and moderate
  subsets on multilevel chapters if needed) so every tutorial renders in
  ~10–25 seconds with zero `cache: true`.
- **Help-page exercises:** each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<dataset_or_function>`);
  Chapters 3 to 19 have none.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.

## Departures from the guide

None.
