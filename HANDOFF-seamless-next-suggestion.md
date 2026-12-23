# Handoff: бесшовная следующая подсказка после принятия (Pith)

Файл для агента, который будет реализовывать фичу локально в форке. Перед открытием PR в upstream этот файл нужно удалить из ветки: PR должен содержать только код, тесты и строку в `CHANGELOG.md`.

## Где работать

- Форк: https://github.com/Columpio/pith
- Ветка: `feat/seamless-next-suggestion`
- База: upstream `kunalgoesbyken/pith`, `master` на коммите `d8307b1` (23.12.2026). В ветке пока только этот handoff-коммит.
- Рабочая копия на этой машине: `C:\Users\kosty\AppData\Local\Temp\gigatool\pith-src` (shallow clone). Если копии нет или нужен чистый клон:
  `git clone -b feat/seamless-next-suggestion https://github.com/Columpio/pith.git`
- Remote `fork` уже добавлен в локальной копии: `https://github.com/Columpio/pith.git`.
- Upstream-репозиторий: https://github.com/kunalgoesbyken/pith

## Что нужно сделать

Сейчас Pith после принятия подсказки:

- если в подсказке остался текст (режим `tab_accepts = "phrase"`, принята только первая фраза) — остаток сразу остаётся на экране, зазора нет;
- если принята вся подсказка (`rest.trim().is_empty()`) — призрак скрывается, затем Pith ждёт `debounce_ms`, заново просит модель и только потом показывает следующую подсказку. На Gemma 4 E2B это ~60 мс паузы + ~100–300 мс генерации.

Нужно: после принятия всей подсказки показывать следующую без пустого момента, если она уже предвычислена (prefetch), и сразу запускать prefetch для следующей. Если prefetch не готов или не прошёл проверки — откатываться на текущее поведение (`withdraw` + `schedule`), то есть это best-effort, а не гарантия нулевого зазора.

Ограничения задачи:

- Меняем только это. Настройки пользователя (`%APPDATA%\Pith\config\config.toml`), пользовательские модели и Explyt CLI/терминалы не трогаем.
- Никаких изменений дефолтов и пользовательских конфигов в PR. Для локальной проверки — отдельная portable-папка `data` рядом со собранным exe.
- Стиль Pith: в коде нет комментариев (см. `CONTRIBUTING.md`), изменения минимальные, в одном месте, видимый пользователю эффект — одна строка в `CHANGELOG.md` под `## [Unreleased]`.
- В upstream PR — только после issue и назначения (`/take`), по правилам `CONTRIBUTING.md`. Сейчас PR не открываем.

## Пользовательский контекст (не часть PR)

- Pith установлен как `v0.4.4`, exe: `%LOCALAPPDATA%\PithApp\current\pith.exe`, настройки: `%APPDATA%\Pith\config\config.toml`, лог: `%LOCALAPPDATA%\Pith\data\pith.log`.
- Сейчас пользователь работает с Gemma 4 E2B: `model_path = 'C:\JBIDEProjectsTMP\llama.cpp\ggufs\gemma-4-E2B-Q4_K_M.gguf'`.
- Текущие настройки: `debounce_ms = 60`, `max_tokens = 36`, `max_words = 16`, `min_continue_logprob = -3.5`, `min_first_word_logprob = -3.0`, `min_word_end_logprob = -3.0`, `context_chars = 600`, `nearby_tokens = 100`, `min_context_chars = 4`, `auto_pause_after = 0`, `idle_unload_secs = 0`, `pause_on_battery_saver = false`, `threads = 8`, `tab_accepts = "phrase"`.
- Модель Gemma 4 E2B Q4_K_M работает на CPU; в логе типичная генерация 100–300 мс, иногда до ~400 мс.
- Установленный Pith сейчас запущен. У приложения единый мьютекс `Local\PithSingleInstance`: второй экземпляр не запустится, а передаст управление установленному. Для теста собранной версии установленный Pith нужно закрыть (tray → Quit или через `PithControl`/`WM_QUIT`), а после теста запустить обратно: `%LOCALAPPDATA%\PithApp\current\pith.exe --background`.

## Сборка и проверки

