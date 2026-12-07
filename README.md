# CutisAI

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-2.15-FF6F00?logo=tensorflow&logoColor=white">
  <img alt="Angular" src="https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white">
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-API-8E75B2?logo=googlegemini&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white">
  <img alt="Azure" src="https://img.shields.io/badge/Microsoft-Azure-0078D4?logo=microsoftazure&logoColor=white">
</p>

**CutisAI** – інтелектуальна вебсистема підтримки лікаря-дерматолога, яка аналізує дерматоскопічні зображення шкірних утворень і пояснює результат класифікації. Система допомагає лікарю оцінити утворення, вести клінічні випадки та обмінюватися результатами гістопатологічних досліджень із лабораторією.

## Демо

Розгорнута версія системи доступна за посиланням:
**https://cutisai.austriaeast.cloudapp.azure.com**

Реєстрацію в системі не передбачено, облікові записи створює адміністратор. Для отримання тестових облікових записів (лікаря, лабораторного спеціаліста та адміністратора) можна звернутися на електронну пошту **cutisai2026@gmail.com**. Сценарії тестування та зображення для аналізу наведено в [docs/test-scenarios.md](docs/test-scenarios.md).

## Основні можливості

- класифікація фото на 7 типів шкірних утворень ансамблем згорткових нейронних мереж AlexNet, ResNet і DenseNet;
- попередня перевірка, чи є знімок дерматоскопічним (MobileNetV2);
- пояснювальний штучний інтелект (XAI): теплові карти Grad-CAM і Grad-CAM++, які показують, на які ділянки утворення спиралася кожна мережа ансамблю;
- текстове пояснення результату за допомогою Gemini;
- ведення пацієнтів і клінічних випадків, направлення на гістопатологічне дослідження;
- опрацювання направлень у лабораторії, PDF-висновок, сповіщення лікаря та лист пацієнту;
- три ролі: адміністратор, лікар, лабораторний спеціаліст.

## Функціональність за ролями

**Адміністратор**
- створення облікових записів лікарів і лабораторних спеціалістів із надсиланням запрошення на електронну пошту;
- редагування даних, блокування та видалення облікових записів;
- перегляд стану системи.

**Лікар**
- ведення карток пацієнтів і клінічних випадків, завантаження дерматоскопічних зображень;
- запуск аналізу ШІ та перегляд результату: прогнозованого класу з оцінками, теплових карт для кожної мережі ансамблю й текстового пояснення;
- формування клінічного висновку та ухвалення рішення: завершення випадку, планування контрольного огляду або направлення на гістопатологічне дослідження;
- отримання сповіщень про готові результати лабораторії, перегляд висновку та закриття випадку.

**Лабораторний спеціаліст**
- перегляд спільної черги направлень і закріплення направлення за собою;
- передавання направлення іншому спеціалісту або відмова від нього;
- збереження чернетки та затвердження гістопатологічного висновку.

Пацієнт не має доступу до системи: після затвердження висновку йому надсилається лист із PDF-документом.

## Результати моделей

| Модель | Accuracy | Macro F1 |
|:---|:---:|:---:|
| AlexNet | 0,806 | 0,637 |
| VGGNet | 0,815 | 0,645 |
| ResNet | 0,809 | 0,649 |
| DenseNet | 0,816 | 0,672 |
| Ансамбль AlexNet + VGGNet + ResNet + DenseNet | 0,830 | 0,685 |
| **Ансамбль AlexNet + ResNet + DenseNet** | **0,831** | **0,693** |

Для системи обрано ансамбль із трьох моделей, який показав найкращі результати на тестовій вибірці (2003 зображення набору HAM10000).

## Технології

| Частина | Технології |
|:---|:---|
| **Серверна частина** | Python, FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic |
| **База даних** | PostgreSQL |
| **Машинне навчання** | TensorFlow (Keras), OpenCV, NumPy, scikit-learn |
| **ШІ-пояснення** | Gemini API |
| **Клієнтська частина** | Angular, TypeScript, Angular Material, RxJS |
| **Документи й пошта** | ReportLab, SMTP |
| **Розгортання** | Docker, Docker Compose, Nginx, Caddy, Microsoft Azure |
| **Тестування** | pytest, Vitest, Playwright |

## Структура проєкту

```
cutis-ai/
├── backend/            серверна частина (FastAPI)
│   ├── app/
│   │   ├── api/        маршрути REST API
│   │   ├── services/   бізнес-логіка: випадки, лабораторія, користувачі
│   │   ├── ai/         моделі, препроцесинг, ансамбль, фільтр, Grad-CAM
│   │   ├── explain/    текстове пояснення через Gemini API
│   │   ├── auth/       сесії, паролі, захист від CSRF
│   │   └── db/         таблиці бази даних
│   ├── alembic/        міграції бази даних
│   └── tests/          тести pytest
├── frontend/           клієнтська частина (Angular)
│   └── src/app/
│       ├── core/       робота з API та автентифікація
│       ├── features/   сторінки адміністратора, лікаря й лаборанта
│       └── shared/     спільні компоненти
├── models/             навчені моделі (.h5)
├── docs/               сценарії тестування та фото
└── docker-compose.yml
```

## Запуск через Docker

```bash
cp .env.example .env      # заповнити пароль БД, SECRET_KEY, ключ Gemini і SMTP
docker compose up -d --build
docker compose exec backend python -m app.cli create-admin
```

Після запуску застосунок доступний за адресою http://localhost:8080.

## Локальний запуск

Потрібні Python 3.11, Node.js 24 і Docker.

1. Запуск PostgreSQL:

   ```bash
   cp .env.example .env
   docker compose up -d db
   ```

2. Серверна частина:

   ```bash
   cd backend
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt -r requirements-ml.txt
   alembic upgrade head
   python -m app.cli create-admin
   uvicorn app.main:app --reload --port 8000
   ```

   Адреса бази даних і секретний ключ задаються в `backend/.env` (`DATABASE_URL`, `SECRET_KEY`).

3. Клієнтська частина (в окремому терміналі):

   ```bash
   cd frontend
   npm ci
   npm start
   ```

   Після запуску застосунок доступний за адресою http://localhost:4200; запити до `/api` передаються серверній частині на порту 8000.

