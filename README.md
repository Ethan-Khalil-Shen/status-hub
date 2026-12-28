# Status Hub

<p align="center"><em>One small desktop panel for the menu bar items of your companion apps.</em></p>

<p align="center">
  <img alt="Native macOS" src="https://img.shields.io/badge/macOS-native-black">
  <img alt="License: All rights reserved" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-lightgrey">
</p>

> **About this repository.** This is the official showcase, documentation, release and feedback repository for Status Hub. The application's source code is private and proprietary and is not included here.

> [TODO: add screenshot] — the Status Hub panel with companion app items.

Status Hub is a small native macOS panel that sits on the desktop and gathers the menu bar items of companion apps in one place, so they stay visible and clickable when the menu bar runs out of room, for example behind a MacBook notch.

## How it works

- Companion menu bar apps integrate through a small client file and need no system permissions.
- Each integrated app writes its current icon, text and tooltip to Status Hub's local data folder, and Status Hub displays it on its panel.
- Clicking an item on the Status Hub panel opens the same menu as clicking the app's menu bar item.
- While Status Hub is showing, it can hide the app's icon from the menu bar. If Status Hub quits, crashes or stops responding (heartbeat timeout), the icon is automatically restored to the menu bar.
- Display options per app include showing the item in Status Hub only, in both Status Hub and the menu bar, or in the menu bar only.

Known companion apps include [Weekly Plan](https://github.com/Ethan-Khalil-Shen/weekly-plan) and [Imperial Hub](https://github.com/Ethan-Khalil-Shen/imperial-hub).

## Download

> [TODO: add download link] — release builds will be published on this repository's Releases page.

## Feedback

Found a bug or have an idea? Please [open an issue](https://github.com/Ethan-Khalil-Shen/status-hub/issues/new/choose).

## License

Copyright (c) 2026 Ethan Khalil Shen. All rights reserved. See [LICENSE](LICENSE).

For commercial licensing enquiries, please get in touch via [LinkedIn](https://www.linkedin.com/in/ethan-shen-b1aa07395/) or [ethankshen.com](https://ethankshen.com).
