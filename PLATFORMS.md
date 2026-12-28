# AudioZavod — реестр площадок и оформления

Обновлено: **28.12.2026**
Рабочая папка: `publisher\audiozavod` · исходники программы: `..\..\Audio_zavod` · сайт: `..\..\bolik.online` · VK CLI: `..\..\vk.bolik.online`
Фактологический бриф: `articles\analyst_brief.md` · фирменный стиль: `..\platforms\BRAND.md`

## Общие данные продукта

- **Бренд / каталог:** Болик онлайн (Bolik online) — каталог проверенных программ для Windows: видео, аудио, графика, разработка, AI, утилиты и драйверы
- **Сайт бренда:** https://bolik.online
- **Название продукта:** AudioZavod
- **Версия:** 0.019 (28.12.2026)
- **Автор / издатель:** Болеслав Байков (Bolik.inc), © 2026 (в исходниках авторство — «bolik.online»)
- **Платформа:** Windows 10/11 (64-бит)
- **Лицензия:** бесплатная (freeware), исходный код отдельно не публикуется
- **Страница программы:** https://bolik.online/audiozavod.php (canonical/hreflang указывают на `soft.bolik.online/audiozavod.php`)
- **Манифест версий:** https://bolik.online/Utilits/Audio_zavod/version.json
- **Скачать (прямой архив):** https://bolik.online/Utilits/Audio_zavod/AudioZavod-0.019-win64.zip
- **Архив:** `AudioZavod-0.019-win64.zip`, 478 610 067 байт (~478,6 МБ)
- **SHA-256:** `716b4767680aa030422919058b3359904c1c1fbdce17a25437b724e41f314395`
- **GitHub:** репозитория AudioZavod нет (у `bolichik-hue` только `VideoTools`, `scoop-bucket`, `chocolatey-videotools`, `winget-pkgs`)
- **Скриншоты:** `screenshots\editor.png`, `ai.png`, `transcript.png`, `export.png`, `inspector.png`, `help.png`, `updates.png`, `account.png`, `timeline.png`, `toolbar.png`
- **Карточки программы:** `platforms\templates\program_audiozavod_1280x720.png`, `platform_audiozavod_1200x630.png`, обложки статей `article_audiozavod_vk_1280x720.png`, `article_audiozavod_dzen_1200x630.png`, иконка `platforms\templates\audiozavod-icon.png`

## Сводка по площадкам

| Площадка | Аккаунт / ссылка | Статус | Следующий шаг |
|---|---|---|---|
| Сайт каталога (bolik.online / soft.bolik.online) | https://bolik.online/audiozavod.php | Работает: версия 0.019, 6 версий в истории, 8 скриншотов в галерее, онлайн-конвертер, счётчик Яндекс.Метрики № 115283958 | Обновить тексты страницы: там 7 AI-модулей вместо 15, нет VST2/MIDI/облака/спектрограммы/CLI |
| Манифест версий | https://bolik.online/Utilits/Audio_zavod/version.json | Работает: latest 0.019, 6 версий (0.014–0.019), совпадает с локальным `version.json` | — |
| Архив 0.019 | https://bolik.online/Utilits/Audio_zavod/AudioZavod-0.019-win64.zip | HTTP 200, `Content-Length` 478 610 067, SHA-256 совпадает | — |
| GitHub — репозиторий | — | **Репозитория AudioZavod нет**; поиск по `bolichik-hue` → 0 | По аналогии с Video Tools: создать `bolichik-hue/AudioZavod` (README из `README.md`, скриншоты) и релиз с архивом |
| GitHub — Scoop bucket / Chocolatey / winget | https://github.com/bolichik-hue/scoop-bucket · `chocolatey-videotools` · `winget-pkgs` | Пакеты есть только для Video Tools | Для AudioZavod не готовились |
| ВКонтакте — сообщество | https://vk.com/bolik_online · id `-191694388` | Сообщество оформлено (общее для Bolik online); лонгрид и пост про AudioZavod — черновики; наличие старых постов про AudioZavod не проверено (VK_USER_TOKEN пуст, `wall.get` с ключом сообщества недоступен) | Опубликовать лонгрид и/или пост из `platforms\vk\longread.md` / `post.md` |
| Дзен (Яндекс) | Канал «Болик онлайн»: https://dzen.ru/id/6b251228e135cb44ad39f178 | Канал оформлен; статьи про AudioZavod — черновик `platforms\dzen\article.md`; публикации не проверялись | Опубликовать статью с обложкой и скриншотами |
| Habr | Аккаунт `bolichik` | Пауза: тексты нейросетевого происхождения отклоняются (п.4 Правил); актуально для любых программ | Не публиковать сгенерированный текст |
| AlternativeTo | https://alternativeto.net/ | Заявки для AudioZavod нет | Подготовить карточку при необходимости |
| Softpedia / MajorGeeks | — | Заявки для AudioZavod нет | — |
| itch.io | — | Заявки для AudioZavod нет | — |
| Microsoft Store | — | Незавершённая регистрация разработчика (общая с Video Tools), MSIX для AudioZavod не готовился | — |

## Графика

Фирменный стиль и генераторы общие: `..\platforms\BRAND.md`, `..\platforms\brandlib.py`, `..\platforms\make_content.py`.

