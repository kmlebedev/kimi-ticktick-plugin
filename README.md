# kimi-ticktick-plugin

Плагин для **Kimi Work** (десктоп), который подключает ваш аккаунт **TickTick** через официальный MCP-сервер TickTick (`https://mcp.ticktick.com`). Управляйте задачами, списками, привычками, фокус-записями и обратными отсчётами прямо из чата с Kimi.

A **Kimi Work** desktop plugin that connects your **TickTick** account through TickTick's official MCP server (`https://mcp.ticktick.com`). Manage tasks, lists, habits, focus records and countdowns right from the Kimi chat.

---

## Возможности / Features

- Задачи: поиск, создание (дата, приоритет, теги, напоминания), обновление, выполнение, удаление, перемещение между списками
- Списки и разделы: создание, переименование, просмотр невыполненных задач
- Теги, комментарии, назначение исполнителей в общих списках
- Привычки: список, создание, чек-ины
- Фокус-записи (Pomodoro) и обратные отсчёты
- Подключённые календари и события

## Требования / Requirements

- Kimi Work для macOS (десктоп)
- Аккаунт TickTick
- Node.js с `npx` — как правило, уже входит в состав Kimi Work; если нет, плагин попробует найти встроенный инструментарий Kimi, иначе установите Node.js

## Установка / Installation

### 1. Получите API-токен TickTick / Get a TickTick API token

Веб-приложение TickTick → аватар → **Settings → Account & Security → API Token** → создайте и скопируйте токен.
(Альтернатива — OAuth: если токен не задан, при первом обращении откроется браузерная авторизация.)

### 2. Сохраните токен / Save the token

```bash
echo "ВАШ_ТОКЕН" > ~/.ticktick-token
chmod 600 ~/.ticktick-token
```

Путь к файлу можно переопределить переменной окружения `TICKTICK_TOKEN_FILE`. Токен хранится только локально и никуда, кроме `api.ticktick.com`, не отправляется.

### 3. Установите плагин в Kimi Work / Install the plugin

**Вариант A — из исходников (рекомендуется для разработки):**

```bash
git clone https://github.com/kmlebedev/kimi-ticktick-plugin.git
```

Затем зарегистрируйте плагин в личном маркете:

```bash
"/Applications/Kimi.app/Contents/Resources/resources/daimon-bundle/bin/kimi-daimon" \
  kimi-plugin register-personal "$(pwd)/kimi-ticktick-plugin" \
  --share-dir "$HOME/Library/Application Support/kimi-desktop/daimon-share" --json
```

После регистрации откройте в Kimi Work **страницу плагинов → вкладка «Personal»** и нажмите **＋** у TickTick. Перезапуск не требуется.

**Вариант B — напрямую из GitHub (CLI):**

```bash
"/Applications/Kimi.app/Contents/Resources/resources/daimon-bundle/bin/kimi-daimon" \
  kimi-plugin install https://github.com/kmlebedev/kimi-ticktick-plugin \
  --share-dir "$HOME/Library/Application Support/kimi-desktop/daimon-share"
```

(При установке через CLI перезапустите Kimi Work, чтобы демон подхватил плагин.)

### 4. Проверьте / Verify

Напишите в чат Kimi, например:

- «Какие у меня задачи на сегодня?» / "What tasks do I have today?"
- «Создай задачу: подготовить презентацию завтра в 15:00, высокий приоритет»
- «Отметь "Купить молоко" выполненной»

## Как это работает / How it works

Kimi Work перенаправляет удалённые MCP-серверы плагинов через свой шлюз, поэтому прямое подключение по URL `https://mcp.ticktick.com` внутри плагина не сработало бы. Плагин запускает локальный stdio-мост [`bin/ticktick-mcp`](bin/ticktick-mcp) (обёртка над [`mcp-remote`](https://www.npmjs.com/package/mcp-remote)), который соединяется с TickTick напрямую — этот подход использует и встроенный плагин KimiCU.

```
Kimi Work ──stdio──> bin/ticktick-mcp ──Streamable HTTP──> https://mcp.ticktick.com
                            (mcp-remote)
```

## Структура / Repository layout

```
kimi.plugin.json   манифест плагина Kimi
bin/ticktick-mcp   stdio-мост: mcp-remote + Bearer/OAuth
icon.png           иконка плагина
locales/           локализация интерфейса плагина
```

## Безопасность / Security

- Токен читается из локального файла `~/.ticktick-token` (или `TICKTICK_TOKEN_FILE`) и передаётся только в заголовке `Authorization` серверу TickTick.
- При использовании OAuth токены хранит [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) локально (`~/.mcp-auth.json`).
- Никакие учётные данные не попадают в манифест плагина и в репозиторий.

## Лицензия / License

[MIT](LICENSE)
