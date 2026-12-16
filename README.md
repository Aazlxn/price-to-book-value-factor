# Value Investing: A Price-to-Book Long–Short Portfolio

An independent extension of FNCE 449 coursework at the University of Calgary. I investigate the historical return spread between low- and high-price-to-book US equity portfolios using the public Kenneth R. French Data Library.

## Approach

- Compare the extreme 30% book-to-market groups and extreme deciles, with published value-weighted and equal-weighted portfolio returns.
- Construct a dollar-neutral portfolio with 50% long and 50% short exposure, cash collateral and explicit borrowing and friction assumptions.
- Examine historical performance, Sharpe ratios, drawdowns, chronological stability and transaction-cost sensitivity.
- Use HAC standard errors to test mean excess returns and estimate Fama–French three-factor exposures.

## Findings (July 1963–December 2025)

The baseline value-weighted 30/30 portfolio returned -0.25% annualized net mean excess return (HAC p = 0.756), compared with 2.16% for the equal-weighted version. The baseline's HML coefficient was 0.523 and annualized arithmetic three-factor alpha was -2.52%. Its results were sensitive to assumed trading friction and deteriorated after 2000. The executed notebook includes the full calculations, plots and limitations; these are historical portfolio-level results, not a claim of tradable alpha.

## Run the notebook

Install the dependencies using `pip install -r requirements.txt`, open `price_to_book_value_strategy.ipynb` in Jupyter, and run all cells. The notebook downloads the two source ZIP files from [the data library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html). Set LOCAL_DATA to a folder containing those ZIP files to run offline.

The source provides pre-formed portfolios, not individual equity holdings. The original stock-level P/B weighting is not recreated; the cost figures are assumptions rather than measured turnover. This is historical quantitative research, not a guarantee of live investment returns.
