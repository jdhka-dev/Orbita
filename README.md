<p align="center">
  <img src="docs/orbita.svg" width="100%" alt="Орбита — дневник МЭШ для Android" />
</p>

<p align="center">
  <a href="https://github.com/jdhka-dev/Orbita/raw/20d0c5436c0b52809533700f0e80dd1cdb64be77/Orbita.apk"><img src="docs/download.svg" width="174" alt="Скачать APK версии 3.1.1" /></a>
  &nbsp;
  <a href="https://github.com/jdhka-dev/Orbita/releases/tag/v3.1.1-orbita"><img src="docs/release.svg" width="155" alt="Релиз 3.1.1" /></a>
</p>

<p align="center">
  <b>Android 8.0+</b> · Kotlin · Jetpack Compose · Material 3 Expressive<br/>
  <a href="PRIVACY.md">Приватность</a> · <a href="CHANGELOG.md">История версий</a> · <a href="THIRD_PARTY_NOTICES.md">Лицензии</a>
</p>

**Орбита** — независимый клиент Московской электронной школы на основе [Дневника МЭШ Expressive](https://github.com/ametistik1337/mesh_expressive). С утра можно посмотреть, в каком кабинете первый урок, после занятий — проверить оценки и задания на завтра. Ближайшие уроки доступны и в виджете на рабочем столе.

## Дневник на телефоне

<p align="center">
  <img src="docs/screenshots/schedule.png" width="31%" alt="Расписание уроков по дням" />
  &nbsp;
  <img src="docs/screenshots/homework.png" width="31%" alt="Домашние задания по предметам" />
  &nbsp;
  <img src="docs/screenshots/marks.png" width="31%" alt="Оценки и средний балл" />
</p>

*Демонстрационные экраны исходного проекта. В «Орбите» по умолчанию используется фиолетовая тема.*

| Раздел | Что можно сделать |
| --- | --- |
| Расписание | Посмотреть время занятий, кабинеты и преподавателей |
| Домашние задания | Открыть задание и приложенные материалы |
| Оценки | Проверить средний балл и включить уведомления об изменениях |
| Оформление | Выбрать шрифт, цветовую палитру и вид значка |
| Приватность | Скрыть личные данные перед показом экрана |

## Установка и обновление

1. Скачайте [Orbita.apk](https://github.com/jdhka-dev/Orbita/raw/20d0c5436c0b52809533700f0e80dd1cdb64be77/Orbita.apk) на телефон с Android 8.0 или новее.
2. Откройте файл и подтвердите установку. Если Android запросит разрешение на установку из этого источника, после установки его можно отозвать.
3. Выберите регион и войдите в дневник. Если после входа браузер предлагает несколько приложений, выберите **Орбита**.

> [!IMPORTANT]
> Версия 3.1.1 — тестовая сборка с отладочной подписью. Вход в школьный аккаунт на реальном устройстве не проверен. Перед установкой ознакомьтесь с [памяткой о данных](PRIVACY.md).

У «Орбиты» отдельный пакет `ru.orbita.diary`. Её можно установить рядом с исходным дневником. Для обновления скачайте новый APK из [релизов](https://github.com/jdhka-dev/Orbita/releases) и установите поверх предыдущего. Проверка обновлений исходного проекта отключена.

<details>
<summary><b>Как проверить скачанный APK</b></summary>

Для файла версии 3.1.1 ожидается SHA-256

```text
68880283af0d5ecf8841de95a205234014f3f81312dd315839eecb838da32075
```

В терминале Linux выполните `sha256sum Orbita.apk`, в macOS — `shasum -a 256 Orbita.apk`, в PowerShell — `Get-FileHash .\Orbita.apk -Algorithm SHA256`. Если значения расходятся, не устанавливайте файл.

</details>

<details>
<summary><b>Сборка из исходников</b></summary>

Установите полный JDK 17, Android SDK Platform 34 и Build Tools 34.0.0. Укажите путь к SDK в `ANDROID_HOME`.

```sh
git clone https://github.com/jdhka-dev/Orbita.git
cd Orbita
./gradlew assembleDebug
```

В Windows запустите `gradlew.bat assembleDebug`. Готовый файл появится в `app/build/outputs/apk/debug/app-debug.apk`. Локальная сборка подписывается вашим отладочным ключом. Для установки обновления поверх существующей версии Android требует совпадающую подпись.

</details>

## Авторы и условия использования

Спасибо [ametistik1337](https://github.com/ametistik1337) за исходный дневник и [документацию](UPSTREAM.md). Проект распространяется по [лицензии MIT](LICENSE). Условия для библиотек, шрифтов и других ресурсов собраны в [отдельном документе](THIRD_PARTY_NOTICES.md).

«Орбита» — неофициальное приложение. Проект не представляет МЭШ или органы государственной власти.
