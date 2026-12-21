<p align="center">
  <img src="https://i.imgur.com/zIow9Hs.png" width="110" alt="Go3 AdBlocker Logo">
</p>

<h1 align="center">GO3 ADBLOCKER · CONFIG</h1>

<p align="center">
  <strong>REMOTE CONFIGURATION.</strong>
</p>

<p align="center">
  <em>One file. One truth. Nothing to download.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-LIVE-3ddc84?style=for-the-badge&labelColor=0a0a0a" alt="Status">
  <img src="https://img.shields.io/badge/FORMAT-JSON-F5D900?style=for-the-badge&labelColor=0a0a0a" alt="Format">
  <img src="https://img.shields.io/badge/VISIBILITY-PUBLIC-222222?style=for-the-badge&labelColor=0a0a0a" alt="Visibility">
</p>

<p align="center">
  <code>01 FILE</code> &nbsp; <code>REMOTE CONTROL</code> &nbsp; <code>NO SOURCE</code>
</p>

---

<p align="center">
  <strong>THIS REPO DOES NOT CONTAIN CODE.</strong>
</p>

## What this is

This repository hosts a single file: `config.json`.

It is the **remote configuration** for the Go3 AdBlocker userscript. Every running copy of the script polls this file on a schedule and reacts to whatever it says — no new version needs to be shipped to change behavior.

**Nothing here is executable. Nothing here reveals the script. Nothing here is a download.**

---

## The file

```json
{
  "killSwitch": false
}
```

| Key | Type | Purpose |
|:---|:---:|:---|
| `killSwitch` | boolean | Globally disables the ad-skipping engine for every client |
| `minVersion` | string | *(reserved)* Forces clients on older versions to update |
| `blockedKeys` | array | *(reserved)* Individual access keys to revoke |

Only `killSwitch` is live today. The others are reserved for future use.

---

## How it's read

- Clients fetch `config.json` from the **raw GitHub URL** on load and every few minutes.
- The response is **JSON-validated** before any decision is made.
- Malformed or unreachable responses are **ignored** — clients fail open, never break.
- No authentication is required. No cookies. No tokens. No headers beyond a standard GET.
- Cache is bypassed with a timestamp query parameter so changes propagate within seconds.

---

## Changing it

1. Open `config.json`
2. Edit the flag
3. Commit
4. Clients pick it up on the next poll

That is the entire workflow. No deploy. No pipeline. No server. No build step.

---

## What this is not

- **Not** source code.
- **Not** a userscript.
- **Not** a distribution channel.
- **Not** an API. Do not depend on it.
- **Not** affiliated with Go3 or any of its parent companies.

---

<p align="center">
  <img src="https://i.imgur.com/zIow9Hs.png" width="64" alt="Go3 AdBlocker Logo">
</p>

<p align="center">
  <strong>SILENCE IS EARNED.</strong>
</p>

<p align="center">
  <em>Access is granted, not distributed.</em>
</p>

<p align="center">
  <a href="https://discord.gg/xHfhD8ysrj">
    <img src="https://img.shields.io/badge/THE%20DOOR-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
  </a>
</p>

<p align="center">
  <sub>© Go3 AdBlocker — Independent Project</sub>
</p>
