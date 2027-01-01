# Авторы и лицензии

«Орбита» — независимая версия [Дневника МЭШ Expressive](https://github.com/ametistik1337/mesh_expressive). Исходный код и изменения проекта распространяются на условиях [MIT](LICENSE). Уведомление об авторских правах ametistik1337 сохранено в репозитории и в [APK](app/src/main/assets/LICENSE.txt).

У сторонних компонентов свои условия. Ниже приведены сведения для версии **3.1.1**. В APK соответствующие документы лежат в `assets/licenses/`.

| Компонент | Условия и источники |
| --- | --- |
| AndroidX, Compose, Kotlin, Coil, OkHttp, Retrofit, Gson, ZXing и другие библиотеки | [Перечень артефактов и версий](app/src/main/assets/licenses/Libraries.txt) · [Apache License 2.0](app/src/main/assets/licenses/Apache-2.0.txt) |
| Protocol Buffers в AndroidX Glance | [BSD 3-Clause и уведомление Google](app/src/main/assets/licenses/Protobuf-BSD-3-Clause.txt) |
| Public Suffix List в OkHttp | [Уведомление OkHttp](app/src/main/assets/licenses/Public-Suffix-List.txt) · [MPL 2.0](app/src/main/assets/licenses/MPL-2.0.txt) · [исходные данные](https://publicsuffix.org/list/public_suffix_list.dat) |
| 14 встроенных шрифтов, в том числе Manrope и Unbounded в оформлении проекта | [Имена авторов, зарезервированные названия и SIL OFL 1.1](app/src/main/assets/licenses/Fonts-OFL-1.1.txt) |
| Gradle Wrapper и инструменты сборки | [Лицензии Gradle 8.6](gradle/wrapper/LICENSE) · [NOTICE](gradle/wrapper/NOTICE) |

Список библиотек составлен по конфигурации Gradle `debugRuntimeClasspath`. Отдельно загружаемые шрифты в APK не входят. Для них действуют условия правообладателей. Шрифт Nothing Ndot исключён из новой сборки, поскольку в метаданных исходного файла не указана лицензия.

Снимки интерфейса в [docs/screenshots](docs/screenshots) и дополнительные варианты значков перенесены из исходного проекта. Названия сервисов и товарные знаки принадлежат их владельцам. MIT не предоставляет права на сторонние товарные знаки. Публичные сертификаты из `app/src/main/res/raw` используются для проверки соединений.
