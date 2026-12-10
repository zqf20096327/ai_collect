<h1 align="center">GPT Crawler</h1>

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com/?font=Space+Mono&amp;weight=700&amp;size=38&amp;duration=2200&amp;pause=900&amp;color=00FFB2&amp;background=101321&amp;center=true&amp;vCenter=true&amp;width=800&amp;height=156&amp;repeat=true&amp;lines=CRAWL+WEBSITE+CONTENT%3BGENERATE+KNOWLEDGE+FILES%3BBUILD+CUSTOM+GPTS" width="100%" alt="Crawl website content · Generate knowledge files · Build custom GPTs" /></p>

<p align="center">
  <a href="https://gitapp.shop/app/gpt-crawler"><img src="https://img.shields.io/badge/Download-GPT%20Crawler-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download GPT Crawler" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>

GPT Crawler crawls website content from one or more URLs and generates knowledge files for people building custom GPTs or assistants.

[Preview](#preview) · [Get started](#get-started) · [Configuration](#configuration) · [Other ways to run](#other-ways-to-run) · [Upload knowledge](#upload-knowledge) · [Package](#package)

## Preview

![A crawl in progress](https://github.com/BuilderIO/gpt-crawler/assets/844291/feb8763a-152b-4708-9c92-013b5c70d2f2)

The [Builder.io assistant example](https://chat.openai.com/g/g-kywiqipmR-builder-io-assistant) uses a file generated from Builder.io documentation to answer integration questions. Access may require a paid ChatGPT plan.

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Get started

You need Node.js 16 or later to run locally.

1. Clone the repository and enter its directory:

   ```sh
   git clone https://github.com/builderio/gpt-crawler
   cd gpt-crawler
   ```

2. Install dependencies:

   ```sh
   npm i
   ```

3. Edit the crawler configuration as described below, then run:

   ```sh
   npm start
   ```

By default, the documented configuration writes `output.json` in the project root.

## Configuration

Set the starting URL and content selector in `config.ts`. For example, this configuration crawls Builder.io documentation:

```ts
export const defaultConfig: Config = {
  url: "https://www.builder.io/c/docs/developers",
  match: "https://www.builder.io/c/docs/**",
  selector: `.docs-builder-container`,
  maxPagesToCrawl: 50,
  outputFileName: "output.json",
};
```

| Option | Purpose |
| :--- | :--- |
| `url` | Starting URL; if a sitemap is provided, its pages are used instead. |
| `match` | Pattern for links to follow. |
| `selector` | Selector for the inner text to collect. |
| `maxPagesToCrawl` | Maximum number of pages to crawl. |
| `outputFileName` | Name of the generated data file. |
| `resourceExclusions` | Optional resource extensions to exclude. |
| `maxFileSize` | Optional maximum output file size in megabytes. |
| `maxTokens` | Optional maximum number of tokens in the output. |

See [the configuration source](src/config.ts) for the available options.

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Other ways to run

### Docker

For containerized execution, configure `config.ts` in the `containerapp` directory. Its `outputFileName` is configured for the container, and `output.json` should be generated in the data folder. See the [container instructions](./containerapp/README.md).

### API server

Install dependencies with `npm install`, then start the Express server:

```sh
npm run start:server
```

The default port is `3000`. Send a POST request to `/crawl` with a configuration JSON body; Swagger documentation is available at `/api-docs`. To override server settings such as the port, copy `.env.example` to `.env` and edit the values.

## Upload knowledge

### Create a custom GPT

For a shareable UI, upload the generated file as knowledge:

1. Go to [ChatGPT](https://chat.openai.com/), click your name and choose **My GPTs**.
2. Choose **Create a GPT**, then **Configure**.
3. Under **Knowledge**, upload the generated file.
4. If the file is too large, use `maxFileSize` to split output into multiple files or `maxTokens` to reduce its size, then upload the resulting files.

Creating or using a custom GPT may require a paid ChatGPT plan. Interface labels may change.

![Uploading knowledge to a custom GPT](https://github.com/BuilderIO/gpt-crawler/assets/844291/22f27fb5-6ca5-4748-9edd-6bcf00b408cf)

### Create a custom assistant

For API access to the knowledge, visit the [OpenAI Assistants page](https://platform.openai.com/assistants), choose **+ Create**, and upload the generated file. See the [OpenAI documentation](https://platform.openai.com/docs/assistants/overview) for details.

![Uploading knowledge to an assistant](https://github.com/BuilderIO/gpt-crawler/assets/844291/06e6ad36-e2ba-4c6e-8d5a-bf329140de49)

## Contributing

Have an improvement? Send a pull request. GPT Crawler was created by Builder.io.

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