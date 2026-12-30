<p align="center">
  <a href="https://oxrion.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oxrion.com/brand/oxrion-logo-dark.svg"><img src="https://oxrion.com/brand/oxrion-logo-light.svg" alt="Oxrion" height="44"></picture></a>
</p>

<h1 align="center">Encrypt your PHP. Keep your source.</h1>

<p align="center">
  Oxrion is a PHP encoder with licensing built in, a modern alternative to ionCube and SourceGuardian.<br>
  Your customers run your code but can't read or change it, and each copy is licensed to its host.
</p>

<p align="center">
  <a href="https://github.com/oxrion/protection-releases/releases/latest/download/oxrion-desktop-windows-x64.exe"><b>Windows</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/oxrion/protection-releases/releases/latest/download/oxrion-desktop-macos-universal.zip"><b>macOS</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/oxrion/protection-releases/releases/latest/download/oxrion-desktop-linux-x64"><b>Linux</b></a> &nbsp;·&nbsp;
  <a href="https://app.oxrion.com"><b>Try it in your browser</b></a> &nbsp;·&nbsp;
  <a href="https://oxrion.com/docs/getting-started/quick-start">Docs</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/desktop-dark.png">
    <img src="assets/desktop-light.png" alt="Oxrion Desktop: choosing a project and the protection options" width="860">
  </picture>
</p>

This repository holds the downloads of **Oxrion Desktop** and the **Oxrion command-line tools**. Their source isn't published here.

## Four tools in one app

| Tool | What it does |
| --- | --- |
| **Encoder** | Encrypts and signs PHP files, folders or ZIP archives. One protected file runs on PHP 8.1 to 8.6. |
| **Licenser** | Signs a license for each customer's domain or IP, with an optional end date. Keeps a history, emails licenses and sends webhooks. |
| **Recovery** | Restores your original source from protected files, with your own key. |
| **Vault** | Keeps your keys in one encrypted file. |

Everything runs on your own computer. Your code is never uploaded, and no account is needed.

## Quick start

1. Download Oxrion Desktop, or open [the browser version](https://app.oxrion.com).
2. Choose your PHP file, folder or ZIP and press **Protect**.
3. Install the free [Oxrion Loader](https://github.com/oxrion/loader-releases) on the server that runs the protected files.

On the command line:

```sh
curl -fsSL https://get.oxrion.com | sh      # Windows: irm https://get.oxrion.com/win | iex
oxrion install encoder
oxrion encoder encode -in ./myplugin -out ./dist/myplugin
```

## Free to try, with every option

Protect as many files as you like. On the Free plan they are trial files: they carry a notice, run for 30 days and aren't cached by OPcache. Pro, bought once, removes these limits. See [Pricing](https://oxrion.com/pricing).

## Check a download

Every [release](https://github.com/oxrion/protection-releases/releases/latest) includes a `SHA256SUMS` file, and builds of each command-line tool for offline machines.

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

On Windows, compare `Get-FileHash .\oxrion-desktop-windows-x64.exe` with its line in `SHA256SUMS`.

## Links

[How it works](https://oxrion.com/how-it-works) · [Documentation](https://oxrion.com/docs) · [Oxrion and ionCube](https://oxrion.com/ioncube-alternative) · [Oxrion and SourceGuardian](https://oxrion.com/sourceguardian-alternative) · [Contact](https://oxrion.com/contact)

Proprietary software, free to use under the [Oxrion Software License](https://oxrion.com/legal/software-license). See [LICENSE](LICENSE).
