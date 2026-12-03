<p align="center">
  <img src="assets/icon.svg" width="96" alt="">
</p>

<h1 align="center">Capybara</h1>

<p align="center">
  Debug React Native, Flutter and web apps from one place: logs, network (including WebSockets), storage, state, and what makes a web page slow and what to fix, streamed live to a local UI.
</p>

<p align="center">
  <a href="https://github.com/lhphuc99/capybara"><b>Code: lhphuc99/capybara</b></a> ·
  <a href="https://capybara.lhphuc.com">Website</a> ·
  <a href="https://capybara.lhphuc.com/#download">Download</a>
</p>

> [!NOTE]
> This repository only introduces Capybara. Its code, issues, pull requests and releases are in **[lhphuc99/capybara](https://github.com/lhphuc99/capybara)**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/network-dark.webp">
  <img src="assets/network-light.webp" alt="Capybara's Network tab: a web app's requests, with the response of the selected one as a JSON tree">
</picture>

## Try it

```bash
npx capybara-devtools   # UI at http://localhost:7357
```

Or install the desktop app for macOS, Windows or Linux from the [website](https://capybara.lhphuc.com/#download) or [GitHub Releases](https://github.com/lhphuc99/capybara/releases).

## What it reads

- **React Native and Expo**: logs, errors, network with WebSockets, AsyncStorage and MMKV, read through Metro with nothing added to the app (React Native 0.85 or later, on Hermes). The [SDK](https://www.npmjs.com/package/@capybara-devtools/react-native) adds state and also works on older versions.
- **Flutter**: logs, Flutter errors and HTTP requests, read through the Dart VM service with nothing added to the app. The [`capybara_devtools`](https://pub.dev/packages/capybara_devtools) package adds WebSockets, storage and state (Riverpod, Bloc).
- **Web** (React, Vite, Next.js): with the [SDK](https://www.npmjs.com/package/@capybara-devtools/web), logs, network, storage and state, why a request failed, and why a page is slow: Web Vitals, slow interactions, what to fix and where it is in your code.
- **State** on the web and in React Native: Redux, Zustand, XState, MobX, TanStack Query, SWR and React Context.
- **AI assistants**: `capybara mcp` lets Claude Code, Cursor and other MCP clients read what Capybara records, and add Capybara to your app for you.

How each one works, and what it can't do yet, is in the [README](https://github.com/lhphuc99/capybara#readme).

<p align="center">
  <sub>MIT licensed · Bugs and ideas go to <a href="https://github.com/lhphuc99/capybara/issues">lhphuc99/capybara</a></sub>
</p>
