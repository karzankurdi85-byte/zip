name: APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o '*.zip'
      - run: |
          perl -0pi -e 's/\r?\n(?=" \+)/\\n/g' $(find . -name ZikrData.java)
      - uses: actions/setup-java@v4
        with: {distribution: temurin, java-version: 17}
      - uses: gradle/actions/setup-gradle@v4
        with: {gradle-version: '8.4'}
      - run: cd "$(dirname "$(find . -name 'settings.gradle*' | head -n 1)")" && gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: zikr-apk
          path: '**/outputs/apk/debug/*.apk'
