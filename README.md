#  Data Science Practice Snippets

Личный репозиторий с фрагментами решения учебных задач, Kaggle-контестов и проектами по анализу данных и машинному обучению. 

>  **Академическая честность:** Некоторые задачи выполнены в рамках учебных курсов НИУ ВШЭ. Данный репозиторий содержит код и методологию для демонстрации технических навыков. Оригинальные учебные датасеты и условия задач не предоставлены.

##  Стек технологий
`Python` `Pandas` `NumPy` `Scikit-learn` `CatBoost` `LightGBM` `PyTorch` `YOLO11` `Matplotlib` `Seaborn`

##  Навигация
###  01. EDA
- **[EDA](data-practice-snippets/EDA/)** - **Разведочный анализ на датасете Human Activity Recognition: очистка, анализ пропусков и выбросов, описательные статистики и визуализация взаимосвязей (Pandas, Seaborn, Matplotlib).**

***Результат:*** Выявление пороговых правил, дающих ~75% accuracy без сложных моделей.

***Инструменты:*** Pandas, NumPy, Matplotlib, Seaborn, Plotly, Scikit-learn (t-SNE).

###  02. ML
- **[gradient_descent](ML/gradient_descent/)** - **Реализация линейной регрессии и стохастического градиентного спуска (SGD) с нуля на `NumPy`.**

***Результат:*** Внедрение L2-регуляризации и Huber Loss снизило ошибку на тесте на 25% по сравнению с базовой MSE.

***Инструменты:*** NumPy, Matplotlib, Scikit-learn (только для метрик и предобработки).

- **[trees](ML/trees/)** - **Реализация дерева решений с поддержкой категориальных признаков и обработкой пропусков.**

***Результат:*** Переход от одиночного дерева (AUC-ROC 0.76) к Random Forest (AUC-ROC 0.81) на датасете Pima Indians.

***Инструменты:*** NumPy, Scikit-learn (только для базовых моделей-ориентиров и метрик).

- **[clustering_and_boosting](ML/clustering_and_boosting/)** - **Сравнение XGBoost, CatBoost и LightGBM на задаче регрессии (DS Salaries) + кластеризация музыкальных предпочтений.**

***Результат:*** LightGBM показал скорость обучения в 7.5 раз выше CatBoost при сопоставимом качестве.

 ***Инструменты:*** Pandas, Scikit-learn, XGBoost, CatBoost, LightGBM, Matplotlib.

###  03. DL

- **[face_verification](DL/face_verification/)** **- Метрическое обучение на PyTorch: кастомный `Triplet Loss` и сэмплер для балансировки пар.**

***Результат:*** AUC-ROC 0.94 за счет добавления BatchNorm и Dropout.

***Инструменты:*** PyTorch, Torchvision, Pandas, Matplotlib.

- **[fully_connected_nets](DL/fully_connected_nets/)** - **Предсказание года выпуска песни (YearPredictionMSD).**

***Результат:*** Снижение RMSE с 9.47 (Ridge) до 8.67 за счет нормализации таргета и регуляризации MLP.

***Инструменты:*** PyTorch, Scikit-learn (StandardScaler), NumPy, Matplotlib.




##  Как воспроизвести
1. Большинство ноутбуков запускались в **Google Colab**.
2. Воспроизведение не предусмотрено в силу отсутствия данных в репозитории.
