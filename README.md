<div align="center">

# 📱 I6simu

**Автономный симулятор iOS 6 для Android · Standalone iOS 6 simulator for Android**

Kotlin · Jetpack Compose · Skeuomorphism · No Internet · No Permissions

</div>

---

## 🇷🇺 Русский

**I6simu** — песочница, в которой живёт целая «iOS 6 образца 2012 года»: глянцевые иконки, кожа, лён, зелёное сукно и жёлтая бумага. Это не лаунчер: приложение работает внутри себя, без интернета и без единого разрешения.

### ✨ Возможности
- 🔒 Экран блокировки: тонкие часы, «сдвиньте для разблокировки» с переливом, камера «потянуть вверх»
- 🏠 Рабочий стол: процедурные обои (капли, рябь, классика), сетка 4×4 на двух страницах, 3D-док с отражением, Spotlight, режим дрожания (перестановка иконок), многозадачность (двойной клик по Home или свайп снизу)
- 🔔 Шторка уведомлений на льняной текстуре: погода, «Нажмите для твита», уведомления и «Clear»
- 📦 20 встроенных приложений: Сообщения (бот), Календарь, Фото, Камера (ирис-затвор), Погода, Часы (мировые, будильник, секундомер, таймер), Карты, Видео (ретро-ТВ), Заметки, Напоминания, Акции, Game Center (Пятнашки), Киоск, App Store (игры и темы), Калькулятор, Компас, Диктофон, Настройки, Утилиты → Контакты, а также Телефон (DTMF), Почта, Safari (офлайн-страницы), Музыка (синтез через AudioTrack)
- 🛡 Нет `INTERNET` и других разрешений в `AndroidManifest.xml`

### 📥 Как скачать APK
1. Откройте вкладку **Releases** репозитория.
2. Скачайте `I6simu-release.apk` (подписан автоматически) или `I6simu-debug.apk`.
3. Разрешите установку из неизвестных источников и установите.

APK также лежит в **Actions → последний запуск → Artifacts**.

### 🛠 Сборка
Положите содержимое `i6simu.zip` в корень репозитория, файл `build.yml` — в `.github/workflows/`, сделайте push в `main`. GitHub Actions сам скачает Gradle 8.7 и соберёт APK.

### 🖼 Скриншоты
| Блокировка | Рабочий стол | Заметки |
|:--:|:--:|:--:|
| _screenshot_ | _screenshot_ | _screenshot_ |

---

## 🇬🇧 English

**I6simu** is a self-contained sandbox recreating iOS 6 (2012): glossy icons, leather, linen, green felt and yellow legal pads. It is **not** a launcher — everything runs inside the app, offline, with zero permissions.

### ✨ Features
- 🔒 Lock screen with shimmering "slide to unlock" and pull-up camera
- 🏠 Home screen with procedural wallpapers, 4×4 icon grid on 2 pages, reflective 3D dock, Spotlight, jiggle mode, multitasking tray
- 🔔 Notification Center on linen texture with weather, tweet stub and "Clear"
- 📦 20 built-in apps: Messages, Calendar, Photos, Camera, Weather, Clock, Maps, Video (retro TV), Notes, Reminders, Stocks, Game Center, Newsstand, App Store, Calculator, Compass, Voice Memos, Settings, Utilities/Contacts, plus Phone, Mail, Safari and Music
- 🛡 No `INTERNET` permission and no other permissions in the manifest

### 📥 Download the APK
1. Open the **Releases** tab.
2. Download `I6simu-release.apk` (auto-signed) or `I6simu-debug.apk`.
3. Allow installs from unknown sources and install it.

### 🛠 Build
Unzip `i6simu.zip` into the repository root, put `build.yml` into `.github/workflows/`, push to `main`. GitHub Actions downloads Gradle 8.7 and builds the APK.

### 📄 Requirements
Android 8.0+ (minSdk 26), targetSdk 34.
