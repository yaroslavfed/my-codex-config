# Глобальная настройка Codex: AGENTS.md, Skills, Project Memory и IDE MCP

Этот файл — инструкция по восстановлению глобальной конфигурации Codex после переустановки системы, смены компьютера или настройки нового рабочего места.

Подключение инструкций, skills и обоих MCP-серверов проверено на macOS. Команды для Linux и Windows приведены как инструкции восстановления; их полный сценарий в рамках этой настройки не проверялся. В частности, доступность VS Code MCP на другой ОС следует проверять по документации установленной версии расширения.

## 1. Рекомендуемая структура Git-репозитория

Храни конфигурацию в отдельном приватном репозитории:

```text
my-codex-config/
├── AGENTS.md
├── .codex/
│   └── config.example.toml
├── project-memory/
│   ├── README.md
│   └── projects/
│       ├── Карта сервисов.md
│       ├── api-gateway/
│       │   ├── api-gateway.md
│       │   └── chat-routes.md
│       └── elph-chat-server/
│           ├── elph-chat-server.md
│           └── messages.md
└── skills/
    ├── branch-report/
    ├── code-review/
    ├── codebase-design/
    ├── grilling/
    ├── learning-mode/
    ├── project-memory/
    ├── review-fixes/
    ├── senior-review/
    ├── systematic-debugging/
    ├── task-investigation/
    ├── token-efficiency/
    ├── verification-before-completion/
    └── zoom-out/
        └── SKILL.md
```

Этот репозиторий — source of truth. Все изменения в `AGENTS.md` и skills делай именно в нём. Выбери фактический путь через `CONFIG_REPO` (в PowerShell — `$CONFIG_REPO`) в начале настройки и повторно задавай его в новых терминальных сессиях. Перед клонированием замени `URL_ПРИВАТНОГО_РЕПОЗИТОРИЯ` настоящим URL. Не храни токены, персональные MCP-конфигурации или корпоративные сведения в Git без соответствующего разрешения: приватность репозитория сама по себе не разрешает перенос рабочих данных.

Codex использует глобальную директорию:

- Linux/macOS: `~/.codex`
- Windows: `%USERPROFILE%\.codex`

Не заменяй весь каталог `~/.agents/skills` ссылкой. Системные skills Codex хранятся отдельно в `~/.codex/skills/.system`.

Подключай:

- `AGENTS.md` — одним symlink;
- каждый пользовательский skill — отдельным symlink внутри `~/.agents/skills`.

---

# 2. Linux — Ubuntu 24.04

## 2.1. Клонирование

```bash
CONFIG_REPO="$HOME/Documents/my-codex-config"
mkdir -p "$(dirname "$CONFIG_REPO")"
if [ ! -d "$CONFIG_REPO/.git" ]; then
  git clone "URL_ПРИВАТНОГО_РЕПОЗИТОРИЯ" "$CONFIG_REPO"
fi
```

Проверка:

```bash
ls -la "$CONFIG_REPO"
find "$CONFIG_REPO/skills" -maxdepth 2 -name SKILL.md -print
```

## 2.2. Подготовка Codex

```bash
mkdir -p ~/.codex ~/.agents/skills
```

Не удаляй существующую:

```text
~/.codex/skills/.system
```

## 2.3. Подключение AGENTS.md

Если по целевому пути уже лежит другой файл или ссылка, сохрани его вручную под свободным именем и повтори команду:

```bash
agents_source="$CONFIG_REPO/AGENTS.md"
agents_target="$HOME/.codex/AGENTS.md"
if [ -L "$agents_target" ] && [ "$(readlink "$agents_target")" = "$agents_source" ]; then
  :
elif [ -e "$agents_target" ] || [ -L "$agents_target" ]; then
  printf 'Путь занят: %s\n' "$agents_target" >&2
else
  ln -s "$agents_source" "$agents_target"
fi
```

## 2.4. Подключение всех пользовательских skills

```bash
for skill in "$CONFIG_REPO"/skills/*; do
  [ -d "$skill" ] || continue
  skill_target="$HOME/.agents/skills/$(basename "$skill")"
  if [ -L "$skill_target" ] && [ "$(readlink "$skill_target")" = "$skill" ]; then
    continue
  fi
  if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
    printf 'Путь занят: %s\n' "$skill_target" >&2
    continue
  fi
  ln -s "$skill" "$skill_target"
done
```

