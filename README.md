# Здорово, сестра! 🌟

<div align="center">
 
  ![GitHub stars](https://img.shields.io/github/stars/Koshem/krosevo?style=social)
  ![GitHub forks](https://img.shields.io/github/forks/Koshem/krosevo?style=social)
  ![Docker](https://img.shields.io/badge/Docker-Required-blue?logo=docker&logoColor=white)
  ![Git](https://img.shields.io/badge/Git-Required-red?logo=git&logoColor=white)
</div>

---

## 💀 Тоби пизда.

---

## 🚀 Быстрый старт

### Шаг 1: Установи Docker Desktop
[![Docker Desktop](https://img.shields.io/badge/Docker%20Desktop-Download-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/products/docker-desktop/)

В интерфейсе разберёшься — всё просто и понятно.

### Шаг 2: Поставь Git на свою богомерзкую винду
[![Git Download](https://img.shields.io/badge/Git-Download-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/downloads)

### Шаг 3: Клонируй репозиторий
```bash
git clone https://github.com/Koshem/krosevo.git
cd krosevo
```

---

## 📁 Структура проекта

```
krosevo/
├── telegraf/
│   └── telegraf.conf    # ← Тебя интересует ЭТОТ файл
├── prometheus/
├── grafana/
└── docker-compose.yml
```

> **Важно!** В файле `telegraf/telegraf.conf` лежат рандомные конфиги для **SNMP** и **Modbus** из интернетов. Может поймёшь, как перенести из забикса в такой формат.

---

## 🔧 Запуск

Когда что-нибудь настроишь в каталоге `telegraf/telegraf.conf`, делай:

```bash
docker-compose up
```

Он автоматом поднимает всю эту хуйню.

---

## 🌐 Веб-интерфейсы

| Сервис | URL | Логин | Пароль | Описание |
|--------|-----|-------|--------|----------|
| **Grafana** | [`http://localhost:3000/login`](http://localhost:3000/login) | `admin` | `admin` | Дашборды и графики |
| **Prometheus** | [`http://localhost:9090/query`](http://localhost:9090/query) | - | - | Метрики и запросы |

### 📊 Grafana
- Источник Prometheus уже настроен
- Разберёшься или нет — хз

### 🔍 Prometheus  
- Можно отслеживать данные
- Но поебаться немного надо :)

---

## 📋 TL;DR (для ленивых)

```bash
# Клонируй
git clone https://github.com/Koshem/krosevo.git
cd krosevo

# Запускай
docker-compose up

# Иди в браузер
# Grafana: localhost:3000 (admin/admin)
# Prometheus: localhost:9090
```

---

## 🛠️ Что где лежит

- **Конфиги Telegraf:** `telegraf/telegraf.conf`
- **SNMP настройки:** в том же файле
- **Modbus настройки:** там же
- **Docker Compose:** `docker-compose.yml`

---

## ⚠️ Важные моменты

1. Убедись, что Docker Desktop запущен
2. Порты 3000 и 9090 должны быть свободны  
3. Если что-то не работает — перезапусти Docker
4. В Grafana уже есть источник данных Prometheus

---

<div align="center">
  
**Удачно поебаться! 🔥**

*Вопросы? Разберёшься по ходу!*

</div>
