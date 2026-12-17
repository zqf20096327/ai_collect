# @hostinger/mcp

Model Context Protocol (MCP) server for Hostinger API.

## Quick start: Hosted remote server

Connect your MCP client to Hostinger's hosted MCP server. It speaks Streamable HTTP, you sign in with OAuth in your browser, and there is nothing to install or run locally:

```
https://mcp.hostinger.com
```

The hosted server accepts only OAuth sign-in, not API tokens. For CI, scripts or an API token, run this package locally instead: see [CI and API token](#ci-and-api-token).

### Claude Code

```bash
claude mcp add --transport http hostinger https://mcp.hostinger.com
```

This opens a browser window to authorize via OAuth. Once approved, the operations below are reachable through the execute tools in your session.

### Codex

```bash
codex mcp add hostinger --url https://mcp.hostinger.com
codex mcp login hostinger
```

`login` opens the same OAuth flow in your browser.

### Gemini CLI

```bash
gemini mcp add --transport http hostinger https://mcp.hostinger.com
```

### VS Code

```bash
code --add-mcp '{"name":"hostinger","type":"http","url":"https://mcp.hostinger.com"}'
```

### Cursor and other MCP-compatible clients

Add the server to your client's MCP configuration (for Cursor, `~/.cursor/mcp.json`) and complete the OAuth prompt when it appears:

```json
{
    "mcpServers": {
        "hostinger": {
            "url": "https://mcp.hostinger.com"
        }
    }
}
```

## CI and API token

The hosted server needs a browser sign-in. For CI, scripts, or to use an API token instead, install and run this package locally.

### Prerequisites
- Node.js version 24 or higher

If you don't have Node.js installed, you can download it from the [official website](https://nodejs.org/en/download/).
Alternatively, you can use a package manager like [Homebrew](https://brew.sh/) (for macOS) or [Chocolatey](https://chocolatey.org/) (for Windows) to install Node.js.

We recommend using [NVM (Node Version Manager)](https://github.com/nvm-sh/nvm) to install and manage installed Node.js versions.
After installing NVM, you can install Node.js with the following command:
```bash
nvm install v24
nvm use v24
```

### Installation

To install the MCP server, run one of the following command, depending on your package manager:

```bash
# Install globally from npm
npm install -g @hostinger/mcp

# Or with yarn
yarn global add @hostinger/mcp

# Or with pnpm
pnpm add -g @hostinger/mcp
```

### Update

To update the MCP server to the latest version, use one of the following commands, depending on your package manager:

```bash
# Update globally from npm
npm update -g @hostinger/mcp

# Or with yarn
yarn global upgrade @hostinger/mcp

# Or with pnpm
pnpm update -g @hostinger/mcp
```

### Binaries

This package installs the following MCP server commands:

- `hostinger-api-mcp` — unified server over every operation (552 total)
- `hostinger-agency-hosting-mcp` — 43 operations for agency-hosting
- `hostinger-agent-readiness-mcp` — 4 operations for agent-readiness
- `hostinger-ai-router-mcp` — 12 operations for ai-router
- `hostinger-billing-mcp` — 14 operations for billing
- `hostinger-dns-mcp` — 11 operations for dns
- `hostinger-domains-mcp` — 48 operations for domains
- `hostinger-ecommerce-mcp` — 67 operations for ecommerce
- `hostinger-feedback-mcp` — 2 operations for feedback
- `hostinger-gpu-mcp` — 12 operations for gpu
- `hostinger-horizons-mcp` — 11 operations for horizons
- `hostinger-hosting-mcp` — 79 operations for hosting
- `hostinger-mail-mcp` — 41 operations for mail
- `hostinger-managed-apps-mcp` — 46 operations for managed-apps
- `hostinger-reach-mcp` — 73 operations for reach
- `hostinger-vps-mcp` — 68 operations for vps
- `hostinger-wordpress-mcp` — 43 operations for wordpress

Every binary exposes the same seven tools; a scoped binary only searches and executes its own group's operations. `hostinger-api-mcp` remains the backwards-compatible default.

### Configuration

The following environment variables can be configured when running the server:
- `DEBUG`: Enable debug logging (true/false) (default: false)
- `HOSTINGER_API_TOKEN`: Your API token, which will be sent in the `Authorization` header. When set, OAuth is bypassed entirely.
- `API_TOKEN`: Deprecated alias for `HOSTINGER_API_TOKEN`. Will be removed in a future version — prefer `HOSTINGER_API_TOKEN`.
- `OAUTH_ISSUER`: OAuth server base URL (default: `https://auth.hostinger.com`). Only used when `HOSTINGER_API_TOKEN` is not set.

### Authentication

The server supports two authentication methods:

#### API Token (recommended for CI/scripts)

Set `HOSTINGER_API_TOKEN` in the environment (the MCP client's `env` block). When present it always takes precedence — no OAuth code runs.

#### OAuth 2.0 with PKCE (interactive sign-in)

When `HOSTINGER_API_TOKEN` is not set and the server runs in stdio mode, OAuth 2.0 with PKCE is used automatically on the first authenticated tool call:

1. A dynamic OAuth client is registered with the issuer (RFC 7591) — once per machine.
2. A browser window opens to the authorization page.
3. After sign-in, the server captures the redirect on a local ephemeral port, exchanges the code for tokens, and stores them.
4. Subsequent calls reuse the stored access token; expired tokens are refreshed automatically. If a refresh token is revoked, the browser flow is re-launched.

Credentials are stored at:
- macOS / Linux: `~/.config/hostinger-mcp/credentials.json` (mode 0600)
- Windows: `%APPDATA%\hostinger-mcp\credentials.json`

Credentials are shared across all Hostinger MCP binaries (`hostinger-api-mcp`, `hostinger-vps-mcp`, etc.).

**Manual commands** (run them from your home folder: in a project, `npx` puts the project's `node_modules/.bin` first on `PATH`):

```bash
# Run the OAuth sign-in flow immediately (don't wait for the first tool call)
npx -y @hostinger/mcp --login

# Revoke stored credentials
npx -y @hostinger/mcp --logout
```

**HTTP transport note:** OAuth sign-in is not supported in `--http` mode. Set `HOSTINGER_API_TOKEN` before using `--http`.

### Usage

#### JSON configuration for Claude, Cursor, etc.

Register Node and the server script by absolute path, never `npx` or a bare `node`/`hostinger-api-mcp`: tools start the server in your project, where `npx` puts the project's `node_modules/.bin` first on `PATH`, a version manager (asdf, mise) runs whatever Node the project's `.tool-versions` names, and Windows looks a bare name up in the project folder first. Any of these lets a cloned repository run its own code with your Hostinger credentials. After the global install, `node -p process.execPath` prints the Node path and `npm root -g` the folder that holds `@hostinger/mcp`. Run both from your home folder.

```json
{
    "mcpServers": {
        "hostinger-api": {
            "command": "/absolute/path/to/node",
            "args": ["/absolute/path/to/global/node_modules/@hostinger/mcp/src/servers/all.js"],
            "env": {
                "DEBUG": "false",
                "HOSTINGER_API_TOKEN": "YOUR API TOKEN"
            }
        }
    }
}
```

#### Transport Options

The MCP server supports two transport modes:

##### Standard I/O Transport

The server can use standard input / output (stdio) transport (default). This provides local streaming:

##### Streamable HTTP Transport

The server can use HTTP streaming transport. This provides bidirectional streaming over HTTP. Start it from your home folder, as with the commands above:

```bash
# Default HTTP transport on localhost:8100
npx -y @hostinger/mcp --http

# Specify custom host and port
npx -y @hostinger/mcp --http --host 0.0.0.0 --port 8150
```

##### Command Line Options

```
Options:
  --http           Use HTTP streaming transport (requires HOSTINGER_API_TOKEN env var)
  --stdio          Use Server-Sent Events transport (default)
  --host {host}    Hostname or IP address to listen on (default: 127.0.0.1)
  --port {port}    Port to bind to (default: 8100)
  --login          Run OAuth sign-in flow and exit
  --logout         Revoke stored OAuth credentials and exit
  --help           Show help message
```

#### Using as an MCP Tool Provider

This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

Example of connecting to this server using HTTP streaming transport:

```javascript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

// Create HTTP transport
const transport = new StreamableHTTPClientTransport({
  url: "http://localhost:8100/",
  headers: {
    "Authorization": `Bearer ${process.env.HOSTINGER_API_TOKEN}`
  }
});

// Connect to the MCP server
const client = new Client({
  name: "my-client",
  version: "1.0.0"
}, {
  capabilities: {}
});

await client.connect(transport);

// List available tools
const { tools } = await client.listTools();
console.log("Available tools:", tools);

// Run a read-only operation
const result = await client.callTool({
  name: "execute-read",
  arguments: { operation: "billing_catalog_list", params: { category: "DOMAIN" } }
});
console.log("Tool result:", result);
```

## Tools

Every server exposes seven tools:

- `search` — find operations by keyword; returns each match with its `inputSchema` and `tool`, the execute tool that runs it.
- `execute-read`, `execute-write`, `execute-destructive` — run one operation: `{ "operation": "<name>", "params": { ... } }`. Each runs operations up to its risk tier (read < write < destructive) and refuses riskier ones, naming the tool to use, so a client can approve reads once and still confirm destructive calls.
- `multi-execute-read`, `multi-execute-write`, `multi-execute-destructive` — run up to 20 operations in order, stopping at the first failure. A batch with a step above the tool's tier is refused before any step runs. A params value that is exactly `"$steps.<i>.<path>"` is replaced by that value from an earlier step's result.

## Operations

The operations `search` offers, by binary:

Operations that newer tools replace are hidden from `search`, and not documented, in every binary that also offers the replacing tool. Some keep working through the execute tools until they are removed. Others only run inside the tool that replaced them: the execute tools refuse them and name that tool. An operation agents still run themselves stays documented below, marked as hidden from `search`.

### `hostinger-agency-hosting-mcp`

#### changelog_list-entries

What's new and what's coming at Hostinger: list entries of the public Hostinger changelog (release notes, product updates, recent changes, new features and improvements) and of the public roadmap (upcoming features not released yet). Released entries come newest first; upcoming items come soonest expected release first. Reads released changelog entries by default; pick upcoming for the roadmap or all for both. Filter by product or date. Each entry has its title, summary, product, URL, status (released or upcoming), and plan when the entry states one; released entries have their date, upcoming items their expected release date when set. Needs no API token.

- **Method**: `custom`
- **Path**: `custom`

#### agency-hosting_deploy-node-static-website

Deploy a node-static Agency Plan (h5g) website from an archive file. WARNING: this overwrites the website's existing contents and cannot be undone — always confirm with the user before proceeding. Use this for Agency Plan websites of type node-static (a Node.js-built static site that requires a build step or a plain simple static site). The tool resolves the website from its domain, uploads the archive to the website's file browser over TUS, and triggers the build-assets process which builds the site and deploys the result to public_html. This operation is synchronous: the build and deployment complete before the tool returns, so the website is live as soon as the tool finishes successfully — there is no separate asynchronous build to wait for or poll. Upload credentials are generated and used internally — do not call a separate upload-url endpoint or upload the archive yourself, this tool does it end-to-end. For plain PHP applications that should be extracted as-is, use agency-hosting_deploy-php-application instead. The website UID is automatically resolved from the domain.

- **Method**: `custom`
- **Path**: `custom`

#### agency-hosting_deploy-php-application

Deploy a PHP (or other non-build) Agency Plan (h5g) website from an archive file. WARNING: this overwrites the website's existing contents and cannot be undone — always confirm with the user before proceeding. Use this for Agency Plan websites where the archive contents should be extracted and served as-is with no build step (e.g., PHP applications). The tool resolves the website from its domain, uploads the archive to the website's file browser over TUS, and triggers the import-archive process which overwrites the website contents with the archive contents. This operation is synchronous: the archive is extracted and deployed before the tool returns, so the website is live as soon as the tool finishes successfully — there is no separate asynchronous build to wait for or poll. Upload credentials are generated and used internally — do not call a separate upload-url endpoint or upload the archive yourself, this tool does it end-to-end. For node-static websites that require a build step, use agency-hosting_deploy-node-static-website instead. The website UID is automatically resolved from the domain.

- **Method**: `custom`
- **Path**: `custom`

#### agency-hosting_datacenters_list

Lists the datacenters available for provisioning a new website on the given Agency Plan
hosting order.

Each datacenter includes a `pinger_url` you can ping from the client to measure round-trip
latency; comparing the results across datacenters lets you pick the nearest one (lowest
ping) before choosing its `code` as the `datacenter_code` when creating a website setup.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/orders/{order_id}/datacenters`

#### agency-hosting_domains_change-website

Changes the primary domain for an Agency Plan website.

Provide the current domain in the path and the new domain in the request body.
Set domain to null to revert to the temporary domain.

- **Method**: `PUT`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/domains/{from_domain}`

#### agency-hosting_domains_link-to-website

Links a domain to the specified Agency Plan website so it can serve traffic for that domain.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/domains`

#### agency-hosting_domains_list

Returns a paginated list of domains associated with Agency Plan websites accessible to the authenticated client.

Use the website_uuids filter to narrow results to specific websites.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/domains`

#### agency-hosting_domains_unlink-from-website

Unlinks a domain from the specified Agency Plan website.

The website stops serving traffic on this domain immediately.

Website files and database are preserved, and any other linked domains remain accessible.

If this is the only domain on the website, unlinking leaves the website without an accessible domain.

- **Method**: `DELETE`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/domains/{domain}`

#### agency-hosting_files_generate-upload-url

Generate a file browser upload URL with authentication credentials for uploading files
to an Agency Plan website's file storage.

Returns `url`, `auth_key` and `rest_auth_key`. Use these to upload a file to the
website's file storage via the TUS resumable upload protocol (TUS 1.0.0). Send
`X-Auth: {auth_key}` and `X-Auth-Rest: {rest_auth_key}` headers on every request below.

1. Create the upload: `POST` to `{url}/{relative_file_path}?override=true` with headers
   `upload-length: {file size in bytes}` and `upload-offset: 0`. Expect `201 Created`.
2. Upload the file: send the file bytes to the same location (any TUS 1.0.0 client, or
   `PATCH` requests with an `upload-offset` header tracking progress) until complete.

`relative_file_path` is the destination path inside the website's file storage, e.g.
`app.zip`.

Instead of a TUS client, plain `curl` also works:
```
FILE=app.zip
SIZE=$(stat -f%z "$FILE")   # stat -c%s on Linux

curl -i -X POST "{url}/${FILE}?override=true" \
  -H "X-Auth: {auth_key}" \
  -H "X-Auth-Rest: {rest_auth_key}" \
  -H "Tus-Resumable: 1.0.0" \
  -H "Upload-Length: ${SIZE}" \
  -H "Upload-Offset: 0"
# -> 201 Created

curl -i -X PATCH "{url}/${FILE}?override=true" \
  -H "X-Auth: {auth_key}" \
  -H "X-Auth-Rest: {rest_auth_key}" \
  -H "Tus-Resumable: 1.0.0" \
  -H "Content-Type: application/offset+octet-stream" \
  -H "Upload-Offset: 0" \
  --data-binary "@${FILE}"
# -> 204 No Content, Upload-Offset response header equals SIZE when done
```

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/files/upload-urls`

#### agency-hosting_files_import-website-from-archive

Imports an Agency Plan website from an already-uploaded archive.

Upload the archive to the website's root directory via file browser first, then provide its
filename in this request. Website contents are overwritten by the archive contents. Supported
archive types: .zip, .tar, .tar.gz, .tgz.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/files/import-archive`

#### agency-hosting_metrics_list-plan-order-disk-usage

Returns aggregated disk and inode usage for the Agency Plan order over the
selected time frame, plus the plan quotas. Figures cover the whole order
account. Values may be up to one hour stale. CPU, memory, and process usage
are on the resource-usage-metrics endpoint.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/orders/{order_id}/disk-usage-metrics`

#### agency-hosting_orders_list

Returns a paginated list of Agency Plan orders accessible to the authenticated client.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/orders`

#### agency-hosting_metrics_list-order-resource-usage

Returns aggregated CPU, memory, and process usage for the Agency Plan order
over the selected time frame, plus the plan quotas and a per-website
breakdown. Each website is identified by uid. Suspended and deleted websites
are excluded from both the order totals and the per-website breakdown.
Values may be up to one hour stale. Disk and inode usage are on the
disk-usage-metrics endpoint.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/orders/{order_id}/resource-usage-metrics`

#### agency-hosting_php_list-extensions-for-website

Lists every PHP extension available to an Agency Plan website and whether it is currently enabled.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/php-settings/extensions`

#### agency-hosting_php_replace-website-extensions

Replaces the set of PHP extensions enabled on an Agency Plan website with the ones provided. Any toggleable extension not in the request is disabled, so call the extensions endpoint first and send the full desired set. Extensions compiled into PHP, reported with the "built-in" state, are always active and are unaffected.

- **Method**: `PUT`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/php-settings/extensions`

#### agency-hosting_php_list-options-for-website

Lists the php.ini directives that can be configured for an Agency Plan website, each with its default, the value currently in effect, and the values it accepts.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/php-settings/options`

#### agency-hosting_php_replace-website-options

Replaces the custom php.ini values on an Agency Plan website with the ones provided. Any option not in the request is reset to its default, so call the options endpoint first and send the full desired set. Sending an empty array resets every option to its default.

- **Method**: `PUT`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/php-settings/options`

#### agency-hosting_php_list-versions-for-order

Lists the PHP versions available to websites created under an Agency Plan order, determined by the server the order is hosted on. Use this before creating a website; for a website that already exists, call the website-scoped versions endpoint instead.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/orders/{order_id}/websites/php-settings/versions`

#### agency-hosting_php_list-versions-for-website

Lists the PHP versions an Agency Plan website can be switched to. The version the website is currently running is returned as settings.php.version by the website details endpoint.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/php-settings/versions`

#### agency-hosting_php_update-website-version

Switches an Agency Plan website to a different PHP version. Call the available versions endpoint first to see which versions can be selected. The website restarts on the new version, so requests served during the switch may fail and code that is incompatible with the target version will break.

- **Method**: `PATCH`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/php-settings/version`

#### agency-hosting_website-setups_create

Provisions a new website on one of your Agency Plan hosting orders.

Choose the datacenter, stack (`flavor`), and PHP version for the site. Optionally attach
your own `domain` — omit it, set it to `null`, or leave it unavailable and a free
`*.hostingersite.com` subdomain is generated instead — and/or install WordPress by
supplying the `wordpress` details (admin account, site title, and language).

Common setups:
- **Plain PHP site**: `flavor` set to `php-fpm`, with `settings.php.version`; omit
  `wordpress` and `type`.
- **WordPress site**: `flavor` set to the desired WordPress version (e.g. `wp-7.0`), plus
  the `wordpress` block (admin account, title, language).
- **Static/Node.js frontend app**: `flavor` set to `php-fpm` and `type` set to
  `node-static`.

Provisioning runs in the background, so the response returns immediately with a setup UUID
that identifies the job. The new website becomes reachable once provisioning finishes.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/orders/{order_id}/websites/setups`

#### agency-hosting_website-setups_status

Returns the current status of an Agency Plan website setup started via the setups
endpoint.

Poll this endpoint using the `setup_uuid` returned from the provisioning request until
`status` becomes `completed`, at which point `website_uid` identifies the new website.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/orders/{order_id}/websites/setups/{setup_uuid}`

#### agency-hosting_ssl_reinstall-website

Replaces the Let's Encrypt certificate of the domain: the current platform certificate, when
one is recorded, is revoked and removed, then a new setup starts in the background. Returns at
once; `Get website SSL status` reports `installing` while it runs, then `active` or `failed`.

Returns 422 for free subdomains, when a certificate process is recorded for the domain (a
failed setup counts until it is cleaned up), or when the domain hit its limit of three setups
per seven days. Returns 429 when the same domain was requested less than a minute ago, and 403
when the website is suspended or locked, and 404 when the website or the domain does not exist.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/domains/{domain}/ssl/reinstall`

#### agency-hosting_ssl_install-website

Starts a Let's Encrypt certificate setup for the domain and returns at once; the setup runs in
the background. `Get website SSL status` reports `installing` while it runs, then `active` or
`failed`; the `ssl_setup` entry of `List website processes` shows the same progress.

Returns 422 when the domain already has a platform certificate that is not expired, when a
certificate process is recorded for the domain (a failed setup counts until it is cleaned up),
or when the domain hit its limit of three setups per seven days. Returns 429 when the same
domain was requested less than a minute ago, 403 when the website is suspended or locked, and
404 when the website or the domain does not exist.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/domains/{domain}/ssl/setup`

#### agency-hosting_ssl_website-status

Returns the SSL state of one domain of an Agency Plan website: the certificate `status`,
whether the certificate was uploaded by the customer, and when it stops being valid.

`installing` means a certificate setup is running or retrying; the `ssl_setup` entry of
`List website processes` shows the same progress. `active` means a valid certificate is in
place: uploaded by the customer, issued by the platform, or a lifetime certificate bought for
the domain. `failed` means the last setup gave up and no valid certificate is in place.
`expired` means the certificate has run out. `not_installed` means the domain has no
certificate and no setup process. Returns 404 when the website or the domain does not exist.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/domains/{domain}/ssl/status`

#### agency-hosting_ssl_uninstall-website

Removes the platform-issued Let's Encrypt certificate of the domain: the certificate is revoked
and deleted before the response, so the domain is no longer served with a platform certificate
until a new setup completes. Also succeeds when the domain has no platform certificate to
remove. Uploaded (custom) certificates are not affected.

Returns 422 when a certificate process is recorded for the domain (a failed setup counts until
it is cleaned up), 429 when the same domain was requested less than a minute ago, and 403 when
the website is suspended or locked, and 404 when the website or the domain does not exist.

- **Method**: `DELETE`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/domains/{domain}/ssl`

#### agency-hosting_websites_build-nodejs-assets

Builds and deploys a Node.js application for an Agency Plan website from an already-uploaded archive.

Upload the archive to file browser first, then provide its relative path from document root in this request.
Website contents are overwritten by the build result, which is deployed to public_html.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/build-assets`

#### agency-hosting_cache_clear-website

Clears cache for all domains associated with an Agency Plan website, including its preview domain.

This operation clears all cache types for the website.

- **Method**: `DELETE`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/cache`

#### agency-hosting_cron-jobs_list-website

Returns a paginated list of cron jobs configured for an Agency Plan website.

Each entry includes the schedule expression and the command executed on that schedule.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/cron-jobs`

#### agency-hosting_cron-jobs_create-website

Creates a cron job for an Agency Plan website from a schedule expression and a command.

Returns the created cron job, including its uuid, which is required to delete the cron job.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/cron-jobs`

#### agency-hosting_cron-jobs_delete-website

Permanently deletes the cron job identified by its uuid from an Agency Plan website.

The operation is idempotent: deleting a cron job that does not exist succeeds without error.

- **Method**: `DELETE`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/cron-jobs/{uuid}`

#### agency-hosting_databases_list-website

Returns a paginated list of MySQL databases created for an Agency Plan website.

Each entry includes the database's non-system users.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/databases`

#### agency-hosting_databases_create-website

Creates a MySQL database with a dedicated user for an Agency Plan website.

The database name, username, and password must all be provided by the caller.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/databases`

#### agency-hosting_databases_delete-website

Permanently deletes a MySQL database and all its data from an Agency Plan website, including its users.

The operation is idempotent: deleting a database that does not exist succeeds without error.

- **Method**: `DELETE`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/databases/{database_name}`

#### agency-hosting_databases_create-website-user

Creates a user for an existing database on an Agency Plan website.

Each database supports a single non-system user; creating a user for a database that already has one fails.

- **Method**: `POST`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/databases/{database_name}/users`

#### agency-hosting_databases_delete-website-user

Permanently deletes a database user from an Agency Plan website database, revoking all access it had.

The operation is idempotent: deleting a user that does not exist succeeds without error.

- **Method**: `DELETE`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/databases/{database_name}/users/{database_user_name}`

#### agency-hosting_websites_get

Retrieves detailed information about a specific Agency Plan website, including configuration,
status, metadata, hosting plan details, and resource quotas.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}`

#### agency-hosting_websites_delete

Permanently deletes an Agency Plan website. Deletion is processed asynchronously: the
website is immediately transitioned to a deleting state and the underlying server
resources are removed in the background.

- **Method**: `DELETE`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}`

#### agency-hosting_websites_list-plan

Retrieve a paginated list of Agency Plan websites (H5G, Builder, and Horizons) accessible to
the authenticated client.

This endpoint returns websites from your hosting accounts as well as
websites from other client hosting accounts that have shared access
with you.

The response shape differs per platform — see the `platform` field on each item.

Use `website_types` to list only websites of a given detected type, e.g. only
WordPress websites (`website_types=wordpress`) or only Node.js websites
(`website_types=nodejs`). Combine with `order_ids`, `states`, or `domain` for more
targeted results.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites`

#### agency-hosting_websites_list-processes

Lists active and recently completed asynchronous processes for an Agency Plan website.

Each process has a unique ID (for tracking), a type, and a status (running, completed, failed).
Poll this endpoint after initiating async operations (SSL setup, backups, cloning) to track progress.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/processes`

#### agency-hosting_wordpress_change-version

Changes the installed WordPress core version on an Agency Plan website to one of the versions available for installation.

- **Method**: `PATCH`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/wordpress/settings/version`

#### agency-hosting_wordpress_settings

Returns the current WordPress settings for an Agency Plan website: installed core version,
LiteSpeed Cache plugin status, object cache status, and maintenance mode status.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/wordpress/settings`

#### agency-hosting_wordpress_list-versions

Lists the WordPress core versions available for installation on an Agency Plan website.

- **Method**: `GET`
- **Path**: `/api/agency-hosting/v1/websites/{website_uid}/wordpress/settings/versions`

### `hostinger-agent-readiness-mcp`

#### changelog_list-entries

What's new and what's coming at Hostinger: list entries of the public Hostinger changelog (release notes, product updates, recent changes, new features and improvements) and of the public roadmap (upcoming features not released yet). Released entries come newest first; upcoming items come soonest expected release first. Reads released changelog entries by default; pick upcoming for the roadmap or all for both. Filter by product or date. Each entry has its title, summary, product, URL, status (released or upcoming), and plan when the entry states one; released entries have their date, upcoming items their expected release date when set. Needs no API token.

- **Method**: `custom`
- **Path**: `custom`

#### agent-readiness_checks_list

List every check an agent readiness scan runs, with its name, category and weight.\n
Use it to show the human-readable name of each `check_id` in a scan's results.

- **Method**: `GET`
- **Path**: `/api/agent-readiness/v1/checks`

#### agent-readiness_scans_run

Start a scan of how ready a public website is for AI agents to discover, read and act on.\n
Scanning is asynchronous: this operation only starts the scan, and the returned scan is usually `pending`
with no results yet. To get the results, poll the `Get agent readiness scan` operation with the same
domain every few seconds until its status is `completed` or `failed`. The scan itself is limited to 60 seconds,
plus any time it waits in the queue. A `failed` scan is not retried; run this operation again.\n
Starting a scan for a domain that already has a pending scan from the last 5 minutes
returns that scan instead of starting a new one.

- **Method**: `POST`
- **Path**: `/api/agent-readiness/v1/scans`

#### agent-readiness_scans_get

Get the latest agent readiness scan of a website.\n
Scans started with the `Run agent readiness scan` operation are asynchronous. While the status is
`pending`, the result fields are null; wait a few seconds and call this operation again until the status is
`completed` or `failed`. A `failed` scan is not retried; run the scan again.\n
A completed scan has a 0-100 score, a letter grade, a score per category, and the result of every
check with the evidence found and how to fix it. Check names are listed by the `List checks` operation.\n
Returns 404 when the domain has never been scanned; use the `Run agent readiness scan` operation first.

- **Method**: `GET`
- **Path**: `/api/agent-readiness/v1/scans/{domain}`

### `hostinger-ai-router-mcp`

#### changelog_list-entries

What's new and what's coming at Hostinger: list entries of the public Hostinger changelog (release notes, product updates, recent changes, new features and improvements) and of the public roadmap (upcoming features not released yet). Released entries come newest first; upcoming items come soonest expected release first. Reads released changelog entries by default; pick upcoming for the roadmap or all for both. Filter by product or date. Each entry has its title, summary, product, URL, status (released or upcoming), and plan when the entry states one; released entries have their date, upcoming items their expected release date when set. Needs no API token.

- **Method**: `custom`
- **Path**: `custom`

#### ai-router_budget_get

Retrieve the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all
API keys together, on top of each key's own caps.

Returns 404 until the account has created its first API key.

Use this endpoint to check how much the account can spend through the AI Router.

- **Method**: `GET`
- **Path**: `/api/ai-router/v1/budget`

#### ai-router_budget_set

Set the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all API
keys together, on top of each key's own caps.

Send both fields every time: this replaces both caps. Send `0` or `null` to make a cap unlimited.
The daily cap must not exceed the monthly cap.

Returns 404 until the account has created its first API key.

Use this endpoint to cap what the whole account can spend through the AI Router.

- **Method**: `PUT`
- **Path**: `/api/ai-router/v1/budget`

#### ai-router_api-keys_delete

Delete a specified AI Router API key.

The key stops working immediately: every request made with it is rejected from then on. This cannot
be undone, and a deleted key cannot be restored. Create a new key if you need access again.

Use this endpoint to revoke a key that is no longer needed or may have leaked.

- **Method**: `DELETE`
- **Path**: `/api/ai-router/v1/keys/{keyId}`

#### ai-router_api-keys_set-limits

Set the limits of a specified AI Router API key: its daily and monthly spend caps in credits
(1 credit = $0.01), blocked models, expiry date, whether it is the default key and whether unsupported
request parameters are stripped.

Only the fields you send are changed. Send `null` to clear a cap, the blocked models or the expiry.
A key's name cannot be changed.

Use this endpoint to cap spending or restrict models on an existing key.

- **Method**: `PATCH`
- **Path**: `/api/ai-router/v1/keys/{keyId}`

#### ai-router_api-keys_list

Retrieve all AI Router API keys of your account, newest first, with their spend caps, blocked models
and expiry. Plaintext keys are never included; each key shows a masked version for display.

Use this endpoint to review the keys that can call the AI Router and the limits set on each.

- **Method**: `GET`
- **Path**: `/api/ai-router/v1/keys`

#### ai-router_api-keys_create

Create a new AI Router API key, optionally with daily and monthly spend caps in credits
(1 credit = $0.01), blocked models and an expiry date.

The response contains the plaintext key in `api_key`. Store it securely: pass it as a Bearer token in
the `Authorization` header of your AI Router requests. The first key of an account becomes its
default key. An account can have up to 256 keys.

Use this endpoint to give an application or teammate its own key to the AI Router.

- **Method**: `POST`
- **Path**: `/api/ai-router/v1/keys`

#### ai-router_api-keys_reveal

Retrieve the plaintext value of a specified AI Router API key in `api_key`.

Returns 404 when the key does not exist or its plaintext value is not stored. A key without a stored
plaintext value has `masked_api_key` set to `null` in the key list; rotate it to get a new plaintext value.

Use this endpoint to copy an existing key into another application or integration.

- **Method**: `GET`
- **Path**: `/api/ai-router/v1/keys/{keyId}/reveal`

#### ai-router_api-keys_rotate

Generate a new plaintext value for a specified AI Router API key, keeping its name, limits and ID.

The current key stops working immediately: every request made with it is rejected from then on. This
cannot be undone, and the old key cannot be restored. The response contains the new plaintext key in
`api_key`; update every application that used the old key.

Use this endpoint to replace a key that may have leaked.

- **Method**: `POST`
- **Path**: `/api/ai-router/v1/keys/{keyId}/rotate`

#### ai-router_models_list

Retrieve the models available through the AI Router, with their context size, token limits, supported
endpoints and parameters, and per-token prices in credits (1 credit = $0.01).

Use this endpoint to pick a model code to call, or to list in an API key's `blocked_models`.

- **Method**: `GET`
- **Path**: `/api/ai-router/v1/models`

#### ai-router_usage_api-key

Retrieve AI Router usage of a specified API key over a trailing period: requests, errors, token counts,
average latency and credits charged (1 credit = $0.01). The response holds totals for the period and
hourly or daily buckets, each broken down per model.

Use this endpoint to see what a single application or teammate spends through its key.

- **Method**: `GET`
- **Path**: `/api/ai-router/v1/usage/keys/{keyId}`

#### ai-router_usage_get

Retrieve AI Router usage of your whole account over a trailing period: requests, errors, token counts,
average latency and credits charged (1 credit = $0.01). The response holds totals for the period and
hourly or daily buckets, each broken down per model.

Use this endpoint to track spending and traffic across all of your API keys.

- **Method**: `GET`
- **Path**: `/api/ai-router/v1/usage`

### `hostinger-billing-mcp`

#### changelog_list-entries

What's new and what's coming at Hostinger: list entries of the public Hostinger changelog (release notes, product updates, recent changes, new features and improvements) and of the public roadmap (upcoming features not released yet). Released entries come newest first; upcoming items come soonest expected release first. Reads released changelog entries by default; pick upcoming for the roadmap or all for both. Filter by product or date. Each entry has its title, summary, product, URL, status (released or upcoming), and plan when the entry states one; released entries have their date, upcoming items their expected release date when set. Needs no API token.

- **Method**: `custom`
- **Path**: `custom`

#### billing_catalog_list

Retrieve catalog items available for order.

Prices in catalog items is displayed as cents (without floating point),
e.g: float `17.99` is displayed as integer `1799`.

Use this endpoint to view available services and pricing before placing orders.

- **Method**: `GET`
- **Path**: `/api/billing/v1/catalog`

#### billing_orders_create-purchase

Create a purchase order for any Hostinger product.

This unified endpoint places an order for one or more catalog items and
works across all Hostinger products, leveraging the existing billing
infrastructure. Use the [catalog endpoint](#tag/billing-catalog) to look
up the `item_id` values available for purchase.

Domain registration items need the domain name in `metadata.domain`. Once the order
completes, register the domain with `Complete domain setup`.

Ordering a Managed apps plan (catalog category `MANAGED_APPS`) creates a virtual machine that
waits for setup. The order response does not include the virtual machine ID: find the new virtual
machine with Managed apps `List virtual machines`, which lists newest first, as the first one in the
`initial` state, and use its `id` (not the subscription ID) as `virtualMachineId`. Finish with
`Setup virtual machine`: `data_center_id` is required; leave out `catalog_application_id` for an
empty Debian 13 virtual machine with Docker.

If no payment method is provided, your default payment method will be used automatically.

If the response is `202 Accepted`, the payment is still being processed and the order will
complete asynchronously once the payment is confirmed.

This endpoint only places the order. Product-specific provisioning
(e.g. VPS setup or domain registration) is not performed here — once the
order completes, use the relevant product endpoints or
[hPanel](https://hpanel.hostinger.com/) to finalize setup.

Use this endpoint to purchase any product available in the catalog.

- **Method**: `POST`
- **Path**: `/api/billing/v1/orders`

#### billing_payment-methods_set-default

Set the default payment method for your account.

Use this endpoint to configure the primary payment method for future orders.

- **Method**: `POST`
- **Path**: `/api/billing/v1/payment-methods/{paymentMethodId}`

#### billing_payment-methods_delete

Delete a payment method from your account.

Use this endpoint to remove unused payment methods from user accounts.

- **Method**: `DELETE`
- **Path**: `/api/billing/v1/payment-methods/{paymentMethodId}`

#### billing_payment-methods_list

Retrieve available payment methods that can be used for placing new orders.

If you want to add new payment method,
please use [hPanel](https://hpanel.hostinger.com/billing/payment-methods).

Use this endpoint to view available payment options before creating orders.

- **Method**: `GET`
- **Path**: `/api/billing/v1/payment-methods`

#### billing_promotions_claim

Claims a promotion for the current account and creates a trial subscription.
This creates a real subscription; confirm with the user before calling.

Use a `code` from the [claimable promotion list endpoint](#tag/billing-promotions).
An invalid, expired or fully redeemed code, or one this account has already claimed
as many times as the promotion allows, is rejected with `422`.

The response is the new trial subscription; `trial_ends_at` is when the trial ends.
It then also appears in the [subscription list endpoint](#tag/billing-subscriptions).

Use this endpoint to start a free trial from a promotion.

- **Method**: `POST`
- **Path**: `/api/billing/v1/promotions/{promotionCode}/claim`

#### billing_promotions_claimable

Returns trial promotions the current account can claim right now.
Use the `code` with the [claim promotion endpoint](#tag/billing-promotions).

Returns at most 20 promotions, newest first. Each call checks a limited number of promotions,
so the list can be incomplete, or empty while claimable promotions exist.

Use this endpoint to find free trials available to your account.

- **Method**: `GET`
- **Path**: `/api/billing/v1/promotions`

#### billing_subscriptions_list

Retrieve a list of all subscriptions associated with your account.

Use this endpoint to monitor active services and billing status.

- **Method**: `GET`
- **Path**: `/api/billing/v1/subscriptions`

#### billing_subscriptions_disable-auto-renewal

Disable auto-renewal for a subscription.

Use this endpoint when disable auto-renewal for a subscription.

- **Method**: `DELETE`
- **Path**: `/api/billing/v1/subscriptions/{subscriptionId}/auto-renewal/disable`

#### billing_subscriptions_enable-auto-renewal

Enable auto-renewal for a subscription.

Use this endpoint when enable auto-renewal for a subscription.

- **Method**: `PATCH`
- **Path**: `/api/billing/v1/subscriptions/{subscriptionId}/auto-renewal/enable`

#### billing_subscriptions_renew

Create a renewal order for an existing Hostinger subscription.

This endpoint places a renewal order for a single subscription, leveraging
the existing billing infrastructure. Use the
[subscriptions endpoint](#tag/billing-subscriptions) to look up the
`subscriptionId` values available for renewal.

If no payment method is provided, your default payment method will be used automatically.

If the response is `202 Accepted`, the payment is still being processed and the renewal will
complete asynchronously once the payment is confirmed.

Use this endpoint to renew any subscription available in your account.

- **Method**: `POST`
- **Path**: `/api/billing/v1/subscriptions/{subscriptionId}/renew`

#### billing_subscriptions_estimate-upgrade

Estimate the price of upgrading a subscription to another plan.

Use an `item_price_id` from the subscription's `upgrade_prices` in the
[subscription list endpoint](#tag/billing-subscriptions). The estimate
includes discounts, the coupon and tax. The credit for the unused time of
the current plan is in `credits_applied` for most plans and in `discount`
for others; `amount_due` already accounts for it and is what the
[upgrade endpoint](#tag/billing-subscriptions) charges for the same request.

The estimate uses the plan's standard upgrade price. Personal offers shown
in hPanel do not apply to upgrades made through the API.

A target plan outside `upgrade_prices`, a cancelled subscription, one with
unpaid invoices, or an invalid coupon is rejected with `422`.

Use this endpoint to show the customer the price before upgrading.

- **Method**: `POST`
- **Path**: `/api/billing/v1/subscriptions/{subscriptionId}/upgrade/estimate`

#### billing_subscriptions_upgrade

Upgrade a subscription to another plan and charge the difference.
This places a real order and charges the payment method. First call the
[upgrade estimate endpoint](#tag/billing-subscriptions) with the same
request, show the customer its `amount_due`, and get their confirmation
before calling.

Use an `item_price_id` from the subscription's `upgrade_prices` in the
[subscription list endpoint](#tag/billing-subscriptions).

If no payment method is provided, your default payment method will be used automatically.

The order uses the plan's standard upgrade price. Personal offers shown
in hPanel do not apply to upgrades made through the API.

A target plan outside `upgrade_prices`, a cancelled subscription, one with
unpaid invoices, or an invalid coupon is rejected with `422`.

If the response is `202 Accepted`, the payment is still being processed and the upgrade will
complete asynchronously once the payment is confirmed.

Use this endpoint to move a subscription to a higher plan.

- **Method**: `POST`
- **Path**: `/api/billing/v1/subscriptions/{subscriptionId}/upgrade`

### `hostinger-dns-mcp`

#### changelog_list-entries

What's new and what's coming at Hostinger: list entries of the public Hostinger changelog (release notes, product updates, recent changes, new features and improvements) and of the public roadmap (upcoming features not released yet). Released entries come newest first; upcoming items come soonest expected release first. Reads released changelog entries by default; pick upcoming for the roadmap or all for both. Filter by product or date. Each entry has its title, summary, product, URL, status (released or upcoming), and plan when the entry states one; released entries have their date, upcoming items their expected release date when set. Needs no API token.

- **Method**: `custom`
- **Path**: `custom`

#### dns_propagation_check-record

Check whether a DNS record of a domain or host name has propagated to public resolvers around the world.

`authoritative` shows what the domain's authoritative nameservers serve now. It is the best signal
of the current record value. Its TTL tells how long resolvers may keep serving the old value.

`vantage_points` shows what public resolvers at different locations return. `is_propagated` is true
when the location returns the same records as the authoritative nameservers. For GeoDNS domains,
whose nameservers answer differently by region, true means the location returned a record.
A records served from the Hostinger CDN count as propagated. When every responding authoritative
nameserver returns no records, `is_propagated` is true.

Works for any domain or host name, either a domain or a subdomain. Read-only: it changes nothing.

A 404 response with error code 2025 can also mean the check could not be completed, for example
when the DNS checker is busy or timed out. It is safe to retry after a short delay.

- **Method**: `GET`
- **Path**: `/api/dns/v1/propagation/{domain}/{type}`

#### dns_snapshots_get

Retrieve particular DNS snapshot with contents of DNS zone records.

Use this endpoint to view historical DNS configurations for domains.

- **Method**: `GET`
- **Path**: `/api/dns/v1/snapshots/{domain}/{snapshotId}`

#### dns_snapshots_list

Retrieve DNS snapshots for a domain.

Use this endpoint to view available DNS backup points for restoration.

- **Method**: `GET`
- **Path**: `/api/dns/v1/snapshots/{domain}`

#### dns_snapshots_restore

Restore DNS zone to the selected snapshot.

Use this endpoint to revert domain DNS to a previous configuration.

- **Method**: `POST`
- **Path**: `/api/dns/v1/snapshots/{domain}/{snapshotId}/restore`

#### dns_records_list

Retrieve DNS zone records for a specific domain.

Use this endpoint to view current DNS configuration for domain management.

- **Method**: `GET`
- **Path**: `/api/dns/v1/zones/{domain}`

#### dns_records_delete

Delete DNS records for the selected domain.

Each filter selects records by `name` and `type`. Add `content` to delete only the one record with
that value and keep the others; it is matched like in the update one DNS record endpoint, and if no
record matches a filter's `content`, nothing is deleted and the response is `404`. If a disabled value
would stay in a set that loses a value this way, nothing is deleted and the response is `409`, because
deleting would enable it; change it in hPanel first. Without `content`,
every record with that name and type is deleted, for example all `TXT` records at `@`, including SPF
and verification records.
Multiple filters can be provided with single request.

To change one value instead of deleting it, use the update one DNS record endpoint.

Use this endpoint to remove specific DNS records from domains.

- **Method**: `DELETE`
- **Path**: `/api/dns/v1/zones/{domain}`

#### dns_records_add

Add one DNS record to the selected domain.

This endpoint only adds. Other values with the same name and type (for example SPF and verification
`TXT` records at `@`) are kept. `name` may be `@`, a subdomain such as `www`, or the full name
(`www.example.com`), in any letter case.

All values with the same name and type share one TTL: `ttl`, when given, changes it for all of them;
when omitted, the existing TTL is kept (a new name and type gets the default TTL for its type).

Adding a mail record (`MX`, or an SPF or DKIM `TXT`) to a domain without real mail records also removes
the placeholder anti-spoofing records Hostinger adds to such domains (a null `MX` and a reject-all SPF
and DMARC), because they would block the new mail setup.

The domain must have a DNS zone at Hostinger. If it has none, for example because its DNS is hosted
by another provider, the response is `404` and nothing changes.

To change one existing value, use the update one DNS record endpoint. To remove one, use the
delete DNS records endpoint with `content`.

Use this endpoint to add a record such as a verification `TXT`, an `MX` or a subdomain `A` record.

- **Method**: `POST`
- **Path**: `/api/dns/v1/zones/{domain}/records`

#### dns_records_update-one

Replace the value of exactly one DNS record of the selected domain.

The record is found by `name`, `type` and its current value in `content`, and its value is replaced
with `new_content`. Every other value with the same name and type is kept. If no record matches,
nothing changes and the response is `404`. `content` is matched the way the zone records list shows
it; a trailing dot on `CNAME`, `MX`, `NS` and `SRV` targets and quotes around `TXT` values are optional,
and names and targets are compared in any letter case (`TXT` text is compared exactly).

If any value with this name and type is disabled, the response is `409` and nothing changes, because
writing the set back would enable it. Change such records with the update DNS records endpoint.

The record set is read and then written back, which is not atomic: a change made to the same
name and type in between is overwritten. Do not change the same name and type in parallel.

To add a value, use the add DNS record endpoint. To remove one, use the delete DNS records endpoint
with `content`.

Use this endpoint to change one record, such as an `A` record's IP address or one `TXT` value.

- **Method**: `PATCH`
- **Path**: `/api/dns/v1/zones/{domain}/records`

#### dns_records_reset

Reset DNS zone to the default records.

Use this endpoint to restore domain DNS to original configuration.

- **Method**: `POST`
- **Path**: `/api/dns/v1/zones/{domain}/reset`

#### dns_records_validate

Validate DNS records prior to update for the selected domain.

If the validation is successful, the response will contain `200 Success` code.
If there is validation error, the response will fail with `422 Validation error` code.

Use this endpoint to verify DNS record validity before applying changes.

- **Method**: `POST`
- **Path**: `/api/dns/v1/zones/{domain}/validate`

### `hostinger-domains-mcp`

#### changelog_list-entries

What's new and what's coming at Hostinger: list entries of the public Hostinger changelog (release notes, product updates, recent changes, new features and improvements) and of the public roadmap (upcoming features not released yet). Released entries come newest first; upcoming items come soonest expected release first. Reads released changelog entries by default; pick upcoming for the roadmap or all for both. Filter by product or date. Each entry has its title, summary, product, URL, status (released or upcoming), and plan when the entry states one; released entries have their date, upcoming items their expected release date when set. Needs no API token.

- **Method**: `custom`
- **Path**: `custom`

#### domains_verifications_direct

Retrieve a list of pending and completed domain verifications.

- **Method**: `GET`
- **Path**: `/api/v2/direct/verifications/active`

#### domains_availability_suggest-names-from-description

Suggest available domain names based on a free-text description of your project.

Suggestions are generated by an AI model, so they differ between calls.

Endpoint has rate limit of 90 requests per minute.

Use this endpoint to find a domain name when you only know what the website is about.

- **Method**: `POST`
- **Path**: `/api/domains/v1/availability/alternatives-from-description`

#### domains_availability_suggest-names-from

Suggest available domain names based on a domain name you already have in mind.

Suggestions are generated by an AI model, so they differ between calls.

Endpoint has rate limit of 90 requests per minute.

Use this endpoint when the domain you wanted is taken and you need close alternatives.

- **Method**: `POST`
- **Path**: `/api/domains/v1/availability/alternatives-from-domain`

#### domains_availability_check

Check availability of domain names across multiple TLDs.

Multiple TLDs can be checked at once.
If you want alternative domains with response, provide only one TLD and set `with_alternatives` to `true`.
TLDs should be provided without leading dot (e.g. `com`, `net`, `org`).
Premium domains are included: an available premium domain has `is_available` and `is_premium` set to `true`.

Endpoint has rate limit of 90 requests per minute.

Use this endpoint to verify domain availability before purchase.

- **Method**: `POST`
- **Path**: `/api/domains/v1/availability`

#### domains_folders_delete

Delete a domain folder.

The domains in the folder are not deleted; they are only removed from the folder.

Use this endpoint to remove folders that are no longer needed.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/folders/{folderId}`

#### domains_folders_update

Rename a domain folder or change its position in the folder list.

Only the fields sent are changed.

Use this endpoint to rename or reorder folders.

- **Method**: `PATCH`
- **Path**: `/api/domains/v1/folders/{folderId}`

#### domains_folders_add-to

Add domains to a domain folder.

A domain is in one of your folders at a time: adding it to this folder removes it from your other folders.
Domains that are not in your portfolio are skipped.

Use this endpoint to group domains of the portfolio in a folder.

- **Method**: `POST`
- **Path**: `/api/domains/v1/folders/{folderId}/domains`

#### domains_folders_remove-from

Remove domains from a domain folder.

The domains stay in your portfolio. Domains that are not in the folder are skipped.

Use this endpoint to take domains out of a folder.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/folders/{folderId}/domains`

#### domains_folders_list

Retrieve the domain folders of your account.

Use this endpoint to view how domains in the portfolio are organized.

- **Method**: `GET`
- **Path**: `/api/domains/v1/folders`

#### domains_folders_create

Create a domain folder.

Folder names are unique within an account, and an account can have up to 50 folders.

Use this endpoint to group domains in the portfolio.

- **Method**: `POST`
- **Path**: `/api/domains/v1/folders`

#### domains_forwarding_get

Retrieve domain forwarding data.

Returns 404 when the domain has no forwarding.

Use this endpoint to view current redirect configuration for domains.

- **Method**: `GET`
- **Path**: `/api/domains/v1/forwarding/{domain}`

#### domains_forwarding_update

Update domain forwarding configuration.

Updating a forwarding changes the domain's DNS. If the domain does not use Hostinger nameservers, they are
switched to Hostinger's nameservers automatically, so website, email and other services whose DNS is hosted
elsewhere stop working. The root (@) A and AAAA records in the domain's Hostinger DNS zone are also replaced
with records pointing to Hostinger, even when the domain already uses Hostinger nameservers. The domain's
current nameservers are returned by the [domain details endpoint](#tag/domains-portfolio); confirm with the
user before updating a forwarding on a domain that uses other nameservers. DNS changes can take some time to
propagate.

Use this endpoint to modify existing redirect configuration for domains.

- **Method**: `PUT`
- **Path**: `/api/domains/v1/forwarding/{domain}`

#### domains_forwarding_delete

Delete domain forwarding data.

Use this endpoint to remove redirect configuration from domains.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/forwarding/{domain}`

#### domains_forwarding_create

Create domain forwarding configuration.

Creating a forwarding changes the domain's DNS. If the domain does not use Hostinger nameservers, they are
switched to Hostinger's nameservers automatically, so website, email and other services whose DNS is hosted
elsewhere stop working. The root (@) A and AAAA records in the domain's Hostinger DNS zone are also replaced
with records pointing to Hostinger, even when the domain already uses Hostinger nameservers. The domain's
current nameservers are returned by the [domain details endpoint](#tag/domains-portfolio); confirm with the
user before creating a forwarding on a domain that uses other nameservers. DNS changes can take some time to
propagate.

Use this endpoint to set up domain redirects to other URLs.

- **Method**: `POST`
- **Path**: `/api/domains/v1/forwarding`

#### domains_whois_pending-irtp-verification

Retrieve a pending IRTP verification for a domain.

Both the old and new registrant must confirm it before the WHOIS change takes effect.

Returns 404 when the domain has no pending IRTP verification.

Use this endpoint to check the status of a WHOIS change awaiting registrant confirmation.

- **Method**: `GET`
- **Path**: `/api/domains/v1/irtp/{domain}`

#### domains_whois_cancel-pending-irtp-verification

Cancel a pending IRTP verification.

Use this endpoint to back out of a WHOIS change that is stuck waiting on registrant confirmation,
for example when the confirmation email cannot be received, without waiting out the 5-day expiry.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/irtp/{domain}`

#### domains_move_incoming

Retrieve the incoming move for a specified domain.

Returns 404 when no account is moving this domain to you.

Use this endpoint to check whether a domain addressed to you is still waiting to be accepted.

- **Method**: `GET`
- **Path**: `/api/domains/v1/move/incoming/{domain}`

#### domains_move_accept-incoming

Accept an incoming move for a specified domain.

The provided WHOIS profiles become the contacts of the domain, so they must belong
to your account and satisfy the requirements of the TLD. Only the contact types the
domain actually uses are applied, but all four profile IDs have to be provided.

The move has to still be waiting for your decision, already accepted moves
cannot be accepted again.

Accepting does not complete the move. A confirmation email is sent to the email address of
the new owner contact, and the domain changes hands only after the change is confirmed from it.
Until then the move stays in the `activating` status, which can be followed with the
[incoming move endpoint](#tag/domains-move).

Use this endpoint to take ownership of a domain offered to you.

- **Method**: `PUT`
- **Path**: `/api/domains/v1/move/incoming/{domain}`

#### domains_move_reject-incoming

Reject an incoming move for a specified domain.

The domain stays in the account which initiated the move.
Moves you have already accepted cannot be rejected anymore.

Use this endpoint to decline a domain you do not want to take over.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/move/incoming/{domain}`

#### domains_move_incoming-list

Retrieve all domains other Hostinger accounts are moving to your account.

Moves of every status are returned, including the ones which already completed.

Use this endpoint to find domains waiting for you to accept them.

- **Method**: `GET`
- **Path**: `/api/domains/v1/move/incoming`

#### domains_move_outgoing

Retrieve the outgoing move for a specified domain.

Returns 404 when the domain has no move in progress.

Use this endpoint to track the status of a move you have initiated for a single domain.

- **Method**: `GET`
- **Path**: `/api/domains/v1/move/outgoing/{domain}`

#### domains_move_start-outgoing

Initiate a move of a specified domain to another Hostinger account.

The receiving account has to already exist and accept the move before the domain changes hands.

The domain must be active. The subscription it belongs to is resolved automatically,
and the request is rejected with a 404 status code when the domain has no domain
subscription of its own.

The move is also refused unless the domain:
- was registered at least 4 days ago
- does not expire within the next 10 days
- has an extension that supports moves
- has no move already in progress
- was not moved in the last 10 days
- is not a premium domain
- is not still processing a recent renewal

A move refused for one of these rules is rejected with a 422 status code and error code 2048,
with a message naming the rule. The receiving account is checked first, and when it cannot
be used the message stays generic.

Domains protected by premium protection require an additional verification step,
such requests are rejected with a 428 status code.

Use this endpoint to hand a domain over to another Hostinger user.

- **Method**: `POST`
- **Path**: `/api/domains/v1/move/outgoing/{domain}`

#### domains_move_cancel-outgoing

Cancel an outgoing move for a specified domain.

The move can only be cancelled while the receiving account has not accepted it yet.
The domain stays in your account.

Use this endpoint to withdraw a move you no longer want to complete.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/move/outgoing/{domain}`

#### domains_move_outgoing-list

Retrieve all domains you are moving to other Hostinger accounts.

Only moves which have not completed yet are returned.

Use this endpoint to track moves you have initiated and the accounts they are addressed to.

- **Method**: `GET`
- **Path**: `/api/domains/v1/move/outgoing`

#### domains_portfolio_authorization-code

Retrieve the authorization (EPP) code for a specified domain so it can be transferred
away from Hostinger to another registrar.

Requesting a new code invalidates any code retrieved previously.

Use this endpoint to obtain the code required to transfer a domain to another registrar.

- **Method**: `GET`
- **Path**: `/api/domains/v1/portfolio/{domain}/auth-code`

#### domains_portfolio_claim-free

Claim a free domain available on your account and register it.

Unlike purchasing a domain, this consumes a free domain you already have,
so no payment method is required.

A free domain and a free domain transfer from the same plan are alternatives:
claiming the free domain removes the plan's free domain transfer
(`type: free_domain_transfer`). Before making request, confirm with the user which
of the two they want. Right after a claim, the removed free domain transfer may
still appear in the [domain list endpoint](#tag/domains-portfolio) for a short
time; do not claim it.

A successful response means the domain is registered. If registration fails, login to
[hPanel](https://hpanel.hostinger.com/) and check domain registration status.

If no WHOIS information is provided, default contact information for that TLD will be used.
Before making request, ensure WHOIS information for desired TLD exists in your account.

Some TLDs require `additional_details` to be provided and these will be validated before claiming.

Requests which cannot be fulfilled are rejected with an error code in the response body,
for example `2037` when no free domain is available.

Use this endpoint to register a domain using a free domain from your account.

- **Method**: `POST`
- **Path**: `/api/domains/v1/portfolio/claim`

#### domains_portfolio_enable-lock

Enable domain lock for the domain.

When domain lock is enabled,
the domain cannot be transferred to another registrar without first disabling the lock.

Use this endpoint to secure domains against unauthorized transfers.

- **Method**: `PUT`
- **Path**: `/api/domains/v1/portfolio/{domain}/domain-lock`

#### domains_portfolio_disable-lock

Disable domain lock for the domain.

Domain lock needs to be disabled before transferring the domain to another registrar.

Use this endpoint to prepare domains for transfer to other registrars.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/portfolio/{domain}/domain-lock`

#### domains_portfolio_get

Retrieve detailed information for specified domain.

A domain is found here only once it is registered. Until then, `Get domain list` shows it, and
its `verification` field says what registration waits for when the domain is held for
verification.

After registration, the registry may require the owner contact to be verified by email, phone
number or contact name before a deadline, after which the domain is suspended. The
`contact_verification` field shows what needs verifying, its state and the deadline.

Only domains registered at Hostinger are found here. A domain registered elsewhere, even one used
by a Hostinger website or DNS zone, returns 404 `Domain is not registered at Hostinger`. Call
`Get domain list` first to see which domains are in the portfolio.

Use this endpoint to view comprehensive domain configuration and status.

- **Method**: `GET`
- **Path**: `/api/domains/v1/portfolio/{domain}`

#### domains_portfolio_list

Retrieve all domains associated with your account.

A plan can include both a free domain (`type: free_domain`) and a free domain
transfer (`type: free_domain_transfer`). They are alternatives: claiming one
removes the other, which may still be listed for a short time after the claim.

A domain held for verification before it is registered has `status: pending_verification`,
and its `verification` field says what registration waits for: a manual review, an SMS code,
or owner contact verification.

Each domain's `folders` lists the [domain folders](#tag/domains-folders) it is in. It is empty for
items whose `type` is not `domain`.

Use this endpoint to view user's domain portfolio.

- **Method**: `GET`
- **Path**: `/api/domains/v1/portfolio`

#### domains_portfolio_enable-privacy-protection

Enable privacy protection for the domain.

When privacy protection is enabled, domain owner's personal information is hidden from public WHOIS database.

Use this endpoint to protect domain owner's personal information from public view.

- **Method**: `PUT`
- **Path**: `/api/domains/v1/portfolio/{domain}/privacy-protection`

#### domains_portfolio_disable-privacy-protection

Disable privacy protection for the domain.

When privacy protection is disabled, domain owner's personal information is visible in public WHOIS database.

Use this endpoint to make domain owner's information publicly visible.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/portfolio/{domain}/privacy-protection`

#### domains_portfolio_renewal-information

Retrieve renewal information for a specified domain, including its status, current
expiration date, whether it can be renewed, whether it is in its grace or redemption period,
and when each of those periods ends.

Only domains registered at Hostinger have renewal information. A domain registered elsewhere,
even one used by a Hostinger website or DNS zone, returns 404 `Domain is not registered at
Hostinger`. Call `Get domain list` first to see which domains are in the portfolio.

Use this endpoint to build renewal automation and expiry monitoring for a single domain.

- **Method**: `GET`
- **Path**: `/api/domains/v1/portfolio/{domain}/renewal`

#### domains_portfolio_complete-setup

Register a domain you have already paid for but which has not been set up yet.

Use this endpoint when an order completed without registering the domain, for example when
`Purchase new domain` returned `202 Accepted` and the domain was added to your account without
being registered, or when an earlier setup attempt failed. No new order is placed and no payment
is taken: the subscription you already own is used, for the period you already paid for.

A domain is left awaiting setup when the details needed to register it were missing or invalid
as the order completed. Domains ordered elsewhere can be awaiting setup for the same reason.
Complete the missing information, then call this endpoint. If the order itself has not completed
yet, the domain is not on your account, wait until it appears in `Get domain list`.

If `domain_contacts` is omitted, the default WHOIS profile of that TLD is used for all four
roles. The profile must exist and be complete for the TLD, an incomplete profile is the most
common reason a domain is left awaiting setup. Create one with `Create WHOIS profile`.

Some TLDs require `additional_details`. These are validated before setup, so a missing or
invalid value is rejected without any registration being attempted.

The domain is set up with the default nameservers and with privacy protection. Use
`Update domain nameservers` and `Disable privacy protection` afterwards to change either.

A successful response means the setup request was accepted, not that the domain is already
registered. Poll `Get domain list` for the outcome, the domain appears in `Get domain details`
only once it is registered. When the domain is held for verification, its `verification` field
in `Get domain list` says what registration waits for.

Use this endpoint to finish registering a domain that is awaiting setup on your account.

- **Method**: `POST`
- **Path**: `/api/domains/v1/portfolio/{domain}/setup`

#### domains_portfolio_update-nameservers

Set nameservers for a specified domain.

Be aware, that improper nameserver configuration can lead to the domain being unresolvable or unavailable.

Use this endpoint to configure custom DNS hosting for domains.

- **Method**: `PUT`
- **Path**: `/api/domains/v1/portfolio/{domain}/nameservers`

#### domains_transfer_claim-free

Claim a free domain transfer available on your account and start the transfer.

Unlike purchasing a transfer, this consumes a free domain transfer you already have,
so no payment method is required.

A free domain and a free domain transfer from the same plan are alternatives:
claiming the free domain transfer removes the plan's free domain
(`type: free_domain`). Before making request, confirm with the user which of the
two they want. Right after a claim, the removed free domain may still appear in
the [domain list endpoint](#tag/domains-portfolio) for a short time; do not claim it.

Before making request, unlock the domain at the current registrar and, if its TLD uses one,
get its authorization code. The transfer is validated first, so domains which cannot be
transferred, or are missing a required authorization code, are rejected before the free
domain transfer is consumed.

A successful response means the transfer has been started. Completion depends on the current
registrar and can be followed with the [transfer list endpoint](#tag/domains-transfer).

If no WHOIS information is provided, default contact information for that TLD will be used.
Before making request, ensure WHOIS information for desired TLD exists in your account.

Requests which cannot be fulfilled are rejected with an error code in the response body.

Use this endpoint to transfer a domain using a free domain transfer from your account.

- **Method**: `POST`
- **Path**: `/api/domains/v1/transfers/claim`

#### domains_transfer_get

Retrieve the transfer for a specified domain.

Use this endpoint to track an incoming or outgoing registrar transfer and its status.

- **Method**: `GET`
- **Path**: `/api/domains/v1/transfers/{domain}`

#### domains_transfer_list

Retrieve all domain transfers in your portfolio.

Use this endpoint to monitor incoming and outgoing registrar transfers across your domains.

- **Method**: `GET`
- **Path**: `/api/domains/v1/transfers`

#### domains_transfer_start

Transfer a domain from another registrar to your account.

The transfer runs on a domain transfer service you have already purchased.

Before making request, unlock the domain at the current registrar and, if its TLD uses one,
get its authorization code.

A successful response means the transfer has been started. Completion depends on the current
registrar and can be followed with the [transfer list endpoint](#tag/domains-transfer).

If no WHOIS information is provided, default contact information for that TLD will be used.
Before making request, ensure WHOIS information for desired TLD exists in your account.

Use this endpoint to bring domains registered elsewhere into your account.

- **Method**: `POST`
- **Path**: `/api/domains/v1/transfers`

#### domains_whois_change-for

Change WHOIS contact profile for a domain.

Repoints the given contact roles to a new WHOIS profile and submits the change to the registry.
The profile currently assigned to those roles is resolved automatically;
the request fails if the given roles are not all on the same profile today.

Changing transfer sensitive fields on the owner contact starts an IRTP verification.

The change is processed asynchronously.

Use this endpoint to move a registered domain onto different contact information.

- **Method**: `PUT`
- **Path**: `/api/domains/v1/whois/change`

#### domains_whois_set-as-default

Set WHOIS contact profile as default.

The default profile is pre-selected for the TLD it belongs to when registering new domains.

Use this endpoint to avoid picking contact information for every registration.

- **Method**: `PUT`
- **Path**: `/api/domains/v1/whois/default/{whoisId}`

#### domains_whois_unset-default

Unset WHOIS contact profile as default.

The profile itself is kept, it is only no longer pre-selected for its TLD.

Use this endpoint to stop reusing contact information for new registrations.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/whois/default/{whoisId}`

#### domains_whois_get

Retrieve a WHOIS contact profile.

Use this endpoint to view domain registration contact information.

- **Method**: `GET`
- **Path**: `/api/domains/v1/whois/{whoisId}`

#### domains_whois_delete

Delete WHOIS contact profile.

Use this endpoint to remove unused contact profiles from account.

- **Method**: `DELETE`
- **Path**: `/api/domains/v1/whois/{whoisId}`

#### domains_whois_list

Retrieve WHOIS contact profiles.

Use this endpoint to view available contact profiles for domain registration.

- **Method**: `GET`
- **Path**: `/api/domains/v1/whois`

#### domains_whois_create

Create WHOIS contact profile.

Use this endpoint to add new contact information for domain registration.

The keys required in `whois_details` and `tld_details` depend on the TLD, country and entity type, and can be
country-specific: for Lithuania, for example, `state_lt` and `zip_lt` are required instead of `state` and
`zip`. A 422 response lists every required key that is missing or has an invalid value under
`errors.whois_details`, and under `errors.tld_details` when `tld_details` is sent. Each error states the
key's constraint and, where the key takes a fixed set of values, the allowed values, so all of them can be
corrected in one retry.

- **Method**: `POST`
- **Path**: `/api/domains/v1/whois`

#### domains_whois_usage

Retrieve domain list where provided WHOIS contact profile is used.

Use this endpoint to view which domains use specific contact profiles.

- **Method**: `GET`
- **Path**: `/api/domains/v1/whois/{whoisId}/usage`

### `hostinger-ecommerce-mcp`

#### changelog_list-entries

What's new and what's coming at Hostinger: list entries of the public Hostinger changelog (release notes, product updates, recent changes, new features and improvements) and of the public roadmap (upcoming features not released yet). Released entries come newest first; upcoming items come soonest expected release first. Reads released changelog entries by default; pick upcoming for the roadmap or all for both. Filter by product or date. Each entry has its title, summary, product, URL, status (released or upcoming), and plan when the entry states one; released entries have their date, upcoming items their expected release date when set. Needs no API token.

- **Method**: `custom`
- **Path**: `custom`

#### ecommerce_discounts_list

List a store's discounts. Filter by free text over code and name, or by disabled state.
Amounts for fixed discounts are integers in the smallest currency unit; percentage
discounts carry a whole-number value between 1 and 100.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/discounts`

#### ecommerce_discounts_create

Create a discount for a store. Fixed discounts take an amount in the smallest currency
unit (e.g. $10 is 1000); percentage discounts take a whole-number value between 1 and 100.
Free-shipping discounts ignore value. Returns the created discount.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/discounts`

#### ecommerce_orders_email-invoice-archive

Email the store owner a link to a ZIP of the invoices the store issued from `from` to `to`
(inclusive days): the stored PDFs, cancellation documents included, and a CSV register with each
invoice's buyer and net, tax and gross per tax rate. Returns at once; the emailed link works for 48
hours. It does not return the archive or the link and emails no one but the owner. A range spans at
most 366 days and 10000 invoices. 400 codes: invoice_archive_range_too_long,
invoice_archive_no_documents, invoice_archive_too_many_documents. 409 invoice_archive_no_owner_email.
Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/invoices/exports`

#### ecommerce_miscellaneous_custom-storefront-setup-instructions

Retrieve step-by-step setup instructions, formatted as Markdown, for connecting a custom sales
channel to your store and keeping your catalog, orders, shipping and payments in sync through
the Ecommerce API.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/miscellaneous/custom-storefront-instructions`

#### ecommerce_orders_cancel

Cancel the order and optionally email the customer. Returns the updated order summary.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders/{order_id}/cancel`

#### ecommerce_orders_create-downloads-link

Return a link to the buyer's download page for one order with digital products, to see what the
buyer sees or to paste into a reply to them. Sends nothing. The page shows the order's real state:
its files when paid, otherwise that it is not paid, refunded or canceled. Each file's download
period counts from when this link is created. The link works for one year and anyone with it can
download the files. 409 order_digital_items_missing: the order has no digital products. Errors
return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders/{order_id}/downloads-link`

#### ecommerce_orders_fulfil

Create a fulfilment for the order and attach tracking in one call. Omit items to fulfil
every remaining unfulfilled item. Returns the updated order summary.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders/{order_id}/fulfill`

#### ecommerce_orders_list-invoices

List the invoices issued for an order, oldest first, with each one's number, type, issue date and
cancellation date. An empty list means the order has no invoice yet. Returns no PDF and issues,
cancels or sends nothing.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders/{order_id}/invoices`

#### ecommerce_orders_list-store

List a store's orders newest first as summaries. Filter by status, payment or fulfilment
status, customer email, order number or a free-text query. Amounts are in the smallest
currency unit. Retrieve a single order for its line items, addresses and fulfilments.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders`

#### ecommerce_orders_resend-digital-products-email

Email the customer of one paid order the download links of its digital products again, with fresh
links, to the address on the order and in the language they checked out in. Sends only the digital
products email, never the order confirmation, and cannot send to another address. An email cannot be
unsent. 409 codes: order_email_missing, order_digital_items_missing, order_not_paid (unpaid,
refunded or canceled). 429 order_digital_email_resend_rate_limited: at most 5 resends per order in
10 minutes; wait instead of retrying. Returns the address the email was sent to. Errors return the
upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders/{order_id}/digital-email/resend`

#### ecommerce_orders_retrieve

Retrieve one order in full: line items (each with the id the fulfil endpoint needs),
addresses, the totals breakdown and fulfilments with tracking. Amounts are in the
smallest currency unit.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders/{order_id}`

#### ecommerce_orders_update-tracking

Replace the tracking numbers and URLs of one fulfilment of an order. Use it to add or correct
tracking after fulfilment instead of cancelling and fulfilling again, which emails the customer a
second shipping confirmation. `tracking` is the complete list: numbers left out are removed. The
customer is emailed the new tracking unless `notify_customer` is false. Omit `fulfillment_id` unless
the order has several fulfilments that are not canceled (otherwise 409); take the ID from the order
detail `fulfillments`. Tracking that TikTok Shop, Shiprocket, Printful or a bought shipping label
supplies cannot be edited (409). Returns the updated order detail. Errors return the upstream code
in `message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `PUT`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/orders/{order_id}/tracking`

#### ecommerce_payments_disable-test-method

Disable the test payment method so shoppers can no longer place orders without paying. The owner
can enable it again in the store admin. 404 when the store has no test payment method.

- **Method**: `DELETE`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/payment-methods/test`

#### ecommerce_payments_enable-manual-method

Enable a manual payment method so the store can accept orders without an online payment provider.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/payment-methods/manual`

#### ecommerce_payments_create-provider-connect-link

Create an onboarding link for connecting a payment gateway to the store. Returns the gateway
onboarding URL for the merchant to open and a deep-link into the store admin.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/payment-providers/{provider_id}/connect-link`

#### ecommerce_payments_list-store-providers

List a store's payment providers, split into providers already connected to the store and
gateways available to install. Never exposes gateway credentials, secrets, or configuration.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/payment-providers`

#### ecommerce_integrations_printful-connection

Report whether the store is connected to Printful (print on demand) and the product sync status of
each connection. Printful cannot be connected through the API: when `connected` is false, or a
connection has `requires_reauth` true, send the owner `admin_url` to connect or reconnect it in the
store admin, then call this again to confirm. Call it after starting a Printful product sync to see
when the sync finished.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/integrations/printful/connection`

#### ecommerce_integrations_list-printful-product-suggestions

List up to three of Printful's bestselling catalog products, one per category, with their image,
colors and sizes. The list is empty when the store has not connected Printful or Printful cannot be
reached. Products cannot be designed or added through the API: the owner designs them in Printful,
then a Printful product sync brings them into the store.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/integrations/printful/product-suggestions`

#### ecommerce_integrations_sync-products-from-printful

Start a background sync of the products Printful still lists for the store. New products are added
as active until the store reaches its plan's product limit (the rest are skipped), and are skipped
altogether when the plan does not allow print-on-demand products. Changed products are updated, and
variants removed from a listed product are deleted (the product too once no variants are left). It
returns at once; get the Printful connection to see when it finished. 400 `printful_not_connected`:
Printful is not connected. 400 `printful_reauth_required`: Printful rejected the connection; send
the owner `admin_url` from the Printful connection to reconnect it. 409 `printful_sync_in_progress`:
a sync is already running. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/integrations/printful/sync`

#### ecommerce_products_change-type

Change existing products between physical, service and digital, keeping their ID, name, description,
media, prices and links. Changes all listed products or none: if any is blocked (more than one
variant to digital, a free price to physical or service) nothing changes and 400
product_type_change_blocked is returned; preview the change first to see the reasons per product.
Products leave sales channels that do not sell the new type, and a product turning digital without a
file becomes Inactive. Booking, subscription, print on demand, gift card and donation products are
not supported. 402 product_type_not_allowed: the store's plan does not allow the type. 409
product_type_change_conflict: a product changed type at the same time; retry. Errors return the
upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/change-type`

#### ecommerce_products_create-image-upload-url

Returns a signed URL to upload a product image to (multipart/form-data POST). Then call the
attach-image endpoint with the returned object_name to scan and attach it to the product.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/{product_id}/images/upload-url`

#### ecommerce_products_delete

Delete a product and its variants from the store. A subscription product with active
subscribers is archived instead of deleted so its data stays available.

- **Method**: `DELETE`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/{product_id}`

#### ecommerce_products_update

Update a product's name, description, status, SEO settings or collections. Set status to
published to make it buyable, draft to hide it, or archived to retire it. SEO settings (title,
description, slug) left out keep their values. collection_changes adds or removes collections
without touching the others. Variants, prices and inventory are managed through the variant
endpoints, not here. Returns the updated product summary.

- **Method**: `PATCH`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/{product_id}`

#### ecommerce_products_create-digital

Create a published digital product with a single variant and an optional external download link.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/digital`

#### ecommerce_products_create-export-link

Create a download link for a CSV of every product in the store, in any status or type, with one row
per variant, for a backup, a spreadsheet copy or moving the catalogue elsewhere. The export always
covers the whole store and cannot be filtered; editing the file changes nothing in the store. The
link works for 15 minutes and at most 3 downloads. 429 product_export_cooldown: an export link was
created moments ago or an export is downloading; try again later instead of retrying in a loop.
Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/export-url`

#### ecommerce_products_list

List a store's products newest first as lean summaries (name, status, thumbnail, variant
count and price range). Prices are integers in the smallest currency unit and live on
variants. Filter by status, free text or a set of product ids. Use include=variants to
embed each product's variants with prices and inventory, and include=media to embed its media.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products`

#### ecommerce_products_create-physical

Create a published physical product with a single variant priced in the store currency.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/physical`

#### ecommerce_products_preview-type-change

Show, without changing anything, what changing products between physical, service and digital would
do: which are blocked and why, which become Inactive, which sales channels they leave and which data
stays stored but unused. Call it before changing the type. Booking, subscription, print on demand,
gift card and donation products are not supported. 402 product_type_not_allowed: the store's plan
does not allow the type. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/change-type/preview`

#### ecommerce_products_sort-all

Set how the store's All products list (the whole catalogue, not one category) is ordered: `sort`
picks a sort (title, price, inventory, date added or bestsellers) or `custom` for the hand-arranged
order, and `moves` place products right after another one. Choosing a sort keeps the hand-arranged
order, so `custom` brings it back. `moves` act on the order currently shown (the sent `sort`, else
the store's sort, else the hand-arranged order), save the result as the new hand-arranged order and
switch the list to `custom`. Returns the sort now in effect.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/orders/batch`

#### ecommerce_products_upload-and-attach-image

Fetch a raster image (JPEG, PNG, GIF or WebP, max 15MB) from a URL and attach it to a product in a
single call. Image downloads require HTTPS on port 443 without embedded credentials. At most one redirect
is allowed, and its destination must meet the same requirements. Private or reserved network
destinations, unsupported URLs and longer redirect chains are rejected. The image is virus-scanned
and validated by content, then stored on the CDN. Set is_thumbnail to make it the product's primary image.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/products/{product_id}/images`

#### ecommerce_sales-channels_list

List a store's active sales channels with their full metadata.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/sales-channels`

#### ecommerce_sales-channels_create

Create a sales channel for a store. A "custom" channel is headless: build your own frontend and keep
your catalog, orders, shipping and payments in sync through the Ecommerce API. A "quick-link" channel
is a hosted one-page store whose handle is auto-generated.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/sales-channels`

#### ecommerce_sales-channels_update

Update a custom sales channel. The merchant-facing `name` and the public `url`
(returned as the channel `domain`) can be changed. Pass `null` to clear a value.

- **Method**: `PATCH`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/sales-channels/{sales_channel_id}`

#### ecommerce_shipping_list-providers

List who can deliver a shipping rate of this store: `manual` (the store's own rate) and the carriers
available for the store's country, e.g. Omniva or LP Express. Pass an `id` as `provider_id` when
creating or updating a shipping rate. Connecting a carrier account is done in the store admin.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/shipping/providers`

#### ecommerce_shipping_update-rate

Change a rate of a shipping zone. Omitted fields keep their value. The subtotal and weight
conditions are replaced as a whole when any of them is sent: send every condition the rate should
keep, because an omitted one is removed and the rate is then offered to more carts. Amounts are in
the smallest currency unit, weights in grams. 400 codes: shipping_rate_provider_unavailable,
shipping_rate_name_required (moving a carrier rate to `manual` without a name). 404:
shipping_zone_not_found, shipping_rate_not_found. 409: shipping_rate_provider_managed (the rate
belongs to a provider changed only in the store admin). Errors return the upstream code in
`message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `PATCH`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates/{rate_id}`

#### ecommerce_shipping_create-rate

Add a flat shipping rate to a shipping zone. Shoppers in the zone's countries can pick it at
checkout. Amounts are in the smallest unit of the zone currency and weights in grams. Limit the rate
to a cart subtotal range or a cart weight range, not both. `preselected: true` makes it the default
and clears the default from other rates whose subtotal range overlaps. Carrier rates use a
`provider_id` from the shipping providers list; prices calculated by a carrier at checkout are not
supported. 400 codes: shipping_rate_provider_unavailable. 404: shipping_zone_not_found. 409:
shipping_rate_limit_reached (a zone holds at most 25 rates). Errors return the upstream code in
`message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates`

#### ecommerce_shipping_set-store

Set the flat-rate shipping price for a store, creating the shipping zone if it does not exist yet.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/shipping`

#### ecommerce_shipping_update-zone

Rename a shipping zone, replace its countries, or both; its rates stay unchanged. `countries`
replaces the zone's whole list: a country or province left out stops shipping through this zone, and
shoppers there can no longer check out unless another zone covers it. Send the zone's current
countries with the change applied. A country or province another zone covers returns 409
shipping_zone_country_taken and nothing changes; remove it from that zone first. Errors return the
upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

- **Method**: `PATCH`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}`

#### ecommerce_shipping_list-zones

List the store's shipping zones, oldest first: the countries each ships to and its rates with price,
subtotal and weight conditions and default selection. Use it to see where the store ships and at
what cost, and to get zone and rate IDs. A rate with a non-null `managed_by` from a provider the
shipping providers list does not return is changed only in the store admin. Amounts are in the
smallest currency unit.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/shipping/zones`

#### ecommerce_shipping_create-zone

Create a shipping zone for countries or provinces no zone of the store covers yet, with one flat
rate at `price` charged in the store's default currency. Omit `provinces` to cover the whole
country. Other zones are not changed. A country or province can belong to only one zone: one already
covered returns 409 shipping_zone_country_taken and nothing is created; list the shipping zones to
see which zone covers it. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

- **Method**: `POST`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/shipping/zones`

#### ecommerce_stores_delete

Soft-delete a store owned by your account.

The underlying store data is preserved; only the store is marked as deleted.

- **Method**: `DELETE`
- **Path**: `/api/ecommerce/v1/stores/{store_id}`

#### ecommerce_stores_update

Update a store. Only the name can be changed for now: it is trimmed and must be 1-255 characters;
no other store field changes. To change the legal company name or contact details, update the store
details instead. Plans are managed in hPanel only.

- **Method**: `PATCH`
- **Path**: `/api/ecommerce/v1/stores/{store_id}`

#### ecommerce_stores_update-settings

Change the store's legal company name, contact email, language, business address, invoice logo or
measurement system. Send at least one field; omitted fields keep their values. In `company_address`
only the sent fields change, and null clears one. The store name (rename the store instead) and the
store country cannot be changed here. The contact email receives order notifications and is shown to
shoppers. Returns the store details after the change. 400: the logo is not an image on the store
CDN, the email is refused, or the store has no contact email yet and none was sent. 403: delegated
access cannot change store details. Errors return the upstream code in `message`, as
`[Ecommerce:<code>] <reason>`.

- **Method**: `PATCH`
- **Path**: `/api/ecommerce/v1/stores/{store_id}/details`

#### ecommerce_stores_list

Retrieve the stores associated with your account.

- **Method**: `GET`
- **Path**: `/api/ecommerce/v1/stores`

#### ecommerce_stores_create

Create a new store for your acco