# FlameSense AI — Project Overview

## 1. Project Introduction

FlameSense AI is an exploratory research and data visualization prototype developed for the **NASA International Space Apps Challenge 2026**, inspired by the challenge **Flame in Freefall**.

The project explores selected NASA research programmes related to combustion in microgravity. It brings together curated research information and interactive data exploration to help users examine and compare relevant research programmes.

## 2. Project Objective

The objective is to make selected microgravity combustion research easier to explore through an interactive interface that organizes programme information, supports filtering and comparison, and presents predefined research insights.

## 3. Key Features

- **Research Explorer:** Browse selected microgravity combustion research programmes.
- **Research Area Filter:** Filter the available records by research area.
- **Data Visualization:** Explore programme information through interactive charts.
- **Programme Comparison:** Compare selected research programmes.
- **Research Insights:** View programme-specific insights generated using predefined rules.

## 4. Research Coverage

The prototype includes selected information relating to three NASA research programmes:

- Burning and Suppression of Solids (BASS)
- Spacecraft Fire Safety (SAFFIRE)
- Advanced Combustion via Microgravity Experiments (ACME)

The information is curated at programme level for exploratory purposes.

## 5. Technology and Implementation

The prototype uses:

- Python
- Gradio
- Interactive data filtering and visualization
- Curated programme-level research information
- Predefined rule-based research insights

## 6. Functional Testing and Validation

Functional testing was conducted to assess selected features and verify the expected behavior of the prototype.

The testing covered:

- Research programme search for BASS, SAFFIRE, and ACME.
- Research area filtering.
- Dynamic result chart.
- Programme comparison.
- Programme-specific research insights.
- Zero-results handling.

The initial test results recorded successful outcomes for the three programme searches and the research area filter. The remaining test cases were marked as pending.

Detailed test cases and recorded outcomes are available in the `testing/functional-test-results.md` file.

## 7. Scope and Limitations

FlameSense AI is an exploratory prototype. Its insights are based on predefined rules and curated information.

The prototype does not include a trained or deployed machine learning model, live NASA data ingestion, fire prediction, or operational fire-risk assessment.

It is intended to support research exploration and information comparison, not to replace scientific analysis or safety assessment.

## 8. Project Context

Developed as part of the NASA International Space Apps Challenge 2026, FlameSense AI provided an opportunity to explore how data organization, visualization, and AI-oriented approaches can support engagement with space-science research.

**Challenge:** Flame in Freefall  
**Event:** NASA International Space Apps Challenge 2026  
**Project:** FlameSense AI  
**NASA Space Apps Challenge 2026 Project:** https://www.spaceappschallenge.org/2026/find-a-team/flamesense-ai/
