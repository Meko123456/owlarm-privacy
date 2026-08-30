---
title: Owlarm Privacy Policy
---

# Owlarm — Privacy Policy

_Last updated: 2026-08-30_

Owlarm is an anti-theft app you install on **your own** phone. It watches for
failed lock-screen attempts and records the event (time, location, and a
front-camera photo when the OS allows one) so you can find out who has your
device. This policy explains exactly what it collects and where that data goes.

## The short version

- Everything Owlarm records **stays on your device** by default.
- **Nothing is ever sent to the developer** or to any Owlarm server — there is
  no Owlarm server.
- Alerts leave your device **only if you turn on a delivery channel yourself**, and
  then they go **directly** to *your* Telegram bot or *your* email — never through us.

## What Owlarm records

- **Camera photos** — captured when someone fails your lock screen (best-effort; the OS only
  permits this on some attempts). The front (selfie) camera by default; if you choose the
  **Both** camera option, a rear-camera photo is taken as well.
- **Event details** — the date/time of the failed attempt and the number of attempts.
- **Location** — *optional*; only if you grant location permission, so an alert can
  say where the phone was.

All of this is stored locally on your device. Delivery credentials you enter (a
Telegram bot token, or a throwaway email + app password) are stored **encrypted**
on the device (Android Keystore / EncryptedSharedPreferences).

## Where the data goes

- **On device:** captures and settings live only on your phone. You choose how long
  captures are kept (a configurable window — 7, 30, or 90 days, or "keep forever" — and
  an optional cap on how many are kept), and you can delete any or all of them at any time.
- **The developer receives nothing.** Owlarm has no backend and makes no analytics
  or tracking calls.
- **If you enable Telegram delivery:** the photo/alert is sent from your device
  directly to the Telegram Bot API, into the bot and chat *you* created. Telegram's
  handling is governed by [Telegram's Privacy Policy](https://telegram.org/privacy).
- **If you enable Email delivery:** the alert is sent from your device via your own
  email account (SMTP) to the address you chose. Your email provider's policy applies.

You are the data controller for anything your device captures and sends.

## Permissions and why

- **Camera** — to take the intruder photo (front, or front + rear if you pick "Both").
- **Location** (optional) — to include where a failed unlock happened.
- **Device Admin** — *listen-only*, solely to be notified of failed unlock attempts.
  Owlarm can never lock, wipe, or otherwise control your phone.
- **Display over other apps / battery exemption / notifications**
  — to reliably fire the camera from the lock screen and keep you informed.
- **Internet** — only to deliver alerts to the channel you configured.

## A note on other people

Because Owlarm photographs whoever is holding the phone, a capture may include a
person other than you. Use Owlarm only on a device you own, to protect that
device — not to monitor another person. Keep captures no longer than you need them.

## Children

Owlarm is not directed at children and collects no data for advertising or
profiling.

## Changes & contact

We may update this policy; material changes will be noted here with a new date.
Questions: **kochlamazashvilimerab@gmail.com**, or open an issue at
[github.com/Meko123456/owlarm-privacy/issues](https://github.com/Meko123456/owlarm-privacy/issues).
