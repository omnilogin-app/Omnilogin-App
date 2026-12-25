<div align="center">

<a href="https://www.omnilogin.net">
  <img src="https://www.omnilogin.net/logo.png" alt="Omnilogin antidetect browser" width="140" />
</a>

# Omnilogin

**Antidetect browser for businesses, agencies and teams, with no-code automation, a local API and a built-in MCP server.**

[Website](https://www.omnilogin.net) · [Download](https://www.omnilogin.net/download) · [Pricing](https://www.omnilogin.net/pricing) · [Docs](https://docs.omnilogin.net/en/) · [Telegram](https://t.me/omnilogin)

![Windows](https://img.shields.io/badge/Windows-10%2B-0078D6?style=flat-square&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-10.14%2B-000000?style=flat-square&logo=apple&logoColor=white)
![Free Edition](https://img.shields.io/badge/Free_Edition-2_profiles-1364F0?style=flat-square)

</div>

## What is Omnilogin?

Omnilogin is a desktop antidetect browser for Windows and macOS. It keeps many browser profiles on one computer, each with its own cookies, local storage, browser fingerprint and proxy, so the accounts and sessions in one profile stay separate from the others.

Teams use it to keep each client's accounts apart, run shops on several marketplaces, share access without sharing passwords, and test websites as they look from other devices and countries.

## Features

| Feature | What it does |
| :-- | :-- |
| [Browser profiles](https://www.omnilogin.net/features/mobile-fingerprint) | Choose Chromium or Firefox and the system each profile reports: Windows, macOS, Linux, Android, iPhone or Custom |
| [Browser automation](https://www.omnilogin.net/features/automation) | Build workflows from 60+ drag-and-drop blocks, run them on many profiles or on a schedule |
| [Windows Multi-Control](https://www.omnilogin.net/features/synchronizer) | Act in one main window and the selected windows repeat it |
| [Local API](https://www.omnilogin.net/features/api) | Open profiles, manage proxies and start workflows from your own code |
| [MCP server](https://www.omnilogin.net/ai/mcp) | Let Claude Code, Codex, Cursor and other AI agents work with your profiles |
| [Teamwork](https://www.omnilogin.net/features/teamwork) | Reader or Manager role per group, 2FA, IP limits and an activity log |
| Proxies | HTTP, HTTPS and SOCKS5 from any provider, [SOCKS5 UDP](https://www.omnilogin.net/features/socks5-udp), [IPv6 proxies](https://www.omnilogin.net/features/ipv6-proxy) from your own network and [4G/5G proxies](https://www.omnilogin.net/features/usb-4g-proxy) from a USB modem |

## Where your data is stored

Profile data stays on your own computer by default. If you turn on **Sync Data**, encrypted backups go to storage you own: Google Drive, S3 or Telegram. Without a backup, profiles are lost if the computer fails, so set one up early.

## Pricing

**Free Edition** includes 2 profiles with no time limit. A **Pro Edition** license is paid upfront for 1, 3, 6 or 12 months and never renews on its own. Longer periods cost less: 10% off for 3 months, 30% for 6 and 40% for 12.

| Profiles | 1-month license |
| --: | --: |
| 10 | $9.90 |
| 50 | $19.90 |
| 100 | $29.90 |
| 500 | $59.90 |
| 1,000 | $99.90 |

Extra members cost from $5 a month each, with lower rates from the 11th member. The first purchase has a 14-day money-back guarantee. Prices read in December 2026; the [pricing page](https://www.omnilogin.net/pricing) has the current ones.

## Get started

1. [Download Omnilogin](https://www.omnilogin.net/download) for Windows or macOS, install it and sign in.
2. In **Profile Management**, click **New Profile** and choose the browser engine, system and proxy.
3. Open the profile and sign in to your account as usual.

The [quick start guide](https://docs.omnilogin.net/en/guide/quick-start) covers each step.

## For developers

The local API runs on your computer on port 35353 and is included in every edition.

```bash
# List profiles
curl http://localhost:35353/profiles

# Open a profile with its window visible
curl "http://localhost:35353/open?profile_id=PROFILE_ID&headless=false"
```

- [API reference](https://docs.omnilogin.net/en/nav/developer-api)
- [omnilogin-mcp](https://github.com/omnilogin-app/omnilogin-mcp): setup guide and tool list for the MCP server
- [omnilogin-sdk](https://github.com/omnilogin-app/omnilogin-sdk): TypeScript SDK
- [omnilogin-python-sdk](https://github.com/omnilogin-app/omnilogin-python-sdk): Python SDK

## Common questions

**Do I need to write code to automate tasks?**
No. Workflows are built from blocks in a drag-and-drop editor. Developers can use the local API instead.

**Is there a Linux or phone app?**
No. Omnilogin runs on Windows 10 or later and macOS.

**How does it compare with other antidetect browsers?**
See the [comparison pages](https://www.omnilogin.net/alternatives), which list prices with the date they were read.

## Community

[Telegram channel](https://t.me/omnilogin) · [Telegram group](https://t.me/+eTsJRgUQ8zw4Yzll) · [YouTube](https://www.youtube.com/@omnilogin2466) · [Facebook](https://www.facebook.com/profile.php?id=100070463485710) · [X](https://x.com/omnilogin92402)

Use Omnilogin in line with the terms of service of the platforms you work on.
