# Endowment Forecast Calculator

[View live site](https://keoramets.github.io/endowment-calculator/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

Explore how gifts, investment earnings, inflation and withdrawals affect an endowment from 2026 through 2046.

[![Forecast inputs, summary figures and projected ending balance](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/bf85e342d9e8867324977ae8ba4236f391b25b3c/docs/previews/endowment-calculator.jpg)](https://keoramets.github.io/endowment-calculator/)

## Try it

Change a withdrawal rate while keeping the other assumptions fixed. Compare the ending balance with the default projection, then reset the inputs to run another scenario. The figures are illustrative.

## Implementation

The calculation and presentation live in [index.html](index.html). JavaScript computes the projection, then renders the summary, annual table and Chart.js graphs from the same results. Chart.js loads from a CDN.

## Run locally

From the repository root, run `python -m http.server 8000` with Python 3 and open [localhost:8000](http://localhost:8000/).
