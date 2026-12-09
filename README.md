<a id="readme-top"></a>

<!--
  Structure follows the Best-README-Template by Othneil Drew:
  https://github.com/othneildrew/Best-README-Template
-->

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

<br />
<div align="center">
  <h3 align="center">Build a REST API across languages and frameworks</h3>

  <p align="center">
    An interactive, step-by-step guide to building a contacts API. Pick your language, framework and storage and the code changes to match.
    <br />
    <a href="https://ollie-s23.github.io/build-a-REST-API-across-languages-and-frameworks-guide/"><strong>Open the guide &raquo;</strong></a>
    <br />
    <br />
    <a href="https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/issues/new?labels=bug">Report a mistake</a>
    &middot;
    <a href="https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/issues/new?labels=enhancement">Request a topic</a>
  </p>
</div>

<details>
  <summary>Table of contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About the project</a>
      <ul>
        <li><a href="#built-with">Built with</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project structure</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About the project

[![Guide screenshot][product-screenshot]](https://ollie-s23.github.io/build-a-REST-API-across-languages-and-frameworks-guide/)

A beginner-friendly guide that builds one small API (a contacts list) in five languages, and shows what changes when you pick a different framework or storage option.

* One guide, many choices: Python, Go, JavaScript, TypeScript, PHP and Rust, with their common frameworks, and in-code, JSON-file, SQL and MongoDB storage.
* Chapters in six parts:
  * **Part 1, steps 0 to 9:** design, folders, database, create/read/update/delete, request safety, a frontend, accounts, and API docs.
  * **Part 2, steps 10 to 16:** Redis, refresh tokens and account locks, CORS and safe headers, logs, caching, audit log, email confirmation and password reset, and shipping.
  * **Part 3, steps 17 to 20:** companies and tags (more than one table), metrics, webhooks, and WebSockets.
  * **Part 4, steps 21 to 25:** file uploads (a picture for each contact), personal data and privacy law (export and erase your data), cursor ("keyset") pagination for the contact list, load testing (k6) and contract testing (Schemathesis), and putting the API on a server safely (Caddy for HTTPS, firewall and SSH checklist, secrets, backups that are restored, CI and deploys). Steps 21 and 22 were contributed by [Redens06](https://github.com/Redens06).
  * **Part 5, steps 26 to 34:** idempotency keys (retry `POST /contacts` without creating a contact twice), and background jobs (the verification and reset emails go through a Redis queue and are sent by a worker), and full-text search (`GET /contacts?q=ada lov` finds words that start with what you type, in the names and the comment, using each database's own search index), and CSV import and export (`GET /contacts/export.csv`, and `POST /contacts/import` that creates all of a file's contacts or none, with a strict hand-written reader and a guard against spreadsheet formulas), and trash and restore (`DELETE /contacts/{id}` moves a contact to a trash, `GET /trash/contacts`, `POST /trash/contacts/{id}/restore` and `DELETE /trash/contacts/{id}`, and a `TRASH_DAYS` setting), and two-factor login (`/2fa/setup` and `/2fa/enable` for an authenticator app and ten recovery codes, `/2fa/disable`, `/2fa/recovery-codes`, an admin reset at `DELETE /users/{id}/2fa`, and a `code` field on `POST /login`), and login with other providers such as Google (OpenID Connect with PKCE: `GET /auth/providers`, `GET /auth/<name>/login` and `GET /auth/<name>/callback`, set up with `OIDC_PROVIDERS` and `PUBLIC_URL`; tested against a fake provider), and request tracing with OpenTelemetry (off until `OTEL_EXPORTER_OTLP_ENDPOINT` is set: a span per request, an `X-Trace-ID` header on replies, `traceparent` read and passed on, spans sent as OTLP over HTTP; tested against a fake collector), and multi-tenancy (off until `TENANCY=on`: every contact, company and tag belongs to one organisation, `POST /orgs`, `GET /orgs` and `/orgs/{id}/members`, and an `X-Org-ID` header on every data call that is checked against the person's memberships; one shared store with an organisation column; MongoDB not run on a real server).
  * **Part 6, steps 35 and 36:** GraphQL (off until `GRAPHQL=on`: `POST /graphql`, the same rules as the REST routes; the language libraries in Python, JavaScript, TypeScript and Rust, a small hand-written engine in Go and PHP; also teaches the idea with a generic example you can reuse; MongoDB not run on a real server), and gRPC (off until `GRPC_ADDR` is set: a server on a port of its own, made from one `contacts.proto` file, with seven calls (one of them a stream), the same login, roles and organisations as the REST routes, and a status code for each refusal; tested in Python, JavaScript, TypeScript and Rust; **the Go and PHP versions are written but not run**; no TLS; also teaches the idea with a generic example you can reuse).
* Each chapter says what was tested and what was not. Not all code is tested, so read the notes before relying on it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built with

* [![HTML][html-shield]][html-url]
* [![CSS][css-shield]][css-url]
* [![JavaScript][js-shield]][js-url]

There is no framework and no build step on the site itself. The guide content was generated from the tested example projects. The optional desktop app uses [Electron](https://www.electronjs.org/) and [electron-builder](https://www.electron.build/).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting started

The guide is static, so there is nothing to install to read it.

### Prerequisites

* A web browser.
* Optional, to try the example code: the toolchain for the language you pick (for example Python 3, Go, Node.js, PHP or Rust).

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide.git
   ```
2. Open `index.html` in your browser
3. To publish your own copy on GitHub Pages: **Settings, Pages**, deploy from the `main` branch and the `/ (root)` folder

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

1. Open the start page and choose a part.
2. On each page pick your language, framework, storage and database. The guide changes to match, and your choices are remembered in your browser for that page.
3. Work through the chapters in order, or use the chapter list at the top to jump.
4. Use **Expand all**, **Options** and **Legend** at the top to show or hide the extra explanations.

The parts are separate pages. Settings are saved per page, so set them again on each part.

_Documentation links are given next to the code in every chapter._

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project structure

```
.
├── index.html          start page
├── part1.html          steps 0 to 9
├── part2.html          steps 10 to 16
├── part3.html          steps 17 to 20
├── part4.html          steps 21 to 25
├── part5.html          steps 26 to 34
├── part6.html          steps 35 and 36
├── assets/
│   ├── guide.css       styles shared by the guide pages
│   ├── guide.js        pickers, remembered choices and chapter list
│   └── index.css       styles for the start page
├── images/             README screenshot
├── main.js             Electron entry point for the desktop app
├── package.json        desktop app scripts and installer settings
├── package-lock.json   pinned dependency versions
├── LICENSE
└── .nojekyll           stops GitHub Pages from running Jekyll over the files
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

- [x] Part 1: build it
- [x] Part 2: harden it and run it
- [x] Part 3: more tables, metrics, webhooks, WebSockets
- [x] Part 4: file uploads, personal data and privacy (started by [Redens06](https://github.com/Redens06) in pull request #1; the code and tests were then completed for every language and framework)
- [x] Part 4, step 23: cursor pagination
- [x] Part 4, step 24: load testing and contract testing
- [x] Part 4, step 25: going live safely (HTTPS, firewall, backups, CI)
- [x] Part 5, step 26: idempotency keys
- [x] Part 5, step 27: background jobs (a Redis queue and a worker for the emails)
- [x] Part 5, step 28: full-text search (`?q=`, with each database's own index)
- [x] Part 5, step 29: CSV import and export (`/contacts/export.csv`, `/contacts/import`)
- [x] Part 5, step 30: trash and restore (`/trash/contacts`, restore, purge, `TRASH_DAYS`)
- [x] Part 5, step 31: two-factor login (TOTP, recovery codes, `/2fa/*`, admin reset)
- [x] Part 5, step 32: login with other providers (OpenID Connect, `/auth/<name>/login`, `/auth/<name>/callback`)
- [x] Part 5, step 33: request tracing (OpenTelemetry: `OTEL_EXPORTER_OTLP_ENDPOINT`, `traceparent`, `X-Trace-ID`)
- [x] Part 5, step 34: multi-tenancy (`TENANCY=on`, an organisation on every row, `X-Org-ID`, `/orgs`)
- [x] Part 6, step 35: GraphQL (`GRAPHQL=on`, `POST /graphql`, a small engine for Go and PHP)
- [x] Part 6, step 36: gRPC (`GRPC_ADDR`, `proto/contacts.proto`; Python, JavaScript, TypeScript and Rust run, Go and PHP not run)
- [ ] WebSockets for PHP (needs a long-running PHP server)
- [ ] Run the MongoDB versions for real

See the [open issues](https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/issues) for proposed changes and known problems.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Corrections and suggestions are welcome.

1. Fork the project
2. Create your branch (`git checkout -b fix/short-description`)
3. Commit your changes (`git commit -m 'Fix a mistake in step 5'`)
4. Push to the branch (`git push origin fix/short-description`)
5. Open a pull request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Oliver Scott - [oliverscott.business@gmail.com](mailto:oliverscott.business@gmail.com)

Project link: [https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide](https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) for the README structure
* [Redens06](https://github.com/Redens06) for the first draft of part 4 (steps 21 and 22: file uploads, and personal data and privacy law)
* [Claude](https://claude.ai) (Anthropic), co-author of the guide's code and text
* [Choose a License](https://choosealicense.com)
* [Shields.io](https://shields.io)
* [GitHub Pages documentation](https://docs.github.com/en/pages)
* [MDN Web Docs](https://developer.mozilla.org)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide.svg?style=for-the-badge
[contributors-url]: https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide.svg?style=for-the-badge
[forks-url]: https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/network/members
[stars-shield]: https://img.shields.io/github/stars/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide.svg?style=for-the-badge
[stars-url]: https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/stargazers
[issues-shield]: https://img.shields.io/github/issues/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide.svg?style=for-the-badge
[issues-url]: https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/issues
[license-shield]: https://img.shields.io/github/license/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide.svg?style=for-the-badge
[license-url]: https://github.com/Ollie-S23/build-a-REST-API-across-languages-and-frameworks-guide/blob/main/LICENSE
[product-screenshot]: images/screenshot.png
[html-shield]: https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white
[html-url]: https://developer.mozilla.org/en-US/docs/Web/HTML
[css-shield]: https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white
[css-url]: https://developer.mozilla.org/en-US/docs/Web/CSS
[js-shield]: https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[js-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript

## Desktop app (Electron)

The guide can also run as a standalone Windows, macOS or Linux app. It is the same static site wrapped in [Electron](https://www.electronjs.org/), with every page bundled inside, so it works offline and needs no browser.

### Run it from source

Requires [Node.js](https://nodejs.org/).

```sh
npm install
npm start
```

### Build an installer

```sh
npm run dist:win     # Windows
npm run dist:mac     # macOS (build on a Mac)
npm run dist:linux   # Linux (build on Linux)
```

Output goes to `dist/`. On Windows this produces:

* `Contacts API Guide Setup 1.0.0.exe`: installer with a setup wizard (Start menu entry and uninstaller)
* `Contacts API Guide 1.0.0.exe`: portable build
* `win-unpacked/`: the unpacked app, which runs without installing

Notes:

* Builds are unsigned, so Windows SmartScreen (or macOS Gatekeeper) shows a warning on first run. Choose **More info, Run anyway**.
* The installer is large (about 120 MB) because every app built with Electron includes its own copy of Chromium.
* `main.js` opens links to the web in your default browser and keeps the app window on the bundled pages.
* The GitHub Pages site is unaffected. The Electron files sit alongside it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