При сообщении о занятом пути проверь его содержимое и перенеси вручную под свободным именем, если хочешь заменить его ссылкой

## 2.5. Проверка

```bash
ls -la ~/.codex/AGENTS.md
ls -la ~/.agents/skills
readlink -f ~/.codex/AGENTS.md
find -L ~/.agents/skills -maxdepth 2 -type f -name SKILL.md -print
cat ~/.codex/AGENTS.md
```

После этого перезапусти Codex / Codex Desktop / агент в IDE.

---

# 3. macOS

На macOS схема практически такая же, как на Linux. Укажи фактическое расположение репозитория в `CONFIG_REPO` и используй его во всех следующих командах. На текущем MacBook это `~/my-codex-config`. Если вставляешь команды с комментариями в интерактивный zsh, предварительно выполни `setopt INTERACTIVE_COMMENTS`.

## 3.1. Клонирование

```bash
CONFIG_REPO="$HOME/my-codex-config"
mkdir -p "$(dirname "$CONFIG_REPO")"
if [ ! -d "$CONFIG_REPO/.git" ]; then
  git clone "URL_ПРИВАТНОГО_РЕПОЗИТОРИЯ" "$CONFIG_REPO"
fi
```

## 3.2. Подготовка

```bash
mkdir -p ~/.codex ~/.agents/skills
```

## 3.3. Подключение AGENTS.md

```bash
agents_source="$CONFIG_REPO/AGENTS.md"
agents_target="$HOME/.codex/AGENTS.md"
if [ -L "$agents_target" ] && [ "$(readlink "$agents_target")" = "$agents_source" ]; then
  :
elif [ -e "$agents_target" ] || [ -L "$agents_target" ]; then
  printf 'Путь занят: %s\n' "$agents_target" >&2
else
  ln -s "$agents_source" "$agents_target"
fi
```

## 3.4. Подключение skills

```bash
for skill in "$CONFIG_REPO"/skills/*; do
  [ -d "$skill" ] || continue
  skill_target="$HOME/.agents/skills/$(basename "$skill")"
  if [ -L "$skill_target" ] && [ "$(readlink "$skill_target")" = "$skill" ]; then
    continue
  fi
  if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
    printf 'Путь занят: %s\n' "$skill_target" >&2
    continue
  fi
  ln -s "$skill" "$skill_target"
done
```

При сообщении о занятом пути проверь его содержимое и перенеси вручную под свободным именем, если хочешь заменить его ссылкой

## 3.5. Проверка

```bash
ls -la ~/.codex/AGENTS.md
ls -la ~/.agents/skills
find -L ~/.agents/skills -maxdepth 2 -type f -name SKILL.md -print
cat ~/.codex/AGENTS.md
```

После этого перезапусти Codex / IDE-agent.

---

# 4. Windows 11

Рекомендуемый путь для репозитория:

```text
C:\Users\<USER>\Documents\my-codex-config
```

Глобальная директория Codex:

```text
%USERPROFILE%\.codex
```

или в PowerShell:

```text
$HOME\.codex
```

## 4.1. Клонирование

PowerShell:

```powershell
$CONFIG_REPO = "$HOME\Documents\my-codex-config"
New-Item -ItemType Directory -Force -Path (Split-Path $CONFIG_REPO) | Out-Null
if (-not (Test-Path "$CONFIG_REPO\.git")) {
    git clone "URL_ПРИВАТНОГО_РЕПОЗИТОРИЯ" $CONFIG_REPO
}
```

## 4.2. Подготовка Codex

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.codex", "$HOME\.agents\skills" | Out-Null
```

Не удаляй:

```text
%USERPROFILE%\.codex\skills\.system
```

## 4.3. Разрешение symbolic links

На Windows создание symlink без запуска терминала от администратора обычно требует включённого **Developer Mode**:

```text
Settings
→ System
→ For developers
→ Developer Mode
```

Альтернатива — запуск PowerShell/Windows Terminal от имени администратора.

## 4.4. Подключение AGENTS.md

```powershell
$agentsSource = "$CONFIG_REPO\AGENTS.md"
$agentsTarget = "$HOME\.codex\AGENTS.md"
$existingAgents = Get-Item -LiteralPath $agentsTarget -Force -ErrorAction SilentlyContinue

