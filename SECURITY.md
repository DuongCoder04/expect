# Security Policy

## Supported Versions

Security fixes are released for the latest published version of `expect-cli` and `expect-sdk`. Please upgrade to the latest version before reporting.

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.

Instead, email **aiden@million.dev** with:

- A description of the vulnerability and its impact
- The affected package(s) and version(s)
- Steps to reproduce, or a proof of concept
- Any suggested fix, if you have one

You should receive an acknowledgement within 72 hours. We'll keep you updated as we investigate and work on a fix, and will credit you in the release notes unless you'd prefer to remain anonymous.

## Scope

Expect runs tests in a real browser with cookies extracted from your local browsers, so we treat anything that could expose those cookies or your session as high severity.

In scope:

- Cookies, session tokens, or other credentials being read for sites outside the one under test, written to disk, logged, or sent anywhere other than the local test browser
- A page under test, or content it loads, being able to escape the test browser, run code on your machine, or reach Expect's local processes
- Prompt injection from a page under test that leads the agent to take actions outside the test plan, such as running shell commands or editing files
- Leaking source code, secrets, or tokens in CI mode or the GitHub Action
- Supply chain issues affecting published packages or release workflows

Out of scope:

- Missed or incorrect findings in test results. Please open a regular issue for these.
- Issues that depend on an already-compromised machine
