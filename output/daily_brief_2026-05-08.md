# Cobblestone Energy -- Daily Risk Monitor
**Date:** 08 May 2026  |  **Theme:** Gas + Carbon -> Power Curve

---

## Trading Narrative

EU gas storage stands at 34.3% full, significantly below the 5-year seasonal average by 12.3 ppt. The daily injection rate is running below its 30-day average by 545 GWh, meaning the storage build is running below seasonal norms, compounding the supply risk. Heading into the injection season with storage this lean increases the probability of a tight winter supply balance.

EUA carbon is rising at EUR 71.81/tonne (+6.8% over 30 days), adding to marginal generation costs and narrowing the coal-to-gas switching window. Gas and carbon are moving in opposite directions over the past 30 days — gas has softened while carbon firms, a divergence that compresses clean dark spreads and supports gas-fired generation economics (30-day correlation: -0.68).

With TTF easing at EUR 43.90/MWh and carbon costs elevated, the cross-commodity input stack keeps near-curve power upside-biased. The TTF curve is near flat (-1.3% premium vs 90d mean), suggesting no strong near-term vs winter pricing divergence. Day-Ahead prices across the five monitored markets: DE EUR 122/MWh, FR EUR 113/MWh, NL EUR 122/MWh, BE EUR 122/MWh, ES EUR 78/MWh. The EUR 44/MWh spread between DE (highest) and ES (lowest) signals grid congestion or divergent fuel/renewable mix. The DE–ES spread of EUR 44/MWh reflects Iberian grid constraints and a higher renewable contribution in Spain. The DE clean spark spread at EUR 18.34/MWh confirms gas-fired generation is profitable at current prices. The primary risk flag is the storage deficit: any demand spike or supply disruption (Norwegian outages, LNG diversion) would re-price the forward curve sharply higher. Watch daily injection prints and TTF prompt spreads as leading indicators.

---

## Monitor Metrics -- 08 May 2026

| # | Metric | Value | Signal |
|---|--------|-------|--------|
| 1 | EU Gas Storage        | 34.3% full           | BELOW AVG |
| 2 | vs 5yr Seasonal Avg   | -12.3 ppt              | TIGHT |
| 3 | Injection vs 30d Avg  | -545 GWh/day        | BELOW AVG |
| 4 | TTF M+1               | EUR 43.90/MWh          | EASING |
| 5 | TTF 30d Momentum      | -12.3%                   | BEARISH |
| 5b| TTF 90d Momentum      | +30.1%                   | BULLISH |
| 5c| TTF Curve Premium     | -1.3%                   | FLAT |
| 6 | EUA Carbon            | EUR 71.81/tonne         | RISING |
| 7 | EUA 30d Momentum      | +6.8%                   | BULLISH |
| 8 | Gas-Carbon 30d Corr   | -0.68                  | STRONG |
| 9  | DE Day-Ahead Power   | EUR 122.44/MWh | HIGH |
| 10 | FR Day-Ahead Power   | EUR 113.40/MWh | HIGH |
| 11 | NL Day-Ahead Power   | EUR 121.78/MWh | HIGH |
| 12 | BE Day-Ahead Power   | EUR 122.06/MWh | HIGH |
| 13 | ES Day-Ahead Power   | EUR 78.02/MWh | LOW |
| 14 | Clean Spark Spread   | EUR 18.34/MWh | POSITIVE |
| 15 | DE Power-Gas Spread  | EUR 78.54/MWh | |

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

*Auto-generated | Data: GIE AGSI+, Yahoo Finance, ENTSO-E | Log: output/logs/2026-05-08_log.json*