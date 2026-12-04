# Inde vs Chine vs marchés émergents : benchmark sur 5 ans

« L'Inde est la nouvelle Chine » : c'est l'un des récits d'investissement les plus répétés de ces dernières années. Ce projet confronte ce récit aux chiffres, de fin 2021 à fin 2026.

![Graphique](chart.png)

## Univers comparé

| Ticker | Quoi |
|---|---|
| INDA | iShares MSCI India ETF |
| FXI | iShares China Large-Cap ETF : les 50 plus grandes valeurs chinoises cotées à Hong Kong |
| EEM | iShares MSCI Emerging Markets ETF : l'ensemble des pays émergents |
| SPY | S&P 500, la référence |

## Résultats (déc. 2021 → déc. 2026, clôtures mensuelles)

| Ticker | Groupe | Perf. totale | Perf. annualisée | Volatilité ann. | Rendement/risque | Pire baisse |
|:--|:--|:--|:--|:--|--:|:--|
| SPY | Marché | +55.6% | +9.2% | 15.6% | 0.59 | -24.8% |
| EEM | Émergents | +24.0% | +4.4% | 18.1% | 0.24 | -30.0% |
| INDA | Inde | +14.6% | +2.8% | 14.5% | 0.19 | -20.2% |
| FXI | Chine | -14.6% | -3.1% | 29.2% | -0.11 | -44.8% |

Corrélation mensuelle Inde / Chine : **0,04**, c'est-à-dire aucune.

## Ce que j'en retiens

1. **Aucun émergent ne bat le S&P 500** sur la période.
2. **L'Inde a été la plus stable, pas la plus rentable.** Sa volatilité est même plus faible que celle du S&P 500, et sa pire baisse la plus limitée (−20 %). Après un pic en 2024, elle a fait du surplace.
3. **La Chine a été la vraie déception** : −15 % sur 5 ans, une volatilité deux fois plus forte que celle de l'Inde et une baisse maximale de 45 %.
4. **L'Inde et la Chine ne bougent pas ensemble du tout** (corrélation de 0,04). Associer les deux dans un portefeuille diversifie vraiment.
5. **L'ETF global EEM fait mieux que l'Inde et la Chine prises seules** : les autres pays (Taïwan, Corée, Brésil…) ont tiré l'ensemble.

## Lancer l'analyse

```bash
pip install -r requirements.txt
python benchmark.py        # tableau, corrélations, régénère chart.png
python benchmark.py --md   # tableau au format Markdown
```

## Méthode et limites

- Données : clôtures mensuelles Interactive Brokers (`data/prices_monthly.csv`), sans les dividendes.
- Tous les ETF sont cotés en dollars : les performances incluent l'effet de change (roupie, yuan…).
- Le ratio « rendement/risque » vaut perf. annualisée / volatilité, sans taux sans risque. Une seule période : **ce n'est pas un conseil d'investissement.**
