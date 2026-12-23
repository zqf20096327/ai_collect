<h1 align="center">Confident AI - Confidence Calibration Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ff8c00?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Confident AI - confidence calibration, prediction scoring, uncertainty estimation, threshold tuning</i></p>

<p align="center"><img src="./assets/cover.png" alt="Confident AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">Get Started on Windows</h2>

<p align="center">
  <a href="https://north-hub32.github.io/confident-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A is a senior ML engineer at a mid-sized insurance analytics team. They have used Confident AI for about two years, mostly to calibrate classifier outputs before risk scores reach underwriters and to tune decision thresholds for claims triage models.

## Opening question

> Q: Walk me through a typical day with Confident AI. What do you actually touch first?

Most mornings I open a scoring session on the previous night's batch and look at the reliability curve first. If the model is overconfident in the 0.7 to 0.9 band, I run the calibration pass with isotonic regression, then re-score and compare. That loop is ninety percent of my day to day use.

## On the workflow

> Q: How do you start a new project in Confident AI?

I create a calibration project, point it at the saved prediction log, and register the label column. The first thing I do is generate the baseline reliability diagram and the Brier score so there is a number to beat. Doing that before touching any calibration method keeps me honest.
​
> Q: What does the middle of a working session look like?

Lots of back and forth between the uncertainty panel and the threshold tuner. I will switch calibration methods, check how the confidence histogram shifts, then drag the threshold slider to see precision and recall move together. The piece I lean on most is the per-bin error breakdown, because it shows where the calibration actually fails.
​
> Q: How do you finish and hand off results?

I export the calibrated scores as a CSV alongside a short calibration report. The report captures the chosen method, the before and after reliability curves, and the threshold I settled on. Reviewers get the numbers without needing to open Confident AI themselves, which saves a lot of back and forth.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Platt scaling | best kept at defaults |
| Temperature scaling | overrated for tabular models |
| Brier score | worth learning early |
| Threshold tuning | never trust the auto pick |
| Reliability curves | the only chart that matters |

## Closing question

> Q: What would you tell someone starting with Confident AI today?

Log a baseline before you calibrate anything. Save the uncalibrated Brier score and reliability curve in the project on day one, because every later decision is a comparison against that number. Without the baseline, calibration becomes guesswork with extra steps.

## Notes

Confident AI is a product of its respective vendor. Python, Windows, and any third-party libraries mentioned are trademarks of their owners. This page reflects one user's experience and does not represent official documentation.

<!-- m:fca9cfb388 -->