if ($null -eq $existingAgents) {
    New-Item -ItemType SymbolicLink -Path $agentsTarget -Target $agentsSource | Out-Null
} elseif ($existingAgents.LinkType -ne 'SymbolicLink' -or $existingAgents.Target -ne $agentsSource) {
    Write-Warning "Путь занят: $agentsTarget"
}
```

При сообщении о занятом пути сохрани существующий файл или ссылку вручную под свободным именем и повтори команду

## 4.5. Подключение всех skills

```powershell
$source = "$CONFIG_REPO\skills"
$target = "$HOME\.agents\skills"

Get-ChildItem $source -Directory | ForEach-Object {
    $link = Join-Path $target $_.Name
    $existingLink = Get-Item -LiteralPath $link -Force -ErrorAction SilentlyContinue

    if ($null -eq $existingLink) {
        New-Item -ItemType SymbolicLink -Path $link -Target $_.FullName | Out-Null
    } elseif ($existingLink.LinkType -ne 'SymbolicLink' -or $existingLink.Target -ne $_.FullName) {
        Write-Warning "Путь занят: $link"
    }
}
```

При сообщении о занятом пути проверь содержимое и перенеси его вручную под свободным именем, если хочешь заменить ссылкой

## 4.6. Проверка

```powershell
Get-Item "$HOME\.codex\AGENTS.md" | Format-List *
Get-Content "$HOME\.codex\AGENTS.md"
Get-ChildItem "$HOME\.agents\skills" -Force
Get-ChildItem "$HOME\.agents\skills" -Recurse -Filter SKILL.md -Force |
    Select-Object FullName
