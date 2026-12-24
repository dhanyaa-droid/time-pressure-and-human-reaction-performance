# Time Pressure and Human Reaction Performance

An exploratory study investigating how time pressure influences human reaction performance through repeated cognitive task sessions.

## Overview

This project explores the relationship between time pressure and human reaction performance using a simple computer based experimental task.

The experiment involves repeated sessions under different time pressure conditions, with reaction times and task outcomes recorded across individual trials.

The primary objective is to examine how changes in available response time may influence:
- Reaction time
- Response accuracy and performance
- Premature responses
- Variability in individual performance across sessions

This is an ongoing, exploratory self study designed to investigate behavioural responses to time constraints using a reproducible, low cost experimental setup.

## Experimental Design

The experiment uses a computer based reaction task with different time pressure conditions.

Data are collected across multiple sessions, with individual trials recorded for subsequent analysis.

### Recorded Variables

The dataset includes:

| Variable | Description |

| Session | Experimental session identifier |
| Condition | Time-pressure condition |
| Trial | Individual trial number |
| Trial start timestamp | Time at which the trial begins |
| Stimulus onset timestamp | Time at which the stimulus appears |
| Response timestamp | Time of participant response |
| Reaction time (ms) | Time between stimulus onset and response |
| Outcome | Recorded trial outcome |
| Premature click count | Number of premature responses |
| Premature click timestamps | Timing of premature responses |
| Deadline (ms) | Response deadline for the trial |
| Stimulus | Stimulus presented |
| Interruption flag | Indicates an interruption |
| Browser focus/visibility | Records browser focus and visibility changes |

## Repository Structure

The repository contains the experimental readings and the materials used to process and visualise the collected data.

- **Readings / Raw Data:** Original experimental observations collected during the sessions.
- **Analysis Scripts:** Code used to process the readings and generate visualisations.
- **Graphs / Visualisations:** Graphical representations of the collected data and analysed variables.

All original experimental readings are retained to preserve data transparency and reproducibility.

## Data Analysis

The collected readings are explored through graphical and statistical analysis.

Visualisations include:
- Reaction time distributions across experimental conditions.
- Comparisons of reaction times between conditions.
- Trial-level performance patterns.
- Variability across sessions.
- Identification of premature responses and potential interruptions.

The analysis is exploratory and intended to identify patterns that may warrant further investigation.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab
- CSV-based experimental data collection

## Current Status

 **Ongoing Project**

The repository currently contains the experimental readings collected so far, along with the analysis code and generated visualisations.

Further data collection and analysis may be undertaken to investigate the consistency of observed patterns across sessions.

No definitive conclusions are drawn at this stage.

## Limitations

- The study currently uses a single participant (self-experimentation).
- The sample size is limited.
- Reaction times may be influenced by factors such as fatigue, attention, device latency and input-device characteristics.
- The experiment is exploratory and does not establish causal or population-level conclusions.

## Research Motivation

Understanding how humans respond under time constraints has applications in cognitive neuroscience, human factors engineering, aviation, and other environments where rapid decision-making is essential.

This project is a small step towards exploring the relationship between cognitive performance and time pressure through behavioural measurements.


This repository is intended for academic and research exploration. Please contact the author before reusing the experimental dataset or associated materials.
