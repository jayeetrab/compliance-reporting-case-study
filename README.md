# AI compliance reporting engine

Checks summarised audit reports against the original documents behind them.

> **This is a written case study, not source code.** I built this as an employee of Tata Consultancy Services for a client, so the code, data and client name stay private. The diagram is simplified.

**Role:** AI/ML Engineer, Tata Consultancy Services  
**Dates:** Jul – Aug 2024

## Results

| Measure | Result |
|---|---|
| Reporting accuracy | **40% → 80%** |
| Volume | **5,000+ transactions a month** |

## The problem

Summarised audit reports have to match the original annexures. Checking them by hand took a lot of effort.

## What I built

- **Data checks:** rules compare each summary with its source.
- **Classification:** AI sorts the records being checked.
- **Anomaly detection:** entries that do not fit are surfaced for attention.

## How it works

```mermaid
flowchart LR
  S[Summarised report] --> C[Rule-based data checks]
  A[Original annexures] --> C
  C --> K[AI classification]
  K --> N[Anomaly detection]
  N --> R[Validated report]
```

## Trade-off

Rules are predictable and easy to explain, while AI copes better with messy records. Using both gives a clearer reason for each result.

## Built with

Python, LLMs, classification, anomaly detection, rules

## More

[Portfolio](https://www.jayeetra-bhattacharjee.co.uk) · [LinkedIn](https://www.linkedin.com/in/jayeetrabhattacharjee) · [Other projects](https://github.com/jayeetrab)
