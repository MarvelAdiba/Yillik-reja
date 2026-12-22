# 1 Yillik O'sish — Android APK (GitHub Actions)

Bu loyiha `1 Yillik O'sish` ilovasini GitHub Actions yordamida avtomatik ravishda haqiqiy **Android `.apk`** faylga yig'ib beradi.

## APK olish bo'yicha 4 qadam:
1. GitHub'da yangi bo'sh repository yarating (masalan, `yillik-osish`).
2. Ushbu arxiv ichidagi barcha fayl va papkalarni (`.github` papkasi bilan birga!) repository'ga yuklab `main` branch'ga push qiling.
3. GitHub'da **Actions** bo'limiga o'ting — `Build Android APK` avtomatik ishga tushadi (2–3 daqiqa davom etadi).
4. Jarayon yashil belgi (✓) bilan tugagach, uning ichiga kiring va **Artifacts → YillikOsish-APK** ni yuklab oling. Ichida telefonga o'rnatiladigan `app-debug.apk` bo'ladi.