```

После настройки перезапусти Codex / Codex Desktop / IDE-agent.

---

# 5. Проверка внутри Codex

После перезапуска создай новую сессию и спроси:

```text
Какие skills тебе доступны?
```

В ответе должны присутствовать твои skills, например:

```text
branch-report
code-review
codebase-design
grilling
learning-mode
review-fixes
project-memory
senior-review
systematic-debugging
task-investigation
token-efficiency
verification-before-completion
zoom-out
```

Для проверки `AGENTS.md`:

```text
На каком языке ты должен отвечать мне согласно глобальным инструкциям?
```

Если в `AGENTS.md` задан русский язык, Codex должен это подтвердить.

## Как выбирать skills

В репозитории 13 пользовательских skills. Для review нужны только три:

- `code-review` — обычное ревью корректности и качества кода, дублирования, шаблонного кода, применимости GRASP, SOLID и GoF, а также достаточности unit, integration и e2e тестов для бизнес-требований. Проверяет, что тесты действительно выявляют поломку поведения и не фиксируют историю изменений вместо функциональности
- `senior-review` — строгое ревью: включает `code-review`, поднимает доступную инфраструктуру в контейнерах и проверяет фичу сквозными сценариями по бизнес-требованиям
- `review-fixes` — разбирает замечания ревью, проверяет их обоснованность, исправляет подтверждённые проблемы по запросу и готовит ответы

Остальные skills выбирай по задаче: `zoom-out` и `task-investigation` для изучения системы; `grilling` для выяснения важных решений пользователя до реализации; `codebase-design` для сравнения архитектурных вариантов; `systematic-debugging` для расследования дефектов; `learning-mode` для совместной учебной разработки; `verification-before-completion` для проверки результата; `token-efficiency` для экономии контекста; `branch-report` для текста MR и Redmine.

`project-memory` хранит Markdown-заметки по репозиториям в соседней папке `project-memory/projects/`. У каждого репозитория своя папка с короткой обзорной заметкой и тематическими заметками по устойчивым сценариям. Скилл лежит в `skills/project-memory/` и находит память по относительному пути `../../project-memory` от своего реального каталога. Он помогает ответить на вопросы об устройстве сервиса, ручках и связях, а также даёт контекст для ревью, исследования задачи, расследования дефекта и `branch-report`. Агент сначала читает обзор и нужные темы, сверяет существенные сведения с текущим кодом, исправляет устаревший пункт вместо добавления противоречащего и создаёт папку для нового репозитория при первом подтверждённом знании. Если папка памяти отсутствует, основная задача продолжается.

Папку `project-memory/projects/` можно открыть как хранилище Obsidian. [Карта сервисов](project-memory/projects/Карта%20сервисов.md), обзорные заметки `[[имя-репозитория]]` и тематические ссылки `[[имя-репозитория/тема|название]]` показывают связи в графе; раздел `Связи` объясняет их назначение. Существующую ссылку `~/.agents/skills/project-memory`, если она указывает на старый отдельный скилл, замени на `"$CONFIG_REPO/skills"/project-memory` перед перезапуском Codex. Старый репозиторий памяти можно сохранить как архив, но текущие заметки находятся здесь.

`grilling` вызывай явно, когда требования или архитектурные решения ещё открыты и ответ зависит от намерения пользователя, а не от уже существующего кода. Например, нужно решить, какой сервис владеет данными или что делать при частичном отказе. Агент сначала изучает доступные факты, затем задаёт по одному важному вопросу, предлагает варианты и рекомендует решение. Результат — согласованные решения до реализации. Если требования уже определены, этот skill не нужен. `task-investigation` исследует текущую систему, а `codebase-design` сравнивает варианты устройства кода при известных требованиях.

`learning-mode` включается только по прямому запросу на учебный режим или совместную пошаговую разработку. Пользователь пишет существенную реализацию реального приложения, а агент по умолчанию полностью готовит тесты, берёт на себя рутинные правки и ведёт работу небольшими проверяемыми этапами: контракт, тест с ожидаемым падением, реализация, проверка и ревью. Агент опирается на действующий план проекта и даёт готовую реализацию по запросу пользователя.

`branch-report` выдаёт название и описание MR отдельно для каждого затронутого репозитория, а для всей задачи — один текст Redmine без раздела «Как проверить». Skill не создаёт MR и не публикует эти тексты.

Общее правило `AGENTS.md` требует сомневаться в собственных решениях и выводах, искать подтверждения и контрпримеры в требованиях, контрактах, коде и тестах и явно обозначать неопределённость при недостатке доказательств.

---

## Проверка путей Project Memory

Linux/macOS:

```bash
SKILL_DIR="$(cd "$HOME/.agents/skills/project-memory" && pwd -P)"
MEMORY_DIR="$(cd "$SKILL_DIR/../../project-memory" && pwd -P)"
printf '%s\n' "$SKILL_DIR" "$MEMORY_DIR"
ls "$MEMORY_DIR/projects"
```

Windows (для символической ссылки, созданной по данной инструкции):

```powershell
$link = Get-Item -LiteralPath "$HOME\.agents\skills\project-memory" -Force
$skillDir = $link.Target
$memoryDir = (Resolve-Path (Join-Path $skillDir "..\..\project-memory")).Path
Get-ChildItem (Join-Path $memoryDir "projects")
```

На macOS разрешение пути проверено успешно. Отдельная ссылка на каталог памяти не нужна. Затем в новой сессии рабочего проекта попроси агента применить skill `project-memory`, прочитать обзорную заметку и сверить важные факты с кодом через IDE MCP без изменения файлов. Успешное разрешение ссылки само по себе не подтверждает использование памяти агентом.

---

# 6. Глобальная конфигурация Codex и IDE MCP

Skills описывают, как агент выполняет задачу, а MCP предоставляет инструменты IDE. Все персональные настройки MCP храни вне рабочих репозиториев.

## 6.1. Конфигурация Codex

Рабочий файл: `~/.codex/config.toml` (Linux/macOS) или `%USERPROFILE%\.codex\config.toml` (Windows). Файл `.codex/config.example.toml` в репозитории — только шаблон. Не заменяй им существующий конфиг целиком.

Добавь или обнови параметр верхнего уровня перед первой секцией TOML:

```toml
project_doc_max_bytes = 65536
```

Сохрани существующие плагины, серверы и параметры авторизации. Не дублируй уже существующий ключ. Этот параметр увеличивает бюджет проектных инструкций; фактическое чтение глобального AGENTS.md и вложенных инструкций проверяй в новой сессии.

Проверка CLI:

```bash
codex --version
codex mcp list
```

Если CLI отсутствует в PATH, установи его по официальной инструкции Codex. На macOS можно использовать уже установленный CLI из приложения, если его исполняемый файл доступен; внутренний путь может изменяться при обновлениях. Desktop и CLI используют глобальную конфигурацию одного локального окружения.

## 6.2. WebStorm MCP

1. Открой Settings и найди MCP Server (обычно Tools → MCP Server).
2. Включи Enable MCP Server. Brave Mode оставь выключенным.
3. В Manual Client Configuration выбери Copy HTTP Stream Config.
4. Возьми фактический URL из скопированной конфигурации и зарегистрируй его глобально:

```bash
codex mcp add webstorm --url "http://127.0.0.1:PORT/stream"
codex mcp get webstorm
```

Замени `PORT` фактическим портом IDE. Не копируй порт между компьютерами и не фиксируй заголовок `IJ_MCP_SERVER_PROJECT_PATH` для одного проекта в глобальной конфигурации. При нескольких открытых проектах явно выбирай нужный `projectPath`, если инструмент его поддерживает. Работа без заголовка проверена с одним открытым проектом; сценарий с несколькими окнами отдельно не проверялся.

Пример секции:

```toml
[mcp_servers.webstorm]
url = "http://127.0.0.1:<PORT>/stream"
```

Оставь WebStorm открытым, начни новую сессию Codex в нужном проекте и выполни `/mcp` в CLI. В Desktop проверь MCP реальным запросом. `enabled: true` подтверждает регистрацию, а не соединение.

Функциональный тест: запроси структуру проекта, диагностику существующего файла, определение символа и цепочки вызовов. Попроси перечислить фактически вызванные инструменты, не менять файлы и не подменять MCP терминалом. Наличие `find_usages` не гарантировано: при его отсутствии явно обозначай ограничение поиска ссылок.

## 6.3. VS Code MCP

Установи расширение:

```bash
code --install-extension vscode-mcp.vscode-mcp
```

Это стороннее расширение. Перед использованием с рабочим кодом проверь его источник, разрешения и корпоративные требования безопасности. Проверенная на macOS версия сервера — 1.1.1; команды и поддерживаемые платформы могут меняться.

Сервер использует STDIO и Node.js 22 независимо от языка проекта. На macOS установи отдельную версию через Homebrew:

```bash
brew install node@22
"$(brew --prefix node@22)/bin/node" --version
echo "$(brew --prefix node@22)/bin/node"
```

Не выполняй `brew link --force node@22` и не меняй основной PATH ради MCP. На Linux используй подходящий способ отдельной установки Node.js 22 и укажи его абсолютный путь. Для Windows сначала проверь поддержку ОС расширением; не считай этот сценарий проверенным.

В VS Code через Command Palette:

1. Выполни `VS Code MCP: Set Up MCP Client`.
2. Если потребуется, выбери исполняемый файл Node.js 22.
3. Выбери `Codex — copy TOML only`.
4. Добавь полученную секцию в глобальный `config.toml`, сохранив остальные настройки.

Пример (замени заполнители фактическими путями из расширения):

```toml
[mcp_servers.vscode_mcp]
command = "<NODE_22_EXECUTABLE>"
args = ["<VSCODE_MCP_SERVER_CLI_PATH>"]
startup_timeout_sec = 10
tool_timeout_sec = 120
default_tools_approval_mode = "writes"
```

На macOS предпочитай стабильный путь `$(brew --prefix node@22)/bin/node`, вычисленный в терминале, а не путь к конкретной версии в Cellar. В TOML вставляй результат команды, а не выражение shell. Путь к `cli.mjs` может содержать версию расширения: после обновления проверь его и при необходимости повторно скопируй конфигурацию.

Открой доверенный workspace, выполни `VS Code MCP: Enable for This Workspace`, затем `VS Code MCP: Show Status`. Для первого теста оставь read enabled, write disabled и execution disabled. Запись включай через `VS Code MCP: Enable Writes for This Session` только при необходимости, запуск задач и отладки — отдельно. Ограничения MCP не заменяют разрешения самого агента.

Проверь регистрацию:

```bash
codex mcp get vscode_mcp
codex mcp get webstorm
```

Перезапусти Codex Desktop или начни новую CLI-сессию в Go-проекте. В CLI проверь `/mcp`: `not started` может означать отложенный запуск до первого вызова.

Функциональный тест: через `vscode_mcp` проверь соответствие workspace текущему каталогу, `list_instances`, `get_document_symbols`, `get_diagnostics`, `find_references` и `get_call_hierarchy` для существующей Go-функции. Не изменяй файлы. При необходимости проверь установленный gopls через `$(go env GOPATH)/bin/gopls version` (если инструменты находятся в стандартном GOPATH/bin).

В проведённых тестах последовательные вызовы прошли 8/8, параллельные — 15/15. Первоначальный `Transport closed` не воспроизвёлся, его причина не установлена. `UNSUPPORTED_ITEMS_OMITTED` и `EXTERNAL_LOCATIONS_OMITTED` означают неполные результаты; не считай такую диагностику или дерево вызовов исчерпывающими.

## 6.4. Выбор IDE и проверка репозитория

Для Go предпочитай `vscode_mcp` и gopls, для Node.js, TypeScript и NestJS — `webstorm` и `webstorm-index` при наличии. Перед вызовом проверяй соответствие проекта. При недоступности MCP используй CLI и сообщай об ограничениях. Диагностика IDE не заменяет тесты, lint, typecheck и build.

Сравни рабочее дерево до и после настройки (`git status --short --untracked-files=all`, при необходимости проверь игнорируемые файлы). Не создавай персональные MCP-файлы в проекте и не изменяй его `.gitignore` ради их скрытия.

---

# 7. Обновление конфигурации

Все изменения делай в `my-codex-config`.

После изменения проверь `git status --short`, `git diff` и `git diff --check`. Добавляй только проверенные файлы, не используй `git add .`. Например, если изменились именно эти три файла:

```bash
git add -- AGENTS.md README.md .codex/config.example.toml
git diff --cached
git commit -m "Обновил конфигурацию Codex и IDE MCP"
git push
```

Команды изменения Git выполняет пользователь или агент по его прямому запросу. Перед отправкой памяти проектов отдельно проверь отсутствие секретов и наличие разрешения на хранение корпоративных сведений в выбранном репозитории.

На другой машине:

```bash
cd "$CONFIG_REPO"
git pull
```

Windows PowerShell:

```powershell
Set-Location $CONFIG_REPO
git pull
```

После `git pull` существующие ссылки на skills и `AGENTS.md` указывают на обновлённые файлы.

Если добавлен **новый** skill, нужно создать symlink для него. Самый простой вариант — повторно выполнить цикл подключения skills для своей ОС.

Если skill удалён из репозитория, его прежняя ссылка в `~/.agents/skills` не исчезнет автоматически. Удаляй только эту ссылку после проверки, что она указывает на удалённый каталог данного репозитория.

---

# 8. Быстрое восстановление — Linux/macOS

Укажи фактический путь в `CONFIG_REPO` (на текущем MacBook — `$HOME/my-codex-config`).

```bash
CONFIG_REPO="$HOME/Documents/my-codex-config"
mkdir -p "$(dirname "$CONFIG_REPO")"
if [ ! -d "$CONFIG_REPO/.git" ]; then
  git clone "URL_ПРИВАТНОГО_РЕПОЗИТОРИЯ" "$CONFIG_REPO"
