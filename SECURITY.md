# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 2.2.x | Yes |
| older than 2.2 | No |

Security fixes are shipped in the latest release. Older installers are kept for
rollback and history, but they do not receive fixes.

## Reporting a vulnerability

Please report privately, not in a public issue:

1. **GitHub private advisory** — open the **Security** tab of this repository and
   choose **Report a vulnerability**.
2. **Support page** — https://kacher.vercel.app, mark the request as **security**.

Include:

- Kacher version and Windows build;
- what you expected and what happened;
- minimal reproduction steps;
- impact assessment;
- relevant logs with personal data removed.

Do not include passwords, tokens, cookies, license keys or other people's data.

## Rules for testing

- Test only on your own installation and your own account.
- Do not access other users' data, devices or licenses.
- Do not run denial-of-service tests, spam, or automated attacks against the
  production service.
- Do not publish exploit details before a fix is available.

## What to expect

- acknowledgement within 3 business days;
- triage and a fix plan after reproduction;
- credit in the release notes if you want it.

There is no bug bounty program.

## Scope

In scope: the Kacher desktop app and installer, the Chrome extension, the license
backend and the public website.

Out of scope: third-party websites and services, DRM circumvention, social
engineering, physical access, and issues that require an already compromised
machine.

---

# Политика безопасности (кратко)

Поддерживается только актуальная линейка **2.2.x**. Уязвимости принимаются
приватно: через **Security → Report a vulnerability** в этом репозитории или
через поддержку на https://kacher.vercel.app с пометкой «security».

Не тестируйте на чужих аккаунтах и устройствах, не запускайте DoS и не
публикуйте детали до исправления. Ответ — в течение 3 рабочих дней. Bug bounty
нет.
