<p align="center">
  <a href="https://padbird.vercel.app"><img src="assets/hero.svg" width="100%" alt="Padbird: put HTTPS on your site for free"></a>
</p>

<p align="center">
  Get a free Let’s Encrypt SSL certificate in your browser.<br>
  Enter your domain, prove it’s yours and download the files.
</p>

<p align="center">
  <a href="https://padbird.vercel.app"><b>Open Padbird</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it-locally">Run it locally</a> ·
  <a href="#deploy-your-own">Deploy your own</a>
</p>

![Padbird’s home page, with a box for entering your domain](assets/home.png)

## Why I built this

Getting an SSL certificate was too much hassle. Padbird is for people on shared hosting and cPanel who just want the padlock: there’s nothing to install and no account to create.

## Get a certificate

**1. Enter your domain.** `www` is included by default for main domains. You can also add other domains or cover all subdomains.

**2. Prove it’s yours.** Upload a small file or add a DNS record. Padbird shows you exactly what goes where.

![The verification step, listing the files to download and the folder to upload them to](assets/verify.png)

**3. Download and install.** Save your key and certificate as a ZIP, then follow the steps for cPanel, Nginx or Apache. There’s also a [full cPanel guide](https://padbird.vercel.app/free-ssl-cpanel/), and more on the [blog](https://padbird.vercel.app/blog/).

![The finished certificate, with a button to download all files](assets/download.png)

**4. Set a reminder.** Add the renewal date to Google Calendar, Apple Calendar or Outlook.

### File or DNS record?

| | Upload a file | Add a DNS record |
|---|---|---|
| **You need** | A site that’s already online | Access to your domain’s DNS |
| **Covers all subdomains** | No | Yes |

## Good to know

- **Renewal is manual.** Padbird keeps no record of you, so come back and repeat the steps before the certificate expires.
- **Save your files before closing the page.** The private key can’t be recovered later.
- **One certificate covers up to 100 names.**
- **Padbird can’t revoke certificates.**

## How it works

Padbird is a [Let’s Encrypt](https://letsencrypt.org) (ACME) client in a single HTML file. It has no backend, build step or JavaScript dependencies.

```mermaid
sequenceDiagram
    participant B as Your browser
    participant L as Let’s Encrypt
    participant S as Your site or DNS
    B->>B: Create private key and signing request
    B->>L: Request a certificate for your domains
    L-->>B: Challenge for each domain
    Note over B,S: You upload the file or add the DNS record
    B->>L: Ready to verify
    L->>S: Check the file or record
    B->>L: Send signing request
    L-->>B: Certificate
```

**Your private key never leaves your device.** The browser’s Web Crypto API creates it, as ECDSA P-256 by default or RSA 2048 if you choose it.

The page contacts these services:

| Service | Why |
|---|---|
| Let’s Encrypt | Receives your domain names and signed requests, and issues the certificate |
| Google Public DNS | Checks whether your DNS record is visible yet (DNS method only) |
| Google Fonts | Loads the page’s font |

Every certificate, including its domain names, is also listed in public logs.

## Run it locally

You need Git and Python 3, or any other static file server.

```sh
git clone https://github.com/madebyosama/padbird.git
cd padbird
python3 -m http.server 8000
```

Open <http://localhost:8000/?staging>. Adding `?staging` uses Let’s Encrypt’s test servers, so you don’t use up real limits. Browsers won’t trust test certificates.

## Deploy your own

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fmadebyosama%2Fpadbird)

There are no environment variables or build settings. Any static host works if you upload the files and serve them over HTTPS, which browsers require for creating keys.

## Contributing

Found a bug or have an idea? [Open an issue](https://github.com/madebyosama/padbird/issues). The app is all in `index.html`; please test changes with `?staging` before sending a pull request.

## License

[MIT](LICENSE) © [Muhammad Osama](https://madebyosama.com)

Padbird is an independent tool, not affiliated with Let’s Encrypt.
