
name: Build SIAM Internet Manager APK

on:
  workflow_dispatch:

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
          gradle-version: '8.11.1'

      - name: Build APK
        run: |
          unzip SIAM_Internet_Manager_GitHub_Source.zip -d android-project
          cd android-project
          gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: SIAM-Internet-Manager-APK
          path: android-project/app/build/outputs/apk/debug/app-debug.apk
