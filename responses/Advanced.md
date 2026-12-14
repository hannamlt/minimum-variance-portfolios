# PS3 Advanced responses

**Central question:** Does using more recent data lead to a better portfolio,
and does allowing short positions help?

Complete this file instead of the Standard responses. Answer every lettered
part of each question inside that question's answer block. Keep the
`<!-- answer-N:start -->` and `<!-- answer-N:end -->` markers, and replace
each TODO with your response. One short paragraph per lettered part is
enough.

Use the report tables as evidence. Cite only the numbers that support each
comparison, with their window and portfolio labels. Do not copy whole tables
or list every value.

Report weights and exposures as percentages, wealth and fees in USD, and
growth and risk in inverse years. Use four decimal places for risk so small
differences remain visible. Report probabilities as percentages and
probability changes in percentage points. Formulas are in the
[mathematical companion](../docs/PS3-Mathematical-Companion.pdf).

## 1. What allocations does each estimation window suggest?

**a. Predict first.** Before you view any allocation results, write two or
three sentences predicting how using 2025 alone might change the short
exposure and the reliability of the risk estimates. If you have already seen
the results, say so and state what you would have expected.

**b. Compare the windows.** For each window, name the shorted stocks. Cite
the short exposure and the estimated risks of the two GMV portfolios that
support your comparison.

**c. Explain.** Revisit your prediction. Explain why covariance, rather than
a stock's own estimated risk alone, determines whether a short position can
help.
Explain why allowing short positions can never increase the minimum
estimated variance when the covariance matrix is held fixed.

<!-- answer-1:start -->
**a. Prediction (written before running the report).** With only 249 daily observations for 8 stocks (36 covariance entries), the 2025 covariance matrix will be much noisier than the 2014–2025 one, and the closed-form GMV solution amplifies that noise through Σ̂⁻¹. I therefore expect the 2025 shorts-allowed portfolio to take larger short positions (higher short exposure) than the 2014–2025 one, and its estimated risk to be lower but less reliable, i.e., more likely to understate the risk realized in 2026.

**b. Compare the windows.** The 2014–2025 shorts-allowed portfolio shorts only AMD (−0.8426%), for a short exposure of 0.8426%; shorting lowers its estimated risk from 2.1690 (long-only) to 2.1683, a difference of only 0.0007. The 2025 shorts-allowed portfolio shorts AMD (−3.2042%) and GS (−8.1605%), for a short exposure of 11.3647%, about 13 times larger; shorting lowers its estimated risk from 1.7623 to 1.7328 (0.0295). Both 2025 portfolios also have lower estimated risk than their 2014–2025 counterparts (1.7328 vs 2.1683 for shorts-allowed), but these are estimates from different samples, not a test of which portfolio is safer.

**c. Explain.** The prediction about short exposure held: the shorter window produced much larger shorts and a larger estimated risk reduction from shorting. Whether the 2025 risk estimate is less reliable is tested in Question 2: the 2025 shorts-allowed portfolio realized 2.3945 in 2026 against an estimated 1.7328, while the 2014–2025 one realized 2.0721 against 2.1683, so the short-window estimate did understate risk. Covariance decides whether a short helps because the portfolio variance depends on the cross terms w_i w_j σ_ij, not only on each stock's own variance. Shorting stock k changes the variance at the margin by an amount proportional to its covariance with the current portfolio, (Σ̂w)_k: a stock that moves with the long holdings acts as a hedge, since its short leg gains when the longs fall. That is why NVDA, which has high own risk (6.2130 in 2014–2025), is not shorted, while GS, which has moderate own risk (4.3932 in 2025) but the highest correlation with the combined longs (0.5872), receives the largest short. Allowing shorts can never increase the minimum estimated variance for a fixed Σ̂_g because every long-only allocation is still feasible when shorts are allowed: the shorts-allowed problem minimizes the same objective over a larger set, so its minimum is less than or equal to the long-only minimum, with equality when the unconstrained optimum is already nonnegative.
<!-- answer-1:end -->

## 2. Which estimates hold up in 2026?

**a. Compare realized risk and net wealth.** At a 3% borrowing rate, compare
the long-only and shorts-allowed portfolios within each window. Identify
which of the four portfolios had the lowest realized risk and which had the
greatest net wealth, and compare them with the equal-weight reference.

