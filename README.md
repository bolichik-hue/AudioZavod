# AudioZavod

**Русский** · **English** · **Deutsch** · **Español** · **中文**

[Русский](#ru) · [English](#en) · [Deutsch](#de) · [Español](#es) · [中文](#zh)

![Редактор AudioZavod](screenshots/editor.png)

---

<a id="ru"></a>

## Русский

**AudioZavod** — бесплатный локальный аудиоредактор с AI для Windows. Запишите голос, уберите паузы, шум и слова-паразиты, подложите музыку и выровняйте громкость под площадки. Всё работает на вашем компьютере: файлы никуда не загружаются, а подписок, рекламы и водяных знаков нет.

**Скачать:** [страница на сайте](https://bolik.online/audiozavod.php) · [установщик 0.026](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe) · [манифест версий](https://bolik.online/Utilits/Audio_zavod/version.json) · [GitHub](https://github.com/bolichik-hue/AudioZavod)

### Кому пригодится

- **Подкастерам** — быстро убрать паузы, шум и слова-паразиты, выровнять громкость под площадки и собрать выпуск.
- **Авторам видео и озвучки** — записать голос, почистить его, подложить музыку и подогнать по времени.
- **Музыкантам** — собрать черновой микс, обработать дорожки эффектами и плагинами, вытащить вокал или барабаны из записи.
- **Интервью, лекциям и разговорам** — распознать речь в текст и выправить запись прямо по этому тексту.
- **Блогерам и всем, кто учится** — собрать ролик или подкаст за один вечер, без освоения профессиональной студии.

### Что умеет

#### 🎚️ Монтаж и эффекты

Несколько дорожек одновременно, наглядные waveform и всё, чтобы собрать микс. Исходные файлы не меняются — любую правку можно отменить.

- **Мультитрек и waveform:** масштабирование колесом, выделение мышью, перетаскивание клипов между дорожками, плавные фейды и кроссфейды без щелчков на стыках.
- **Прослушивание с места:** клик ставит курсор, Space или «▶ С места» (P) играет с нужного момента, перемотка кликом и автопрокрутка — как в Audacity.
- **11 встроенных эффектов с пресетами:** эквалайзер, компрессор, реверберация, лимитер, дисторшн, шумовой гейт, фильтры НЧ/ВЧ, режектор, хорус и эхо — на клипе, дорожке или всём миксе.
- **VST3 и VST2:** 10 бесплатных VST3-плагинов уже в комплекте, свои плагины тоже подключаются; любой параметр можно настроить автоматизацией.
- **Запись с микрофона:** пишите голос поверх готовых дорожек с прослушиванием, калибровкой смещения и метками.

![Редактор: дорожки, waveform и инспектор](screenshots/editor.png)
*Редактор: дорожки, waveform и инспектор*

#### 🤖 15 AI-модулей — бесплатно и локально

Все AI-модули считаются прямо на вашем процессоре: без подписок, платных API и загрузки записей в облако.

- **Транскрипция речи** — текст с таймкодами, метки на таймлайне, файлы SRT/VTT/TXT для субтитров и расшифровок.
- **Удаление пауз и шумоподавление** — запись становится чище и живее.
- **Стемы** — вокал, барабаны, бас и остальное из одной записи: для караоке, ремиксов и разбора песни.
- **Автодакинг** — музыка сама приглушается, когда вы говорите.
- **Озвучка текста** — обычные голоса Windows работают офлайн, нейроголоса подключаются при желании.
- **Умный монтаж, умное завершение, авто-цепочка для голоса, растяжение времени и тона, диаризация спикеров, джингл и аутро** — 15 помощников на каждый случай.

![AI-модули](screenshots/ai.png)
*15 AI-модулей*

#### 📝 Правка по тексту

Программа распознаёт запись в текст, и вы правите выпуск как документ: удаляете слова и паузы, переносите фрагменты, а оговорку заменяете озвучкой — аудио пересобирается само.

- Слова-паразиты и паузы длиннее 0,6 секунды находятся одним действием.
- Отмена работает на уровне слов, результат умного монтажа можно сравнить «до и после».
- Достаточно написать правильный текст — программа произнесёт его и вставит на место старого.

![Правка по тексту](screenshots/transcript.png)
*Правка по тексту*

#### 📤 Экспорт и громкость под площадки

- **Форматы:** WAV, MP3, FLAC, OGG — весь микс или выделение; каждая дорожка отдельным файлом в ZIP.
- **Громкость:** нормализация по LUFS (по умолчанию −14 LUFS, как просят площадки) или по пику.
- **Метаданные:** название, исполнитель, обложка и главы из меток — в MP3, FLAC и WAV.

![Экспорт и пресеты](screenshots/export.png)
*Экспорт и пресеты*

#### 🎨 Интерфейс и языки

- **Обновлённый интерфейс 0.026:** разгруженный тулбар, палитра эффектов с поиском, быстрые кнопки на клипах, компактные дорожки 64 px, обзор проекта и онбординг при первом запуске.
- **Тема под себя:** тёмная, светлая или «как в системе», плотность интерфейса и акцентный цвет, скрытие панелей по Tab.
- **Пять языков:** интерфейс, подсказки и встроенная справка на русском, английском, немецком, испанском и китайском.
- **Обновления без хлопот:** новая версия приходит в программу сама; можно вернуться на любую из последних версий.

![Тёмная тема](screenshots/theme-dark.png)
*Тёмная тема*

![Светлая тема](screenshots/theme-light.png)
*Светлая тема*

#### 🧰 Ещё полезное

Шаблоны проектов «Подкаст», «YouTube» и «Стриминг», пресеты экспорта, пакетная обработка нескольких файлов, спектрограмма, синхронизация проекта с bolik.online, импорт MIDI в аудиодорожку и экспорт меток в MIDI, командная строка для скриптов, точное превью микса с плагинами и автоматизацией, вывод WASAPI exclusive / ASIO.

![Встроенная справка](screenshots/help.png)
*Встроенная справка на 5 языках*

### Что нового в 0.026

- Новый интерфейс: разгруженный тулбар с меню «⋯ Ещё», единые SVG-иконки, сворачиваемые секции инспектора, полоса обзора проекта.
- Палитра эффектов с поиском, пресеты-чипы и быстрый сброс параметров.
- Быстрые кнопки на клипе при наведении, компактные дорожки 64 px, подсказка времени и индикатор привязки.
- Настройки интерфейса: тема «как в системе», плотность, акцентный цвет, ширина инспектора, скрытие панелей по Tab.
- Онбординг при первом запуске, тосты с кнопкой «Повторить», справка по ? и F1.
- В 0.025 появилось прослушивание с места: Space играет с курсора или выделения, инструмент «▶ С места» (P), автопрокрутка.

### Честные ограничения

- Разделение на стемы на процессоре работает медленнее реального времени.
- Нейроголоса для озвучки требуют интернет; обычные голоса Windows работают офлайн.
- MIDI — только импорт .mid/.midi и экспорт меток; редактора нот нет.
- Плагины CLAP не поддерживаются.
- WASAPI exclusive и ASIO проигрывают готовый микс, а не отдельные дорожки в реальном времени.
- Установщик подписан самоподписанным сертификатом, поэтому SmartScreen может предупредить: нажмите **Подробнее → Всё равно запустить**.

### Системные требования

- Windows 10/11 (64-бит), WebView2 Runtime (входит в состав Microsoft Edge).
- Около 1 ГБ свободного места на диске (установщик — 503,7 МБ).
- Интернет нужен для обновлений, аккаунта и облачной синхронизации; монтаж, эффекты и AI-модули работают офлайн — плагины, AI-модели и всё необходимое уже внутри установщика.

### Установка

1. Скачайте установщик `AudioZavod-Setup-0.026.exe` со [страницы программы](https://bolik.online/audiozavod.php) или по [прямой ссылке](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe).
2. Запустите его — программа установится в `%LOCALAPPDATA%\Programs\AudioZavod` без прав администратора и создаст ярлык в меню «Пуск» (ярлык на рабочем столе — по желанию). Установщик на пяти языках; при удалении он предлагает удалить пользовательские данные.
3. Готово — ffmpeg, плагины и AI-модели уже в комплекте, доустанавливать ничего не нужно.

**Текущая версия:** 0.026 (29.12.2026)  
**Размер установщика:** 503 678 896 байт (~503,7 МБ)  
**SHA-256:** `62bd5db2beec9cf5a7135b888d02a6b47784bddcb66302eba8a92c0eac6401fe`

Проверить хеш в PowerShell:

```powershell
Get-FileHash .\AudioZavod-Setup-0.026.exe -Algorithm SHA256
```

**Обновления:** новая версия приходит в программу сама и перезапускает её; вернуться на любую из последних версий можно кнопкой с версией в правом верхнем углу окна.

### Обратная связь

- [Страница программы на сайте](https://bolik.online/audiozavod.php) — версии, онлайн-конвертер и описание.
- [Сообщество ВКонтакте «Bolik online»](https://vk.com/bolik_online) — новости и комментарии.
- [GitHub-репозиторий](https://github.com/bolichik-hue/AudioZavod) — релизы и материалы.
- [Каталог программ Bolik online](https://bolik.online).

### Лицензия

Бесплатная программа для Windows (freeware). Исходный код отдельно не публикуется. Сторонние плагины и библиотеки распространяются под собственными лицензиями.

© 2026 Болеслав Байков (Bolik.inc)


---

<a id="en"></a>

## English

**AudioZavod** is a free local AI audio editor for Windows. Record your voice, cut pauses, noise and filler words, add music and match the loudness platforms expect. Everything runs on your computer: your files are never uploaded, and there are no subscriptions, ads or watermarks.

**Download:** [website page](https://bolik.online/audiozavod.php) · [0.026 installer](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe) · [version manifest](https://bolik.online/Utilits/Audio_zavod/version.json) · [GitHub](https://github.com/bolichik-hue/AudioZavod)

### Who it is for

- **Podcasters** — quickly remove pauses, noise and filler words, match platform loudness and publish an episode.
- **Video and voice-over creators** — record your voice, clean it up, add music and fit it to the timeline.
- **Musicians** — put together a rough mix, process tracks with effects and plugins, pull vocals or drums out of a recording.
- **Interviews, lectures and conversations** — turn speech into text and fix the recording right from that text.
- **Bloggers and learners** — make a video or a podcast in one evening, without learning a professional studio.

### What it can do

#### 🎚️ Editing and effects

Several tracks at once, clear waveforms and everything you need to build a mix. Source files stay untouched — every edit can be undone.

- **Multi-track and waveform:** mouse-wheel zoom, mouse selection, clip dragging between tracks, smooth fades and click-free crossfades at the joins.
- **Play from cursor:** click to place the cursor, press Space or “▶ From cursor” (P) to play from there, click-to-seek and auto-scroll — like Audacity.
- **11 built-in effects with presets:** equalizer, compressor, reverb, limiter, distortion, noise gate, low-pass/high-pass filters, notch, chorus and echo — on a clip, a track or the whole mix.
- **VST3 and VST2:** 10 free VST3 plugins are included, and your own plugins work too; any parameter can be automated.
- **Microphone recording:** record your voice over the finished tracks with monitoring, offset calibration and markers.

![Editor: tracks, waveform and inspector](screenshots/editor.png)
*Editor: tracks, waveform and inspector*

#### 🤖 15 AI modules — free and local

All AI modules run on your own processor: no subscriptions, paid APIs or cloud uploads.

- **Speech transcription** — text with timecodes, markers on the timeline, SRT/VTT/TXT files for subtitles and transcripts.
- **Pause removal and noise reduction** — the recording becomes cleaner and livelier.
- **Stems** — vocals, drums, bass and other parts out of one recording: for karaoke, remixes and song analysis.
- **Auto-ducking** — the music lowers itself while you speak.
- **Text to speech** — Windows voices work offline, neural voices are optional.
- **Smart edit, smart ending, voice chain, time and pitch stretch, speaker diarization, jingle and outro** — 15 helpers for every job.

![AI modules](screenshots/ai.png)
*15 AI modules*

#### 📝 Edit by text

The app turns speech into text and you edit the episode like a document: remove words and pauses, move fragments, replace a slip of the tongue with voice-over — the audio rebuilds itself.

- One click finds filler words and pauses longer than 0.6 seconds.
- Undo works at word level, and the smart edit result can be compared before and after.
- Type the correct text — the app speaks it and puts it in place of the old one.

![Edit by transcript](screenshots/transcript.png)
*Edit by transcript*

#### 📤 Export and platform-ready loudness

- **Formats:** WAV, MP3, FLAC, OGG — the whole mix or the selection; every track as a separate file in a ZIP.
- **Loudness:** normalise by LUFS (−14 LUFS by default, as platforms ask) or by peak.
- **Metadata:** title, artist, cover art and chapters from markers — in MP3, FLAC and WAV.

![Export and presets](screenshots/export.png)
*Export and presets*

#### 🎨 Interface and languages

- **Refreshed 0.026 interface:** a decluttered toolbar, searchable effect palette, quick clip buttons, compact 64 px tracks, project overview and first-run onboarding.
- **Make it yours:** dark, light or system theme, interface density and accent colour, Tab to hide panels.
- **Five languages:** interface, tooltips and built-in help in Russian, English, German, Spanish and Chinese.
- **Hassle-free updates:** a new version arrives in the app by itself; you can roll back to any of the recent versions.

![Dark theme](screenshots/theme-dark.png)
*Dark theme*

![Light theme](screenshots/theme-light.png)
*Light theme*

#### 🧰 Useful extras

“Podcast”, “YouTube” and “Streaming” project templates, export presets, batch processing of several files, spectrogram, project sync with bolik.online, MIDI import into an audio track and marker export to MIDI, command line for scripts, exact mix preview with plugins and automation, WASAPI exclusive / ASIO output.

![Built-in help](screenshots/help.png)
*Built-in help in 5 languages*

### What's new in 0.026

- New interface: decluttered toolbar with a “⋯ More” menu, unified SVG icons, collapsible inspector sections, project overview strip.
- Searchable effect palette, preset chips and quick parameter reset.
- Quick clip buttons on hover, compact 64 px tracks, time tooltip and snap indicator.
- Interface settings: system theme, density, accent colour, inspector width, Tab to hide panels.
- First-run onboarding, toasts with a “Retry” button, help on ? and F1.
- 0.025 added play from cursor: Space plays from the cursor or selection, the “▶ From cursor” tool (P), auto-scroll.

### Honest limitations

- Stem separation on CPU runs slower than real time.
- Neural voices for voice-over need the internet; regular Windows voices work offline.
- MIDI is import of .mid/.midi and marker export only; there is no note editor.
- CLAP plugins are not supported.
- WASAPI exclusive and ASIO play the finished mix, not individual tracks in real time.
- The installer is signed with a self-signed certificate, so SmartScreen may warn you: click **More info → Run anyway**.

### System requirements

- Windows 10/11 (64-bit), WebView2 Runtime (included with Microsoft Edge).
- About 1 GB of free disk space (the installer is 503.7 MB).
- Internet is needed for updates, the account and cloud sync; editing, effects and AI modules work offline — plugins, AI models and everything else are inside the installer.

### Installation

1. Download `AudioZavod-Setup-0.026.exe` from the [program page](https://bolik.online/audiozavod.php) or via the [direct link](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe).
2. Run it — the app installs to `%LOCALAPPDATA%\Programs\AudioZavod` without administrator rights and creates a Start menu shortcut (a desktop shortcut is optional). The installer is available in five languages; on uninstall it offers to remove user data.
3. Done — ffmpeg, plugins and AI models are already included, nothing else to install.

**Current version:** 0.026 (29.12.2026)  
**Installer size:** 503,678,896 bytes (~503.7 MB)  
**SHA-256:** `62bd5db2beec9cf5a7135b888d02a6b47784bddcb66302eba8a92c0eac6401fe`

Verify the hash in PowerShell:

```powershell
Get-FileHash .\AudioZavod-Setup-0.026.exe -Algorithm SHA256
```

**Updates:** a new version arrives in the app by itself and restarts it; you can roll back to any of the recent versions with the version button in the top-right corner.

### Feedback

- [Program page on the website](https://bolik.online/audiozavod.php) — versions, online converter and description.
- [VK community “Bolik online”](https://vk.com/bolik_online) — news and comments.
- [GitHub repository](https://github.com/bolichik-hue/AudioZavod) — releases and materials.
- [Bolik online software catalogue](https://bolik.online).

### License

Free software for Windows (freeware). The source code is not published separately. Third-party plugins and libraries are distributed under their own licenses.

© 2026 Болеслав Байков (Bolik.inc)


---

<a id="de"></a>

## Deutsch

**AudioZavod** ist ein kostenloser lokaler KI-Audioeditor für Windows. Nehmen Sie Ihre Stimme auf, entfernen Sie Pausen, Rauschen und Füllwörter, unterlegen Sie Musik und passen Sie den Pegel an die Plattformen an. Alles läuft auf Ihrem Computer: Dateien werden nirgendwohin hochgeladen, und es gibt keine Abos, Werbung oder Wasserzeichen.

**Herunterladen:** [Seite auf der Website](https://bolik.online/audiozavod.php) · [Installationsprogramm 0.026](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe) · [Versionsmanifest](https://bolik.online/Utilits/Audio_zavod/version.json) · [GitHub](https://github.com/bolichik-hue/AudioZavod)

### Für wen ist es gedacht

- **Podcaster** — Pausen, Rauschen und Füllwörter schnell entfernen, den Pegel an die Plattformen anpassen und die Folge fertigstellen.
- **Video- und Sprachaufnahmen** — Stimme aufnehmen, bereinigen, Musik unterlegen und zeitlich anpassen.
- **Musiker** — einen Rohmix zusammenstellen, Spuren mit Effekten und Plugins bearbeiten, Gesang oder Drums aus einer Aufnahme herauslösen.
- **Interviews, Vorlesungen und Gespräche** — Sprache in Text umwandeln und die Aufnahme direkt über diesen Text korrigieren.
- **Blogger und Lernende** — ein Video oder einen Podcast an einem Abend erstellen, ohne ein Profistudio zu lernen.

### Was es kann

#### 🎚️ Schnitt und Effekte

Mehrere Spuren gleichzeitig, übersichtliche Wellenformen und alles für den Mix. Die Quelldateien bleiben unverändert — jeder Schritt lässt sich rückgängig machen.

- **Mehrspur und Wellenform:** Zoomen mit dem Mausrad, Auswahl per Maus, Verschieben von Clips zwischen Spuren, weiche Fades und knackfreie Crossfades an den Übergängen.
- **Wiedergabe ab Position:** Klick setzt den Cursor, Space oder „▶ Ab Position“ (P) spielt ab dort, Klick zum Spulen und Auto-Scroll — wie in Audacity.
- **11 eingebaute Effekte mit Presets:** EQ, Kompressor, Reverb, Limiter, Distortion, Noise Gate, Tief-/Hochpass, Notch, Chorus und Echo — auf Clip, Spur oder dem ganzen Mix.
- **VST3 und VST2:** 10 kostenlose VST3-Plugins sind enthalten, eigene Plugins lassen sich ebenfalls einbinden; jeder Parameter ist automatisierbar.
- **Mikrofonaufnahme:** Stimme über fertige Spuren aufnehmen — mit Monitoring, Offset-Kalibrierung und Marken.

![Editor: Spuren, Wellenform und Inspektor](screenshots/editor.png)
*Editor: Spuren, Wellenform und Inspektor*

#### 🤖 15 KI-Module — kostenlos und lokal

Alle KI-Module laufen direkt auf Ihrem Prozessor: ohne Abos, bezahlte APIs oder Cloud-Uploads.

- **Sprachtranskription** — Text mit Zeitcodes, Marken auf der Zeitleiste, SRT/VTT/TXT-Dateien für Untertitel und Transkripte.
- **Pausen entfernen und Rauschminderung** — die Aufnahme wird sauberer und lebendiger.
- **Stems** — Gesang, Drums, Bass und den Rest aus einer Aufnahme: für Karaoke, Remixe und Songanalyse.
- **Auto-Ducking** — die Musik wird leiser, während Sie sprechen.
- **Sprachausgabe** — Windows-Stimmen laufen offline, Neural-Stimmen sind optional.
- **Intelligenter Schnitt, intelligentes Ende, Stimmkette, Zeit- und Tonhöhendehnung, Sprecher-Diarisierung, Jingle und Outro** — 15 Helfer für jeden Fall.

![KI-Module](screenshots/ai.png)
*15 KI-Module*

#### 📝 Bearbeitung per Text

Die App wandelt Sprache in Text um, und Sie bearbeiten die Folge wie ein Dokument: Wörter und Pausen entfernen, Abschnitte verschieben, einen Versprecher per Sprachausgabe ersetzen — das Audio wird automatisch neu zusammengesetzt.

- Ein Klick findet Füllwörter und Pausen länger als 0,6 Sekunden.
- Rückgängig funktioniert auf Wortebene, das Ergebnis des intelligenten Schnitts lässt sich als Vorher/Nachher vergleichen.
- Schreiben Sie den richtigen Text — die App spricht ihn und setzt ihn an die Stelle des alten.

![Bearbeitung per Transkript](screenshots/transcript.png)
*Bearbeitung per Transkript*

#### 📤 Export und plattformgerechte Lautheit

- **Formate:** WAV, MP3, FLAC, OGG — der ganze Mix oder die Auswahl; jede Spur als eigene Datei im ZIP.
- **Lautheit:** Normalisierung nach LUFS (−14 LUFS als Standard, wie von Plattformen verlangt) oder nach Spitzenwert.
- **Metadaten:** Titel, Interpret, Cover und Kapitel aus Marken — in MP3, FLAC und WAV.

![Export und Voreinstellungen](screenshots/export.png)
*Export und Voreinstellungen*

#### 🎨 Oberfläche und Sprachen

- **Überarbeitete Oberfläche 0.026:** aufgeräumte Symbolleiste, Effekt-Palette mit Suche, Schnellknöpfe an Clips, kompakte 64-px-Spuren, Projektübersicht und Onboarding beim ersten Start.
- **Nach Ihrem Geschmack:** dunkles, helles oder System-Design, Dichte der Oberfläche und Akzentfarbe, Panels per Tab ausblenden.
- **Fünf Sprachen:** Oberfläche, Tooltips und integrierte Hilfe auf Russisch, Englisch, Deutsch, Spanisch und Chinesisch.
- **Updates ohne Aufwand:** eine neue Version kommt von selbst in die App; Sie können auf jede der letzten Versionen zurückkehren.

![Dunkles Design](screenshots/theme-dark.png)
*Dunkles Design*

![Helles Design](screenshots/theme-light.png)
*Helles Design*

#### 🧰 Nützliche Extras

Projektvorlagen „Podcast“, „YouTube“ und „Streaming“, Export-Presets, Stapelverarbeitung mehrerer Dateien, Spektrogramm, Projekt-Sync mit bolik.online, MIDI-Import in eine Audiospur und Marker-Export als MIDI, Befehlszeile für Skripte, exakte Mix-Vorschau mit Plugins und Automation, WASAPI-exclusive-/ASIO-Ausgabe.

![Integrierte Hilfe](screenshots/help.png)
*Integrierte Hilfe in 5 Sprachen*

### Neu in 0.026

- Neue Oberfläche: aufgeräumte Symbolleiste mit „⋯ Mehr“-Menü, einheitliche SVG-Icons, einklappbare Inspektor-Abschnitte, Projektübersichtsleiste.
- Effekt-Palette mit Suche, Preset-Chips und schnelles Zurücksetzen von Parametern.
- Schnellknöpfe an Clips beim Überfahren, kompakte 64-px-Spuren, Zeit-Tooltip und Rast-Indikator.
- Oberflächen-Einstellungen: System-Design, Dichte, Akzentfarbe, Breite des Inspektors, Panels per Tab ausblenden.
- Onboarding beim ersten Start, Toasts mit „Wiederholen“-Knopf, Hilfe über ? und F1.
- In 0.025 kam die Wiedergabe ab Position: Space spielt ab Cursor oder Auswahl, Werkzeug „▶ Ab Position“ (P), Auto-Scroll.

### Ehrliche Einschränkungen

- Stem-Trennung auf der CPU läuft langsamer als Echtzeit.
- Neural-Stimmen für die Sprachausgabe brauchen Internet; normale Windows-Stimmen laufen offline.
- MIDI ist nur Import von .mid/.midi und Marker-Export; einen Noteneditor gibt es nicht.
- CLAP-Plugins werden nicht unterstützt.
- WASAPI exclusive und ASIO spielen den fertigen Mix ab, nicht einzelne Spuren in Echtzeit.
- Das Installationsprogramm ist mit einem selbstsignierten Zertifikat signiert, daher kann SmartScreen warnen: **Weitere Informationen → Trotzdem ausführen**.

### Systemanforderungen

- Windows 10/11 (64 Bit), WebView2 Runtime (im Lieferumfang von Microsoft Edge).
- Etwa 1 GB freier Speicherplatz (das Installationsprogramm ist 503,7 MB groß).
- Internet wird für Updates, Konto und Cloud-Synchronisation benötigt; Schnitt, Effekte und KI-Module funktionieren offline — Plugins, KI-Modelle und alles Weitere sind im Installer enthalten.

### Installation

1. Laden Sie `AudioZavod-Setup-0.026.exe` von der [Programmseite](https://bolik.online/audiozavod.php) oder über den [Direktlink](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe) herunter.
2. Starten Sie es — das Programm wird ohne Administratorrechte nach `%LOCALAPPDATA%\Programs\AudioZavod` installiert und legt eine Verknüpfung im Startmenü an (Desktop-Verknüpfung optional). Der Installer ist in fünf Sprachen verfügbar; bei der Deinstallation bietet er an, Benutzerdaten zu entfernen.
3. Fertig — ffmpeg, Plugins und KI-Modelle sind bereits enthalten, nichts weiter zu installieren.

**Aktuelle Version:** 0.026 (29.12.2026)  
**Größe des Installationsprogramms:** 503 678 896 Bytes (~503,7 MB)  
**SHA-256:** `62bd5db2beec9cf5a7135b888d02a6b47784bddcb66302eba8a92c0eac6401fe`

Hash in PowerShell prüfen:

```powershell
Get-FileHash .\AudioZavod-Setup-0.026.exe -Algorithm SHA256
```

**Updates:** eine neue Version kommt von selbst in die App und startet sie neu; auf jede der letzten Versionen kehren Sie mit der Versions-Schaltfläche oben rechts zurück.

### Feedback

- [Programmseite auf der Website](https://bolik.online/audiozavod.php) — Versionen, Online-Konverter und Beschreibung.
- [VK-Community „Bolik online“](https://vk.com/bolik_online) — Neuigkeiten und Kommentare.
- [GitHub-Repository](https://github.com/bolichik-hue/AudioZavod) — Releases und Materialien.
- [Software-Katalog Bolik online](https://bolik.online).

### Lizenz

Kostenlose Software für Windows (Freeware). Der Quellcode wird nicht separat veröffentlicht. Drittanbieter-Plugins und -Bibliotheken stehen unter ihren eigenen Lizenzen.

© 2026 Болеслав Байков (Bolik.inc)


---

<a id="es"></a>

## Español

**AudioZavod** es un editor de audio local con IA gratuito para Windows. Graba tu voz, quita pausas, ruido y muletillas, añade música y ajusta el volumen que piden las plataformas. Todo funciona en tu ordenador: los archivos nunca se suben a ningún sitio, y no hay suscripciones, anuncios ni marcas de agua.

**Descargar:** [página en el sitio](https://bolik.online/audiozavod.php) · [instalador 0.026](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe) · [manifiesto de versiones](https://bolik.online/Utilits/Audio_zavod/version.json) · [GitHub](https://github.com/bolichik-hue/AudioZavod)

### Para quién es

- **Podcasters** — quitar rápido pausas, ruido y muletillas, ajustar el volumen a las plataformas y publicar el episodio.
- **Creadores de vídeo y locución** — grabar la voz, limpiarla, poner música y ajustarla a los tiempos.
- **Músicos** — montar una mezcla de prueba, procesar pistas con efectos y plugins, sacar la voz o la batería de una grabación.
- **Entrevistas, clases y conversaciones** — convertir la voz en texto y corregir la grabación desde ese texto.
- **Blogueros y estudiantes** — hacer un vídeo o un pódcast en una tarde, sin aprender a usar un estudio profesional.

### Qué puede hacer

#### 🎚️ Edición y efectos

Varias pistas a la vez, formas de onda claras y todo lo necesario para armar la mezcla. Los archivos originales no cambian — cualquier ajuste se puede deshacer.

- **Multipista y forma de onda:** zoom con la rueda, selección con el ratón, arrastre de clips entre pistas, fundidos suaves y fundidos cruzados sin clics en las uniones.
- **Reproducir desde el cursor:** un clic coloca el cursor; Espacio o «▶ Desde el cursor» (P) reproduce desde ahí, con salto por clic y desplazamiento automático — como en Audacity.
- **11 efectos integrados con preajustes:** ecualizador, compresor, reverberación, limitador, distorsión, puerta de ruido, filtros paso alto/bajo, notch, chorus y eco — en el clip, la pista o toda la mezcla.
- **VST3 y VST2:** incluye 10 plugins VST3 gratuitos y también puedes conectar los tuyos; cualquier parámetro se automatiza.
- **Grabación con micrófono:** graba tu voz sobre las pistas terminadas con monitorización, calibración del desfase y marcadores.

![Editor: pistas, forma de onda e inspector](screenshots/editor.png)
*Editor: pistas, forma de onda e inspector*

#### 🤖 15 módulos de IA — gratis y en local

Todos los módulos de IA se calculan en tu propio procesador: sin suscripciones, API de pago ni subidas a la nube.

- **Transcripción de voz** — texto con códigos de tiempo, marcadores en la línea de tiempo y archivos SRT/VTT/TXT para subtítulos y transcripciones.
- **Quitar pausas y reducción de ruido** — la grabación suena más limpia y viva.
- **Stems** — voz, batería, bajo y el resto de una grabación: para karaoke, remezclas y analizar una canción.
- **Auto-ducking** — la música baja sola cuando hablas.
- **Voz sintética** — las voces de Windows funcionan sin conexión, las voces neuronales son opcionales.
- **Edición inteligente, final inteligente, cadena de voz, estirar tiempo y tono, diarización de hablantes, jingle y outro** — 15 ayudantes para cada tarea.

![Módulos de IA](screenshots/ai.png)
*15 módulos de IA*

#### 📝 Edición por texto

La app convierte la voz en texto y editas el episodio como un documento: quitas palabras y pausas, mueves fragmentos, sustituyes un lapsus con locución — el audio se reconstruye solo.

- Con un clic encuentra muletillas y pausas de más de 0,6 segundos.
- Deshacer funciona a nivel de palabra y el resultado de la edición inteligente se compara antes y después.
- Escribe el texto correcto — la app lo pronuncia y lo coloca en lugar del anterior.

![Edición por transcripción](screenshots/transcript.png)
*Edición por transcripción*

#### 📤 Exportación y volumen para plataformas

- **Formatos:** WAV, MP3, FLAC, OGG — toda la mezcla o la selección; cada pista como archivo aparte en un ZIP.
- **Volumen:** normalización por LUFS (−14 LUFS por defecto, como piden las plataformas) o por pico.
- **Metadatos:** título, artista, carátula y capítulos a partir de marcadores — en MP3, FLAC y WAV.

![Exportación y preajustes](screenshots/export.png)
*Exportación y preajustes*

#### 🎨 Interfaz e idiomas

- **Interfaz renovada 0.026:** barra despejada, paleta de efectos con búsqueda, botones rápidos en los clips, pistas compactas de 64 px, vista general del proyecto y onboarding al primer inicio.
- **A tu gusto:** tema oscuro, claro o del sistema, densidad de la interfaz y color de acento, ocultar paneles con Tab.
- **Cinco idiomas:** interfaz, sugerencias y ayuda integrada en ruso, inglés, alemán, español y chino.
- **Actualizaciones sin líos:** la nueva versión llega sola a la app; puedes volver a cualquiera de las últimas versiones.

![Tema oscuro](screenshots/theme-dark.png)
*Tema oscuro*

![Tema claro](screenshots/theme-light.png)
*Tema claro*

#### 🧰 Detalles útiles

Plantillas de proyecto «Podcast», «YouTube» y «Streaming», preajustes de exportación, procesamiento por lotes de varios archivos, espectrograma, sincronización del proyecto con bolik.online, importación de MIDI a una pista de audio y exportación de marcadores a MIDI, línea de comandos para scripts, vista previa exacta de la mezcla con plugins y automatización, salida WASAPI exclusive / ASIO.

![Ayuda integrada](screenshots/help.png)
*Ayuda integrada en 5 idiomas*

### Novedades de 0.026

- Nueva interfaz: barra despejada con menú «⋯ Más», iconos SVG unificados, secciones del inspector plegables, barra de vista general del proyecto.
- Paleta de efectos con búsqueda, chips de preajustes y reinicio rápido de parámetros.
- Botones rápidos en el clip al pasar el ratón, pistas compactas de 64 px, sugerencia de tiempo e indicador de ajuste.
- Ajustes de interfaz: tema del sistema, densidad, color de acento, ancho del inspector, ocultar paneles con Tab.
- Onboarding en el primer inicio, avisos con botón «Reintentar», ayuda con ? y F1.
- En 0.025 llegó la reproducción desde el cursor: Espacio reproduce desde el cursor o la selección, herramienta «▶ Desde el cursor» (P), auto-scroll.

### Límites honestos

- La separación de stems en CPU va más lenta que el tiempo real.
- Las voces neuronales para locución necesitan internet; las voces normales de Windows funcionan sin conexión.
- MIDI es solo importar .mid/.midi y exportar marcadores; no hay editor de notas.
- Los plugins CLAP no son compatibles.
- WASAPI exclusive y ASIO reproducen la mezcla terminada, no pistas sueltas en tiempo real.
- El instalador está firmado con un certificado autofirmado, así que SmartScreen puede avisar: **Más información → Ejecutar de todas formas**.

### Requisitos

- Windows 10/11 (64 bits), WebView2 Runtime (incluido con Microsoft Edge).
- Unos 1 GB de espacio libre en disco (el instalador ocupa 503,7 MB).
- Internet es necesario para actualizaciones, cuenta y sincronización en la nube; la edición, los efectos y los módulos de IA funcionan sin conexión — plugins, modelos de IA y todo lo demás ya están dentro del instalador.

### Instalación

1. Descarga `AudioZavod-Setup-0.026.exe` desde la [página del programa](https://bolik.online/audiozavod.php) o por el [enlace directo](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe).
2. Ejecútalo — el programa se instala en `%LOCALAPPDATA%\Programs\AudioZavod` sin permisos de administrador y crea un acceso directo en el menú Inicio (acceso directo en el escritorio, opcional). El instalador está en cinco idiomas; al desinstalar ofrece eliminar los datos del usuario.
3. Listo — ffmpeg, los plugins y los modelos de IA ya vienen incluidos, no hay que instalar nada más.

**Versión actual:** 0.026 (29.12.2026)  
**Tamaño del instalador:** 503 678 896 bytes (~503,7 MB)  
**SHA-256:** `62bd5db2beec9cf5a7135b888d02a6b47784bddcb66302eba8a92c0eac6401fe`

Verificar la suma en PowerShell:

```powershell
Get-FileHash .\AudioZavod-Setup-0.026.exe -Algorithm SHA256
```

**Actualizaciones:** la nueva versión llega sola a la app y la reinicia; puedes volver a cualquiera de las últimas versiones con el botón de versión de la esquina superior derecha.

### Comentarios

- [Página del programa en el sitio](https://bolik.online/audiozavod.php) — versiones, convertidor online y descripción.
- [Comunidad VK «Bolik online»](https://vk.com/bolik_online) — noticias y comentarios.
- [Repositorio de GitHub](https://github.com/bolichik-hue/AudioZavod) — versiones y materiales.
- [Catálogo de programas Bolik online](https://bolik.online).

### Licencia

Software gratuito para Windows (freeware). El código fuente no se publica aparte. Los plugins y bibliotecas de terceros se distribuyen con sus propias licencias.

© 2026 Болеслав Байков (Bolik.inc)


---

<a id="zh"></a>

## 中文

**AudioZavod** 是一款免费的 Windows 本地 AI 音频编辑器。录制人声，去掉停顿、噪声和口头禅，配上音乐，并把响度调到平台要求的标准。一切都在你的电脑上完成：文件不会上传到任何地方，没有订阅、广告和水印。

**下载：** [官网页面](https://bolik.online/audiozavod.php) · [0.026 安装程序](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe) · [版本清单](https://bolik.online/Utilits/Audio_zavod/version.json) · [GitHub](https://github.com/bolichik-hue/AudioZavod)

### 适合谁用

- **播客作者** — 快速去掉停顿、噪声和口头禅，把响度调成平台标准，然后发布节目。
- **视频与配音创作者** — 录制人声、清理嗓音、配上音乐并对齐时间。
- **音乐人** — 搭出粗混，用效果和插件处理音轨，从录音中提取人声或鼓声。
- **采访、讲座与对话** — 把语音转成文字，直接按文字修正录音。
- **博主与学习者** — 一个晚上做出视频或播客，不用先学会专业录音棚。

### 功能亮点

#### 🎚️ 剪辑与效果

同时处理多条轨道，波形清晰，混音工具一应俱全。原始文件不会被修改——每一步都能撤销。

- **多轨与波形：** 滚轮缩放、鼠标选区、在轨道间拖动片段、柔和淡入淡出，接缝处交叉淡化无爆音。
- **从光标处播放：** 点击放置光标，按空格或「▶ 从光标处」(P) 从那里播放，点击跳转并自动滚动——像 Audacity 一样。
- **11 种内置效果及预设：** 均衡器、压缩器、混响、限制器、失真、噪声门、低通/高通滤波器、陷波、合唱和回声——可用于片段、轨道或整个混音。
- **VST3 与 VST2：** 内置 10 个免费 VST3 插件，也可接入自己的插件；任意参数都能自动化。
- **麦克风录音：** 在已有轨道上叠录人声，可边听边录，支持延迟校准和标记。

![编辑器：轨道、波形和检查器](screenshots/editor.png)
*编辑器：轨道、波形和检查器*

#### 🤖 15 个 AI 模块——免费、本地运行

所有 AI 模块都在你自己的处理器上运行：无订阅、无付费 API、不上传云端。

- **语音转写** — 带时间码的文字、时间线上的标记，以及用于字幕和文稿的 SRT/VTT/TXT 文件。
- **删除停顿与降噪** — 录音更干净、节奏更紧凑。
- **分轨** — 从一段录音中提取人声、鼓、贝斯和其余部分：适合卡拉 OK、混音和歌曲分析。
- **自动闪避** — 说话时音乐自动压低。
- **文字配音** — Windows 语音可离线使用，神经语音可选。
- **智能剪辑、智能结尾、人声处理链、时间与音高拉伸、说话人分离、片头音效与片尾** — 15 个助手应对各种场景。

![AI 模块](screenshots/ai.png)
*15 个 AI 模块*

#### 📝 按文本编辑

软件把录音识别成文字，你像改文档一样编辑节目：删除词语和停顿、移动片段、用配音替换口误——音频会自动重新拼接。

- 一键找出 0.6 秒以上的停顿和口头禅。
- 支持按词撤销，智能剪辑的结果可对比前后效果。
- 输入正确文字——软件会朗读并替换原来的片段。

![按文本编辑](screenshots/transcript.png)
*按文本编辑*

#### 📤 导出与平台响度标准

- **格式：** WAV、MP3、FLAC、OGG——整个混音或选区；每条轨道可单独导出为 ZIP 中的文件。
- **响度：** 可按 LUFS 归一化（默认 −14 LUFS，正是平台要求的标准）或按峰值归一化。
- **元数据：** 在 MP3、FLAC 和 WAV 中写入标题、艺术家、封面和由标记生成的章节。

![导出与预设](screenshots/export.png)
*导出与预设*

#### 🎨 界面与语言

- **焕新的 0.026 界面：** 简洁的工具栏、可搜索的效果面板、片段快捷按钮、64 px 紧凑轨道、项目概览和首次启动引导。
- **按你的喜好：** 深色、浅色或跟随系统主题，界面密度和强调色，按 Tab 隐藏面板。
- **五种语言：** 界面、提示和内置帮助支持俄语、英语、德语、西班牙语和中文。
- **省心更新：** 新版本会自动送到软件里；也可以回退到最近任意版本。

![深色主题](screenshots/theme-dark.png)
*深色主题*

![浅色主题](screenshots/theme-light.png)
*浅色主题*

#### 🧰 实用小功能

「播客」「YouTube」「直播」项目模板、导出预设、多文件批处理、频谱图、与 bolik.online 同步项目、把 MIDI 导入为音频轨道并把标记导出为 MIDI、用于脚本的命令行、带插件和自动化的精确混音预览、WASAPI exclusive / ASIO 输出。

![内置帮助](screenshots/help.png)
*5 种语言的内置帮助*

### 0.026 新内容

- 新界面：简洁工具栏和「⋯ 更多」菜单、统一的 SVG 图标、可折叠的检查器分区、项目概览条。
- 可搜索的效果面板、预设标签和参数快速重置。
- 鼠标悬停时的片段快捷按钮、64 px 紧凑轨道、时间提示和吸附指示。
- 界面设置：跟随系统主题、密度、强调色、检查器宽度、按 Tab 隐藏面板。
- 首次启动引导、带「重试」按钮的提示消息、按 ? 和 F1 打开帮助。
- 0.025 新增从光标处播放：空格从光标或选区播放、「▶ 从光标处」工具 (P)、自动滚动。

### 如实说明的局限

- 在 CPU 上分轨比实时速度慢。
- 配音的神经语音需要联网；普通 Windows 语音可离线使用。
- MIDI 仅支持导入 .mid/.midi 和导出标记，没有音符编辑器。
- 不支持 CLAP 插件。
- WASAPI exclusive 和 ASIO 播放的是完成的混音，而不是实时分轨播放。
- 安装程序使用自签名证书签名，SmartScreen 可能会提示：点击**更多信息 → 仍要运行**。

### 系统要求

- Windows 10/11（64 位），WebView2 Runtime（随 Microsoft Edge 提供）。
- 约 1 GB 可用磁盘空间（安装程序约 503.7 MB）。
- 更新、账户和云端同步需要联网；剪辑、效果和 AI 模块可离线使用——插件、AI 模型和其他所需内容都已内置在安装程序中。

### 安装

1. 从[程序页面](https://bolik.online/audiozavod.php)或[直接链接](https://bolik.online/Utilits/Audio_zavod/AudioZavod-Setup-0.026.exe)下载 `AudioZavod-Setup-0.026.exe`。
2. 运行它——程序会安装到 `%LOCALAPPDATA%\Programs\AudioZavod`，无需管理员权限，并在开始菜单创建快捷方式（桌面快捷方式可选）。安装程序支持五种语言；卸载时会询问是否删除用户数据。
3. 完成——ffmpeg、插件和 AI 模型都已内置，无需额外安装。

**当前版本：** 0.026（29.12.2026）  
**安装程序大小：** 503 678 896 字节（约 503.7 MB）  
**SHA-256：** `62bd5db2beec9cf5a7135b888d02a6b47784bddcb66302eba8a92c0eac6401fe`

在 PowerShell 中校验哈希：

```powershell
Get-FileHash .\AudioZavod-Setup-0.026.exe -Algorithm SHA256
```

**更新：** 新版本会自动送到软件里并重新启动；点击窗口右上角的版本按钮可回退到最近任意版本。

### 反馈

- [官网程序页面](https://bolik.online/audiozavod.php) — 版本、在线转换器和说明。
- [VK 社区「Bolik online」](https://vk.com/bolik_online) — 新闻与评论。
- [GitHub 仓库](https://github.com/bolichik-hue/AudioZavod) — 发布版本与资料。
- [Bolik online 软件目录](https://bolik.online)。

### 许可

免费的 Windows 软件（freeware）。源代码不单独公开。第三方插件和库按其各自的许可证分发。

© 2026 Болеслав Байков (Bolik.inc)
