# Bank API (FastAPI + PostgreSQL)

Современный RESTful API для банковских симуляций, построенный на высокопроизводительном стеке.

## 🚀 Стек технологий
* **FastAPI** — асинхронный фреймворк для создания API.
* **PostgreSQL** — надежная реляционная база данных.
* **SQLAlchemy** — мощная ORM для работы с данными.
* **Pydantic** — валидация данных и работа со схемами.
* **Alembic** — миграции базы данных.

## 🛠 Функционал
- [x] Создание и управление пользователями.
- [x] Открытие мультивалютных счетов.
- [x] Проведение транзакций между счетами.
- [x] Валидация остатка перед списанием.

## 📦 Быстрый запуск (Docker)
```bash
# Клонируйте репозиторий
git clone github.com

# Запустите контейнеры
docker-compose up -d
```
После запуска документация доступна по адресу: `http://localhost:8000/docs`
# bank-api.
FastAPI PostgreSQL SQLAlchemy Pydantic 
# Core Banking Simulation & AI Ledger System

An advanced, production-ready Core Banking and AI-driven ledger simulation system. The project features high-performance banking computations, transaction engines, automated tax handling, and an embedded Machine Learning model for anomaly detection.

## 🛠️ Architecture & Tech Stack
- **Backend & Core:** Modern C++ (Core Banking Logic) & Python (Service Layer).
- **AI / Machine Learning:** PyTorch & NumPy (Predictive modeling, cash flow forecasting, transaction anomaly detection).
- **API & Delivery:** FastAPI (Asynchronous REST API) wrapped inside Docker containers.
- **Data Layer:** Object-Oriented Database Simulation with highly optimized transactional safety.

## 🚀 Key Features
- **End-of-Day (EOD) Processing:** High-speed calculation of interest accruals, deposit yields, and country-specific tax distributions.
- **AI Anomaly Detection:** PyTorch-powered neural network analyzing transaction patterns to flags potential fraud before ledger entry.
- **Containerized Architecture:** Fully decoupled components orchestrated via Docker for seamless cloud deployment.

## 📦 How to Run via Docker
```bash
docker build -t banking-ai-core .
docker run -p 8000:8000 banking-ai-core
```
