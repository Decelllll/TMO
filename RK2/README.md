# РК 2. SVM и случайный лес на Toy Dataset

Вариант 4. Задача — предсказать значение `Illness` и сравнить две модели по нескольким метрикам. В обучающей выборке 120 000 записей, в тестовой — 30 000.

[Задание на сайте курса](https://github.com/ugapanyuk/courses_current/wiki/TMO_RK_2) · [Ноутбук](RK2.ipynb) · [Отчёт в PDF](RK2.pdf)

По F1 для класса `Yes` линейный SVM немного опередил случайный лес (0,1355 и 0,1274). При этом ROC-AUC у обеих моделей близка к 0,5. На этом наборе обе модели слабо различают классы.

Для запуска нужен файл [toy_dataset.csv](toy_dataset.csv). [Toy Dataset, Carlo Lepelaars](https://www.kaggle.com/datasets/carlolepelaars/toy-dataset) · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
