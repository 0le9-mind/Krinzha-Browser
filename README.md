# Збирання APK для Крінжа Браузера на серверах GitHub (ПК не потрібен)
name: Build APK

on:
  workflow_dispatch:        # запуск вручну кнопкою Run workflow
  push:
    branches: [main]        # і автоматично після завантаження файлів

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      # Якщо в репозиторії лежить KrynzhaBrowser.zip — розпаковуємо його
      - name: Знайти проєкт
        id: find
        run: |
          if [ -f KrynzhaBrowser.zip ]; then unzip -q -o KrynzhaBrowser.zip; fi
          if [ -f KrynzhaBrowser/settings.gradle.kts ]; then
            echo "dir=KrynzhaBrowser" >> "$GITHUB_OUTPUT"
          else
            echo "dir=." >> "$GITHUB_OUTPUT"
          fi

      - name: Зібрати APK
        working-directory: ${{ steps.find.outputs.dir }}
        run: gradle assembleDebug --no-daemon

      - name: Зберегти APK
        uses: actions/upload-artifact@v4
        with:
          name: krynzha-browser-apk
          path: ${{ steps.find.outputs.dir }}/app/build/outputs/apk/debug/app-debug.apk
# Krinzha-Browser
Новий український браузер
