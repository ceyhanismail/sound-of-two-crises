# 🎧 The Sound of Two Crises

**Sonifying Germany's economy through the 2008 financial crisis and the COVID-19 pandemic.**

*Mini-project for the course **Auditory Data Science**, M.Sc. Informatics for Natural Sciences, Bielefeld University (2026).*

---

## The question

The 2008 financial crisis and the COVID-19 pandemic both hit the German economy hard, but in very different ways.
**What do the two crises *sound* like, and what does the near-silent labour market tell us about the *Kurzarbeit* (short-time work) policy?**

Instead of only plotting the data, I turned five economic indicators into a layered piece of sound, so the two crises can be *heard* side by side.

## Listen

| Clip | What it covers |
|---|---|
| [`audio/germany_2008.wav`](audio/germany_2008.wav) | 2007–2010: financial crisis |
| [`audio/germany_covid.wav`](audio/germany_covid.wav) | 2019–2022: COVID-19 pandemic |

Each month of data = 0.5 seconds of sound.

![Spectrograms of the two clips](figures/spectrograms_comparison.png)

## Data

Five monthly series, aligned from 2005 to 2022:

| Variable | Source |
|---|---|
| DAX index | Yahoo Finance (`^GDAXI`, via `yfinance`) |
| Unemployment rate | OECD via FRED (`LRHUTTTTDEM156S`) |
| Inflation rate (YoY) | OECD via FRED (`CPALTT01DEM659N`) |
| Energy price (Brent crude) | EIA via FRED (`MCOILBRENTEU`) |
| Search interest: *Kurzarbeit*, *Rezession* | Google Trends (Germany) |

![The two crisis windows compared](figures/crisis_comparison.png)

## Sound design

Every variable gets its own sonic identity, so you can follow each one in the mix:

| Variable | Sound | Idea behind it |
|---|---|---|
| DAX | Melody, 220–880 Hz | The "headline" voice of the economy |
| Unemployment | Granular crowd texture | The human cost, heard as a crowd |
| Energy price | Bass drone, 55–110 Hz | The physical foundation underneath |
| Inflation | Distortion over the whole mix | Inflation erodes the value of everything |
| Search interest | Stereo whisper layer | Public anxiety spreading |
| DAX drop > 10 % in a month | Noise-burst earcon | Crash alarm |

All mappings use **global min/max over 2005–2022**, not per crisis, so the two clips are honestly comparable.

## What you can hear

- **Stock market:** 2008 is a long, deep fall with a slow recovery. COVID is a short, sharp dip and a fast rebound.
- **Unemployment:** the crowd clearly thickens in 2008–09 but stays almost steady during COVID. That is *Kurzarbeit*, made audible.
- **Inflation:** the 2008 mix *cleans up* (disinflation), while the COVID mix grows *harsher* into the 2022 inflation spike.
- **Public attention:** "Kurzarbeit" searches during COVID were about **7× higher** than in 2009.

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook sound_of_two_crises.ipynb
```

## Repository structure

```
├── sound_of_two_crises.ipynb   # full analysis + sonification
├── data/                       # FRED + Google Trends CSVs
├── audio/                      # rendered WAV clips
├── figures/                    # plots and spectrograms
└── requirements.txt
```

## Tools

Python · NumPy · pandas · SciPy (signal filtering) · Matplotlib · soundfile · yfinance

---
*Data: Yahoo Finance; Federal Reserve Bank of St. Louis (FRED); Google Trends. Google Trends values are a relative 0–100 index, used as a proxy for public attention.*