- Нужны Rust MSVC (в системе Rust 1.100.1, cargo 1.100.1), CMake (есть 4.4.5) и `libclang.dll`. Сейчас `libclang` на машине не найден; варианты из `docs/architecture.md#build-and-test`: установить LLVM или `pip install libclang` и выставить `LIBCLANG_PATH` на `clang\native` из пакета.
- Сборка: `cargo build --release -p pith` (первая сборка компилирует llama.cpp, занимает несколько минут).
- Portable-данные для запуска: создать `target\release\data`; запуск:
  `cargo run --release -p pith -- --model "C:\JBIDEProjectsTMP\llama.cpp\ggufs\gemma-4-E2B-Q4_K_M.gguf"` (модель можно скопировать или указать этот путь). Чтобы не трогать настройки пользователя, обязательно portable `data` рядом с exe.
- Перед PR/по завершении:
  - `cargo fmt --all --check`
  - `cargo clippy --locked --workspace --all-targets --features pith-windows/testing -- -D warnings`
  - `cargo clippy --locked --workspace --lib --bins -- -D clippy::unwrap_used`
  - `cargo test --locked --workspace`
  - e2e-сценарии из `crates/windows/examples/e2e` (см. `docs/architecture.md`) и ручная проверка в Notepad/Obsidian.
- `cargo test` без установленных зависимостей может не пройти на этой машине из-за libclang — это первое, что нужно решить.

## Карта кода

Ядро (без платформенных зависимостей):

- `crates/core/src/engine/mod.rs`
  - `enum Phase { Idle, Requested, Checking(Finished), Offering(Offer), Showing(Shown) }`
  - поля `Engine`: `generation: u64`, `phase`, `sent`, `ignores`, `forced`, `unlanded`, `last_accept`, `counts`, `field: Option<FieldSnapshot>` и т. д.
  - `Engine::handle(Event) -> Vec<Action>` — диспетчер событий.
- `crates/core/src/engine/events.rs`
  - `Event`: `Field`, `DebounceElapsed`, `Completed { generation, result }`, `Accept`, `AcceptWord`, `InsertFailed`, `Dismiss`, `Drawn`, `Trigger`, `SetConfig` и др.
  - `Action`: `ScheduleDebounce`, `StartCompletion { generation, request }`, `CancelCompletion`, `Warm(CompletionRequest)`, `Show { cuts, placement, style, source }`, `Hide`, `Insert`, `ArmKeys` и др.
- `crates/core/src/engine/completion.rs`
  - `schedule()` — ставит `Action::ScheduleDebounce { generation, delay_ms: config.debounce_ms }`, если поле пригодно.
  - `on_debounce(generation)` — только при совпадении `generation` и `Phase::Idle` строит `request()` и отправляет `Action::StartCompletion`.
  - `request(field)` — строит `CompletionRequest` через `build(field, &config, &primer, &recalled)`.
  - `on_completed(generation, result)` — принимает результат только если `generation == self.generation` и `Phase::Requested`; прогоняет через `suggestion()`/`checked_reply`, создаёт `Phase::Showing(Shown { text, cuts: Vec::new(), source, shown_at: Some(Instant::now()), engaged: false, counted: false, reply })` и вызывает `show_current(out)`.
- `crates/core/src/engine/accept.rs`
  - `accept_suggestion(shown, span, out)` (строки ~97–148):
    - `accepted = span.take(&suggestion)`, `rest = suggestion[accepted.len()..]`
    - `ignores.accepted(&field.app)`, `counts.record_accept`, `Action::Insert(accepted)`, `field.before.push_str(&accepted)`, `unlanded.push(Landing { ... })`
    - **если `rest.trim().is_empty()` (строки ~131–135): `forced = None; withdraw(out); generation += 1; schedule(out);` — вот этот путь и даёт зазор.**
    - иначе: `Phase::Showing(Shown { text: rest, shown_at: None, engaged: true, counted: true, reply })` и `show_current(out)` — остаток показывается сразу, без работы модели.
  - `on_accept` — точка входа из `Event::Accept` / `Event::AcceptWord`.
