# AI Skills

Free, open source skills that teach AI agents to audit web apps for AI readiness, SEO, performance, security, accessibility, and more.

Each skill has a matching web tool at [lucasmaues.com/tools](https://lucasmaues.com/tools?utm_source=github).

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI, which supports Claude Code, Codex, Cursor, and other agents:

```bash
# Choose from the list
npx skills add lucasm/skills

# Install one skill
npx skills add lucasm/skills --skill seo-meta-tags-checker
```

Or copy a folder from [`skills/`](skills) into the skills folder of your agent, such as `.claude/skills/` for Claude Code.

Then ask in your own words, for example: *"Check the SEO of example.com"*.

## Skills

| Skill | What it does | Web tool |
| --- | --- | --- |
| [`domain-info-checker`](skills/domain-info-checker/SKILL.md) | Inspect domain name details, WHOIS information, DNS records, IP addresses, and registration availability. | [Open](https://lucasmaues.com/tools/domain-info-checker?utm_source=github) |
| [`security-vulnerability-scanner`](skills/security-vulnerability-scanner/SKILL.md) | Scan HTTP security headers, SSL certificates, malware, and more web vulnerabilities. | [Open](https://lucasmaues.com/tools/security-vulnerability-scanner?utm_source=github) |
| [`performance-speed-tester`](skills/performance-speed-tester/SKILL.md) | Measure page load time on browsers and agents, Core Web Vitals, and optimization opportunities. | [Open](https://lucasmaues.com/tools/performance-speed-tester?utm_source=github) |
| [`uptime-status-checker`](skills/uptime-status-checker/SKILL.md) | Check real-time website and services availability, HTTP response codes, and global latency. | [Open](https://lucasmaues.com/tools/uptime-status-checker?utm_source=github) |
| [`accessibility-ux-checker`](skills/accessibility-ux-checker/SKILL.md) | Audit WCAG accessibility compliance, contrast, semantic HTML, and usability issues. | [Open](https://lucasmaues.com/tools/accessibility-ux-checker?utm_source=github) |
| [`seo-meta-tags-checker`](skills/seo-meta-tags-checker/SKILL.md) | Inspect meta tags and Open Graph cards for social media sharing, search engine, and AI visibility. | [Open](https://lucasmaues.com/tools/seo-meta-tags-checker?utm_source=github) |
| [`geo-ai-audit-checker`](skills/geo-ai-audit-checker/SKILL.md) | Audit Generative Engine Optimization (GEO) to see how well AI models and agents can discover, crawl, and cite website content via WebMCP, llms.txt, robots.txt, and more. | [Open](https://lucasmaues.com/tools/geo-ai-audit-checker?utm_source=github) |
| [`web-standards-structured-data-validator`](skills/web-standards-structured-data-validator/SKILL.md) | Validate Schema.org JSON-LD structured data for rich snippets, HTML/CSS markup, and W3C standards best practices. | [Open](https://lucasmaues.com/tools/web-standards-structured-data-validator?utm_source=github) |
| [`api-endpoint-tester`](skills/api-endpoint-tester/SKILL.md) | Test API endpoint availability, latency, headers, and HTTP status responses. | [Open](https://lucasmaues.com/tools/api-endpoint-tester?utm_source=github) |
| [`traffic-market-analyzer`](skills/traffic-market-analyzer/SKILL.md) | Check estimated website traffic, audience sources, and competitor positioning. | [Open](https://lucasmaues.com/tools/traffic-market-analyzer?utm_source=github) |
| [`privacy-compliance-checker`](skills/privacy-compliance-checker/SKILL.md) | Audit privacy policies, cookie consent banners, and tracking scripts against GDPR, CCPA, and LGPD. | [Open](https://lucasmaues.com/tools/privacy-compliance-checker?utm_source=github) |
| [`green-energy-carbon-footprint-analyzer`](skills/green-energy-carbon-footprint-analyzer/SKILL.md) | Analyze a website’s estimated CO2 emissions, green hosting status, and environmental impact. | [Open](https://lucasmaues.com/tools/green-energy-carbon-footprint-analyzer?utm_source=github) |
| [`technology-stack-detector`](skills/technology-stack-detector/SKILL.md) | Detect runtime language, frameworks, CMS, analytics, CDN, and hosting technologies used by any website. | [Open](https://lucasmaues.com/tools/technology-stack-detector?utm_source=github) |
| [`pwa-checker`](skills/pwa-checker/SKILL.md) | Verify Progressive Web App (PWA) readiness, including icons, web manifest, service worker, offline support, screenshots, installation capabilities, and more. | [Open](https://lucasmaues.com/tools/pwa-checker?utm_source=github) |
| [`broken-links-checker`](skills/broken-links-checker/SKILL.md) | Find dead links, redirect chains, canonical issues, and HTTP error status codes. | [Open](https://lucasmaues.com/tools/broken-links-checker?utm_source=github) |
| [`ai-content-detector`](skills/ai-content-detector/SKILL.md) | Analyze web pages for AI-generated text patterns, originality, and duplicate content. | [Open](https://lucasmaues.com/tools/ai-content-detector?utm_source=github) |
| [`website-history-archive`](skills/website-history-archive/SKILL.md) | Explore historical snapshots, past design changes, and archived versions of a domain. | [Open](https://lucasmaues.com/tools/website-history-archive?utm_source=github) |
| [`image-extractor`](skills/image-extractor/SKILL.md) | Extract and download images, icons, and SVGs from web pages, including dimensions and file formats. | [Open](https://lucasmaues.com/tools/image-extractor?utm_source=github) |
| [`font-typeface-checker`](skills/font-typeface-checker/SKILL.md) | Identify font families, weights, sizes, and web font providers used across any website. | [Open](https://lucasmaues.com/tools/font-typeface-checker?utm_source=github) |
| [`color-palette-extractor`](skills/color-palette-extractor/SKILL.md) | Extract primary colors, CSS variables, gradients, and contrast ratios used across a website. | [Open](https://lucasmaues.com/tools/color-palette-extractor?utm_source=github) |
| [`crypto-encoder-decoder`](skills/crypto-encoder-decoder/SKILL.md) | Encode, decode, hash, and inspect URLs, Base64, JWT tokens, HTML entities, SHA hashes, and AES payloads locally in your browser. | [Open](https://lucasmaues.com/tools/crypto-encoder-decoder?utm_source=github) |

## Structure

```text
skills/
└── <skill-name>/
    ├── SKILL.md    # When to use the skill, and the instructions
    └── scripts/    # Optional helpers, without dependencies
```

The skills follow the [Agent Skills specification](https://agentskills.io/specification). The folder name must match the `name` in `SKILL.md` and the address of the web tool.

## Responsible use

Use these skills on sites that you own or have permission to test. Some steps call public third-party services: do not use them with private addresses or data.

## License

[MIT](LICENSE) © [Lucas Maués](https://lucasmaues.com/?utm_source=github)