**b. Separate fees from holdings.** For each shorts-allowed portfolio, cite
its borrowing fee and its 0% result. Decide whether the fee or the different
holdings explain most of its wealth difference from the long-only portfolio.
Long-only portfolios owe no fee, so their wealth is the same at both rates.

**c. Explain the short positions.** For one shorts-allowed portfolio, cite
its long and short gains before fees and one shorted stock's 2026 price
change. Explain how a short position can lose money while still offsetting
fluctuations in the long holdings, as the estimation window suggested. Then
compare that portfolio's 2026 realized risk with the long-only portfolio
from the same window, and state whether the expected offset held up.

<!-- answer-2:start -->
**a. Compare realized risk and net wealth.** At 3% borrowing, the long-only portfolio beats the shorts-allowed portfolio in both windows on both measures. In 2014–2025, long-only realized 2.0283 and ended at USD 11,432.98, versus 2.0721 and USD 11,294.68 for shorts-allowed. In 2025, long-only realized 2.0526 and ended at USD 10,710.83, versus 2.3945 and USD 10,026.92 for shorts-allowed, the only portfolio below the USD 10,253.15 benchmark. Of the four GMV portfolios, the 2014–2025 long-only portfolio had both the lowest realized risk and the greatest net wealth. The equal-weight reference was much riskier (realized risk 3.3082) but ended with the most wealth, USD 12,679.38, so all four GMV portfolios delivered their intended lower risk at the cost of lower wealth in this episode.

**b. Separate fees from holdings.** The 2014–2025 shorts-allowed portfolio owed a fee of USD 1.84 and ended at USD 11,296.53 at 0%, still USD 136.45 below the long-only portfolio, so its holdings explain about 99% of its USD 138.30 shortfall at 3%. The 2025 shorts-allowed portfolio owed USD 20.01 and ended at USD 10,046.93 at 0%, USD 663.90 below its long-only counterpart, so holdings again explain about 97% of the USD 683.91 shortfall. Fees are small because they accrue on the short value only (3% × 126/252 = 1.5% of the average short value); the 2025 portfolio fails the benchmark even at 0%, so the fee does not change its success.

**c. Explain the short positions.** For the 2025 shorts-allowed portfolio, the long positions gained USD 713.90 before fees and the short positions lost USD 666.97, nearly cancelling them. Most of the loss came from AMD, whose price rose 158.5096% in 2026, turning a USD 320.42 short into a USD 507.89 loss. A short loses money whenever the stock rises, but GMV does not choose it for its expected return: it chooses it because, in the 2025 window, AMD and GS moved with the long holdings (correlations 0.4024 and 0.5872), so the short leg was expected to gain when the longs fell and reduce day-to-day fluctuations. That offset did not hold up: the portfolio's 2026 realized risk was 2.3945, above the 2.0526 of the 2025 long-only portfolio, so the shorts added variance rather than removing it, consistent with AMD's large stock-specific rally dominating its co-movement with the longs.
<!-- answer-2:end -->

## 3. How likely was success under each model, and what can we conclude?

**a. Compare predictions with outcomes.** For each fitted model, cite the
two GMV portfolios' success probabilities at a 3% borrowing rate and their
observed success or failure from Question 2. Within each window, does the
portfolio with the lowest estimated variance have the highest modeled
success probability? Use the estimated growth and risk in the allocation
tables to explain why it need not.

**b. Interpret the fee effect.** For each shorts-allowed portfolio, report
the change in success probability from 0% to 3% fees, in percentage points.
Explain why this change cannot be positive when the holdings and simulated
price paths are unchanged.

**c. Compare the two models.** The report evaluates each window's GMV
portfolios only under that window's model, so comparing an optimized
portfolio across windows changes both its weights and the model. The
equal-weight portfolio has the same holdings under both models. Cite its
success probability under each model. Use its estimated growth and risk in
the Estimation windows table to explain why they differ. No additional
simulations are required.

**d. Answer the central question.** Use the observed results and the modeled
probabilities to state whether using only 2025 prices led to a better
portfolio and whether allowing short positions helped. Support your answer
with two numerical comparisons. Explain one advantage and one limitation of
using only 2025 prices.

