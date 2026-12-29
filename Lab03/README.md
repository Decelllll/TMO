# ЛР 3. Метод ближайших соседей

Задача — определить вид пингвина методом ближайших соседей. Для подбора числа соседей используются GridSearchCV и RandomizedSearchCV с двумя способами кросс-валидации.

[Задание на сайте курса](https://github.com/ugapanyuk/courses_current/wiki/LAB_TMO__KNN) · [Отчёт в Jupyter](report.ipynb)

При подборе во всех четырёх случаях лучшим оказалось K = 1. На тесте модель с одним соседом ошиблась один раз. С исходным K = 5 она верно определила вид всех 69 пингвинов.

Файл [penguins.csv](penguins.csv) взят из набора [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/).
