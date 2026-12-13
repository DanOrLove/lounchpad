<p align="center">
  <img src="docs/assets/banner.png" width="100%" alt="Lunchpad — открытый лаунчер для macOS">
</p>

<p align="center">
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-1C3380?style=for-the-badge&labelColor=0B0D11&logo=apple&logoColor=F2F3F5">
  <img alt="Swift 6" src="https://img.shields.io/badge/Swift-6.0-473DAD?style=for-the-badge&labelColor=0B0D11&logo=swift&logoColor=F2F3F5">
  <a href="LICENSE"><img alt="Лицензия MIT" src="https://img.shields.io/badge/license-MIT-1487AD?style=for-the-badge&labelColor=0B0D11"></a>
  <img alt="Версия 0.1.0" src="https://img.shields.io/badge/version-0.1.0-1487AD?style=for-the-badge&labelColor=0B0D11">
</p>

<p align="center">
  <a href="https://github.com/DanOrLove/lounchpad/raw/refs/heads/main/dist/Lunchpad-v0.1.0.dmg">
    <img height="40" alt="Скачать DMG" src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-DMG-1487AD?style=for-the-badge&labelColor=1C3380&logo=apple&logoColor=F2F3F5">
  </a>
</p>

**Lunchpad** — открытый лаунчер для macOS на SwiftUI. Показывает приложения из `/Applications` на полупрозрачном системном фоне: искать, раскладывать по папкам и открывать одной клавишей — без Dock, без лишних окон и без прав администратора.

