# Network Intrusion Detection with Machine Learning

Classifying network connections as normal or attack, and identifying the kind of attack.

> Originally a data science course case study, done with help from online resources.
> I am now revisiting it: cleaning the code, fixing mistakes and documenting it.
> Work in progress.

## Problem
An intrusion detection system has to spot malicious connections among normal traffic.
- **Binary task:** normal vs. attack
- **Multiclass task:** normal, DoS, Probe, R2L, U2R

## Data
About 817,000 connection records with 41 features each (basic, content, time-based and
host-based traffic features), following the KDD Cup 1999 feature set.
Around 71% are normal traffic, and the R2L and U2R classes are extremely rare.

| Category | Attack types in this project |
|---|---|
| DoS (flooding) | Back, Neptune, Smurf |
| Probe (scanning) | NMap, PortSweep, Satan |
| R2L (remote break-in) | FTPWrite, GuessPassword |
| U2R (privilege escalation) | BufferOverflow, RootKit |

## Roadmap
- [ ] Data loading and exploration
- [ ] Feature selection
- [ ] Binary models
- [ ] Multiclass models
- [ ] Results and limitations

## Tools
Python, pandas, scikit-learn, imbalanced-learn, statsmodels, XGBoost, matplotlib, seaborn
