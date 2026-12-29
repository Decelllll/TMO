# РК 1. Корреляции в Heart Disease

Вариант 4, задача 1. По заданию нужно разобраться с пропусками, посчитать корреляции и выбрать признаки, которые стоит проверить в модели.

[Задание на сайте курса](https://github.com/ugapanyuk/courses_current/wiki/TMO_RK_1) · [Ноутбук](RK1.ipynb) · [Отчёт в PDF](RK1.pdf)

В исходной таблице 1 025 строк и ни одной пустой ячейки. При сверке с данными UCI оказалось, что за значениями `ca = 4` и `thal = 0` скрываются пропуски. После удаления таких записей и полных повторов для расчёта корреляций осталось 296 строк.

## Данные

- [heart.csv](heart.csv) — таблица для расчётов. [Heart Disease Dataset, David Lapp](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- [processed.cleveland.data](processed.cleveland.data) — исходная таблица Cleveland для сверки. A. Janosi, W. Steinbrunn, M. Pfisterer, R. Detrano, 1989. [UCI Heart Disease](https://doi.org/10.24432/C52P4X) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
