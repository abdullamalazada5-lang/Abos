name: Build Nuh Quran v9 Android APK

on:
  push:
  workflow_dispatch:

jobs:
  build-apk:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Extract latest project ZIP
        run: |
          ZIP_FILE=$(ls -t *.zip 2>/dev/null | head -n 1 || true)
          if [ -n "$ZIP_FILE" ]; then
            unzip -o "$ZIP_FILE" -x ".github/*"
          fi

      - name: Bundle Offline Uthmani Font & Makkah Adhan MP3
        run: |
          mkdir -p www/fonts www/audio
          for url in \
            "https://verses.quran.foundation/fonts/quran/hafs/uthmanic_hafs/UthmanicHafs1Ver18.woff2" \
            "https://cdn.jsdelivr.net/gh/quran/quran.com-frontend-next@master/public/fonts/quran/hafs/uthmanic_hafs/UthmanicHafs1Ver18.woff2" \
            "https://cdn.alquran.cloud/public/fonts/UthmanicHafs1Ver18.woff2"; do
            if curl -fSL --retry 2 --connect-timeout 15 "$url" -o www/fonts/UthmanicHafs1Ver18.woff2 && [ -s www/fonts/UthmanicHafs1Ver18.woff2 ]; then
              break
            fi
          done
          for aurl in \
            "https://cdn.aladhan.com/audio/adhans/a1.mp3" \
            "https://www.islamcan.com/audio/adhan/azan1.mp3" \
            "https://cdn.aladhan.com/audio/adhans/a2.mp3"; do
            if curl -fSL --retry 2 --connect-timeout 20 "$aurl" -o www/audio/adhan.mp3 && [ $(stat -c%s www/audio/adhan.mp3 2>/dev/null || echo 0) -gt 20000 ]; then
              break
            fi
          done

      - name: Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Setup Java 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Install dependencies and add Android
        run: |
          npm install
          rm -rf android
          npx cap add android
          npx cap sync android

      - name: Configure Android permissions (Mic, Speech, TTS, Exact Alarms), Icons & Adhan Sound
        run: |
          python3 - << 'PY'
          p = "android/app/src/main/AndroidManifest.xml"
          s = open(p, "r", encoding="utf-8").read()
          perms = [
              "RECORD_AUDIO",
              "MODIFY_AUDIO_SETTINGS",
              "POST_NOTIFICATIONS",
              "SCHEDULE_EXACT_ALARM",
              "USE_EXACT_ALARM",
              "RECEIVE_BOOT_COMPLETED",
              "WAKE_LOCK",
              "VIBRATE",
              "ACCESS_COARSE_LOCATION",
              "ACCESS_FINE_LOCATION"
          ]
          ins = "\n    ".join(
              f'<uses-permission android:name="android.permission.{x}" />'
              for x in perms if x not in s
          )
          if ins:
              s = s.replace("<application", ins + "\n    <application", 1)
          query_block = '<queries><intent><action android:name="android.speech.RecognitionService" /></intent><intent><action android:name="android.intent.action.TTS_SERVICE" /></intent></queries>'
          if "android.speech.RecognitionService" not in s:
              s = s.replace("<application", query_block + "\n    <application", 1)
          open(p, "w", encoding="utf-8").write(s)
          PY
          mkdir -p android/app/src/main/res/raw
          if [ -s www/audio/adhan.mp3 ]; then
            cp www/audio/adhan.mp3 android/app/src/main/res/raw/adhan.mp3
          fi
          rm -rf android/app/src/main/res/mipmap-anydpi-v26
          for d in android/app/src/main/res/mipmap-*; do
            cp www/icon-192.png "$d/ic_launcher.png" 2>/dev/null || true
            cp www/icon-192.png "$d/ic_launcher_round.png" 2>/dev/null || true
          done
          mkdir -p android/app/src/main/res/drawable
          cp www/icon-192.png android/app/src/main/res/drawable/ic_stat_icon_config_sample.png

      - name: Build Android APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload Nuh Quran v9 APK
        uses: actions/upload-artifact@v4
        with:
          name: nuh-quran-v9-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