- **Карточка программы:** `platforms\templates\program_audiozavod_1280x720.png`, `platform_audiozavod_1200x630.png` (иконка `audiozavod-icon.png`, текст «AudioZavod — Локальный аудиоредактор с AI для Windows: мультитрек, эффекты, VST3/VST2 и экспорт», ссылка `bolik.online/audiozavod.php`).
- **Аватар и обложки сообществ/каналов:** те же, что у Bolik online (общий бренд): `..\platforms\vk\*`, `..\platforms\dzen\*` и т.д.
- **Скриншоты:** `screenshots\` — копии из `Audio_zavod\site_src\img\audiozavod\` (10 шт.: editor 1424×749, ai/transcript/export/help/account/updates 1424×805, timeline 1025×562, inspector 399×659, toolbar 1424×118).

Пересобрать карточку:

```powershell
# из папки publisher
python platforms\make_content.py program --title "AudioZavod" --icon audiozavod\platforms\templates\audiozavod-icon.png `
  --subtitle "Локальный аудиоредактор с AI для Windows: мультитрек, эффекты, VST3/VST2 и экспорт" `
  --bullets "AI-транскрипция · 11 эффектов · VST3/VST2 · LUFS · MIDI · CLI" `
  --url "bolik.online/audiozavod.php" --size 1280x720 --out audiozavod\platforms\templates\program_audiozavod_1280x720.png
```

## Материалы

| Файл | Что это |
|---|---|
| `README.md` | README для будущего GitHub-репозитория (5 языков, скриншоты, установка, SHA-256) |
| `articles\analyst_brief.md` | Фактологический бриф (сверка 28.12.2026) |
| `platforms\vk\longread.md` | Черновик статьи-лонгрида для ВКонтакте |
| `platforms\vk\post.md` | Черновик короткого поста-анонса для ВКонтакте |
| `platforms\vk\README.md` | Заметки по публикации в VK, UTM, хештеги |
| `platforms\dzen\article.md` | Черновик статьи для Дзена |
| `platforms\dzen\README.md` | Заметки по публикации в Дзене |
| `screenshots\` | 10 скриншотов программы |
| `platforms\templates\` | Карточки программы и иконка |

## Детали по площадкам

### Сайт bolik.online

- Страница программы: https://bolik.online/audiozavod.php (канонический URL — `soft.bolik.online/audiozavod.php`).
- Манифест и архивы: `Utilits/Audio_zavod/` (в манифесте хранится до 10 версий, старые архивы удаляются при деплое).
- На странице: описание, монтаж и эффекты (6 карточек), AI-модули (7 карточек — отстаёт от версии 0.019, где 15 модулей), онлайн-конвертер (ffmpeg.wasm, до 300 МБ, нормализация −14 LUFS), галерея из 8 скриншотов, скачивание, история версий, SHA-256.
- Деплой: `Audio_zavod\scripts\deploy.py` (README программы отмечает переезд с FTP reg.ru на облако Beget — раздел деплоя требует обновления).

### ВКонтакте

- Сообщество: «Bolik online» — https://vk.com/bolik_online, id `-191694388`.
- Материалы: `platforms\vk\longread.md`, `platforms\vk\post.md`, `platforms\vk\README.md`.
- UTM:
  - статья: `https://bolik.online/audiozavod.php?utm_source=vk&utm_medium=article&utm_campaign=audiozavod`
  - пост: `https://bolik.online/audiozavod.php?utm_source=vk&utm_medium=social&utm_campaign=audiozavod`
- CLI: `..\..\vk.bolik.online` (`node vk.mjs check`, `node vk.mjs post "…" --attach "…"`). Ключ сообщества (`VK_TOKEN`) умеет `wall.post`; `wall.get` с ним недоступен (нужен `VK_USER_TOKEN`, сейчас пуст).
- Хештеги: `#AudioZavod #аудиоредактор #монтажзвука #подкасты #Windows #бесплатныепрограммы #bolikonline`.

### Дзен (Яндекс)

- Канал «Болик онлайн»: https://dzen.ru/id/6b251228e135cb44ad39f178.
- Материалы: `platforms\dzen\article.md`, `platforms\dzen\README.md`.
- UTM: `https://bolik.online/audiozavod.php?utm_source=zen&utm_medium=article&utm_campaign=audiozavod`.
- Публикация — через Дзен-Студию (обложка + скриншоты в редакторе).

### GitHub

- Репозитория AudioZavod нет; аккаунт `bolichik-hue`. Для публикации по аналогии с Video Tools нужны: репозиторий `AudioZavod` с `README.md` (5 языков) и `screenshots/`, релиз с архивом `AudioZavod-0.019-win64.zip` (478,6 МБ), social preview.
- Ссылки на GitHub в статьях **не давать**, пока репозиторий не создан.

## Журнал изменений

- **28.12.2026** — создан пакет публикации AudioZavod в `publisher\audiozavod`: `README.md` (5 языков), `PLATFORMS.md`, фактологический бриф (`articles\analyst_brief.md`), черновики статей для VK и Дзена, заметки по площадкам, скриншоты (10 шт.), карточки программы. Факты сверены: версия 0.019, архив 478 610 067 байт, SHA-256 `716b4767…`, 127+13 тестов, 15 AI-модулей, 11 встроенных эффектов.
