# PER-Bayes – barcha natijalar


## Jadval 1. Korpus tarkibi (sinf va Object bo'yicha)

|                              |   Yozuvlar |
|:-----------------------------|-----------:|
| ('Emotion', 'angry')         |       1105 |
| ('Emotion', 'fear')          |       1084 |
| ('Emotion', 'happy')         |       1123 |
| ('Emotion', 'neutral')       |       1082 |
| ('Emotion', 'sad')           |       1048 |
| ('Emotion', 'surprise')      |       1119 |
| ('Person', 'human_female')   |       3328 |
| ('Person', 'human_male')     |       3233 |
| ('Robot', 'robotic_vocoder') |       1324 |
| ('Robot', 'tts_a')           |       1323 |
| ('Robot', 'tts_b')           |       1328 |
| ('Robot', 'tts_c')           |       1251 |
| ('Robot', 'voice_cloner')    |       1335 |
| ('Jami', '')                 |      19683 |

## Jadval 2. Diapazonlar va informativlik

| Belgi     | Person         | Emotion        | Robot           |   I_t, % |   I_e, % |
|:----------|:---------------|:---------------|:----------------|---------:|---------:|
| MFCC      | -18.4 … -1.76  | -19.4 … 3.57   | -18.6 … -5.27   |      8.1 |     46.2 |
| DeltaMFCC | -5.03 … 5.03   | -5.46 … 6.37   | -3.3 … 3.31     |      6.1 |     43.1 |
| Pitch     | 93 … 232       | 102 … 299      | 106 … 214       |      8.5 |     51.3 |
| Energy    | 0.143 … 0.908  | 0.203 … 1.15   | 0.169 … 1       |      0.1 |     41.1 |
| Jitter    | 0.24 … 0.96    | 0.3 … 1.2      | 0.065 … 0.335   |     61.8 |     68.1 |
| HNR       | 10.7 … 25.2    | 8.78 … 23.2    | 18.9 … 35       |     39.3 |     55.7 |
| ZCR       | 0.0249 … 0.115 | 0.0364 … 0.144 | 0.0134 … 0.0767 |     22.9 |     55.2 |
| Entropy   | 0.474 … 0.878  | 0.52 … 0.927   | 0.32 … 0.679    |     27.9 |     51.5 |

## Jadval 4. PER-Bayes test to'plamida

|                      |   Precision |   Recall |   F1-score |   AUC |   Support |
|:---------------------|------------:|---------:|-----------:|------:|----------:|
| Person               |       0.834 |    0.931 |      0.88  | 0.972 |      1312 |
| Emotion              |       0.947 |    0.82  |      0.879 | 0.974 |      1312 |
| Robot                |       0.975 |    0.992 |      0.983 | 0.999 |      1313 |
| Macro avg / Accuracy |       0.919 |    0.914 |      0.914 | 0.914 |      3937 |

beta: 1-bosqich = 0.7, 2-bosqich = 1.0


## Jadval 5. Modellarni taqqoslash (test)

|               |   Accuracy |   Macro-P |   Macro-R |   Macro-F1 |   F1 Person |   F1 Emotion |   F1 Robot |
|:--------------|-----------:|----------:|----------:|-----------:|------------:|-------------:|-----------:|
| KNN           |      0.859 |     0.874 |     0.859 |      0.856 |       0.814 |        0.785 |      0.969 |
| SVM (RBF)     |      0.887 |     0.891 |     0.887 |      0.887 |       0.841 |        0.844 |      0.975 |
| Random Forest |      0.919 |     0.926 |     0.919 |      0.918 |       0.888 |        0.88  |      0.987 |
| XGBoost       |      0.917 |     0.923 |     0.917 |      0.916 |       0.885 |        0.878 |      0.986 |
| RNN (LSTM)    |      0.866 |     0.878 |     0.866 |      0.866 |       0.819 |        0.812 |      0.966 |
| CNN           |      0.893 |     0.906 |     0.893 |      0.892 |       0.856 |        0.848 |      0.973 |
| PER-Bayes     |      0.914 |     0.919 |     0.914 |      0.914 |       0.88  |        0.879 |      0.983 |

## Chalkashlik matritsalari (qator – haqiqiy sinf)


KNN: [[1189, 58, 65], [415, 886, 11], [7, 0, 1306]]
SVM (RBF): [[1168, 104, 40], [275, 1035, 2], [22, 1, 1290]]
Random Forest: [[1251, 33, 28], [252, 1057, 3], [3, 0, 1310]]
XGBoost: [[1243, 42, 27], [248, 1061, 3], [6, 1, 1306]]
RNN (LSTM): [[1187, 85, 40], [354, 956, 2], [47, 1, 1265]]
CNN: [[1242, 29, 41], [322, 988, 2], [27, 2, 1284]]
PER-Bayes: [[1222, 60, 30], [233, 1076, 3], [11, 0, 1302]]


