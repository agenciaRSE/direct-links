# 🔗 Direct Links

**A skill for Claude Code and Claude Desktop: every time Claude asks you to change a setting, it gives you the direct link to that exact screen.**

Google Cloud, Search Console, GA4, Tag Manager, Business Profile, Google Ads, Merchant Center, Meta, GitHub, WordPress, Plesk, cPanel, Cloudflare, Stripe. With the project, account, property or resource already selected, so you open the link and do the step. No menus, no project picker, no "which of my five Google accounts was it?".

[English](#why) · [Español](#-en-español) · [Website](https://agenciarse.com/en/claude-skills/direct-links/)

## Why

Claude is great at telling you *what* to change. Then it says something like:

> Go to Google Cloud › APIs & Services › Credentials, pick the project and create a desktop client.

And you spend the next two minutes opening the console, switching to the right Google account, finding the project in a long list, working out where the setting lives this year and hoping you are in the right place. Multiply that by every manual step of a setup. It is also exactly where mistakes happen: the right change in the wrong project.

Claude usually already knows the project id, the property, the site URL or the repo. Direct Links makes it put them in the link.

## Before and after

Without the skill:

> Go to Google Cloud › APIs & Services › Credentials, pick the project and create a desktop client.

With the skill:

> 1. Open https://console.cloud.google.com/auth/clients/create?project=acme-drive&authuser=ops@acme.com (account **ops@acme.com**).
> 2. Application type **Desktop app**, name `Drive reader`, **Create**.

One click: right account, right project, right screen.

## What it does

- **One link per manual step**, placed in the step that uses it, right before the action: "Open … → click **Add secret**".
- **Deep, not shallow**: it fills in every identifier it knows (project id, account, property id, site URL, resource id, tab) and links the resource itself rather than the list that contains it.
- **Right account**: in Google consoles it adds `authuser=` when you work with several accounts, and says which account to use next to the link.
- **Built from facts, never guessed**: ids come from tool output, config files, the conversation or the page Claude is on. If one is unknown, it links the closest screen where you can pick it and tells you what to pick.
- **Honest when there is no URL**: for desktop app menus or native dialogs it says so, gives the menu path and adds the closest useful link (download page, docs, the web counterpart).
- **Checks links when it can**: if Claude has a browser or HTTP tool, it opens the link once when that is cheap.
- **Careful with destructive steps**: it links the exact item, names it and says what must *not* be touched next to it.
- **No secrets in URLs**: tokens, passwords and personal data never go into a link.
- **Does the local setup for you** (1.1): when the step is on your own computer, Claude creates the folder and the file you have to fill in, makes it private if it is a key or a token, opens it in the editor (or opens the exact Windows/macOS settings page), and checks it once you save, without ever reading the secret aloud. You only paste and save.

## Supported consoles

The skill ships with URL patterns for the screens people get sent to most often. For anything else, Claude applies the same rules to whatever console you are using.

| Service | Screens with a ready-made pattern |
| --- | --- |
| **Google Cloud / Auth Platform** | OAuth clients (list, one client, create), branding, audience, data access, verification center, enable an API, API keys, service accounts, IAM, project billing |
| **Google Search Console** | Property overview, users and permissions, sitemaps, URL inspection of a given URL, settings |
| **Google Analytics 4** | Property access, data streams, property admin, custom definitions |
| **Google Tag Manager** | Container workspace, user management |
| **Google Business Profile** | Profiles of the account, API access request |
| **Google Ads / Merchant Center** | Account overview, account access, Merchant Center overview |
| **Google account / Workspace** | Third-party app access, admin console |
| **GitHub** | Pull request, Actions secrets, branch protection, collaborators |
| **Meta (Facebook / Instagram)** | Business settings: people, partners |
| **WordPress** | Any `wp-admin` screen: settings, plugins, reading, plugin pages |
| **Plesk / cPanel** | Domain view, server admin, cPanel home |
| **Cloudflare** | DNS records of a zone |
| **Stripe** | Settings (live and test), webhooks |

## Install

### Claude Code

As a plugin:

```text
/plugin marketplace add agenciaRSE/direct-links
/plugin install direct-links@direct-links
```

Or copy `skills/direct-links` into `~/.claude/skills/`.

Claude loads the skill on its own whenever a reply asks you to click, enable, create, delete, rotate, approve or edit something in a dashboard. To make it a habit on every reply, add one line to your `~/.claude/CLAUDE.md`:

```text
Whenever you ask me to change a setting or do a manual step in a web console, use the direct-links skill and give me the direct link to that exact screen.
```

### Claude Desktop and claude.ai

Download `direct-links.zip` from the [latest release](https://github.com/agenciaRSE/direct-links/releases/latest) and upload it in **Settings → Capabilities → Skills**. It works the same in chats and in the **Code** tab: the skill is instructions only, so it needs nothing from your machine.

## Use it

You do not need to do anything. Ask Claude to set something up and the manual steps come with their links. You can also ask directly:

- "Give me the link"
- "Where is that setting?"
- "Which screen do I open to add the service account to Search Console?"

## Requirements and privacy

- **Nothing to install or run**: the skill is a single `SKILL.md` with instructions and URL patterns. No scripts, no dependencies, no network calls of its own.
- **Your ids stay where they were**: Claude only uses ids already in your conversation, tools or files.
- **No secrets in links**: the skill tells Claude never to put tokens, passwords or personal data in a URL.

## FAQ

**Does Claude make up URLs?**
The skill tells it not to. Patterns come from the list above, and ids from what Claude can see. When an id is missing, it links the screen where you choose it instead of guessing.

**What if a console changes its URLs?**
Google and others move screens from time to time. If Claude has a browser or HTTP tool, it checks the link when that is cheap. If a pattern breaks, open an issue and we update it.

**Can I add my own consoles?**
Yes. Add a section to `SKILL.md` with your patterns (your intranet, your CRM, your hosting panel) and Claude will use them.

**Is it free?**
Yes. Open source under the MIT licence.

---

## 🇪🇸 En español

**Una skill para Claude Code y Claude Desktop: cada vez que Claude te pide cambiar un ajuste, te da el enlace directo a esa pantalla exacta.**

Google Cloud, Search Console, GA4, Tag Manager, Perfil de Empresa, Google Ads, Merchant Center, Meta, GitHub, WordPress, Plesk, cPanel, Cloudflare o Stripe, con el proyecto, la cuenta, la propiedad o el recurso ya elegidos. Abres el enlace y haces el paso: sin menús, sin buscar el proyecto en una lista y sin dudar con qué cuenta de Google entrar.

Antes, Claude decía «Ve a Google Cloud › APIs y servicios › Credenciales, elige el proyecto y crea un cliente de escritorio». Con la skill te da el enlace a la pantalla de crear el cliente, en ese proyecto y con esa cuenta, y te dice qué rellenar.

- Un enlace por cada paso manual, justo antes de la acción.
- Enlaces profundos, con el id del proyecto, la cuenta, la propiedad o el recurso que ya conoce. Nunca se inventa un id: si le falta, enlaza la pantalla donde se elige y te dice qué elegir.
- La cuenta correcta en las consolas de Google (`authuser=`), indicada junto al enlace.
- Si no hay URL (menús de una app de escritorio), lo dice, te da la ruta del menú y el enlace más útil que haya.
- En los pasos que borran algo, enlaza el elemento exacto y dice qué no hay que tocar.
- Sin secretos ni datos personales en los enlaces.
- **En tu propio equipo hace la preparación por ti** (1.1): crea la carpeta y el archivo que tienes que rellenar, lo deja privado si es una clave o un token, te lo abre en el editor (o abre la página exacta de Configuración de Windows o macOS) y lo comprueba cuando guardas, sin mostrar nunca el secreto. Tú solo pegas y guardas.

**Instalación en Claude Code:** `/plugin marketplace add agenciaRSE/direct-links` y después `/plugin install direct-links@direct-links`. También puedes copiar `skills/direct-links` en `~/.claude/skills/`.

**Instalación en Claude Desktop y claude.ai:** descarga `direct-links.zip` de la [última versión](https://github.com/agenciaRSE/direct-links/releases/latest) y súbelo en **Ajustes → Capacidades → Skills**. Funciona igual en los chats y en la pestaña **Code**: son solo instrucciones, no necesita nada de tu equipo.

Más información en [agenciarse.com](https://agenciarse.com/skills-claude/direct-links/).

Hecho por [AGENCIA RSE](https://agenciarse.com). Licencia MIT.
