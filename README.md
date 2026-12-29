# Zapret Mobile

Android-клиент для локального обхода DPI на основе [ByeDPIAndroid](https://github.com/dovecoteescapee/ByeDPIAndroid).

## Что это
Приложение использует Android VPNService как локальный туннель и ByeDPI для обработки соединений. Это **не удалённый VPN**: приложение не предоставляет VPN-сервер, не шифрует весь трафик до удалённой точки и не меняет внешний IP-адрес.

## Сборка
GitHub Actions собирает проект из upstream-исходников с рекурсивными submodules. При push в main запускаются unit-тесты и сборка APK; APK публикуются как Actions artifact и в GitHub Release.

## Состояние функций
- Базовый DPI bypass унаследован от ByeDPIAndroid.
- Сохраняются возможности и настройки upstream.
- Автоматический подбор и переключение стратегий пока не реализованы.

## Лицензия
Upstream ByeDPIAndroid распространяется под GNU GPL v3. Сохраняйте LICENSE и уведомления об авторских правах при распространении производных сборок.

CI workflow: `.github/workflows/android-build.yml`.