fi

mkdir -p ~/.codex ~/.agents/skills

agents_source="$CONFIG_REPO/AGENTS.md"
agents_target="$HOME/.codex/AGENTS.md"
if [ -L "$agents_target" ] && [ "$(readlink "$agents_target")" = "$agents_source" ]; then
  :
elif [ -e "$agents_target" ] || [ -L "$agents_target" ]; then
  printf 'Путь занят: %s\n' "$agents_target" >&2
else
  ln -s "$agents_source" "$agents_target"
fi

for skill in "$CONFIG_REPO"/skills/*; do
  [ -d "$skill" ] || continue
  skill_target="$HOME/.agents/skills/$(basename "$skill")"
  if [ -L "$skill_target" ] && [ "$(readlink "$skill_target")" = "$skill" ]; then
    continue
  fi
  if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
    printf 'Путь занят: %s\n' "$skill_target" >&2
    continue
  fi
  ln -s "$skill" "$skill_target"
done

find -L ~/.agents/skills -maxdepth 2 -type f -name SKILL.md -print
```

Настрой глобальный `config.toml`, лимит инструкций и MCP по разделу 6, проверь Project Memory по разделу 5. Перезапусти Codex.

---

# 9. Быстрое восстановление — Windows 11

PowerShell:

```powershell
$CONFIG_REPO = "$HOME\Documents\my-codex-config"
New-Item -ItemType Directory -Force -Path (Split-Path $CONFIG_REPO) | Out-Null
if (-not (Test-Path "$CONFIG_REPO\.git")) {
    git clone "URL_ПРИВАТНОГО_РЕПОЗИТОРИЯ" $CONFIG_REPO
}

New-Item -ItemType Directory -Force -Path "$HOME\.codex", "$HOME\.agents\skills" | Out-Null

$agentsSource = "$CONFIG_REPO\AGENTS.md"
$agentsTarget = "$HOME\.codex\AGENTS.md"
$existingAgents = Get-Item -LiteralPath $agentsTarget -Force -ErrorAction SilentlyContinue

if ($null -eq $existingAgents) {
    New-Item -ItemType SymbolicLink -Path $agentsTarget -Target $agentsSource | Out-Null
} elseif ($existingAgents.LinkType -ne 'SymbolicLink' -or $existingAgents.Target -ne $agentsSource) {
    Write-Warning "Путь занят: $agentsTarget"
}

$source = "$CONFIG_REPO\skills"
$target = "$HOME\.agents\skills"

Get-ChildItem $source -Directory | ForEach-Object {
    $link = Join-Path $target $_.Name
    $existingLink = Get-Item -LiteralPath $link -Force -ErrorAction SilentlyContinue

    if ($null -eq $existingLink) {
        New-Item -ItemType SymbolicLink -Path $link -Target $_.FullName | Out-Null
    } elseif ($existingLink.LinkType -ne 'SymbolicLink' -or $existingLink.Target -ne $_.FullName) {
        Write-Warning "Путь занят: $link"
    }
}

Get-ChildItem "$HOME\.agents\skills" -Recurse -Filter SKILL.md -Force |
    Select-Object FullName
```

Если создание `SymbolicLink` выдаёт ошибку доступа, включи Windows Developer Mode или запусти PowerShell от имени администратора.

Настрой глобальный `config.toml`, лимит инструкций и поддерживаемые MCP по разделу 6, проверь Project Memory по разделу 5. Перезапусти Codex.

---

# 10. Итоговая схема

```text
CONFIG_REPO/                    ← приватный Git-репозиторий
├── AGENTS.md
├── README.md
├── .codex/config.example.toml  ← только шаблон
├── skills/
│   ├── project-memory/SKILL.md
│   └── ...                    ← остальные 12 skills
└── project-memory/
    ├── README.md
    └── projects/

~/.codex/
├── AGENTS.md                  → CONFIG_REPO/AGENTS.md
├── config.toml                 ← локальный, не в Git
│   ├── project_doc_max_bytes
│   ├── webstorm
│   └── vscode_mcp
├── auth.json                   ← локальная авторизация
└── skills/.system/

~/.agents/skills/
├── project-memory              → CONFIG_REPO/skills/project-memory
└── ...                         → отдельные ссылки на остальные skills

Codex CLI / Desktop
├── global instructions
├── custom skills и Project Memory
├── WebStorm MCP (Streamable HTTP)
└── VS Code MCP (STDIO, Node.js 22)
```

Главное правило: **source of truth — Git-репозиторий `my-codex-config`; локальные настройки, авторизация и системные данные агентов остаются вне Git и рабочих репозиториев.**
