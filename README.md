# МВР-ПКР — сборка APK через GitHub Actions

В репозитории лежит:
- сайт (страница МВР-ПКР) — файлы в корне: mvr_pkr_pwa.html, manifest.json, sw.js, иконки;
- проект Android-обёртки TWA в папке app/ (внутри — настоящий Chrome, Web Bluetooth работает);
- workflow .github/workflows/build-apk.yml, который на каждый push собирает APK.

## Что сделать один раз

1. Загрузите ВСЕ файлы этого архива в корень репозитория
   (перетащите содержимое папки на страницу репозитория в раздел загрузки).
2. Settings -> Pages -> Source: Deploy from a branch, Branch: main, /(root) -> Save.
3. Дождитесь зелёной галочки у запуска в разделе Actions (обычно 3-6 минут).
4. В разделе Actions откройте запуск -> внизу, в блоке Artifacts, скачайте MVR-PKR-APK.
5. Внутри архива - app-debug.apk. Перекиньте на телефон и установите
   (при установке разрешите установку из этого источника).

## Если в приложении видна адресная строка

Значит Chrome не сверил цифровую подпись. Проверьте, что на странице
https://ВАШ-ЛОГИН.github.io/ИМЯ-РЕПО/.well-known/assetlinks.json открывается JSON
(если нет - убедитесь, что файл .well-known/assetlinks.json загружен в репозиторий).
Отпечаток в этом файле уже вписан: 9YyEMYlQVZeadAAN8sPBJhqCaLqUX9Qde9uuKPVVQUs=.
Строку SHA256 из лога сборки Actions можно сверить с этим значением - они должны совпадать.

## Мелочи

- Ключ подписи release.keystore.p12 лежит в репозитории (пароль MVR-PKR-2026).
  Для личного пользования это нормально; для публикации в Google Play ключ надо пересоздать отдельно.
- Иконку приложения можно заменить: перегенерируйте app/src/main/res/mipmap-*/ic_launcher.png
  и icon-512.png / icon-192.png.
- Версия приложения меняется в app/build.gradle (versionCode и versionName).