**e. State the limits.** Changing the window changes both the number of
observations and how recent they are. Explain why this experiment cannot
separate those two effects. Explain why a small Monte Carlo standard error
and this single observed 2026 episode cannot establish forecast accuracy.

<!-- answer-3:start -->
**a. Compare predictions with outcomes.** At 3%, the 2014–2025 model gives 64.26% for long-only and 63.95% for shorts-allowed; both succeeded in 2026. The 2025 model gives 93.92% for long-only and 90.82% for shorts-allowed; long-only succeeded but shorts-allowed failed, despite its 90.82% modeled probability. In both windows the lowest-variance portfolio (shorts-allowed) does not have the highest modeled probability. GMV ignores growth, and success depends on growth above the 5% benchmark relative to risk. Shorting lowered estimated growth more than it lowered risk: in 2025, growth fell from 0.2769 to 0.2486 while risk fell only from 1.7623 to 1.7328, so the margin-to-risk ratio (ĝ − 0.05)/σ̂ fell from about 0.129 to 0.115. In 2014–2025 the changes are tiny (growth 0.1105 to 0.1098, risk 2.1690 to 2.1683), and so is the probability gap (0.31 pp).

**b. Interpret the fee effect.** Moving from 0% to 3% changes the success probability by −0.07 pp for the 2014–2025 shorts-allowed portfolio (64.02% to 63.95%) and by −0.42 pp for the 2025 one (91.24% to 90.82%). This change cannot be positive: with the same holdings and the same simulated paths, the fee is nonnegative on every path, so each path's net terminal wealth at 3% is less than or equal to its wealth at 0%. A path that fails at 0% still fails at 3%, so the count of successes can only stay the same or fall. The 2025 portfolio loses more because its short exposure is about 13 times larger.

**c. Compare the two models.** The equal-weight portfolio has the same holdings under both models, yet its success probability is 73.11% under the 2014–2025 model and 85.78% under the 2025 model. Its estimated growth is much higher in the 2025 window (0.3096 vs 0.1968) and its estimated risk slightly lower (3.0293 vs 3.1322), so the 2025 model gives it a larger growth margin over the benchmark relative to risk, which raises the probability. The difference comes from the fitted parameters, mainly the mean growth estimated from one unusually strong year, not from the portfolio.

**d. Answer the central question.** In this experiment, using only 2025 prices did not lead to a better portfolio, and allowing short positions did not help. Observed: the 2014–2025 long-only portfolio ended at USD 11,432.98 versus USD 10,710.83 for the 2025 long-only portfolio, with lower realized risk (2.0283 vs 2.0526); and within the 2025 window, allowing shorts cut net wealth from USD 10,710.83 to USD 10,026.92 and raised realized risk from 2.0526 to 2.3945. Modeled: the 2025 model was the more optimistic (90.82% for its shorts-allowed portfolio), yet that portfolio was the only failure, while the 2014–2025 model's more cautious probabilities (about 64%) were consistent with both of its portfolios succeeding. An advantage of 2025 alone is that it reflects the current market regime, for example the current correlations between the tech and bank stocks. A limitation is that 249 observations estimate 8 means and 36 covariance entries poorly: the standard error of the equal-weight mean growth is about 3.03/√249 ≈ 0.19 per year, versus about 0.06 for the 12-year window, and the GMV solve amplifies covariance noise into larger short positions (11.3647% vs 0.8426%).

**e. State the limits.** The two windows differ in both length (3,016 vs 249 growth observations) and recency, and they always change together here, so any difference in results could come from either. Separating them would require, for example, a one-year window from an earlier year (same size, not recent) or a 12-year window that weights recent data more heavily. A small Monte Carlo standard error (0.17–0.34 pp) only says that 20,000 paths estimate the model's own probability precisely; it assumes the fitted MAGBM, with constant drift and covariance, is correct and ignores the uncertainty in ĝ and Σ̂_g themselves. The 2026 result is one 126-day realization shared by all portfolios (including AMD's 158.51% rise), so a single success or failure cannot confirm or refute a probability such as 64% or 91%.
<!-- answer-3:end -->

An incorrect initial prediction does not reduce your score when you explain
and reconsider it using the results. No additional window, fee rate, or
simulation code is required.
