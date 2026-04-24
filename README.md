# ml-draft
# Metryki klasyfikacji: Precision, Recall i F1 score

Ten dokument pokazuje prosty i intuicyjny przykład metryk jakości klasyfikacji na podstawie macierzy pomyłek (confusion matrix). Przykład nie używa modelu ani biblioteki ML.

## Przykład problemu

Rozważamy klasyfikację binarną:
- klasa pozytywna: chory
- klasa negatywna: zdrowy

### Confusion matrix

|                | Predykcja: chory | Predykcja: zdrowy |
|----------------|------------------|-------------------|
| **Rzeczywiste: chory**   | 8 (TP)           | 2 (FN)            |
| **Rzeczywiste: zdrowy** | 1 (FP)           | 9 (TN)            |

Na tej podstawie:
- TP (True Positive) = 8  
- FN (False Negative) = 2  
- FP (False Positive) = 1  
- TN (True Negative) = 9  

## Definicje metryk

### Precision

Miara jakości predykcji pozytywnych.

| Wzór | Obliczenie | Wynik |
|-----|-----------|-------|
| TP / (TP + FP) | 8 / (8 + 1) | **0.89** |

### Recall (Sensitivity / Czułość)

Miara kompletności wykrywania klasy pozytywnej.

| Wzór | Obliczenie | Wynik |
|-----|-----------|-------|
| TP / (TP + FN) | 8 / (8 + 2) | **0.80** |

### F1 score

Średnia harmoniczna precision i recall.

| Wzór | Obliczenie | Wynik |
|-----|-----------|-------|
| 2 · (P · R) / (P + R) | 2 · (0.89 · 0.80) / (0.89 + 0.80) | **0.84** |

## Podsumowanie metryk

| Metryka   | Wartość |
|-----------|---------|
| Precision | 0.89 |
| Recall    | 0.80 |
| F1 score  | 0.84 |

## Minimalny przykład w Pythonie

    TP = 8
    FP = 1
    FN = 2

    precision = TP / (TP + FP)
    recall = TP / (TP + FN)
    f1 = 2 * precision * recall / (precision + recall)

    print("Precision:", precision)
    print("Recall:", recall)
    print("F1 score:", f1)

## Uwagi praktyczne

- Recall jest równoważny pojęciu czułości (sensitivity).
- F1 score jest szczególnie przydatny przy niezbalansowanych danych.
- W klasyfikacji wieloklasowej metryki liczy się osobno dla każdej klasy (one-vs-rest), a następnie uśrednia (macro, weighted, micro).