- `crates/core/src/engine/show.rs`
  - `Shown { text, cuts, source, shown_at, engaged, counted, reply }`
  - `withdraw()` — `Phase::Idle`, `Action::Hide`, `DisarmKeys`.
  - `reset()` — при `Phase::Requested` отправляет `Action::CancelCompletion`, увеличивает `generation`, очищает `forced`/`sent`/`unspelled`/`unlanded`.
  - `show_current` / `show_suggestion` — выбирает `cuts = candidates(&shown.text, &field.after)`, шлёт `Action::Show` (при пустом `cuts` — `give_up`).
  - `on_drawn(drawn)` — при `Drawn::Shown(index)` фиксирует `shown.text = cuts[index]`, считает `counts.record_shown()`, `arm`; при `Drawn::Nothing` — `give_up`.
- `crates/core/src/engine/typing.rs`
  - `on_field(field)` — на смену/обновление поля: `reset`, `schedule`, `typed_through` (если пользователь набирает буквы, совпадающие с призраком, остаток подсказки подрезается), `insert_pending` (ожидание вставки/landing grace), `warmable` → `Action::Warm`.
  - `on_field_lost` — `reset` и `field = None`.
- `crates/core/src/engine/trigger.rs` — `Event::Trigger`/force trigger, тоже пользуется `StartCompletion`.
- `crates/core/src/engine/dismissal.rs` — `Dismiss`/игнор, `Drawn::Nothing` и т. п.

Платформенный слой (его тоже нужно обновить, иначе не соберётся Windows/Linux/macOS):

- `crates/windows/src/run/effects.rs` (строки ~76–180): `apply(Vec<Action>)`
  - `Action::StartCompletion { generation, request }` → `self.worker.submit(generation, request)`
  - `Action::CancelCompletion` → `self.worker.cancel()`
  - `Action::Warm(request)` → `self.worker.warm(request)`
  - `Action::Show` → `self.overlay.show(...)`, затем `Event::Drawn(...)`
- `crates/windows/src/run/inbox.rs` (строки ~181–184): `completion_done(generation, result)` → `self.dispatch(Event::Completed { generation, result })`.
- `crates/app/src/setup.rs` (строки ~168–192): `spawn_worker` создаёт `DoneCallback` и шлёт `WorkerMessage::Done(generation, result)`; платформы (`crates/app/src/platform/windows.rs`, `linux.rs`, `macos.rs`) превращают это в `Inbound::Done`; `crates/windows/src/run/inbox.rs` и `crates/shell/src/run/handle.rs` диспатчат `Event::Completed`.
- `crates/infer/src/worker.rs`:
  - `Worker::submit(generation, request)` — `latest.store(generation)`, `Job::Complete(generation, request)`; `Worker::cancel()` — `latest.store(0)`; `Worker::warm(request)` — `Job::Warm(request)`.
  - В одном inference-потоке `serve` (строки ~319–380): перед вычислением проверяет `latest == generation`; если пришла более новая работа, старый `Job::Complete` отбрасывается через `Job::or_newer`. Колбэк `on_done(generation, result)` вызывается только для актуальной генерации.
  - Это важно: **нельзя просто так вызвать `submit` для prefetch** — он перезапишет `latest` и сломает текущую подсказку/следующий запрос. Нужен отдельный вид job/канал для prefetch, либо отдельная логика приоритета/отмены.

## Рекомендуемая реализация (минимальный путь)

1. **Состояние в `Engine`**: добавить кэш предвычисленной подсказки, например:
   - `prefetch: Option<Prefetched>` с полями `key`/`field_id`, `before: String` (какое `field.before` должно быть после принятия), `after: String`, `completion: Completion`, `prompt: String`, `id: u64`.
   - Отдельный монотонный `prefetch_id: u64` (не путать с `generation`, чтобы не ломать `Completed`-логику).
