# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2027-01-02 12:39 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 79 | 174.4 | 11.2% | +14.8% |
| 🥈 | SolarNet-Ensamble×5 | profe (reto 5) | 79 | 176.5 | 11.3% | +14.6% |
| 🥉 | SolarNet-Nubes | profe (reto 2) | 79 | 179.2 | 11.5% | +12.3% |
| 4 | SolarNet-GRU | profe | 79 | 182.5 | 11.7% | +12.1% |
| 5 | SolarNet-Ponderada | profe (reto 3) | 79 | 183.2 | 11.8% | +11.2% |
| 6 | SolarNet-Transformer | profe (reto 4) | 79 | 187.5 | 12.0% | +6.6% |
| 7 | Rowan-SolarHybrid | rowanvrock96 | 78 | 190.1 | 12.2% | +7.1% |
| 8 | SolarNet-CNN | profe (reto 4) | 79 | 190.6 | 12.2% | +6.4% |
| 9 | Persistencia × radiación | profe | 79 | 195.0 | 12.5% | +14.4% |
| 10 | Persistencia 3 días | profe (reto 1) | 79 | 230.7 | 14.8% | +2.6% |
| 11 | Persistencia | profe | 79 | 261.0 | 16.8% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 14 | 170.1 | 11.8% | +35.0% |
| 🥈 | Rowan-SolarHybrid | rowanvrock96 | 14 | 172.1 | 11.9% | +33.4% |
| 🥉 | SolarNet-Cuantiles (q50) | profe (reto 6) | 14 | 182.9 | 12.7% | +32.6% |
| 4 | SolarNet-Nubes | profe (reto 2) | 14 | 187.0 | 13.0% | +30.7% |
| 5 | SolarNet-Ensamble×5 | profe (reto 5) | 14 | 193.4 | 13.4% | +27.8% |
| 6 | SolarNet-CNN | profe (reto 4) | 14 | 194.6 | 13.5% | +31.2% |
| 7 | SolarNet-Transformer | profe (reto 4) | 14 | 196.4 | 13.6% | +26.6% |
| 8 | SolarNet-Ponderada | profe (reto 3) | 14 | 212.1 | 14.7% | +23.9% |
| 9 | Persistencia × radiación | profe | 14 | 244.8 | 17.0% | +13.5% |
| 10 | Persistencia 3 días | profe (reto 1) | 14 | 299.3 | 20.7% | +10.6% |
| 11 | Persistencia | profe | 14 | 335.6 | 23.3% | — |

![backtest](resultados/backtest.png)
