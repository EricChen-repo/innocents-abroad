# International Diversification: Innocents Abroad Case Study

<!--
Save this as README.md at the top level of the project repo.
Replace your-username and repo-name in the links, and add your report and slides.
-->

Group project for ECN 164: International Finance.

### Business Task
A client asks why they shouldn't keep everything in U.S. stocks, which have historically returned more than most foreign markets. This project tests whether a U.S. investor benefits from investing abroad. It looks at returns and risk in dollars, how closely markets move together, how much currency movements help or hurt, and what a mix of U.S. and developed-market stocks would have looked like.

### Data Set
- Monthly stock index values and exchange rates for 8 countries (Australia, Canada, China, Germany, India, Japan, U.K., U.S.), December 1990 to August 2013
- Annual returns of the S&P 500, MSCI EAFE (developed markets outside North America) and MSCI EM (emerging markets), in local currency and in U.S. dollars
- 3-month U.S. Treasury yield from [FRED](https://fred.stlouisfed.org/series/DGS3MO), averaging about 3.1%, used as the risk-free rate
- Source case: Harvard Business School Case 204-141, "Innocents Abroad: Currencies and International Stock Returns." The case data is copyrighted and is not included in this repo.

### Tools
- Google Sheets (returns, volatility, correlation matrix, portfolio frontier)
- Mean-variance portfolio optimization and the Capital Allocation Line

### Key Findings
- **Higher return came with higher risk.** China had the highest dollar return (20.26% a year) and the highest volatility (47.24%). India was next (15.70%, 36.23%). The U.S. had the lowest volatility (15.07%) and an 11.49% return. Japan returned 3.30%.
- **Developed markets move together; China and India don't.** In local currency, the U.S. had a correlation of 0.79 with both Canada and the U.K. and 0.75 with Germany, but only 0.15 with China and 0.28 with India. Low-correlation markets are where diversification can help most.
- **The S&P 500 had the best risk-adjusted return in dollars.** Sharpe ratios were 0.41 for the S&P 500, 0.24 for EAFE and 0.29 for EM.
- **Currency decided the emerging-market result.** EM beat the S&P 500 by 13.50 points in local currency, but currency depreciation took away 13.01 points, leaving a 0.49 point edge in dollars. EAFE trailed the S&P 500 by 4.25 points in local currency, and currency gains of 1.35 points narrowed the gap to 2.90.
- **The mix with the lowest risk was modest.** Combining the S&P 500 and EAFE with the sample correlation, $\sigma_p^2 = w^2\sigma_E^2 + (1-w)^2\sigma_S^2 + 2w(1-w)\rho\,\sigma_E\sigma_S$, gave:

| Period | Correlation $\rho$ | Lowest-risk mix (EAFE / S&P 500) | Volatility vs. all S&P 500 | Return vs. all S&P 500 |
|---|---|---|---|---|
| 1991-2001 | 0.57 | 50% / 50% | about 15% vs. 17.13% | 11.2% vs. 15.64% |
| 2002-2013 | 0.92 | 0% / 100% | no reduction | no change |
| 1991-2013 | 0.75 | about 35% / 65% | 17.87% vs. 18.50% | 10.30% vs. 11.46% |

- **Takeaway:** Investing abroad did not raise returns for a U.S. investor. It reduced risk only slightly, and that benefit disappeared after 2002 as the U.S. and developed markets became more correlated.

**Limits:** Returns are average monthly returns compounded, which run higher than buy-and-hold returns for volatile markets (China's would be about 11% a year, with data starting May 1994). The portfolio results rest on 11 to 23 annual observations, and the last one is an 8-month partial year annualized. The risk-free rate is held constant at 3.1%. Only two assets were optimized.

### Team
- Jessica Lucero
- Ermila Cruz Rodriguez
- Vy Nguyen
- Ryan Kan
- Eric Chen
- Shiven Aggarwal

### Report and Slides
- Read the [full report](Innocents-Abroad-Report.pdf)
- View the [presentation slides](Portfolio-Diversification-Slides.pdf)

### Figures
<!-- Optional: drag screenshots into this file while editing it on GitHub and paste the image links below. -->

<kbd><img width="700" alt="Equity market risk and return in U.S. dollars" src="PASTE-IMAGE-LINK-HERE"></kbd>

<kbd><img width="700" alt="Effective frontier of EAFE and S&P 500" src="PASTE-IMAGE-LINK-HERE"></kbd>