2. **Когда запускать prefetch**:
   - Когда подсказка реально показана: в `on_drawn` при `Phase::Showing` и `Drawn::Shown(index)` (после того как `shown.text` финализирован), либо после `on_completed`, если не ждать `Drawn`. Лучше после `on_drawn`: если отрисовка не удалась, prefetch не нужен. Не делать prefetch для `shown.reply`.
   - Гипотетический field для запроса: клон текущего `self.field`, у которого `before = field.before + shown.text` (это состояние после принятия всей подсказки), `after` прежний. `CompletionRequest` строить через `self.request(&hypothetical)`, чтобы сохранить контекст/память/стиль. `request` — приватный метод `Engine`, доступен внутри crate.
   - Отправлять новое действие, например `Action::StartPrefetch { id, request }` (или добавить поле/вариант в `StartCompletion`). В `effects.rs` вызывать новый метод `worker.prefetch(id, request)`.
   - **Worker**: добавить `Job::Prefetch(u64, CompletionRequest)` и отдельный callback/сообщение (например, `Event::Prefetched { id, result }`), чтобы результат не шёл в `Event::Completed` и не требовал `Phase::Requested`/совпадения `generation`. `serve` должен обрабатывать prefetch с низшим приоритетом: если во время prefetch пришёл обычный `Complete`, prefetch нужно отменить/выбросить (или хотя бы не блокировать надолго: модель занята одним потоком, поэтому prefetch, начатый до нажатия следующей клавиши, может задержать обычную подсказку; проверять отмену по `latest`/отдельному атому и по возможности не запускать prefetch, если поле не стабильно). Можно начать с простого: prefetch запускается только после `on_drawn`, отменяется при следующем `reset`/смене поля/`CancelCompletion`.
   - **Отмена**: при `reset`, `on_field_lost`, `Dismiss`, `SetConfig`, смене поля/текста — сбрасывать `prefetch` и слать `Action::CancelPrefetch` (или использовать существующий `CancelCompletion`, если реализовано так, что он отменяет и prefetch, но не трогает текущую показываемую подсказку).
3. **Принятие (`on_accept`/`accept_suggestion`)**:
   - В ветке `rest.trim().is_empty()` после `field.before.push_str(&accepted)` проверить: есть ли `prefetch` с `field_id`/`key` текущего поля, `before == field.before`, `after == field.after`, и результат ещё актуален.
   - Если есть — прогнать `Completion` через те же фильтры, что и обычный ответ: `suggestion(&completion, &field.before, &field.after, &self.config, Gate::Auto { ignored_in_a_row: 0 /* ignores.accepted() уже вызван выше */ }, &prompt)` (см. `crates/core/src/context/prompt.rs`). Если вернулся `Some(text)`:
     - `self.forced = None;`
     - `self.phase = Phase::Showing(Shown { text, cuts: Vec::new(), source: /* recall.source_of(field, &text) или None */, shown_at: None, engaged: true, counted: true, reply: false });`
     - `self.show_current(out);` — без `Hide`, без `ScheduleDebounce`, без `StartCompletion`. Важно: `shown_at: None` и `engaged: true/counted: true`, как у остатка фразы в текущем коде; это сохраняет возможность сразу нажать Tab ещё раз и не искажает статистику.
     - Сразу запустить prefetch для новой подсказки (шаг 2).
   - Если prefetch нет/не прошёл — оставить текущий fallback: `forced = None; withdraw(out); generation += 1; schedule(out);`.
   - Если в подсказке остался `rest` — путь не менять, он уже показывает остаток мгновенно.
4. **Инвалидация**:
   - Любое изменение `field.before`/`field.after`, смена `field_id`, `Event::Field`, `Reset`, `Dismiss`, `SetConfig`, `InsertFailed`, `on_field_lost` должны сбрасывать кэш и отменять prefetch. Сверка `before`/`after` при использовании — обязательная защита от устаревшего результата.
   - Не использовать prefetch для ответов (`shown.reply`), а также когда `field.after` не пустой/не закрывающая пунктуация (обычно такие поля и так не показывают подсказки).
   - Проверить, что prefetch не ломает `accept_race_ms`/`can_accept`: после мгновенной следующей подсказки `shown_at: None` должен позволять немедленный повторный Tab.