## Jadval 6. Kross-validatsiya va ablyatsiya (o'rtacha ± SKO)

| Model               | Accuracy      | Macro-F1      | F1 Emotion    | EER, %      | p (McNemar)   | b / c      |
|:--------------------|:--------------|:--------------|:--------------|:------------|:--------------|:-----------|
| KNN                 | 0.859 ± 0.003 | 0.856 ± 0.003 | 0.792 ± 0.006 | 1.94 ± 0.24 | 1e-170        | 1469 / 331 |
| SVM (RBF)           | 0.889 ± 0.004 | 0.889 ± 0.004 | 0.850 ± 0.005 | 1.74 ± 0.12 | 5.5e-59       | 846 / 306  |
| Random Forest       | 0.921 ± 0.003 | 0.920 ± 0.004 | 0.885 ± 0.006 | 1.02 ± 0.12 | 2.5e-05       | 145 / 227  |
| XGBoost             | 0.919 ± 0.003 | 0.919 ± 0.003 | 0.884 ± 0.005 | 1.19 ± 0.17 | 0.0036        | 117 / 167  |
| Naive Bayes (yassi) | 0.845 ± 0.003 | 0.844 ± 0.003 | 0.794 ± 0.004 | 2.17 ± 0.27 | 5.5e-200      | 1851 / 452 |
| RNN (LSTM)          | 0.867 ± 0.003 | 0.867 ± 0.003 | 0.823 ± 0.003 | 2.15 ± 0.24 | 1.2e-125      | 1344 / 381 |
| CNN                 | 0.898 ± 0.002 | 0.898 ± 0.002 | 0.859 ± 0.003 | 1.66 ± 0.23 | 2.6e-32       | 655 / 294  |
| PER-ML (β = 1)      | 0.916 ± 0.004 | 0.916 ± 0.004 | 0.882 ± 0.006 | 1.18 ± 0.13 | 0.26          | 18 / 11    |
| PER-NB (β = 0)      | 0.795 ± 0.005 | 0.792 ± 0.005 | 0.709 ± 0.009 | 2.62 ± 0.12 | 0             | 2799 / 405 |
| PER-Bayes (to'liq)  | 0.916 ± 0.004 | 0.916 ± 0.004 | 0.882 ± 0.005 | 1.21 ± 0.10 | –             | 0 / 0      |

PER-Bayes OOF aniqligi 0.916, 95 % bootstrap oraliq [0.913; 0.920].
Jadval ostidagi matn: Вклад иерархии (PER-ML − плоский XGBoost): Δ macro-F1 = -0.3 п.п.; байесовской части (PER-Bayes − PER-ML): +0.0 п.п.; PER-Bayes − PER-NB: +12.4 п.п.
ESLATMA: 'filtrsiz / klassik filtr' qatorlarini jadvaldagi tayyor belgilardan hisoblab bo'lmaydi (Kalman filtri audio kadrlarida ishlaydi) – ularni maqoladan olib tashlang yoki audio bo'yicha fill_tables.py ni ishlating.


## Jadval 7. EER va vaqt

| Model          |   O'z testi EER, % | Yangi sintezator (LOGO) EER, %   |   Vaqt, ms/yozuv (klassifikatsiya) |
|:---------------|-------------------:|:---------------------------------|-----------------------------------:|
| XGBoost        |               0.97 | 1.01 ± 0.11                      |                              0.029 |
| PER-ML (β = 1) |               1.07 | 1.00 ± 0.12                      |                              0.074 |
| PER-Bayes      |               1.2  | 1.15 ± 0.08                      |                              0.073 |

Robot ichidagi Object qiymatlari: ['robotic_vocoder', 'tts_a', 'tts_b', 'tts_c', 'voice_cloner']. LOGO – bittasini o'qitishdan chiqarib, unda tekshirish.
ASVspoof 2019 LA, In-the-Wild ustunlari va AASIST, wav2vec 2.0 qatorlari tashqi korpus va GPU talab qiladi – ularni maqoladan olib tashlash tavsiya etiladi.


## Rasm 14. SHAP – o'rtacha |SHAP|

|           |   1-bosqich |   2-bosqich |
|:----------|------------:|------------:|
| MFCC      |      0.3718 |      0.3542 |
| DeltaMFCC |      0.3484 |      0.1727 |
| Pitch     |      0.6126 |      1.2117 |
| Energy    |      0.2067 |      0.7446 |
| Jitter    |      4.3151 |      0.881  |
| HNR       |      2.168  |      0.5426 |
| ZCR       |      1.2164 |      1.0212 |
| Entropy   |      1.5017 |      0.5788 |

Eng muhim 3 ta belgi: 1-bosqich: Jitter, HNR, Entropy; 2-bosqich: Pitch, ZCR, Jitter
