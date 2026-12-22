
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# Bayes Rules! Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/johnson.bayesrules/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/johnson.bayesrules/actions)
<!-- badges: end -->

Package website:
<https://learnr2-tutorials.github.io/johnson.bayesrules/>

## About this package

**johnson.bayesrules** is a collection of tutorials, one per chapter,
accompanying [*Bayes Rules! An Introduction to Applied Bayesian
Modeling*](https://www.bayesrulesbook.com/) (1st edition) by Alicia A.
Johnson, Miles Q. Ott, and Mine Dogucu. Students work through each
chapter’s Bayesian analyses in R with **bayesrules**, **rstanarm**,
**bayesplot**, and **tidybayes**, using AI to build an analysis in their
own Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**.

## Installation

``` r
remotes::install_github("learnr2-tutorials/johnson.bayesrules", dependencies = TRUE)
```

## Suggested paths

- **Full Bayesian sequence:** Tutorials 1 through 19 across Unit 1
  (Bayesian Foundations, 1–8), Unit 2 (Posterior Simulation &
  Regression/Classification, 9–14), and Unit 3 (Hierarchical Bayesian
  Models, 15–19).
- **Bayesian foundations & MCMC:** Tutorials 1 through 8 for
  prior-to-posterior intuition, conjugate families, grid approximation,
  Metropolis-Hastings, and posterior prediction.
- **Applied Bayesian regression & multilevel models:** Tutorials 9
  through 19 for generalized linear and hierarchical models with
  **rstanarm**.

## Tutorials

    learnr2::run_tutorial(name = "big-bayesian-picture",
                         package = "johnson.bayesrules")

- *The Big (Bayesian) Picture* (“big-bayesian-picture”). Chapter 1.
- *Bayes’ Rule* (“bayes-rule”). Chapter 2.
- *The Beta-Binomial Bayesian Model* (“beta-binomial-model”). Chapter 3.
- *Balance and Sequentiality in Bayesian Analyses*
  (“balance-and-sequentiality”). Chapter 4.
- *Conjugate Families* (“conjugate-families”). Chapter 5.
- *Approximating the Posterior* (“approximating-posterior”). Chapter 6.
- *MCMC under the Hood* (“mcmc-under-the-hood”). Chapter 7.
- *Posterior Inference and Prediction* (“posterior-inference”). Chapter
  8.
- *Simple Normal Regression* (“simple-normal-regression”). Chapter 9.
- *Evaluating Regression Models* (“evaluating-regression”). Chapter 10.
- *Extending the Normal Regression Model* (“extending-normal-models”).
  Chapter 11.
- *Poisson and Negative Binomial Regression*
  (“poisson-negbin-regression”). Chapter 12.
- *Logistic Regression* (“logistic-regression”). Chapter 13.
- *Naive Bayes Classification* (“naive-bayes”). Chapter 14.
- *Hierarchical Models are Exciting* (“hierarchical-models-intro”).
  Chapter 15.
- *Normal Hierarchical Models without Predictors*
  (“normal-hierarchical”). Chapter 16.
- *Normal Hierarchical Models with Predictors*
  (“hierarchical-predictors”). Chapter 17.
- *Non-Normal Hierarchical Regression and Classification*
  (“non-normal-hierarchical”). Chapter 18.
- *Adding More Layers* (“adding-more-layers”). Chapter 19.