5. **Тесты и проверка**:
   - Юнит-тесты в `crates/core/src/engine/tests/accept.rs` (хелперы `suggest`, `suggest_field`, `field`, `completion` — в `engine/tests/mod.rs`):
     - при готовом prefetch `Event::Accept` на всю подсказку даёт `Action::Insert` + `Action::Show` с следующей подсказкой, без `Action::Hide` и без `Action::ScheduleDebounce`/`StartCompletion` (если prefetch уже готов);
     - без prefetch поведение прежнее: `Insert`, `Hide`, `ScheduleDebounce`;
     - устаревший prefetch (изменился `field.before`/`after` или поле) игнорируется и срабатывает fallback;
     - цепочка из двух принятий подряд: после первого показана вторая подсказка, после второго — третья/или fallback;
     - `rest`-путь (`tab_accepts = "phrase"`) не изменился; существующий тест `a_phrase_accept_keeps_the_rest_showing...` должен проходить.
   - Проверить property-тесты `crates/core/tests/engine_properties`: инварианты по `Action::StartCompletion`/`CancelCompletion`/`Show`/`Hide` (файл `harness/invariants.rs`) могут не знать о новых действиях — обновить аккуратно.
   - Windows e2e: добавить сценарий в `crates/windows/examples/e2e/checks/` (есть accept-chain/race тесты; посмотреть `checks/race.rs`, `checks/typing.rs`) или хотя бы прогнать существующие e2e.
   - Ручная проверка: запустить собранный Pith с portable `data`, открыть Notepad/Obsidian, набрать фразу, дождаться призрака, Tab (целиком, без запятой), убедиться, что следующая подсказка появляется сразу и в логе нет лишнего `ScheduleDebounce`; проверить, что при быстром наборе prefetch не тормозит обычные подсказки.
6. **Changelog**: в `CHANGELOG.md` под `## [Unreleased]` / `### Added` (или `Changed`, как решит мейнтейнер) одна строка вида: `- Windows/Linux/macOS: after you keep a whole suggestion, the next suggestion appears at once when it is already prepared.` Точную формулировку согласовать со стилем файла.

## Подводные камни

- **Один inference-поток**: prefetch и обычная генерация конкурируют за CPU. Если пользователь печатает, prefetch должен немедленно отменяться; иначе можно получить регресс задержки и «то есть, то нет». Возможно, prefetch стоит запускать с небольшой задержкой после появления подсказки (например, 80–150 мс) или только если подсказка уже показана и не было ввода; в handoff это решение оставить на реализацию.
- **`generation`**: сейчас это единый счётчик для `DebounceElapsed`/`Completed`; prefetch нельзя проводить через тот же `generation`, иначе `on_completed` либо проигнорирует его, либо испортит `Phase::Requested`. Нужен отдельный id/событие или явный `purpose` в `Action`/`Job`/`WorkerMessage`.
- **`Action::Warm`** уже отправляет запрос без callback в `Worker` (`Job::Warm`), но результат не возвращает — для prefetch не подходит.
- **`reset`/`CancelCompletion`**: сейчас `CancelCompletion` вызывает `worker.cancel()` → `latest.store(0)`. Если prefetch использует тот же механизм, убедиться, что отмена prefetch не сбрасывает только что запрошенную обычную генерацию.
- **Права/терминалы**: Explyt CLI и любые TUI/терминалы в эту задачу не входят; Pith их не читает по дизайну. Не пытаться «починить» это в этом PR.
- **Настройки**: не менять дефолты `Config` и не включать пользовательские значения в PR. Если фича понадобится upstream как опциональная, обсудить с мейнтейнером отдельный конфиг-ключ; локально можно оставить всегда включённой.

## Публикация в upstream (позже)

1. Открыть issue в `kunalgoesbyken/pith` с описанием: после принятия всей подсказки Pith показывает следующую только после `debounce` + новой генерации; предлагается prefetch продолжения и мгновенный показ при Tab; описать компромисс по CPU.
2. По `CONTRIBUTING.md` — комментарий `/take` и план; дождаться назначения (для первого вклада).
3. Удалить этот handoff-файл из ветки, оставить только код, тесты и строку в `CHANGELOG.md`.
4. Прогнать команды из раздела «Сборка и проверки», заполнить PR-шаблон (`.github/pull_request_template.md`), приложить «How I checked it» и скриншот/видео, если фича видима.
5. PR: `Closes #<issue>`.
