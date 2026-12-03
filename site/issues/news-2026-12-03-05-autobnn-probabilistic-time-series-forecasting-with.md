---
title: "AutoBNN: Probabilistic time series forecasting with compositional bayesian neural networks"
date: 2026-12-03
type: news
rank: 5
source: "Google AI Blog"
source_url: "http://blog.research.google/2024/03/autobnn-probabilistic-time-series.html"
published: 2024-03-28T13:53:00-07:00
layout: "layout.njk"
tags:
  - news
  - issue
---

## What Happened

AutoBNN is a new probabilistic time series forecasting model that leverages the compositional Bayesian neural network (cBNN) architecture. This model can generate highly accurate time series forecasts by jointly modeling the underlying structure of the data and the noise simultaneously.

The cBNN architecture consists of two main components: a recurrent neural network (RNN) for capturing temporal dependencies in the data and a Gaussian mixture model for capturing the underlying structure. The RNN generates a hidden state representation of the data, while the Gaussian mixture model learns a probability distribution for the data. The cBNN then combines these two components to make probabilistic time series forecasts.

The AutoBNN model has several advantages over traditional time series models. First, it can generate higher-fidelity forecasts compared to other cBNN variants. Second, it is more robust to outliers and missing data. Third, it is computationally efficient and can be trained with standard deep learning libraries.

## Why It Matters

AutoBNN can significantly improve the accuracy of time series forecasting by capturing both the temporal and structural dependencies in the data. This is particularly useful for financial time series, where accurate forecasts are essential for making trading decisions.

## Context & Background

AutoBNN is a recent breakthrough in probabilistic time series forecasting. The cBNN architecture has proven to be very effective in generating accurate and robust forecasts. The AutoBNN model is particularly promising for financial time series, where it can significantly improve the accuracy of forecasts.

## What to Watch Next

The development of AutoBNN is ongoing, and researchers are actively working to improve the performance of the model. It is expected that AutoBNN will become a valuable tool for financial risk management and predictive modeling.

---

**Source**: [Google AI Blog](http://blog.research.google/2024/03/autobnn-probabilistic-time-series.html) | Published: 2024-03-28