[Почему Lunchpad](#почему-lunchpad) · [Возможности](#возможности) · [Установка](#установка) · [Горячие клавиши](#горячие-клавиши) · [Сборка](#сборка-из-исходников) · [FAQ](#faq) · [English](#english)

## Почему Lunchpad

| Минимум интерфейса | Всё на клавиатуре | Нативный SwiftUI |
| :-- | :-- | :-- |
| Одна сетка, поиск и папки. Полупрозрачный фон, никаких панелей и настроек на первом плане. | Открыть, найти, запустить — не отпуская клавиатуры: Enter запускает первый результат поиска. | Swift 6 и SwiftUI, один исполняемый пакет. Сторонних зависимостей нет. |

## Возможности

- **Сетка приложений.** Lunchpad обходит `/Applications` (включая вложенные `.app`) и показывает всё в адаптивной сетке с настоящими иконками и названиями. Клик по иконке открывает приложение.
- **Поиск.** Начните печатать — список фильтруется на лету. Enter открывает первый результат.
- **Папки.** Перетащите одно приложение на другое — они соберутся в папку. Клик по папке открывает её содержимое, двойной клик по названию переименовывает; Enter сохранит, Esc отменит.
- **Глобальная горячая клавиша.** Назначается любая клавиша или сочетание с ⌘, ⌥, ⌃ или ⇧ — лаунчер вызывается из любого приложения.
- **Запуск при входе.** Включается одним переключателем; если macOS запросит подтверждение, приложение откроет нужный раздел настроек.
- **Оттенок стекла.** Цвет полупрозрачного фона выбирается пипеткой, hex-кодом или одним из готовых пресетов.

## Установка

1. [Скачайте установщик Lunchpad](https://github.com/DanOrLove/lounchpad/raw/refs/heads/main/dist/Lunchpad-v0.1.0.dmg) и откройте файл DMG.
2. Перетащите `Lunchpad.app` в папку `Applications`, затем извлеките образ DMG.
3. При первом запуске нажмите на приложение правой кнопкой в Finder, выберите **Открыть** и подтвердите запуск.

> [!NOTE]
> Это разовое подтверждение macOS для community-сборки без подписи Developer ID. Приложение подписано ad-hoc — этого достаточно для локального запуска.

При первом запуске Lunchpad покажет короткое знакомство из трёх шагов: назначить клавишу или сочетание для открытия лаунчера и включить автозапуск. Позже обе настройки доступны в меню рядом с поиском — там же меняется оттенок фона. Лаунчер открывается во весь экран поверх рабочего стола; Esc прячет его.

Если macOS не запускает приложение, нажмите `Lunchpad.app` правой кнопкой в Finder и выберите **Открыть**. Если появилось сообщение, что приложение повреждено, удалите старую копию и скачайте DMG заново по ссылке выше.

## Горячие клавиши

| Действие | Клавиши |
| :-- | :-- |
| Открыть лаунчер | назначенная глобальная клавиша (по умолчанию ⌥Space) |
| Открыть первый результат поиска | Enter (когда в поиске есть запрос) |
| Очистить поиск | Esc |
| Закрыть папку или спрятать лаунчер | Esc |
| Переименовать папку | двойной клик по названию |
| Сохранить или отменить переименование | Enter / Esc |

Esc работает по очереди: первое нажатие очищает поиск, второе закрывает открытую папку, третье прячет лаунчер.

## Сборка из исходников

Нужны **macOS 14** или новее, **Swift 6** и **Command Line Tools for Xcode**.

```sh
xcode-select --install
git clone https://github.com/DanOrLove/lounchpad.git
cd lounchpad
./build-release.sh
```

Готовое приложение появится в `dist/Lunchpad.app`, установщик — в `dist/Lunchpad-v0.1.0.dmg`. Скрипт пересоздаёт bundle приложения с нуля, добавляет ресурсы и корректную ad-hoc-подпись для community-сборки.

| Скрипт | Что делает |
| :-- | :-- |
| `./build-release.sh` | Полная сборка: приложение + DMG. |
| `./build-app.sh` | Только приложение в `dist/Lunchpad.app`. |
| `./build-dmg.sh` | DMG из уже собранного приложения. |

Для публикации с подписью Developer ID задайте имя сертификата при сборке:

```sh
LUNCHPAD_CODESIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" ./build-release.sh
```

> [!IMPORTANT]
> Для распространения через Developer ID также нужна нотарификация Apple. Без сертификата macOS попросит вручную подтвердить первый запуск, а автозапуск может потребовать разрешения в **Системные настройки → Основные → Объекты входа**.

## Разработка

| Файл | Что делает |
| :-- | :-- |
| `Sources/Lunchpad/LunchpadApp.swift` | Точка входа приложения и конфигурация окна. |
| `Sources/Lunchpad/LauncherView.swift` | Сетка приложений, папки, поиск, настройки вида и горячая клавиша. |
| `Sources/Lunchpad/LauncherStore.swift` | Список приложений, папки и пользовательские настройки. |
| `Sources/Lunchpad/OnboardingView.swift` | Первое знакомство и захват горячей клавиши. |
| `Sources/Lunchpad/GlobalHotKeyManager.swift` | Системная горячая клавиша. |
| `Sources/Lunchpad/WindowBackdrop.swift` | Полупрозрачный фон окна и оттенок стекла. |
| `Scripts/GenerateIcon.swift` | Генерация значка приложения: PNG 1024×1024, `.iconset` и `.icns`. |

Сторонние Swift-пакеты не используются: всё, что нужно, собирается командой `swift build`. Папки хранятся в `~/Library/Application Support/Lunchpad/folders.json`, настройки — в `UserDefaults`. Сетевых запросов в коде нет.

Предложения и исправления — через [GitHub Issues](https://github.com/DanOrLove/lounchpad/issues) и Pull Requests. Перед PR прочитайте [CONTRIBUTING.md](CONTRIBUTING.md).

## FAQ

<details>
<summary>Почему macOS предупреждает, что разработчик не подтверждён?</summary>

Community-сборка не подписана сертификатом Developer ID, поэтому первый запуск нужно подтвердить вручную: правый клик по `Lunchpad.app` → **Открыть**. Это делается один раз.
</details>

<details>
<summary>Что делать, если macOS пишет «приложение повреждено»?</summary>

Удалите старую копию приложения и скачайте DMG заново по ссылке выше.
</details>

<details>
<summary>Где хранятся папки и настройки?</summary>

Папки — в `~/Library/Application Support/Lunchpad/folders.json`. Горячая клавиша, автозапуск и оттенок фона — в `UserDefaults` приложения. Ничего никуда не отправляется.
</details>

<details>
<summary>Какие приложения попадают в лаунчер?</summary>

Все `.app` из `/Applications`, включая вложенные папки. Приложения из других мест не индексируются. Список читается при запуске; обновить его вручную можно командой **⌘R** или пунктом меню «Обновить список приложений».
</details>

<details>
<summary>Автозапуск включён, но приложение не открывается при входе. Что проверить?</summary>

Откройте **Системные настройки → Основные → Объекты входа** и разрешите Lunchpad. macOS требует подтверждения для приложений, добавленных в автозапуск.
</details>

<details>
<summary>Нужны ли сторонние зависимости?</summary>

Нет. Проект собирается Swift Package Manager, сторонних Swift-пакетов нет. Для сборки достаточно Command Line Tools for Xcode.
</details>

## Лицензия

Проект распространяется по лицензии MIT — [LICENSE](LICENSE).

---

## English

<details>
<summary>Full English description</summary>

**Lunchpad** is an open-source SwiftUI launcher for macOS. It shows the apps from `/Applications` over a translucent system background: search them, group them into folders and open them with a single key — no Dock, no extra windows, no administrator rights.

### Why Lunchpad

- **Minimal interface.** One grid, search and folders over a translucent background.
- **Keyboard first.** Open, search, launch — Enter runs the first result.
- **Native SwiftUI.** Swift 6, one executable package, no third-party dependencies.

### Features

- **App grid.** Scans `/Applications` (including nested `.app` bundles) and renders an adaptive grid with real icons and names. Click an icon to open the app.
- **Search.** Type to filter the list instantly; Enter opens the first result.
- **Folders.** Drag one app onto another to create a folder. Click a folder to open it, double-click its title to rename it; Enter saves, Esc cancels.
- **Global hotkey.** Any key or a combination with ⌘, ⌥, ⌃ or ⇧ opens the launcher from any app.
- **Launch at login.** A single toggle; if macOS asks for approval, the app opens the right settings pane.
- **Background tint.** Pick the translucent backdrop color with the color picker, a hex code or a preset.

### Install

1. [Download the Lunchpad installer](https://github.com/DanOrLove/lounchpad/raw/refs/heads/main/dist/Lunchpad-v0.1.0.dmg) and open the DMG.
2. Drag `Lunchpad.app` to `Applications`, then eject the disk image.
3. On first launch, Control-click the app in Finder, choose **Open** and confirm. This one-time confirmation is required for the community build without a Developer ID.

On first launch Lunchpad shows a short three-step onboarding: assign a key or shortcut and enable launch at login. Both settings are available later in the menu next to the search field, where the background tint can be changed as well.

If macOS refuses to launch the app, Control-click `Lunchpad.app` in Finder and choose **Open**. If macOS says the app is damaged, delete the old copy and download the DMG again.

### Hotkeys

| Action | Keys |
| :-- | :-- |
| Open the launcher | assigned global key (⌥Space by default) |
| Open the first search result | Enter (with a query in the search field) |
| Clear search | Esc |
| Close a folder or hide the launcher | Esc |
| Rename a folder | double-click its title |
| Save or cancel renaming | Enter / Esc |

### Build from source

Requires macOS 14+, Swift 6 and Xcode Command Line Tools.

```sh
xcode-select --install
git clone https://github.com/DanOrLove/lounchpad.git
cd lounchpad
./build-release.sh
```

The app ends up in `dist/Lunchpad.app` and the installer in `dist/Lunchpad-v0.1.0.dmg`. The script rebuilds the app bundle from scratch, adds resources and applies a correct ad-hoc signature. `./build-app.sh` builds only the app, `./build-dmg.sh` packages an already built app into a DMG.

To sign with a Developer ID, pass the certificate name:

```sh
LUNCHPAD_CODESIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" ./build-release.sh
```

Distribution with a Developer ID also requires Apple notarization. Without a certificate macOS asks for a manual confirmation on first launch, and launch at login may need approval in **System Settings → General → Login Items**.

### Development

`Sources/Lunchpad/LauncherView.swift` — UI, app grid, folders, appearance; `LauncherStore.swift` — apps, folders, settings; `OnboardingView.swift` — first-run onboarding and hotkey capture; `GlobalHotKeyManager.swift` — system hotkey; `WindowBackdrop.swift` — translucent backdrop; `Scripts/GenerateIcon.swift` — icon generation. There are no third-party Swift packages.

### License

MIT — see [LICENSE](LICENSE).
</details>