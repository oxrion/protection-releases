<p align="center">
  <a href="https://oxrion.com"><img src="https://oxrion.com/brand/oxrion-logo-light.svg" alt="Oxrion" height="40"></a>
</p>

<p align="center"><strong>Oxrion is a PHP encoder with licensing built in: protect your PHP source code and license it to each customer.</strong></p>

# Oxrion Desktop — PHP encoder and licensing app (releases)

**Oxrion** is a PHP encoder with licensing built in — a modern alternative to ionCube and SourceGuardian. It encrypts your PHP source code so customers can run it but not read or change it, and licenses each copy to a customer's server. [Compare Oxrion with ionCube](https://oxrion.com/compare).

This repository publishes the downloads of **Oxrion Desktop**, the free app for **PHP source code protection**, and of the **Oxrion command-line tools**. The source of the apps is not published here.

With Oxrion Desktop you:

- **Protect** PHP files, folders or ZIP archives. One protected file runs on every supported PHP version (8.1 and newer).
  - **Cloud** — with a Cloud token from the [Oxrion Console](https://console.oxrion.com): free files every month, then pay per file.
  - **Self-hosted** — one payment, unlimited files, protected on your own computer; your source never leaves it.
- **License** your code to each customer: sign per-host licenses offline, keep a License History, email licenses and send webhooks.
- **Recover** your original source offline with your own recovery key.
- **Keep your keys** in the Vault, one encrypted file on your computer.

Protected code runs on any server with the free [Oxrion loader](https://github.com/oxrion/loader-releases).

## Download

The easiest way is [oxrion.com/download](https://oxrion.com/download). Direct links to the latest release:

| Platform | File |
| --- | --- |
| Windows (x64) | [oxrion-protection-windows-x64.exe](https://github.com/oxrion/protection-releases/releases/latest/download/oxrion-protection-windows-x64.exe) |
| macOS (Universal) | [oxrion-protection-macos-universal.zip](https://github.com/oxrion/protection-releases/releases/latest/download/oxrion-protection-macos-universal.zip) |
| Linux (x64) | [oxrion-protection-linux-x64](https://github.com/oxrion/protection-releases/releases/latest/download/oxrion-protection-linux-x64) |

The command-line tools (`oxrion`, Recovery and Licenser) install with one command — see [oxrion.com/install](https://oxrion.com/install). Raw builds for offline machines are attached to each [release](https://github.com/oxrion/protection-releases/releases/latest).

## Verify a download

Every release includes a `SHA256SUMS` file. On Linux or macOS, in the folder with your download:

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

On Windows (PowerShell), compare the output of `Get-FileHash .\oxrion-protection-windows-x64.exe` with the line for that file in `SHA256SUMS`.

## Learn more

- [How Oxrion works](https://oxrion.com/how-it-works)
- [Documentation](https://docs.oxrion.com) — start with the [Quick start](https://docs.oxrion.com/getting-started/quick-start/)
- [Pricing](https://oxrion.com/pricing) — free plan available
- Questions or problems: [oxrion.com/contact](https://oxrion.com/contact)

## License

Free to use under the [Oxrion Software License](https://oxrion.com/legal/software-license) — see [LICENSE](LICENSE). The software is proprietary; its source is not published.
