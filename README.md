# Marketing Channel Attribution Model

## Business Question
Which marketing channels deserve credit for driving
customer conversions — and how should we allocate
our $50,000 marketing budget?

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Business Scenario
StyleHub — hypothetical e-commerce fashion retailer
investing in 5 marketing channels:
- Facebook Ads
- Google Ads
- Instagram
- Email Marketing
- Organic Search

## Dataset
- 1,000 simulated customer journeys
- 682 conversions (68.2% conversion rate)
- Total revenue: $185,377.92

## Attribution Models Compared
| Model | Logic | Winner |
|---|---|---|
| First Touch | 100% to first channel | Facebook Ads |
| Last Touch | 100% to last channel | Email Marketing |
| Linear | Equal credit to all | Instagram |
| Time Decay | More credit to recent | Instagram |
| Position Based | 40/20/40 split | Email Marketing |

## Budget Allocation (Position-Based Model)
| Channel | Revenue Share | Recommended Budget |
|---|---|---|
| Email Marketing | 20.94% | $10,470 |
| Instagram | 20.56% | $10,280 |
| Facebook Ads | 20.31% | $10,155 |
| Google Ads | 19.11% | $9,555 |
| Organic Search | 19.07% | $9,535 |

## Key Findings
- All 5 channels contribute equally (19-21% revenue share)
- Facebook Ads best for awareness (First Touch winner)
- Email Marketing best for conversions (Last Touch winner)
- Instagram most consistent mid-journey channel
- Marketing mix is well balanced across all channels

## Recommendations
1. Adopt Position-Based as primary attribution model
2. Maintain balanced budget across all 5 channels
3. Optimize email sequences to improve conversion rate
4. Grow Instagram retargeting for mid-journey users
5. Invest in SEO to reduce paid channel dependency
6. Use First Touch data to protect Facebook budget

## How to Run
1. Clone this repository
2. Install requirements:
   pip install pandas numpy matplotlib seaborn
3. Open attribution_analysis.ipynb in Jupyter Notebook
4. Run all cells
