# Varjupaigakoerte adopteerimise ennustamine

Masinõppeprojekt, mille eesmärk on ennustada, kas varjupaigaloom adopteeritakse 30 päeva jooksul, tuginedes looma tunnustele (vanus, sugu, suurus, tervis, vaktsineerimine jpm).

## Andmestik

[PetFinder Adoption Prediction](https://www.kaggle.com/competitions/petfinder-adoption-prediction/data) (Kaggle), ~15 000 looma kirjet.


## Meetod

1. **EDA** — jaotused, seosed sihtmuutujaga, confounding variable analüüs (vanus vs vaktsineerimine)
2. **Andmete eeltöötlus** — tunnuste valik, binaarse sihtmuutuja loomine (`FastAdoption`)
3. **Mudelid** — Logistic Regression, Random Forest, tehisnärvivõrk (ANN)
4. **Hindamine** — accuracy, precision, recall, confusion matrix, feature importance

## Tulemused

| Mudel | Accuracy |
|---|---|
| Logistic Regression | ~59% |
| Random Forest | ~60% |
| ANN | ~61% |

Kõige olulisemad ennustajad Random Forest'i järgi: **vanus** ja **fotode arv** (kokku ~50% mudeli otsustusest).

## Peamine leid

EDA käigus tundus vaktsineerimise ja adopteerimise vahel vastuintuitiivne seos (vaktsineerimata loomad adopteeriti kiiremini). Sügavam analüüs (vanuse järgi kontrollimine) näitas, et tegemist on **confounding variable'iga** — vaktsineerimata loomad on lihtsalt keskmiselt nooremad, ning noorust adopteeritakse kiiremini, mitte vaktsineerimise staatust ennast.

## Edasised sammud

- Fotode analüüs CNN abil (andmestikuga kaasas olevad pildid jäid mahupiirangu tõttu käesolevast tööst välja)
- Kuulutuse teksti analüüs (NLP)
- Keerukamad mudelid (nt XGBoost)

## Käivitamine

```bash
pip install -r requirements.txt
jupyter notebook pet_adoption_analysis.ipynb
```
