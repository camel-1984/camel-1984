# Молчанов Ростислав Андреевич

**ИТМО · 3-й курс бакалавриата, группа M3304**

Факультет информационных технологий и программирования. Программа «Разработка программного обеспечения / Software Engineering», направление 09.03.02 «Информационные системы и технологии».

Специалист по информационным системам в ООО «ГазСпецСтрой» с апреля 2026 года по настоящее время.

## Проекты

### [Voice Denoise](https://github.com/camel-1984/voice-denoise)

Шумоподавление речи с помощью полносвязной и свёрточной нейросетей. Сравнение на 210 отложенных записях показало, что FFN улучшила оценку разборчивости речи при снижении SI-SDR. В репозитории можно послушать один фрагмент до обработки и после обеих моделей.

`Python` · `PyTorch` · `NumPy` · `SciPy` · `SoundFile` · `pystoi` · `STFT`

### [Arbitration](https://github.com/camel-1984/arbitration)

Сервис оценки автомобилей на торгах по банкротству. По параметрам лота он показывает ориентир по стартовой цене, вероятность продажи на первых торгах и диапазон итоговой цены. На отложенных торгах медианная ошибка прогноза без стартовой цены составила 26,7% против 34,4% у базового метода.

`Python` · `pandas` · `NumPy` · `scikit-learn` · `CatBoost` · `PyArrow / Parquet` · `FastAPI` · `Uvicorn` · `HTML / CSS / JS`

### [Online Earthquake Detector](https://github.com/camel-1984/online-earthquake-detector)

Детектор сильной тряски, который обновляет оценку по мере поступления сигналов сейсмостанций. На отложенной выборке он предупредил вовремя в 13 из 21 случая, когда предупреждение было возможно. В одном эпизоде запас составил 3,03 секунды.

`Python` · `pandas` · `NumPy` · `SciPy` · `scikit-learn` · `CatBoost` · `joblib` · `Jupyter`

### [Smart Scale Debunk](https://github.com/camel-1984/smart-scale-debunk)

Обратный инжиниринг умных весов как чёрного ящика. На девяти поздних замерах линейная модель по одной массе воспроизвела показания процента жира со средней абсолютной ошибкой 0,199 п.п. против 1,276 п.п. у прогноза по среднему.

`Python` · `SciPy` · `JupyterLab` · `uv` · `unittest`

### [Road Crash Analysis](https://github.com/camel-1984/road-crash-analysis)

Исследование связи освещения с тяжестью ДТП и интерактивный дашборд. При сравнении ночных аварий внутри одних и тех же территорий доля ДТП с погибшими была выше на 4,95 п.п. на участках без освещения.

`Python` · `pandas` · `NumPy` · `SciPy` · `scikit-learn` · `H3` · `Plotly` · `Matplotlib` · `Streamlit` · `Jupyter`

### [Car Dealer](https://github.com/camel-1984/car-dealer)

Микросервисный бэкенд автосалона для заказов, каталога и тест-драйвов. Сервис заказов проверяет наличие по gRPC. После оплаты событие сохраняется в Transactional Outbox и через RabbitMQ передаётся на склад. Сценарии заказов и склада покрыты интеграционными тестами.

`Java 21` · `Spring Boot` · `PostgreSQL` · `gRPC` · `RabbitMQ` · `Keycloak / JWT` · `Liquibase` · `OpenAPI` · `Gradle` · `Docker Compose` · `JUnit 5` · `Testcontainers`

### [Kultura](https://github.com/camel-1984/kultura)

Офлайн-дневник тренировок, питания и восстановления. Можно выбрать программу, записать подходы и рабочие веса и отслеживать прогресс. История версий сохраняет план, который действовал в день тренировки.

`TypeScript` · `React` · `Vite` · `Electron` · `Node.js` · `SQLite` · `Playwright`

### [Bludo](https://github.com/camel-1984/bludo)

Фотодневник приготовленных блюд для macOS. Снимки можно добавить пачкой из Finder или выбрать в медиатеке, подписать и упорядочить по датам. Если один файл не читается, остальные фотографии всё равно попадают в ленту.

`Swift` · `SwiftUI` · `PhotoKit` · `Image I/O` · `Swift Package Manager` · `Swift Testing`

## Учебные проекты

- [Machine Learning](https://github.com/camel-1984/itmo-machine-learning) — классические модели, нейросеть на NumPy и поиск по тексту.
- [C++](https://github.com/camel-1984/itmo-cpp) — интерпретатор ITMOScript, контейнеры и планировщик задач с зависимостями.
- [C#](https://github.com/camel-1984/itmo-csharp) — объектно-ориентированное проектирование, консольный навигатор и система банкомата.
- [Algorithms and Data Structures](https://github.com/camel-1984/itmo-algorithms-and-data-structures) — обходы графов, кратчайшие пути и остовные деревья.
- [Database Design](https://github.com/camel-1984/itmo-database-design) — проектирование схем, аналитические запросы, секционирование и шардирование.
- [Operating Systems](https://github.com/camel-1984/itmo-operating-systems) — администрирование Linux, управление процессами и работа с файловыми системами.
