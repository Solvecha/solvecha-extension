<p align="center">
  <a href="https://solvecha.com/?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension"><img src="https://solvecha.com/site/static/apple-touch-icon.png" width="64" height="64" alt="Solvecha"></a>
</p>

<h1 align="center">Solvecha browser extension</h1>

<p align="center">
  Official extension by solvecha.com. Solves reCAPTCHA v2 image challenges in Chrome, Firefox, Playwright, Puppeteer and Selenium.<br>
  Uses your <a href="https://solvecha.com/?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension">Solvecha</a> API key. Free tier: 100 a day after you confirm your e-mail (20 before).
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/solvecha/nanhlnpggjipehifcaecgifkaicdoojp">Chrome Web Store</a> ·
  <a href="https://addons.mozilla.org/firefox/addon/solvecha/">Firefox Add-ons</a> ·
  <a href="https://github.com/Solvecha/solvecha-extension/releases/latest">Version 0.1.11</a>
</p>

---

## Install from a store

For your own browser, use the store version. It updates itself.

- [Chrome Web Store](https://chromewebstore.google.com/detail/solvecha/nanhlnpggjipehifcaecgifkaicdoojp)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/solvecha/)

A new version can reach the stores later than this page, because each store reviews it first.

## Download for automation

The current release is **0.1.11**. Get `solvecha-chrome-0.1.11.zip` from [Releases](https://github.com/Solvecha/solvecha-extension/releases/latest) and unzip it.

```bash
curl -sL -o solvecha.zip https://github.com/Solvecha/solvecha-extension/releases/latest/download/solvecha-chrome.zip
unzip -q solvecha.zip -d solvecha-extension
```

Each release lists the SHA-256 of the files. `solvecha-firefox-0.1.11.xpi` is not signed. Load it as a temporary add-on (`about:debugging`, or `install_addon(path, temporary=True)` in Selenium). To install it for good, use the [store version](https://addons.mozilla.org/firefox/addon/solvecha/).

## Get an API key

1. Create an account on [solvecha.com](https://solvecha.com/register?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension). No card needed. You get 100 solves a day after you confirm your e-mail (20 before).
2. Copy your key from the [dashboard](https://solvecha.com/dashboard?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension).

## Chrome or Chromium by hand

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and pick the unzipped folder.
3. Open the extension's settings and paste your key.

## Playwright

Extensions need a headed browser or a virtual display such as `xvfb-run`. Use Chromium, Chrome for Testing or the Chromium that Playwright installs. Google Chrome 137 and newer ignores `--load-extension`.

```js
import { chromium } from "playwright";

const ext = "/path/to/solvecha-extension"; // the unzipped folder
const context = await chromium.launchPersistentContext("/tmp/profile", {
  headless: false,
  args: [`--disable-extensions-except=${ext}`, `--load-extension=${ext}`],
});

// Save the key once. It stays in the profile folder.
let [worker] = context.serviceWorkers();
worker ??= await context.waitForEvent("serviceworker");
await worker.evaluate((key) => chrome.storage.local.set({ apiKey: key }), "YOUR_API_KEY");

const page = await context.newPage();
await page.goto("https://www.google.com/recaptcha/api2/demo");
// The extension solves the challenge. Wait for the result you need.
```

## Puppeteer

```js
import puppeteer from "puppeteer";

const ext = "/path/to/solvecha-extension"; // the unzipped folder
const browser = await puppeteer.launch({
  headless: false,
  args: [`--disable-extensions-except=${ext}`, `--load-extension=${ext}`],
});

// Save the key once on the settings page.
const worker = await browser.waitForTarget((t) => t.type() === "service_worker");
const id = new URL(worker.url()).host;
const settings = await browser.newPage();
await settings.goto(`chrome-extension://${id}/options.html`);
await settings.type("#key", "YOUR_API_KEY");
await settings.click("#save-key");

const page = await browser.newPage();
await page.goto("https://www.google.com/recaptcha/api2/demo");
```

## Selenium

```python
from selenium import webdriver

ext = "/path/to/solvecha-extension"  # the unzipped folder
options = webdriver.ChromeOptions()
options.add_argument(f"--load-extension={ext}")
options.add_argument("--user-data-dir=/tmp/profile")  # keeps the saved key

driver = webdriver.Chrome(options=options)
# First run: open the extension's settings page once and save your key.
driver.get("https://www.google.com/recaptcha/api2/demo")
```

Wait for the token before you submit a form: the field `g-recaptcha-response` holds a long token when the challenge is solved.

## Agents and containers

Some tools load the extension as a plain folder and cannot run a script in it (Skyvern, Docker, CI). Put the key in a file for them. This works in the Chrome zip from Releases, not in the store versions.

1. Unzip the file into a folder, for example `extensions/solvecha`.
2. In that folder, copy `solvecha.example.json` to `solvecha.json` and enter your key:

```json
{ "apiKey": "YOUR_API_KEY" }
```

3. Load the folder. The key in the file is used even in a fresh profile and wins over a saved key.

**Skyvern** (`.env`, the folder must be `./extensions/solvecha` as Skyvern sees it):

```bash
EXTENSIONS_BASE_PATH=./extensions
EXTENSIONS='["solvecha"]'
```

In Skyvern's Docker image, mount the folder too: `./extensions:/app/extensions`.

**Docker, Selenium or any Chromium**:

```bash
xvfb-run chromium --disable-extensions-except=/extensions/solvecha --load-extension=/extensions/solvecha
```

On a server without a screen use `xvfb-run` or the flag `--headless=new`. The old headless mode loads no extensions. When the container runs as root, Chromium also needs `--no-sandbox`.

Optional settings in the same file: `autoOpen`, `autoSolve`, `sendFeedback` (true or false), `openDelayMs`, `solveDelayMs`, `clickDelayMs`, `submitDelayMs` (milliseconds), `maxRounds` (1 to 50) and `excludedHosts` (a list such as `["*.example.com"]`). A file without a valid key is ignored.

> **Keep the key private.** Never commit `solvecha.json` and never put it in a public Docker image. Add `solvecha.json` to `.gitignore` and `.dockerignore`, and mount it at run time. HAR files and traces of Playwright or Skyvern contain the key, so do not share them. An agent that may open `chrome-extension://` addresses can read the file: allow only `http` and `https`. If a key leaks, make a new one in the dashboard.

## Tips

- **Fewer challenges:** run the extension in [CloakBrowser](https://solvecha.com/docs/cloakbrowser?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension), a Chromium build with a real-looking fingerprint.
- **No browser?** Use the [API](https://solvecha.com/docs?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension) directly, in sync mode for one-request answers, or the [MCP server](https://solvecha.com/docs/ai-agents?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension) for AI agents.
- **Settings:** delays, auto-open, excluded sites and the Google-feedback switch are on the extension's settings page.

## What the extension sends

Only to `api.solvecha.com`: the challenge pictures and the task text, and after each round whether Google accepted it (you can turn this off). No page addresses, no cookies. See the [privacy policy](https://solvecha.com/legal/privacy?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension).

## Links

[Website](https://solvecha.com/?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension) · [Docs](https://solvecha.com/docs/browser-extension?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension) · [Pricing](https://solvecha.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=solvecha-extension) · [Support](mailto:hello@marin.sh)

<sub>This repository contains release builds only. © 2026 Marin Solutions UG (haftungsbeschränkt). Free to use with a Solvecha account; redistribution of modified builds is not allowed. Not affiliated with Google.</sub>
