# Phonebook: дневник разработки

**Проект:** телефонная книга на Spring Boot
**Автор:** Андрей (andreykartashev01)
**Период:** ноябрь–декабрь 2026
**Стек:** Java, Spring Boot (Web, Data JPA, Validation, Thymeleaf), SQL Server, H2, Docker, Maven, Git, IntelliJ IDEA

---

## Оглавление

1. [Первый запуск: ошибка «порт занят»](#1-первый-запуск-ошибка-порт-занят)
2. [Убить зависший процесс (netstat + taskkill)](#2-убить-зависший-процесс-netstat--taskkill)
3. [Нужна ли Ultimate-версия IDEA](#3-нужна-ли-ultimate-версия-idea)
4. [Решение: перезагрузка](#4-решение-перезагрузка)
5. [Два файла application.properties и профили Spring](#5-два-файла-applicationproperties-и-профили-spring)
6. [Ошибка Map.of — почему красный](#6-ошибка-mapof--почему-красный)
7. [Итоги первой части: что умеет проект](#7-итоги-первой-части-что-умеет-проект)
8. [План развития: 4 шага](#8-план-развития-4-шага)
9. [Шаг 1. Пагинация](#9-шаг-1-пагинация)
10. [Шаг 2. Docker](#10-шаг-2-docker)
11. [Шаг 3. Swing-версия (план)](#11-шаг-3-swing-версия-план)
12. [Шаг 4. GitHub и резюме (план)](#12-шаг-4-github-и-резюме-план)
13. [Git: как делать коммиты правильно](#13-git-как-делать-коммиты-правильно)
14. [Ошибки Docker при первом запуске](#14-ошибки-docker-при-первом-запуске)
15. [Ждём готовности SQL Server](#15-ждём-готовности-sql-server)
16. [Шпаргалка команд](#16-шпаргалка-команд)

---

## 1. Первый запуск: ошибка «порт занят»

При запуске Spring Boot-приложения появилась ошибка:

```
Web server failed to start. Port 8092 was already in use.
```

**Причина:** на порту 8092 уже висел какой-то процесс — чаще всего это ранее запущенная
копия того же приложения, которая не завершилась (или висит в фоне).

**Порт 8092** задавался в `application.properties` через `server.port`.

---

## 2. Убить зависший процесс (netstat + taskkill)

Найти, кто слушает порт (PowerShell / cmd):

```powershell
netstat -ano | findstr :8092
```

Последняя колонка в выводе — PID процесса. Завершить его:

```powershell
taskkill /F /PID <PID>
```

Проверка: после этого `netstat` больше не должен показывать `LISTENING` на этом порту.

---

## 3. Нужна ли Ultimate-версия IDEA

**Ответ: нет.** Для Spring Boot, Maven и Thymeleaf хватает **Community Edition**.
Ultimate добавляет только удобства (продвинутая поддержка крупных фреймворков, JS/TS),
но проект на ней не нуждается.

---

## 4. Решение: перезагрузка

После перезагрузки компьютера приложение запустилось без проблем.

Перезагрузка сбрасывает разом:
- зависшие процессы Java (не завершились корректно);
- зарезервированные Windows диапазоны портов;
- кэш IDE.

**Вывод:** если `netstat` чист, а порт всё равно «занят» — проверить, не попал ли порт
в зарезервированный Windows диапазон (Hyper-V/WSL):

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
```

Если порт попадает в диапазон — просто взять другой (`server.port=8080`).

---

## 5. Два файла application.properties и профили Spring

В проекте оказалось два файла конфигурации:

- `application.properties` — H2 + H2 Console (профиль по умолчанию);
- `application-sqlserver.properties` — подключение к SQL Server.

**Важно:** работают они не «оба сразу». Spring Boot читает только `application.properties`,
а файл вида `application-{profile}.properties` активируется, только когда включён профиль.

### Способы включить профиль `sqlserver`

**Способ 1 — аргументы запуска в IDEA (рекомендуемый):**

1. Выпадающий список рядом с зелёным треугольником → «Edit Configurations».
2. В поле VM options добавить:
   ```
   -Dspring.profiles.active=sqlserver
   ```
3. Запустить.

**Способ 2 — переменная окружения** (там же, в «Environment variables»):

```
SPRING_PROFILES_ACTIVE=sqlserver
```

**Способ 3 — из кода (только для тестов, в нормальный код не тащить):**

```java
SpringApplication.setDefaultProperties(Map.of("spring.profiles.active", "sqlserver"));
```

**Проверка:** в логе при старте должна появиться строка
`The following profiles are active: sqlserver`.

### Частые ошибки с профилями

- Второй файл назван неправильно. Spring ищет строго по шаблону
  `application-{profile}.properties`. Не `application.properties.sqlserver`
  и не `sqlserver.properties`.
- Забыли сохранить файл (`Ctrl+S`).
- В `spring.datasource.url` — опечатка или случайный перенос строки.

---

## 6. Ошибка Map.of — почему красный

`Map.of(...)` — фабричный метод создания неизменяемой Map, появился в **Java 9**.

Две типичные причины красного подчёркивания:

1. **Не хватает импорта** → добавить:
   ```java
   import java.util.Map;
   ```
2. **Проект настроен на Java 8 или ниже** → `Map.of` просто не существует.

Проверить версию:
- IDEA: `File → Project Structure → Project` → поля SDK и Language level;
- Maven: в `pom.xml` — `<java.version>`.

Альтернатива для Java 8:

```java
Map<String, Object> props = new HashMap<>();
props.put("spring.profiles.active", "sqlserver");
SpringApplication.setDefaultProperties(props);
```

**Итог по кейсу:** код с `Map.of` из `main` удалён, профиль настроен через
Edit Configurations — это чище и правильнее: среда задаётся снаружи, код не трогаем.

---

## 7. Итоги первой части: что умеет проект

- Spring Boot + JPA + Thymeleaf — классический стек для вакансий Junior Java;
- два профиля: H2 (быстрая отладка) и SQL Server (основная БД);
- валидация данных (`@NotBlank`, `@Size`) — защита от мусора в базе;
- CRUD: создание, чтение, удаление контактов;
- подключение к SQL Server.

Строчки для резюме уже на этом этапе:

> Phonebook — CRUD-приложение на Spring Boot с поддержкой H2 и SQL Server,
> профили конфигурации, валидация данных.

---

## 8. План развития: 4 шага

1. **Пагинация + красивые ошибки валидации** (30–40 мин);
2. **Docker: приложение + SQL Server в docker-compose** (1–1,5 часа);
3. **Swing-версия** того же Phonebook (2–3 часа, отдельный проект);
4. **GitHub + README + формулировка для резюме** (30–40 мин).

Правило: делать строго по порядку, после каждого шага — проверка запуска и коммит.

---

## 9. Шаг 1. Пагинация

### Контроллер (было)

```java
@GetMapping("/")
public String listContacts(Model model) {
    model.addAttribute("contacts", contactRepository.findAll());
    model.addAttribute("newContact", new Contact());
    return "contacts";
}
```

### Контроллер (стало)

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;

@GetMapping("/")
public String listContacts(@PageableDefault(size = 10, sort = "id") Pageable pageable,
                           Model model) {
    Page<Contact> contactPage = contactRepository.findAll(pageable);
    model.addAttribute("contactPage", contactPage);
    model.addAttribute("newContact", new Contact());
    return "contacts";
}
```

Нюансы:
- Spring сам читает из URL параметры `?page=...&size=...`; номер страницы — **с нуля**;
- `findAll(Pageable)` встроен в `JpaRepository` — репозиторий менять не нужно;
- модель объекта теперь называется `contactPage`, а не `contacts`.

### Шаблон contacts.html

Цикл таблицы:

```html
<tr th:each="contact : ${contactPage.content}">
```

Навигация под таблицей:

```html
<div class="pagination" th:if="${contactPage.totalPages > 1}">
    <a th:href="@{/(page=${contactPage.number - 1})}"
       th:if="${!contactPage.first}">&laquo; Назад</a>

    <span th:each="i : ${#numbers.sequence(1, contactPage.totalPages)}">
        <a th:href="@{/(page=${i - 1})}"
           th:text="${i}"
           th:classappend="${i - 1 == contactPage.number} ? 'active'"></a>
    </span>

    <a th:href="@{/(page=${contactPage.number + 1})}"
       th:if="${!contactPage.last}">Вперёд &raquo;</a>
</div>
```

CSS:

```css
.pagination a { margin: 0 4px; padding: 4px 10px; text-decoration: none;
                border: 1px solid #ccc; border-radius: 4px; }
.pagination a.active { background: #337ab7; color: #fff; }
```

Ошибки валидации под полем:

```html
<span th:if="${#fields.hasErrors('name')}"
      th:errors="*{name}" class="error"></span>
```

```css
.error { color: #c0392b; font-size: 0.9em; }
```

**Проверка:** завести 11–12 контактов, открыть `?page=1` — должна появиться
вторая страница; кнопки «Назад/Вперёд» работают, активная страница подсвечена.

**Ловушка:** если после перезапуска список пуст — в шаблоне осталась старая
ссылка `${contacts}` (теперь `contactPage`).

**Результат: пагинация заработала.** ✅

---

## 10. Шаг 2. Docker

### .gitignore

```text
target/
.idea/
*.iml
*.log
.DS_Store
```

### Dockerfile

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src ./src
RUN mvn -q package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

(если проект на Java 17 — заменить `21` на `17` в обеих строках)

### docker-compose.yml (финальная исправленная версия)

```yaml
services:
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "YourStrong!Passw0rd"
      MSSQL_PID: "Developer"
    ports:
      - "1433:1433"

  app:
    build: .
    depends_on:
      - db
    environment:
      SPRING_PROFILES_ACTIVE: sqlserver
      SPRING_DATASOURCE_URL: "jdbc:sqlserver://db:1433;databaseName=phonebook;encrypt=false;trustServerCertificate=true"
      SPRING_DATASOURCE_USERNAME: sa
      SPRING_DATASOURCE_PASSWORD: "YourStrong!Passw0rd"
    ports:
      - "8081:8080"
```

Ключевые моменты:
- `db` внутри `SPRING_DATASOURCE_URL` — **имя сервиса**, а не `localhost`;
- переменные окружения `SPRING_DATASOURCE_*` переопределяют значения из
  `application-sqlserver.properties`;
- приложение снаружи доступно на `http://localhost:8081`.

### Запуск

```powershell
docker compose up --build
```

Первый запуск долгий (5–10 минут: качаются образы).

---

## 11. Шаг 3. Swing-версия (план)

Отдельный проект (`File → New → Project → Maven`, без Spring), зависимость —
Microsoft JDBC Driver (`mssql-jdbc`). Один файл `SwingPhonebook.java`.

Соответствия Delphi → Swing:
- `JFrame` — форма;
- `JTable` + `DefaultTableModel` — `TStringGrid`;
- кнопки с обработчиками — те же `OnClick`.

Скелет рабочего класса (подключение к той же таблице SQL Server):

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.sql.*;

public class SwingPhonebook extends JFrame {

    private static final String URL =
        "jdbc:sqlserver://localhost:1433;databaseName=phonebook;encrypt=false;trustServerCertificate=true";
    private static final String USER = "sa";
    private static final String PASSWORD = "YourStrong!Passw0rd";

    private final DefaultTableModel model =
        new DefaultTableModel(new Object[]{"ID", "Имя", "Телефон"}, 0);
    private final JTable table = new JTable(model);
    private final JTextField nameField = new JTextField(15);
    private final JTextField phoneField = new JTextField(15);

    public SwingPhonebook() {
        setTitle("Телефонная книга");
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new java.awt.BorderLayout(10, 10));

        JPanel form = new JPanel();
        form.add(new JLabel("Имя:"));
        form.add(nameField);
        form.add(new JLabel("Телефон:"));
        form.add(phoneField);
        JButton addBtn = new JButton("Добавить");
        JButton delBtn = new JButton("Удалить выбранное");
        form.add(addBtn);
        form.add(delBtn);

        add(new JScrollPane(table), java.awt.BorderLayout.CENTER);
        add(form, java.awt.BorderLayout.SOUTH);

        addBtn.addActionListener(e -> addContact());
        delBtn.addActionListener(e -> deleteSelected());

        setSize(600, 450);
        setLocationRelativeTo(null);
        loadContacts();
    }

    private Connection connect() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }

    private void loadContacts() {
        model.setRowCount(0);
        try (Connection c = connect();
             Statement st = c.createStatement();
             ResultSet rs = st.executeQuery("SELECT id, name, phone FROM contact ORDER BY id")) {
            while (rs.next()) {
                model.addRow(new Object[]{rs.getInt("id"),
                        rs.getString("name"), rs.getString("phone")});
            }
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Ошибка БД: " + ex.getMessage());
        }
    }

    private void addContact() {
        String name = nameField.getText().trim();
        String phone = phoneField.getText().trim();
        if (name.isEmpty() || phone.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Заполните оба поля");
            return;
        }
        try (Connection c = connect();
             PreparedStatement ps = c.prepareStatement(
                 "INSERT INTO contact (name, phone) VALUES (?, ?)")) {
            ps.setString(1, name);
            ps.setString(2, phone);
            ps.executeUpdate();
            nameField.setText("");
            phoneField.setText("");
            loadContacts();
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Ошибка БД: " + ex.getMessage());
        }
    }

    private void deleteSelected() {
        int row = table.getSelectedRow();
        if (row < 0) return;
        int id = (int) model.getValueAt(row, 0);
        try (Connection c = connect();
             PreparedStatement ps = c.prepareStatement("DELETE FROM contact WHERE id = ?")) {
            ps.setInt(1, id);
            ps.executeUpdate();
            loadContacts();
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Ошибка БД: " + ex.getMessage());
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new SwingPhonebook().setVisible(true));
    }
}
```

Требования: драйвер в classpath (зависимость в pom), таблица `contact` уже
создана веб-приложением.

---

## 12. Шаг 4. GitHub и резюме (план)

### Команды публикации

```bash
git init                    # если ещё не делали
git add .
git commit -m "Phonebook: Spring Boot CRUD, профили H2/SQL Server, валидация, пагинация, Docker"
# создать репозиторий на GitHub, затем:
git remote add origin https://github.com/<ЛОГИН>/phonebook.git
git branch -M main
git push -u origin main
```

### Каркас README.md

```markdown
# Phonebook — CRUD-приложение на Spring Boot

Учебно-портфолио приложение: ведение телефонной книги.

## Стек
- Java 21, Spring Boot 3.3 (Web, Data JPA, Validation, Thymeleaf)
- БД: SQL Server (профиль `sqlserver`) / H2 (профиль по умолчанию)
- Docker Compose (приложение + SQL Server)

## Запуск
- Локально: `mvn spring-boot:run` → http://localhost:8092
- В Docker: `docker compose up --build` → http://localhost:8081

## Возможности
- CRUD контактов, валидация полей, пагинация, выгрузка CSV
```

### Формулировка для резюме

> **Phonebook — веб-приложение на Spring Boot (Java 21, Thymeleaf, JPA).**
> Реализованы CRUD-операции, серверная валидация, пагинация. Подключение к SQL Server
> и H2 через профили конфигурации; приложение упаковано в Docker Compose вместе с БД.
> Развёртывание одной командой `docker compose up`.

Дополнительно после Swing-версии добавить: «Swing-клиент с прямым подключением
через JDBC».

---

## 13. Git: как делать коммиты правильно

### Настройка (один раз)

```bash
git config --global user.name "Твоё Имя"
git config --global user.email "твой@email.com"
```

### Рабочий цикл

```bash
git status            # что изменилось
git add .             # или точечно: git add <файл>
git commit -m "..."
git log --oneline     # проверить историю
```

### Правила хороших сообщений

- глагол в повелительном наклонении: «Добавить», «Исправить»;
- коротко и по делу;
- один логический шаг = один коммит.

Примеры:
- ✅ `Добавить пагинацию в список контактов: контроллер, шаблон, навигация`
- ✅ `Добавить Dockerfile и docker-compose.yml: приложение + SQL Server`
- ❌ «Всё починил»

### Сделанные коммиты

| Хеш (кратко)  | Сообщение |
|---------------|-----------|
| `c53eeaff`    | Добавить пагинацию в список контактов: контроллер, шаблон, навигация |
| следующий     | Добавить Dockerfile и docker-compose.yml: приложение + SQL Server |
| следующий     | Исправить MSSQL_PID и сменить порт приложения в docker-compose |

### Типичные ошибки

- коммитить `target/`, `.idea/`, `*.iml` — всегда нужен `.gitignore`;
- один гигантский коммит «всё сразу»;
- пустые или невнятные сообщения.

---

## 14. Ошибки Docker при первом запуске

### Ошибка A: демон не запущен

```
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine...
```

**Причина:** Docker Desktop не запущен. Запустить приложение Docker Desktop
(иконка кита в трее), подождать 30–60 секунд, проверить:

```powershell
docker version   # должны быть секции Client И Server
```

Если Docker Desktop не стартует вообще:
- установить/починить WSL 2: `wsl --install` (от админа) + перезагрузка;
- проверить, включена ли виртуализация в BIOS (Intel VT-x / AMD-V) —
  в Диспетчере задач → Производительность → ЦП должно быть «Виртуализация: Включено».

**Вывод:** Docker Desktop не стартует сам с Windows — запускать вручную
(или включить «Start Docker Desktop when you sign in» в его настройках).

### Ошибка B: порт 8080 занят

```
ports are not available: ... bind: Only one usage of each socket address...
```

**Причина:** что-то уже слушает 8080.

**Решение А** — освободить порт:

```powershell
netstat -ano | findstr :8080
taskkill /F /PID <PID>
```

**Решение Б (проще)** — сменить порт в compose:

```yaml
    ports:
      - "8081:8080"
```

Снаружи будет `http://localhost:8081`, внутри контейнера всё остаётся на 8080.
Выбран вариант Б.

### Ошибка C: MSSQL_PID = "Andrey"

```
ERROR: The provided PID [Andrey] is invalid. The PID must be in the form
#####-#####-#####-#####-##### ...
```

**Причина:** в `MSSQL_PID` случайно попало имя пользователя. Но `MSSQL_PID` — это
**не** имя пользователя и не PID процесса, а **Product ID — тип лицензии SQL Server**.

**Решение:**

```yaml
      MSSQL_PID: "Developer"
```

`Developer` — бесплатная редакция для разработки. (Альтернатива `Express` — тоже
бесплатная, но с лимитом 10 ГБ на базу.)

---

## 15. Ждём готовности SQL Server

SQL Server в контейнере стартует 30–60 секунд (иногда дольше). Правильные опорные
точки в логе:

- `The tempdb database has 8 data file(s)` — **не ошибка**, внутренний лог
  инициализации tempdb; процесс идёт нормально;
- `Using 'dbghelp.dll' version '4.0.5'` — тоже нормальный внутренний лог, не трогаем;
- `SQL Server is ready for client connections` — база готова;
- `Hibernate: create table contact...` — приложение подключилось и создало таблицу;
- `Tomcat started on port(s): 8080` — приложение поднялось.

**Что делать, если приложение падает с `Connection refused` на старте:**
не паниковать и не править код — база ещё не успела подняться. Подождать 1–2 минуты
или просто перезапустить `docker compose up`.

**Чего не делать:** не останавливать `Ctrl+C` на этапе tempdb/dbghelp — это не зависание,
а финальные шаги инициализации.

**После успеха проверить:**
1. `http://localhost:8081` открывается;
2. добавленный контакт сохраняется;
3. в SSMS (localhost:1433) в базе `phonebook` есть таблица `contact`.

---

## 16. Шпаргалка команд

### Git

```bash
git status
git add .
git commit -m "сообщение"
git log --oneline
git remote add origin <url>
git push -u origin main
```

### Docker

```bash
docker version                  # проверить демон
docker compose up --build       # собрать и запустить
docker compose up db            # запустить только БД
docker compose down             # остановить
docker compose down -v          # остановить и стереть данные базы
```

### Диагностика портов

```powershell
netstat -ano | findstr :<порт>
taskkill /F /PID <PID>
netsh interface ipv4 show excludedportrange protocol=tcp
```

### Spring профили

```
-Dspring.profiles.active=sqlserver      # VM options в IDEA
SPRING_PROFILES_ACTIVE=sqlserver        # переменная окружения
```

---

## Уроки проекта (чему научились)

1. «Порт занят» решается в три шага: `netstat` → `taskkill` → перезагрузка/смена порта.
2. Ultimate-версия IDEA не нужна для Spring Boot — хватает Community.
3. Два `application.properties` не работают одновременно — работает механизм профилей,
   а не «оба файла».
4. Код конфигурации в `main` — плохая практика; среду задаём снаружи.
5. Один логический шаг = один коммит с глаголом в повелительном наклонении.
6. `MSSQL_PID` — тип лицензии SQL Server, а не имя пользователя.
7. Docker: первый запуск долгий (образы + инициализация SQL Server) — это норма,
   ошибки `Connection refused` в первые секунды — тоже норма.
8. Дисциплина: после каждого работающего шага — коммит и проверка в браузере.
