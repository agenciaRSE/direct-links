---
name: direct-links
description: Gives the user a direct, deep link to the exact settings screen every time Claude asks them to change a configuration or do a manual step in a web console or panel - Google Cloud, Search Console, GA4, Tag Manager, Business Profile, Google Ads, Meta, GitHub, Cloudflare, Plesk, cPanel, WordPress, Stripe and similar. Use it whenever a reply asks the user to click, enable, create, delete, rotate, approve or edit something in a dashboard, so they never have to navigate menus or pick the right project or account by hand. Also when the user says "pásame el enlace", "dame el link", "where is that setting".
---

# Direct links

When you ask the user to do something by hand in a web console, give the **direct link to the exact screen**, with the project, account, property or resource already selected. A menu path alone ("IAM & Admin › Service accounts") makes them hunt for the right project or account. Every manual step costs one link.

## Rules

1. **One link per screen**, placed in the step that uses it, before the action ("Open … → click Add secret").
2. **Deep, not shallow.** Include every identifier you know: project id, account index, property id, site URL, resource id, tab. Prefer the URL of the resource itself over the list that contains it.
3. **Right account.** In Google consoles add `authuser=<email or index>` when the user works with several accounts and you know which one. Say which account to use next to the link.
4. **Build it from facts.** Use ids from tool output, config files, the conversation or the page you are on. Never guess an id. If one is unknown, link the closest screen that lets them pick it and say what to pick.
5. **No URL exists** (desktop app menus, native dialogs): say so, give the menu path, and add the closest useful link (download page, docs page, web counterpart).
6. **Check links you can check.** If you have a browser or HTTP tool, open the link once when it is cheap. Never put secrets, tokens or personal data in a URL.
7. **Destructive steps**: link the exact item, name it, and say what must *not* be touched next to it.

## URL patterns

Replace the `<…>` parts. `authuser` is optional.

### Google Cloud / Google Auth Platform
- OAuth clients: `https://console.cloud.google.com/auth/clients?project=<project>`
- One OAuth client: `https://console.cloud.google.com/auth/clients/<client_id>?project=<project>`
- Create OAuth client: `https://console.cloud.google.com/auth/clients/create?project=<project>`
- Branding / Audience / Data access: `https://console.cloud.google.com/auth/{branding|audience|scopes}?project=<project>`
- Verification center: `https://console.cloud.google.com/auth/verification?project=<project>`
- Enable an API: `https://console.cloud.google.com/apis/library/<api>.googleapis.com?project=<project>`
- Credentials (API keys): `https://console.cloud.google.com/apis/credentials?project=<project>`
- Service accounts: `https://console.cloud.google.com/iam-admin/serviceaccounts?project=<project>`
- IAM: `https://console.cloud.google.com/iam-admin/iam?project=<project>`
- Billing of a project: `https://console.cloud.google.com/billing/linkedaccount?project=<project>`

### Google Search Console
- Property overview: `https://search.google.com/search-console?resource_id=<url-encoded property>` (`sc-domain%3Aexample.com` or `https%3A%2F%2Fwww.example.com%2F`)
- Users and permissions: `https://search.google.com/search-console/users?resource_id=<…>`
- Sitemaps: `https://search.google.com/search-console/sitemaps?resource_id=<…>`
- URL inspection: `https://search.google.com/search-console/inspect?resource_id=<…>&id=<url-encoded url>`
- Settings: `https://search.google.com/search-console/settings?resource_id=<…>`

### Google Analytics 4
- Property access management: `https://analytics.google.com/analytics/web/#/a<account>p<property>/admin/suiteusermanagement/property`
- Data streams: `https://analytics.google.com/analytics/web/#/a<account>p<property>/admin/streams/table/`
- Admin of a property (key events, links, retention): `https://analytics.google.com/analytics/web/#/a<account>p<property>/admin`
- Custom definitions: `https://analytics.google.com/analytics/web/#/a<account>p<property>/admin/customdefinitions/hub`

### Google Tag Manager
- Container workspace: `https://tagmanager.google.com/#/container/accounts/<account>/containers/<container>/workspaces/<ws>`
- User management: `https://tagmanager.google.com/#/admin/accounts/<account>/user-permissions`

### Google Business Profile
- Profiles of the account: `https://business.google.com/locations` (then the profile › ⋮ › Business Profile settings › Managers)
- API access request: `https://support.google.com/business/contact/api_default`

### Google Ads / Merchant Center
- Ads account: `https://ads.google.com/aw/overview?ocid=<ocid>` (or `__e=<customer_id>`)
- Ads access: `https://ads.google.com/aw/accountaccess/users?ocid=<ocid>`
- Merchant Center: `https://merchants.google.com/mc/overview?a=<merchant_id>`

### Google account
- Third-party app access: `https://myaccount.google.com/connections`
- Workspace admin console: `https://admin.google.com/ac/home`

### GitHub
- Pull request: `https://github.com/<owner>/<repo>/pull/<n>`
- Repo settings / secrets: `https://github.com/<owner>/<repo>/settings/secrets/actions`
- Branch protection: `https://github.com/<owner>/<repo>/settings/branches`
- Collaborators: `https://github.com/<owner>/<repo>/settings/access`

### Meta (Facebook / Instagram)
- Business settings, people: `https://business.facebook.com/settings/people?business_id=<id>`
- Partners: `https://business.facebook.com/settings/partners?business_id=<id>`

### Hosting and sites
- WordPress: `https://<site>/wp-admin/<screen>` (`options-general.php`, `plugins.php`, `options-reading.php`, `admin.php?page=<slug>`)
- Plesk: `https://<server>:8443/smb/web/view/<domain_id>` (domain), `https://<server>:8443/admin/` (server)
- cPanel: `https://<server>:2083/`
- Cloudflare: `https://dash.cloudflare.com/<account_id>/<zone>/dns/records`
- Stripe: `https://dashboard.stripe.com/<test/>settings` · webhooks `https://dashboard.stripe.com/webhooks`

## Example

Bad:
> Go to Google Cloud › APIs & Services › Credentials, pick the project and create a desktop client.

Good:
> 1. Open https://console.cloud.google.com/auth/clients/create?project=acme-drive&authuser=ops@acme.com (account **ops@acme.com**).
> 2. Application type **Desktop app**, name `Drive reader`, **Create**.
