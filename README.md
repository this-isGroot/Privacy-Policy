# Privacy-Policy
OpenAI ChatGPT Privacy Policy

This repository contains the privacy policy for my custom ChatGPT assistant (“**TridiumNiagaraHelper**”) and its associated GitHub Action that reads from my private BMS-related repositories.

The goal of this document is to explain, in plain language, what data is accessed, how it is used, and what is **not** done with it.

---

## 1. What this GPT does

The TridiumNiagaraHelper GPT is a custom assistant designed to help with:

- Building automation systems (BAS / BMS)
- Niagara / Tridium–related workflows
- Control logic, documentation lookup, and related technical tasks

As part of that, the GPT uses a **custom Action** that calls the **GitHub REST API** to read files from one or more GitHub repositories that I own.

---

## 2. What data is accessed from GitHub

The GitHub Action is configured to:

- Call `https://api.github.com` using a **Personal Access Token (PAT)** that I created in my GitHub account.
- Access **only the repositories and scope** I have explicitly granted (typically:
  - A single repo such as `this-isGroot/BMS`
  - Permissions limited to **read-only access to contents**)

Through this Action, the GPT can:

- Read file contents (e.g. markdown, HTML, documentation, code snippets)
- List directory contents and file metadata in those repos

The GPT **cannot**:

- Write to the repositories
- Create, modify, or delete files
- Change issues, pull requests, or settings

All access is limited by the permissions of the PAT I configured in GitHub.

---

## 3. How the Personal Access Token (PAT) is handled

- The PAT is stored securely by **OpenAI**, as part of the GPT Action configuration.
- The PAT is **never displayed** in conversation and is **not visible** to end users of the GPT.
- The GPT can only use the PAT to call the GitHub API endpoints that are defined in the Action’s OpenAPI schema (for example, “get file contents from this repo”).

If the PAT is ever compromised or no longer needed, I can revoke it directly from my GitHub account, which immediately invalidates its use.

---

## 4. Data you type into the GPT

When you use the TridiumNiagaraHelper GPT:

- Your messages are processed by **OpenAI’s systems** to generate responses.
- In some cases, the GPT may:
  - Use your prompt text to decide which GitHub file(s) to read
  - Include relevant excerpts from those files in its answer

No additional tracking or storage is implemented by me beyond what is already done by OpenAI.

For details on how OpenAI handles your data, retention, and logs, please refer to:

- **OpenAI’s Privacy Policy**: you can find the latest version on OpenAI’s official website.

---

## 5. What I do _not_ do with your data

I do **not**:

- Sell or rent any data you provide to the GPT.
- Intentionally share your prompts or GitHub content with third parties, outside of:
  - OpenAI (for running the GPT and its Actions)
  - GitHub (for serving repository contents via its API).

The GPT does not maintain its own external database, server, or logging system outside of what OpenAI and GitHub already provide as part of their normal services.

---

## 6. GitHub’s handling of repository data

When the GPT calls the GitHub API:

- The request goes from OpenAI’s infrastructure to GitHub’s servers.
- GitHub processes those requests under its own terms and privacy statement.

For details on how GitHub handles API calls, repository data, and logs, please refer to:

- **GitHub Privacy Statement**: available on GitHub’s official website.

---

## 7. Scope and intended use

This GPT and the associated GitHub Action are intended for:

- My own use and/or limited internal use by people working with the same BAS / Niagara / BMS materials.
- Technical assistance with documentation and code that is already present in my repositories.

It is **not** intended as a general-purpose data collection tool.

---

## 8. Changes to this policy

I may update this privacy policy from time to time (for example, if I change which repositories are used or how the GPT interacts with them).

- When changes are made, I will update the “Last updated” date at the top of this document.
- Significant changes to how data is accessed or used will be reflected here before or at the time they are applied.

---

## 9. Contact

If you have questions or concerns about this privacy policy, or about how this GPT interacts with GitHub repositories, you can reach me via:

- GitHub: [@this-isGroot](https://github.com/this-isGroot)

Please include “TridiumNiagaraHelper GPT Privacy” in the subject or message so I know what it’s about.
