<h1 align="center">FilesToEuro</h1>
<p align="center"><b>Automatic phone backups to your own European cloud storage. No middleman, no account.</b></p>
<p align="center"><a href="https://play.google.com/store/apps/details?id=app.filestoeuro.android">Get it on Google Play</a></p>

<p align="center">![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white) ![Google Play Billing](https://img.shields.io/badge/Google%20Play%20Billing-34A853?style=for-the-badge&logo=googleplay&logoColor=white)</p>

## The product

FilesToEuro backs up the folders you choose on your Android phone to WebDAV storage you own, such as Koofr, Hetzner Storage Box or Nextcloud. Files travel straight from the phone to the provider over HTTPS, so your data stays in Europe and under your control.

## What I built

- **Full Android app** in Flutter with a native Kotlin layer for background work, the system folder picker and encrypted credential storage (Android Keystore).
- **Reliable sync engine:** safe conflict handling and a strict "never delete remote files" policy.
- **Free and Pro tiers** with Google Play Billing and purchase verification.
- **Native Rust bridge** for the Filen.io end-to-end encrypted cloud.
- Website, store listing and release pipeline.

## Screenshots

<p align="center"><img src="screenshots/Screenshot_20260927_235301_FilesToEuro.jpg" width="230"> <img src="screenshots/Screenshot_20260927_235310_FilesToEuro.jpg" width="230"> <img src="screenshots/Screenshot_20260927_235322_FilesToEuro.jpg" width="230"></p>

---

### About me

I'm **Martin**, a freelance developer from the Netherlands. I build Android apps, websites, dashboards and API integrations, from idea to live product.

[martnl.nl](https://www.martnl.nl) · [All projects](https://github.com/martnl5)

<sub>Source code for this product is private. Happy to walk you through it in writing.</sub>
