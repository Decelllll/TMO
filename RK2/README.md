# РК № 2. Методы построения моделей машинного обучения

Катков Д. А., ИУ3С-52Б. Вариант 4.

[Задание](https://github.com/ugapanyuk/courses_current/wiki/TMO_RK_2) · [Ноутбук](RK2.ipynb) · [Отчёт](RK2.pdf)

## Задание

Для набора варианта 4 подготовить признаки, обучить две модели, оценить их как минимум по двум метрикам и объяснить выбор метрик и полученные результаты.

## Данные

[toy_dataset.csv](toy_dataset.csv) из [Toy Dataset](https://www.kaggle.com/datasets/carlolepelaars/toy-dataset), Carlo Lepelaars, Kaggle, [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

Целевой столбец — `Illness`. Для сравнения линейного SVM и случайного леса использовано одно разбиение на 120 000 обучающих и 30 000 тестовых записей.

## Запуск

Python 3.12, Jupyter. Файл данных лежит рядом с ноутбуком. Команду для установки библиотек нужно выполнить в папке `RK2`.

```bash
python -m pip install -r requirements.txt
```
