name: Build APK
on:
  workflow_dispatch:
  push:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7
      - run: yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses || true
      - run: unzip -q TecladoBB.zip
      - run: cd TecladoBB && gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: TecladoBB-apk
          path: TecladoBB/app/build/outputs/apk/debug/app-debug.apk
