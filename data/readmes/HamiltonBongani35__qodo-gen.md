<h1 align="center">Qodo Gen - AI Test Generation and PR Review on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat&labelColor=555" alt="Release v1.0"></p>
​
<p align="center"><i>Qodo Gen - AI code review, test generation, pull request analysis, IDE extension</i></p>

<p align="center"><img src="./assets/cover.png" alt="Qodo Gen on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://hamiltonbongani35.github.io/qodo-gen/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A is a backend engineer at a mid-sized fintech, eight years in, mostly Java and Go services. They have used Qodo Gen for about a year, mainly to generate tests and to review pull requests before they touch the reviewer queue.
​
## Opening question

> Q: What does Qodo Gen actually do in your day to day?

Mostly it writes the tests I do not want to write by hand. I highlight a service method in the editor, open the Qodo Gen panel, and ask for test coverage. It reads the surrounding codebase, not just the file, so the mocks it produces usually line up with our real interfaces. Then I trim.

## On the workflow
​
> Q: How do you start a piece of work in Qodo Gen?

I load the repository first so the extension can index it, then I work from the editor rather than a chat window. For a new feature branch I ask for tests against the changed files straight away, before the code is finished. That surfaces missing branches early, which is more useful than testing at the end.

> Q: What does the middle of a session look like?

It is a loop between the editor and the Qodo Gen panel. I add a failing case, ask it to extend the test file, run the suite, and send every failure back to it. The part I lean on is the pull request analysis view. It flags changed behaviour I forgot to cover, and I usually accept three or four of its suggestions per branch.

> Q: And when you are finishing up?

I run the code review on the pull request before I request a human reviewer. It comments in the diff with suggested fixes, and I resolve the ones I agree with right there. Then I mark the generated tests that are still rough and leave a note for the reviewer. The queue moves faster after that.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Test coverage | worth learning early |
| Prompt style | best kept at defaults |
| PR review comments | filter aggressively |
| Whole repo indexing | overrated in 2024 |
| Small diffs | where it shines most |

## Closing question

> Q: What would you tell someone starting with Qodo Gen today?

Enable the pull request review on a small, low-risk repository first. One week of reading its comments against real diffs teaches you where it is reliable and where it is not. Do not let it review anything before you have seen its output on something you know cold.

## Notes

Qodo Gen is a trademark of Qodo. Feature availability, pricing, and behaviour may change between releases and IDE versions. This interview reflects one practitioner's experience, not a guarantee of results.

<!-- m:eab57a2abf -->
