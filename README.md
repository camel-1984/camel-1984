# Молчанов Ростислав Андреевич

**ИТМО · 3-й курс бакалавриата, группа M3304**

Факультет информационных технологий и программирования. Программа «Разработка программного обеспечения / Software Engineering», направление 09.03.02 «Информационные системы и технологии».

Специалист по информационным системам в ООО «ГазСпецСтрой» с апреля 2026 года по настоящее время.

## Технологии в проектах

**Языки**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white)

**ML и данные**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Datasets](https://img.shields.io/badge/Datasets-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![PEFT](https://img.shields.io/badge/PEFT-475569?style=flat-square)
![TRL](https://img.shields.io/badge/TRL-475569?style=flat-square)
![LoRA](https://img.shields.io/badge/LoRA-7456B8?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-00684A?style=flat-square&logo=mongodb&logoColor=white)

**Бэкенд и инфраструктура**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**ИИ и агентные инструменты**

![Qwen](https://img.shields.io/badge/Qwen-615CED?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-18181B?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-333333?style=flat-square&logo=ollama&logoColor=white)

## Проекты

### [Qwen Fine-Tuning](https://github.com/camel-1984/qwen-fine-tuning)

Сравнение исходной Qwen2.5-0.5B-Instruct, полного дообучения, обучения двух последних блоков и LoRA на задаче генерации русскоязычных поздравлений. В 22 запусках исследованы гиперпараметры, размер батча и переобучение. На 20 тестовых запросах при слепой оценке LLM по четырём критериям полностью прошли проверку 7 ответов Full, 1 LoRA и ни одного Base и last2; меньший validation loss не всегда означал лучшую генерацию.

`Python` · `PyTorch` · `Hugging Face Transformers` · `Datasets` · `PEFT` · `TRL` · `LoRA` · `Jupyter`

### [Car Dealer](https://github.com/camel-1984/car-dealer)

Микросервисный бэкенд автосалона для заказов, каталога и тест-драйвов. Сервис заказов проверяет наличие по gRPC. После оплаты событие сохраняется в Transactional Outbox и через RabbitMQ передаётся на склад. Сценарии заказов и склада покрыты интеграционными тестами.

`Java 21` · `Spring Boot` · `PostgreSQL` · `gRPC` · `RabbitMQ` · `Keycloak / JWT` · `Liquibase` · `OpenAPI` · `Gradle` · `Docker Compose` · `JUnit 5` · `Testcontainers`

### [Arbitration](https://github.com/camel-1984/arbitration)

Сервис оценки автомобилей на торгах по банкротству. По параметрам лота он показывает ориентир по стартовой цене, вероятность продажи на первых торгах и диапазон итоговой цены. На отложенных торгах медианная ошибка прогноза без стартовой цены составила 26,7% против 34,4% у базового метода.

`Python` · `pandas` · `NumPy` · `scikit-learn` · `PyArrow / Parquet` · `FastAPI` · `Uvicorn` · `HTML / CSS / JS`

### [Voice Denoise](https://github.com/camel-1984/voice-denoise)

Шумоподавление речи с помощью полносвязной и свёрточной нейросетей. Сравнение на 210 отложенных записях показало, что FFN улучшила оценку разборчивости речи при снижении SI-SDR. В репозитории можно послушать один фрагмент до обработки и после обеих моделей.

`Python` · `PyTorch` · `NumPy` · `SciPy` · `SoundFile` · `pystoi` · `STFT`

### [Online Earthquake Detector](https://github.com/camel-1984/online-earthquake-detector)

Детектор сильной тряски, который обновляет оценку по мере поступления сигналов сейсмостанций. На отложенной выборке он предупредил вовремя в 13 из 21 случая, когда предупреждение было возможно. В одном эпизоде запас составил 3,03 секунды.

`Python` · `pandas` · `NumPy` · `SciPy` · `scikit-learn` · `joblib` · `Jupyter`

### [Road Crash Analysis](https://github.com/camel-1984/road-crash-analysis)

Исследование связи освещения с тяжестью ДТП и интерактивный дашборд. При сравнении ночных аварий внутри одних и тех же территорий доля ДТП с погибшими была выше на 4,95 п.п. на участках без освещения.

`Python` · `pandas` · `NumPy` · `SciPy` · `scikit-learn` · `H3` · `Plotly` · `Matplotlib` · `Streamlit` · `Jupyter`

## Другие проекты

### [Smart Scale Debunk](https://github.com/camel-1984/smart-scale-debunk)

Обратный инжиниринг умных весов как чёрного ящика. На девяти поздних замерах линейная модель по одной массе воспроизвела показания процента жира со средней абсолютной ошибкой 0,199 п.п. против 1,276 п.п. у прогноза по среднему.

`Python` · `SciPy` · `JupyterLab` · `uv` · `unittest`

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
