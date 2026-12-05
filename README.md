<div align="center">

<img src="docs/readme/hero.png" alt="Tokens 4 Breakfast: every AI tool's spend, tokens and limits, live in your Mac menu bar. The popover shows €21,033 of API-equivalent value, a Claude session at 78% running 21% over pace, and Codex on the Pro plan." width="100%">

<br>
<br>

**AI spend, tokens and rate limits across 11 providers, in one private Mac menu bar app.**<br>
Claude Code · Claude · Codex · Cursor · GitHub Copilot · OpenAI · Anthropic API · Grok · DeepSeek · Mistral · OpenRouter

<br>

[![Download for macOS](https://img.shields.io/badge/Download%20for%20macOS-free-F59E0B?style=for-the-badge&logo=apple&logoColor=white)](https://www.tokens4breakfast.app/download?source=github_readme)
[![Website](https://img.shields.io/badge/tokens4breakfast.app-website-2B2520?style=for-the-badge)](https://www.tokens4breakfast.app)

![Version](https://img.shields.io/badge/version-2.2.1-F59E0B)
![macOS 14.6+](https://img.shields.io/badge/macOS-14.6%2B-000000?logo=apple&logoColor=white)
![Apple Silicon & Intel](https://img.shields.io/badge/Apple%20Silicon%20%26%20Intel-%E2%9C%93-555)
![English & Deutsch](https://img.shields.io/badge/English%20%26%20Deutsch-%E2%9C%93-555)
![Pro](https://img.shields.io/badge/Pro-%2414.99%20one--time-F59E0B)
![No telemetry](https://img.shields.io/badge/telemetry-none-1ca86a)
[![Stars](https://img.shields.io/github/stars/onekapisch/Tokens-4-Breakfast?style=social)](https://github.com/onekapisch/Tokens-4-Breakfast/stargazers)

</div>

<br>

> [!NOTE]
> **Tokens 4 Breakfast is a commercial, closed-source macOS app.** This repository hosts the public docs and the issue tracker, not the source code. Bug reports and feature requests are welcome in [Issues](https://github.com/onekapisch/Tokens-4-Breakfast/issues).

## Why

If you build with AI, your spend and your limits are spread across a handful of tools, and you usually find out about either one too late:

- **The bill.** Claude, ChatGPT, Cursor, Copilot and a few API keys each bill separately, and nothing adds them up until the invoices arrive.
- **The limit.** You hit a Claude or Codex window halfway through an agent run, with no warning.

Tokens 4 Breakfast keeps both numbers in your menu bar while you work: what your usage is worth, what your subscriptions cost, and how much of each limit you have left.

## A look inside

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/popover-limits.png" alt="The Limits tab: Claude session at 23%, 51% under pace, weekly across all models at 40%, an on-track forecast, and Codex weekly at 22% on pace" width="100%">
      <p align="center"><b>Limits.</b> Every window with its reset time, a pace marker and a forecast.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/popover-insights.png" alt="The Insights tab: 144.02M Claude tokens this week, 43.88B all time, and €1,949 of API-equivalent value over 30 days" width="100%">
      <p align="center"><b>Insights.</b> Tokens and their API-equivalent value at a glance.</p>
      <img src="docs/readme/popover-plans.png" alt="The Plans tab: subscriptions return 8.1 times their price in API value this month, with Claude Max, ChatGPT Pro and Grok SuperGrok listed" width="100%">
      <p align="center"><b>Plans.</b> Whether your subscriptions pay for themselves.</p>
    </td>
  </tr>
</table>

<sub>Screenshots are rendered from the app with sample data, not a real account.</sub>

## What you get

- **Live numbers in the menu bar.** Show a provider's cost, all-provider spend, a subscription total, a Claude 5-hour or weekly cap, or Codex and Grok usage, with up to two extra compact metrics beside it.
- **Know your pace.** Every 5-hour and weekly meter marks where an even pace would be, with one word beside it: *burning fast*, *on pace* or *room to spare*. 90% used with an hour to go reads very differently from 90% with two days left.
- **Limits before you hit them.** Claude 5-hour, weekly and per-model limits, Codex limits and the Grok weekly limit, each with a reset time and a burn-rate forecast. Claude limits alert you as you approach the cap, and a weekly cap pinned in the menu bar alerts at 80%, 95% and 100%.
- **Usage in real money.** Claude Code and Codex usage is valued at each model's published API rate, including cache reads, cache writes and Claude fast mode, so a flat subscription still shows what the same tokens would have cost. Models without a public rate are marked unpriced, never guessed.
- **Codex credits, watched.** The Codex section shows your credit balance the way Codex counts it, and tells you once when you reach your plan limit and further work starts drawing on credits.
- **Subscription tracking.** Add Claude, ChatGPT, Cursor, Copilot, Gemini, Grok, Mistral and other plans by hand, and see them next to your usage-based spend.
- **Focus Mode.** Set a dollar budget for a work session and get warned at 80% and 100%.
- **Your currency.** Show spend in EUR, GBP and more, at a conversion rate you set.
- **Privacy Audit Log.** Every outbound request the app makes is logged in Settings, with host, reason and time.
- **English and German.** The whole app is translated into German, with numbers, money and dates in your region's format.

## New in 2.2: Notch Approvals <sup>Pro</sup>

<p align="center">
  <img src="docs/readme/notch-approvals.png" alt="A Claude Code permission request dropped from the MacBook notch: the command, a short description, an orange Network dot, and Deny and Allow buttons" width="100%">
</p>

Claude Code and Codex permission prompts drop from the notch, so you can answer them without switching to the terminal. **Return** allows, **Esc** denies, or click.

- **Keep typing.** With Accessibility allowed, focus stays in the app you are working in. If you are typing when a card appears, Return keeps going to your app; Option-Return answers the card.
- **A risk dot.** Commands that delete data, use admin rights or reach the network are marked. Nothing is ever labelled safe.
- **One switch per agent.** Settings > Approvals adds a single permission hook to Claude Code or Codex and backs up the file first. Switching it off removes exactly that hook.
- **Fails open.** A request you do not answer within 25 seconds goes back to the session's own prompt, and so does any error. Nothing shows on a locked or sleeping screen.
- **Stays on your Mac.** Requests are never stored, logged or sent anywhere; the app keeps only a count of answers.

## Usage Intelligence <sup>Pro</sup>

<p align="center">
  <img src="docs/readme/window-intelligence.png" alt="The Usage Intelligence window: 144.02M tokens and €1,949 of API-equivalent value, every limit healthy, where work went by project, and the model mix led by Opus 5.5 and GPT-6.1" width="100%">
</p>

A full dashboard for heavy users: **Limit Runway** (when you will hit each cap at your current pace), **Efficiency** (where a cheaper model would do the job) and **Plan Value** (whether your plans pay for themselves), plus breakdowns by provider, model, project and session.

<p align="center">
  <img src="docs/readme/value-per-percent.png" alt="The Value per 1% of your limit card: Codex weekly at $2.33 of work per 1%, 4.1 times less than last week; Claude weekly at $5.00 per 1%, about the same as last week" width="600">
</p>

**Since 2.0.17: what 1% of your limit buys.** How much work each 1% of your weekly Claude or Codex limit covers, compared with last week, so you can see when a limit tightens.

**Since 2.1: reset history and insights export.** Every limit reset with its declared and detected time and usage before and after, and a one-click export of your insights as CSV files.

<table>
  <tr>
    <td width="45%" valign="top">
      <img src="docs/readme/widget-large.png" alt="The large desktop widget: Claude session at 78% warming, weekly and Opus healthy, Codex weekly at 88% critical, Grok weekly at 33%, and a Copilot plan, with $21,336 of API-equivalent value" width="100%">
    </td>
    <td width="55%" valign="top">
      <p><b>Desktop widgets.</b> Small, medium and large widgets show your closest limit, every connected provider, or every limit at once. Data older than 30 minutes is greyed out with the time of its last reading, so a stale figure never looks live.</p>
      <p><b>The liquid notch.</b> When a limit resets, the notch celebrates in one of three styles, Dew, Mercury or Ferro, each with its own soft sound. Gold for a scheduled reset, mint for one outside the declared window.</p>
    </td>
  </tr>
</table>

Pro also adds per-provider daily and weekly **budgets** with alerts, **CSV export**, a weekly summary and the shareable **Token Card**.

## Settings that stay out of your way

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/window-providers.png" alt="The Providers settings page: Claude, Codex and Grok connected and live, with OpenAI, Cursor and GitHub Copilot available to add" width="100%">
      <p align="center"><b>Providers.</b> Local sources connect without a key.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/window-display.png" alt="The Display settings page: menu bar icon styles and the metric the menu bar shows" width="100%">
      <p align="center"><b>Display.</b> Choose exactly what the menu bar shows.</p>
    </td>
  </tr>
</table>

## Supported providers

11 providers connect. 8 of them report real spend; Claude Web and Grok report live rate limits only, and DeepSeek reports an account balance, so the app shows no dollar figure for those three.

| Provider | What it reports | How it connects |
|---|---|---|
| **Claude Code** | Spend (API-equivalent), projects, models, sessions | Local session files. No key. |
| **Claude Web** | Claude 5-hour, weekly and per-model limits | Your claude.ai session, via a guided connect in Settings |
| **Cursor** | Spend, projects, models, sessions | Local Cursor data. No key. |
| **Codex** | Spend, plan limits and credits | Local Codex CLI sessions. No key. |
| **GitHub Copilot** | Subscription value and monthly quota (AI credits or premium requests, as GitHub reports it) | Your local Copilot CLI login. No key. |
| **Grok** | Grok weekly limit (SuperGrok or X Subscription) | Your local Grok CLI login. No key. |
| **Anthropic API** | Organization API spend | Anthropic Admin API key (organizations only) |
| **OpenAI** | Organization API spend | OpenAI organization Admin API key |
| **Mistral** | Organization API spend | Mistral Enterprise Admin API key |
| **OpenRouter** | Spend, model mix, remaining credits | OpenRouter API key |
| **DeepSeek** | Account balance | DeepSeek API key |
| **Gemini** | Coming soon | Not collecting yet |

OpenAI, Anthropic API and Mistral need an organization admin key; a personal key cannot read their usage endpoints. Keys are stored in the macOS Keychain and sent only to that provider's API.

## Free vs Pro

| | Free | Pro |
|---|:---:|:---:|
| **Price** | $0, no time limit | **$14.99 one-time**, no subscription |
| Providers | 1 | All available |
| Live limits, resets and forecasts | ✓ | ✓ |
| Spend for today, 7 or 30 days | ✓ | ✓ |
| Menu bar live metric | ✓ | ✓ |
| Morning digest | ✓ | ✓ |
| Subscription tracking | ✓ | ✓ |
| Focus Mode | ✓ | ✓ |
| Privacy Audit Log | ✓ | ✓ |
| Notch Approvals for Claude Code and Codex | Demo | ✓ |
| Desktop widgets | | ✓ |
| Full history, any range | | ✓ |
| Projects, models and sessions | | ✓ |
| Plan Advisor and Plan Value | | ✓ |
| Reset history and early resets | | ✓ |
| Budget caps and spend alerts | | ✓ |
| Liquid notch reset celebrations | | ✓ |
| CSV export and weekly PNG report | | ✓ |
| Shareable Token Card | | ✓ |
| Lifetime updates | | ✓ |

The short pace forecast under each limit is Free; the runway forecasts in the Usage Intelligence window are Pro.

Pro is licensed per Mac and comes with a 14-day money-back guarantee. If you bought Pro at the $7.99 launch price, you keep everything, including future updates.

## Privacy and security

- **Local storage.** Usage lives in a SQLite database on your Mac. There is no Tokens 4 Breakfast account and no cloud backend.
- **No prompts, ever.** The app keeps usage metadata only (token counts, model, timestamp, cost). Your prompts and responses are never stored or sent anywhere.
- **No telemetry.** The only network calls go to the providers you connect, a license check when you activate Pro, and the update check. Each one appears in the Privacy Audit Log.
- **Credentials in the Keychain.** API keys and sessions are stored in the macOS Keychain and sent only to the matching provider.
- **Approvals stay local.** Notch Approvals talks to Claude Code and Codex over a private local socket that only the signed app can use. Requests are never stored or sent.
- **Signed and notarized** by Apple, with the hardened runtime. Built in Germany.

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## Install

1. **[Download the latest release](https://www.tokens4breakfast.app/download?source=github_readme).**
2. Open the .zip and drag **Tokens 4 Breakfast** to `/Applications`.
3. Launch it, click the menu bar icon, and connect a provider in Settings.

**Or with Homebrew:**

```sh
brew tap onekapisch/tap
brew trust onekapisch/tap
brew install --cask onekapisch/tap/tokens-4-breakfast
```

Homebrew 7 and later only load casks from taps you have trusted, so `brew tap` and `brew trust` are needed once.

**Updating:** built-in auto-update (Sparkle). The app tells you when a new version is ready to install.<br>
**Uninstalling:** quit the app and move it to the Trash, or run `brew uninstall --zap --cask onekapisch/tap/tokens-4-breakfast` if you installed it with Homebrew. Your data is in `~/Library/Application Support/Tokens4Breakfast`; saved keys are in your login Keychain under `com.onekapisch.tokensforbreakfast`.<br>
**Requirements:** macOS 14.6 Sonoma or later, Apple Silicon or Intel.

## Recent releases

| Version | Highlights |
|---|---|
| **2.2.1** · 5 Dec 2026 | Bugs 4 Breakfast: a new app icon, Settings › License lists what Free and Pro include, and clearer wording in English and German |
| **2.2** · 2 Dec 2026 | Notch Approvals (Pro): answer Claude Code and Codex permission prompts from the notch with Return or Esc, a risk dot for risky commands, and a 25-second fall-back to the normal prompt |
| **2.1.1** · 21 Nov 2026 | A steadier reset chime: a sound that cannot start no longer affects the app |
| **2.1** · 16 Nov 2026 | Liquid notch reset animation (Dew, Mercury, Ferro) with its own sounds, desktop widgets, reset history and insights export (Pro) |
| **2.0.20** · 15 Nov 2026 | Tokens 4 Breakfast in German, with numbers, money and dates in your region's format |
| **2.0.19** · 1 Nov 2026 | Claude Max and Ultra plan names, weekly-only limits on verified Ultra accounts, Max and Ultra API credits shown but not counted, X Subscription plans for Grok and Cursor, and GPT-6.1 Terra priced |
| **2.0.18** · 23 Oct 2026 | Sharper pace marker with overshoot and headroom shading, clearer OpenRouter connection errors, safer Keychain reads, and Claude Haiku 5.5 priced |
| **2.0.17** · 4 Oct 2026 | Pace marker on every 5-hour and weekly limit, Codex credits watch, value per 1% of your limit (Pro), and Claude Opus 5.5 / Sonnet 5.5 and GPT-6.1 Sol priced |
| **2.0.16** · 19 Sep 2026 | GPT-6 and Claude Fable 5.1 priced; every model rate re-checked against the providers' official pricing pages |
| **2.0.15** · 18 Sep 2026 | Extra metrics in the menu bar, weekly-limit alerts at 80/95/100%, and a selectable period for the popover's headline figure |
| **2.0.14** | Focus sessions back in the popover, a burn-rate forecast per limit, and early-reset tracking |
| **2.0.10** | Anthropic API organization spend |
| **2.0.9** | Spend in your own currency, the standalone Copilot CLI, and Codex per-model limits |
| **2.0.6** | Grok / SuperGrok weekly limit |

Full notes for each version appear in the app's What's New sheet.

## How it compares

[ccusage](https://www.tokens4breakfast.app/alternatives/ccusage-gui) is a command-line tool for local agent usage and costs; Tokens 4 Breakfast puts that kind of visibility in a native menu bar app and adds subscriptions, budgets and more providers. [CodexBar](https://www.tokens4breakfast.app/alternatives/codexbar-alternative) is a free, open-source menu bar tracker for coding-provider limits; Tokens 4 Breakfast also tracks spend, subscriptions and budgets around those limits. More side-by-side pages: [tokens4breakfast.app/alternatives](https://www.tokens4breakfast.app/alternatives).

## FAQ

<details>
<summary><b>Is it open source?</b></summary>
<br>
No, it is a commercial app. This repo holds the docs and the issue tracker.
</details>

<details>
<summary><b>Does it read my prompts?</b></summary>
<br>
No. It keeps token counts, model names, timestamps and cost, never conversation content.
</details>

<details>
<summary><b>Does it send my data anywhere?</b></summary>
<br>
No telemetry. It only calls the providers you connect, plus the Pro license check and the update check.
</details>

<details>
<summary><b>Why is there no dollar figure for Claude Web, Grok or DeepSeek?</b></summary>
<br>
Those providers report limits or a balance, not spend, and the app does not invent one.
</details>

<details>
<summary><b>What about Gemini?</b></summary>
<br>
Google does not currently expose the account usage data the app needs, so Gemini stays disabled until it does.
</details>

<details>
<summary><b>What does Notch Approvals change in my Claude Code or Codex setup?</b></summary>
<br>
One permission hook, added when you switch an agent on in Settings > Approvals (in <code>~/.claude/settings.json</code> or <code>~/.codex/hooks.json</code>). Everything else in those files is kept, the first change is backed up, and switching off removes exactly that hook. If the app is not running or anything goes wrong, you get the normal prompt.
</details>

<details>
<summary><b>Can I use Pro on more than one Mac?</b></summary>
<br>
Pro is licensed per Mac. The free plan has no device limit.
</details>

More answers in the **[full FAQ](https://www.tokens4breakfast.app/faq)**.

## Roadmap and feedback

The roadmap follows what users ask for. Want a provider or a feature? **[Open an issue](https://github.com/onekapisch/Tokens-4-Breakfast/issues/new/choose).** Many recent features, including the pace marker and the multi-metric menu bar, started as requests.

## More from OneKapisch

Other apps from the same studio, [onekapisch.com](https://www.onekapisch.com):

<table>
  <tr>
    <td align="center" valign="top" width="16%"><a href="https://www.mac4breakfast.app/"><img src="docs/readme/apps/m4b.png" width="56" alt="Mac 4 Breakfast icon"><br><b>Mac 4 Breakfast</b></a><br><sub>Your one battery app that does it all.</sub></td>
    <td align="center" valign="top" width="16%"><a href="https://getlumel.app/"><img src="docs/readme/apps/lumel.png" width="56" alt="LUMEL icon"><br><b>LUMEL</b></a><br><sub>Brighter than macOS allows. Darker than its minimum.</sub></td>
    <td align="center" valign="top" width="16%"><a href="https://clip4breakfast.app/"><img src="docs/readme/apps/clip.png" width="56" alt="Clip 4 Breakfast icon"><br><b>Clip 4 Breakfast</b></a><br><sub>The clipboard manager that never slows your Mac down.</sub></td>
    <td align="center" valign="top" width="16%"><a href="https://github.com/onekapisch/chime-4-breakfast"><img src="docs/readme/apps/chime.png" width="56" alt="Chime 4 Breakfast icon"><br><b>Chime 4 Breakfast</b></a><br><sub>Run-completion alerts. Open source.</sub></td>
    <td align="center" valign="top" width="16%"><a href="https://github.com/onekapisch/easy-write"><img src="docs/readme/apps/easywrite.png" width="56" alt="Easy Write icon"><br><b>Easy Write</b></a><br><sub>On-device writing tools. Open source.</sub></td>
    <td align="center" valign="top" width="16%"><a href="https://www.skylocation.app/"><img src="docs/readme/apps/sky.png" width="56" alt="SkyLocation icon"><br><b>SkyLocation</b></a><br><sub>Know where you are. Without internet or signal.</sub></td>
  </tr>
</table>

<br>

<div align="center">

**If Tokens 4 Breakfast is useful to you, a ⭐ helps other builders find it.**

[Website](https://www.tokens4breakfast.app) · [Download](https://www.tokens4breakfast.app/download?source=github_readme) · [FAQ](https://www.tokens4breakfast.app/faq) · [Privacy](https://www.tokens4breakfast.app/privacy)

<sub>Built in Germany by <a href="https://www.onekapisch.com">OneKapisch</a>.</sub>

</div>
