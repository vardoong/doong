---
date: '2026-12-09T13:21:04+09:00'
draft: false
title: "앱 에뮬레이터 띄우기"
---

# evulator

## Android emulator

`flutter emulators --launch Medium_Phone_API_37.0`

`flutter run`

Once the emulator screen appears (about 30 seconds to a minute), flutter run installs and starts the app.

---

## iOS Simulator

`open -a Simulator`

`flutter run`

If both the Simulator and your phone are connected, flutter run asks you to pick one, or you can name it with flutter run -d iPhone.

---

## 기기 지정

`flutter run -d [기기명]`

---

While it's running, type these keys in the terminal where flutter run is running:
- r: apply code changes instantly (hot reload)
- R: restart the app
- q: quit

New images or other assets need R or a fresh run to show up.
