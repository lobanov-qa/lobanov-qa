## 🎯 Обо мне

Евгений, QA Engineer (Python). Занимаюсь автоматизацией тестирования на pytest: API, UI и нагрузка, отчёты в Allure, прогоны в GitHub Actions.

Ищу работу в тестировании: Новосибирск (офис, гибрид) или удалёнка по РФ.

Почта: evgenii-lobanov-qa@yandex.ru, Telegram: @lobanov_e_i.

---

## 📊 Активность

<div align="center">
  <table border="0" cellpadding="0" cellspacing="0" width="100%">
    <tr>
      <td valign="top" width="50%" align="center">
        <img src="https://github-stats-sigma-nine.vercel.app/github_stats.svg?cache=1" alt="GitHub Stats" width="480" />
      </td>
      <td valign="top" width="50%" align="center">
        <table border="0" cellpadding="0" cellspacing="0" width="100%">
          <tr>
            <td align="center">
              <img src="https://github-readme-streak-stats-tan-three.vercel.app?user=lobanov-qa&theme=dracula&hide_border=true&card_width=280" alt="GitHub Streak" width="360" />
            </td>
          </tr>
          <tr>
            <td height="10"></td> 
          </tr>
          <tr>
            <td align="center">
              <img src="http://github-profile-summary-cards-chi.vercel.app/api/cards/profile-details?username=lobanov-qa&theme=dracula&card_width=280" alt="Profile Details" width="360" />
            </td>
          </tr>
        </table>
      </td>
    </tr>
  </table>
</div>

---
## 🔧 Навыки и инструменты

![Python](https://img.shields.io/badge/python-3670A0?style=flat-square&logo=python&logoColor=ffdd54) ![Pytest](https://img.shields.io/badge/pytest-%23ffffff.svg?style=flat-square&logo=pytest&logoColor=2f9fe3) ![Pydantic](https://img.shields.io/badge/-pydantic-%23E92063?style=flat-square&logo=pydantic&logoColor=white) ![Playwright](https://img.shields.io/badge/-playwright-%232EAD33?style=flat-square&logo=playwright&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=flat-square&logo=postgresql&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=flat-square&logo=githubactions&logoColor=white) ![Locust](https://img.shields.io/badge/-locust-%2300B075?style=flat-square&logo=locust&logoColor=white) 

---
## 🚀 Проекты

Портфолио: фреймворк для микросервисов RESTful Booker Platform и три работы с курсов Никиты Филонова.

### [pytest-booker-platform-api](https://github.com/lobanov-qa/pytest-booker-platform-api)

[![API tests](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/ci.yml/badge.svg)](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/ci.yml) [![Deploy docs](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/deploy-docs.yml/badge.svg)](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/deploy-docs.yml)

Автотесты API сервиса бронирования отелей: комнаты, брони, авторизация, отчёты - микросервисы на REST. Тесты написаны на Python + pytest, HTTPX с таймаутами и ретраями, валидация ответов Pydantic и JSON Schema, данные генерирует Faker.
CI прогоняет тесты и обновляет [отчёты](https://lobanov-qa.github.io/pytest-booker-platform-api/): Allure с историей прогонов, покрытие API по эндпоинтам.

### [autotests-api](https://github.com/lobanov-qa/autotests-api)

[![API tests](https://github.com/lobanov-qa/autotests-api/actions/workflows/tests.yml/badge.svg)](https://github.com/lobanov-qa/autotests-api/actions/workflows/tests.yml)

Тесты API приложения с онлайн-курсами: регистрация, курсы, задания, файлы. Клиент на HTTPX с JWT-авторизацией и CRUD-методами. Методы клиента обёрнуты в Allure-шаги. 

### [autotests-ui](https://github.com/lobanov-qa/autotests-ui)

[![UI tests](https://github.com/lobanov-qa/autotests-ui/actions/workflows/tests.yml/badge.svg)](https://github.com/lobanov-qa/autotests-ui/actions/workflows/tests.yml)

UI-тесты веб-версии приложения с онлайн-курсами на Playwright: регистрация, авторизация, создание и удаление курсов. Page Object с переиспользуемыми компонентами, параллельный запуск через pytest-xdist в разных браузерах.

### [performance-tests](https://github.com/lobanov-qa/performance-tests)

[![Performance tests](https://github.com/lobanov-qa/performance-tests/actions/workflows/performance-tests.yml/badge.svg)](https://github.com/lobanov-qa/performance-tests/actions/workflows/performance-tests.yml)

Нагрузочное тестирование имитации банковской системы на Locust: сквозные сценарии по HTTP и gRPC, данные перед прогонами создаёт seeding-билдер по плану сценария. Стенд в docker-compose: Kafka, Redis, PostgreSQL, MinIO, метрики под нагрузкой в Grafana и Prometheus.

---
## 🎓 Курсы

Сертификаты на Stepik: [stepik.org/users/419833413/profile](https://stepik.org/users/419833413/profile)
