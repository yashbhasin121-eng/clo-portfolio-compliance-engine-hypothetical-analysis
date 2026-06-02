# clo-portfolio-compliance-engine-hypothetical-analysis - A Python-based analytics tool that automates CLO compliance testing and hypothetical trade analysis based on the Offering Circular.
## What it does - Takes two inputs:- **Base_Portfolio.xlsx** — current portfolio holdings- **Hypo_Trades.xlsx** — proposed trade listRebuilds the portfolio post-trade and runs the full OC compliance test suite on both, producing a side-by-side comparison
## Tests covered - - Par Value Coverage Tests (Class A/B through Class E) - Interest Coverage Tests - Collateral Quality Tests (WARF, WARR, WAS, WAL) - 30+ Portfolio Profile Tests (asset type, concentration,rating, domicile, industry)
## Outputs - Excel report with side-by-side current vs. hypothetical results - PDF summary for portfolio manager review
## Built with - Python · Pandas · NumPy · OpenPyXL · Google Colab
## Notes - Decision-support tool only — not investment, legal, or accounting advice. The Offering Circular and Collateral Management Agreement govern all binding figures.
