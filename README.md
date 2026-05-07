# Usability Engineering Survey Analysis

This repository contains the Jupyter Notebook and supporting analysis files for a usability engineering coursework project investigating user experiences during online checkout processes on laptop and desktop platforms.

## Project Overview

The analysis explores survey responses related to:

* Online checkout satisfaction
* UI latency
* Checkout usability
* Form entry experience
* Delivery option selection
* Website familiarity
* Account and guest checkout behaviour

The project includes:

* Data preprocessing
* Categorical normalization
* Likert-scale encoding
* Text preprocessing and trigram analysis
* Exploratory Data Analysis (EDA)
* Statistical hypothesis testing
* Visualization

## Research Question

> Does experiencing UI latency significantly affect user satisfaction during the online checkout process?

## Statistical Methods

The following statistical methods were used:

* Descriptive statistics
* Shapiro–Wilk normality test
* Mann–Whitney U test

The Mann–Whitney U test was selected because:

* the dependent variable was ordinal (Likert scale)
* the data violated normality assumptions
* the comparison involved two independent groups


## Notes

The dataset was preprocessed to:

* standardize categorical responses
* encode Likert-scale responses numerically
* clean and tokenize free-text responses
* generate trigram frequency analysis for qualitative usability insights

