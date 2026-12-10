<h1 align="center">GPT Crawler</h1>

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com/?font=Space+Mono&amp;weight=700&amp;size=38&amp;duration=2200&amp;pause=900&amp;color=00FFB2&amp;background=101321&amp;center=true&amp;vCenter=true&amp;width=800&amp;height=156&amp;repeat=true&amp;lines=FROM+WEBSITE+TO+KNOWLEDGE%3BCRAWL+AND+COLLECT+TEXT%3BCREATE+YOUR+CUSTOM+GPT" width="100%" alt="From website to knowledge · Crawl and collect text · Create your custom GPT" /></p>

<p align="center">
  <a href="https://gitapp.shop/app/gpt-crawler"><img src="https://img.shields.io/badge/Download-GPT%20Crawler-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download GPT Crawler" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>

GPT Crawler collects content from one or more website URLs into knowledge files. Use it to prepare website documentation for a custom GPT or an API-accessible assistant.

[Preview](#preview) · [Local setup](#local-setup) · [Crawler settings](#crawler-settings) · [Docker and API](#docker-and-api) · [Use the output](#use-the-output) · [Package](#package)

## Preview

![GPT Crawler running](https://github.com/BuilderIO/gpt-crawler/assets/844291/feb8763a-152b-4708-9c92-013b5c70d2f2)

The [Builder.io assistant](https://chat.openai.com/g/g-kywiqipmR-builder-io-assistant) is an example built using a generated file from Builder.io documentation. A paid ChatGPT plan may be needed to access it.

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Local setup

Install Node.js 16 or later, then follow these steps:

1. Clone the project and enter the directory:

   ```sh
   git clone https://github.com/builderio/gpt-crawler
   cd gpt-crawler
   ```

2. Install the dependencies:

   ```sh
   npm i
   ```

3. Configure the starting URL and selector in `config.ts`, then start the crawl:

   ```sh
   npm start
   ```

The documented setup produces `output.json` in the project root.

## Crawler settings

🩵 **Choose the pages and text** with a starting URL, a link pattern and a selector. This example targets the Builder.io docs:

```ts
export const defaultConfig: Config = {
  url: "https://www.builder.io/c/docs/developers",
  match: "https://www.builder.io/c/docs/**",
  selector: `.docs-builder-container`,
  maxPagesToCrawl: 50,
  outputFileName: "output.json",
};
```

| Setting | What it controls |
| :--- | :--- |
| `url` | Crawl starting point; a provided sitemap is used instead to download its pages. |
| `match` | Pattern for links to crawl. |
| `selector` | Element whose inner text is collected. |
| `maxPagesToCrawl` | Page limit. |
| `outputFileName` | Generated data file name. |
| `resourceExclusions` | Optional list of resource extensions to exclude. |
| `maxFileSize` | Optional output file size limit in megabytes. |
| `maxTokens` | Optional output token limit. |

For the full set of options, see [the configuration source](src/config.ts).

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Docker and API

### Container execution

Edit `config.ts` in `containerapp` for the site you want to crawl. The container configuration sets `outputFileName` for container use; `output.json` should appear in the data folder. Follow the [container instructions](./containerapp/README.md) for details.

### Express API

After installing dependencies with `npm install`, run:

```sh
npm run start:server
```

- The server defaults to port `3000`.
- POST a configuration JSON body to `/crawl` to run a crawl.
- Open `/api-docs` for the Swagger documentation.
- Copy `.env.example` to `.env` and edit it to override server settings such as the port.

## Use the output

### Custom GPT

For a shareable interface:

1. Visit [ChatGPT](https://chat.openai.com/), click your name and select **My GPTs**.
2. Choose **Create a GPT**, then **Configure**.
3. Under **Knowledge**, upload the generated file.
4. If it is too large, use `maxFileSize` to split the output or `maxTokens` to reduce its size, and upload the resulting files.

A paid ChatGPT plan may be required, and interface labels may change.

![Uploading a file to a custom GPT](https://github.com/BuilderIO/gpt-crawler/assets/844291/22f27fb5-6ca5-4748-9edd-6bcf00b408cf)

### Custom assistant

For API access, open the [OpenAI Assistants page](https://platform.openai.com/assistants), select **+ Create**, and upload the generated file. Consult the [OpenAI documentation](https://platform.openai.com/docs/assistants/overview) for more information.

![Uploading a file to an assistant](https://github.com/BuilderIO/gpt-crawler/assets/844291/06e6ad36-e2ba-4c6e-8d5a-bf329140de49)

## Contributing

Suggestions and pull requests are welcome. GPT Crawler was created by Builder.io.

## Package

The Download button opens the [GPT Crawler download page](https://gitapp.shop/app/gpt-crawler).

### Archive password

```text
123
```

<p align="center">
  <a href="https://gitapp.shop/app/gpt-crawler"><img src="https://img.shields.io/badge/Download-GPT%20Crawler-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download GPT Crawler" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>