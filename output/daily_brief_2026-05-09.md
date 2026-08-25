# Cobblestone Energy -- Daily Risk Monitor
**Date:** 09 May 2026  |  **Theme:** Gas + Carbon -> Power Curve

---

## Trading Narrative

EU gas storage stands at 34.5% full, significantly below the 5-year seasonal average by 12.3 ppt. The daily injection rate is running below its 30-day average by 608 GWh, meaning the storage build is running below seasonal norms, compounding the supply risk. Heading into the injection season with storage this lean increases the probability of a tight winter supply balance.

EUA carbon is rising at EUR 70.88/tonne (+5.1% over 30 days), adding to marginal generation costs and narrowing the coal-to-gas switching window. Gas and carbon are moving in opposite directions over the past 30 days — gas has softened while carbon firms, a divergence that compresses clean dark spreads and supports gas-fired generation economics (30-day correlation: -0.62).

With TTF easing at EUR 43.56/MWh and carbon costs elevated, the cross-commodity input stack keeps near-curve power upside-biased. The TTF curve discount of -2.3% signals contango — near-term prices are below the 90-day mean, suggesting the market is relaxed on prompt supply but cautious further out. Day-Ahead prices across the five monitored markets: DE EUR 136/MWh, FR EUR 99/MWh, NL EUR 131/MWh, BE EUR 125/MWh, ES EUR 87/MWh. The EUR 49/MWh spread between DE (highest) and ES (lowest) signals grid congestion or divergent fuel/renewable mix. The DE–ES spread of EUR 49/MWh reflects Iberian grid constraints and a higher renewable contribution in Spain. The DE clean spark spread at EUR 32.81/MWh confirms gas-fired generation is profitable at current prices. The primary risk flag is the storage deficit: any demand spike or supply disruption (Norwegian outages, LNG diversion) would re-price the forward curve sharply higher. Watch daily injection prints and TTF prompt spreads as leading indicators.

---

## Monitor Metrics -- 09 May 2026

| # | Metric | Value | Signal |
|---|--------|-------|--------|
| 1 | EU Gas Storage        | 34.5% full           | BELOW AVG |
| 2 | vs 5yr Seasonal Avg   | -12.3 ppt              | TIGHT |
| 3 | Injection vs 30d Avg  | -608 GWh/day        | BELOW AVG |
| 4 | TTF M+1               | EUR 43.56/MWh          | EASING |
| 5 | TTF 30d Momentum      | -18.2%                   | BEARISH |
| 5b| TTF 90d Momentum      | +22.0%                   | BULLISH |
| 5c| TTF Curve Premium     | -2.3%                   | CONTANGO |
| 6 | EUA Carbon            | EUR 70.88/tonne         | RISING |
| 7 | EUA 30d Momentum      | +5.1%                   | BULLISH |
| 8 | Gas-Carbon 30d Corr   | -0.62                  | STRONG |
| 9  | DE Day-Ahead Power   | EUR 136.03/MWh | HIGH |
| 10 | FR Day-Ahead Power   | EUR 98.56/MWh | LOW |
| 11 | NL Day-Ahead Power   | EUR 130.51/MWh | HIGH |
| 12 | BE Day-Ahead Power   | EUR 124.81/MWh | HIGH |
| 13 | ES Day-Ahead Power   | EUR 86.90/MWh | LOW |
| 14 | Clean Spark Spread   | EUR 32.81/MWh | POSITIVE |
| 15 | DE Power-Gas Spread  | EUR 92.47/MWh | |

---

## Charts

### Chart 1 -- EU Gas Storage vs 5yr Seasonal Average
![Gas Storage](output/charts/chart1_gas_storage.png)

### Chart 2 -- EUA Carbon vs TTF Gas (90 Days)
![EUA vs TTF](output/charts/chart2_eua_vs_ttf.png)


### Chart 3 -- Power Prices & Clean Spark Spread
![Power](output/charts/chart3_power_spark.png)

### Chart 4 -- TTF Curve Signal: 30d vs 90d MA (Backwardation / Contango)
![TTF Curve](output/charts/chart4_ttf_curve.png)

### Chart 5 -- EU Gas Injection Pace vs Seasonal Average
![Injection Pace](output/charts/chart5_injection_pace.png)

### Chart 6 -- Cross-Zone Power Spreads (vs DE Day-Ahead)
![Power Spreads](output/charts/chart6_power_spreads.png)

---

*Auto-generated | Data: GIE AGSI+, Yahoo Finance, ENTSO-E | Log: output/logs/2026-05-09_log.json*