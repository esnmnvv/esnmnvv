[README.md](https://github.com/user-attachments/files/35683014/README.md)
<h1 align="center">Привет, я Канат 👋</h1>
<h3 align="center">Java Backend / Fullstack разработчик · Spring Boot + React</h3>

<p align="center">
  Студент 3 курса «Программной инженерии», КГТУ им. И. Раззакова · Бишкек
</p>

---

## 👨‍💻 Обо мне

- ☕ Пишу бэкенд на **Java 21 + Spring Boot**: REST API, Spring Security, JPA/Hibernate, PostgreSQL
- ⚛️ Фронтенд делаю на **React**, поэтому могу собрать приложение целиком: от базы данных до интерфейса
- 🧪 Покрываю код тестами: JUnit и Spring Boot Test на бэкенде, Playwright на фронтенде
- 🤝 Работаю в команде через GitHub Flow: задачи в Issues, отдельные ветки, Pull Request и code review
- 🌱 Сейчас углубляюсь в Java backend и ищу стажировку **Java Backend Developer**

## 🛠️ Стек

**Backend**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/JPA_/_Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white)

**Базы данных**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![H2](https://img.shields.io/badge/H2-1F5C99?style=for-the-badge&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=for-the-badge&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)

**Инструменты**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)

## 🚀 Проекты

### 🍲 Eat Tasty — командный проект (Spring Boot + React)
Сервис рецептов и питания: каталог рецептов, подбор рациона, калории, список покупок, премиум-подписка.
Команда работает по задачам в Issues и через Pull Request с ревью. Репозиторий команды закрытый, мои задачи в нём:

- **Оплата подписки через Stripe Checkout** (бэкенд и фронтенд): `PaymentController`, приём вебхуков Stripe с проверкой подписи, хранение платежей и событий, тестовый платёжный шлюз для разработки, тесты контроллера и проверки подписи
- **История веса и прогресс**: REST API, сервис с расчётом прогресса, валидация входных данных, свои исключения и `GlobalExceptionHandler`, unit- и controller-тесты на JUnit
- **Интерфейс тестовых платежей и премиум-доступа** на React, e2e-тесты на Playwright
- **Карта ближайших магазинов** на OpenStreetMap

`Java 21` `Spring Boot` `Spring Security` `Spring Data JPA` `PostgreSQL` `Stripe` `JUnit` `React` `Playwright`

### 🔐 [Eatasty Auth](https://github.com/esnmnvv/usaidMarketPlace) — Spring Boot API + React
Регистрация, вход, защищённый профиль и выход. Авторизация через серверную сессию в cookie (Spring Security),
слои controller → service → repository, DTO для запросов и ответов. База: H2 по умолчанию или PostgreSQL через Spring-профиль.
Фронтенд на React по архитектуре Feature-Sliced Design.

`Java 21` `Spring Boot` `Spring Security` `JPA` `H2` `PostgreSQL` `Maven` `React`

### 🐄 [VetAI — онлайн-ветеринар](https://github.com/esnmnvv/VetAI) · [демо](https://online-vet-delta.vercel.app)
ИИ-помощник для фермеров Кыргызстана: фермер отмечает признаки болезни животного и получает уровень срочности, вероятную причину
и ближайшие ветклиники. Сделан по ТЗ (ГОСТ 19.201-78): серверная проверка ответа LLM по JSON Schema, правила безопасности,
админ-панель, PostgreSQL, CI в GitHub Actions, unit-, интеграционные и e2e-тесты.

`TypeScript` `React` `Node.js` `PostgreSQL` `Vercel` `Groq LLM` `Google Maps API`

### 📚 [Семестр — планировщик студента](https://github.com/esnmnvv/semestr)
Регистрация и вход, профиль, предметы и задания. Сервер на Express, PostgreSQL с миграциями, хеширование паролей, тесты API и браузерные тесты.

`Node.js` `Express` `PostgreSQL` `SQL` `JavaScript` `Playwright`

### 🍎 [FruitMarket](https://github.com/esnmnvv/FruitMarket)
Маркетплейс фруктов: каталог, корзина, роли продавца и администратора, свой сервер авторизации.

`React` `Zustand` `Tailwind CSS` `Node.js`

## 📫 Контакты

[![Email](https://img.shields.io/badge/Email-esenomanovkanat@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:esenomanovkanat@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-@esnmnvv-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/esnmnvv)
