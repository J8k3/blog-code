# AGENTS.md (blog-code)

Code samples from my blog, one folder per post. Read the workspace root `AGENTS.md` first.

**This repo is public.** Keep hostnames, IP addresses, internal domain names, account IDs, email addresses and any private project context out of code, docs and commit messages. Samples use placeholders (for example `i-0123456789abcdef0`, `https://oldportal.domain.com`) and generic private ranges only.

## Contents

| Folder | What | Stack |
|---|---|---|
| `AWS-EBS-Snapshots/` | Two Lambda handlers: snapshot every attached EBS volume, and delete tagged snapshots past a retention window. The README covers input, IAM and scheduling. | Python 3, boto3 |
| `Cidr-Tool/` | A static AWS VPC CIDR calculator (`index.html`, `static.html`, `cidr.js`). | HTML and JavaScript, no build |
| `PowerShell-SP-Alert-Fix/` | Rewrites SharePoint alert URLs after a farm move (SharePoint 2007/2010). | PowerShell, SharePoint Management Shell |
| `PowerShell-SP-Cleanup/` | Removes closed web parts that block a SharePoint 2007 to 2010 upgrade. | PowerShell, SharePoint Management Shell |
| `pi-hole/` | `claude.txt`, a list of domains to allow in Pi-hole for Claude. | Plain text |

## Build and test

There is no build, no test suite and no CI. Each sample stands alone. Checks that work on the Mac:
- `python3 -m py_compile AWS-EBS-Snapshots/*.py` (syntax only; the handlers need AWS to run, so test them in a non-production account).
- `node --check Cidr-Tool/cidr.js`, then open `Cidr-Tool/index.html` in a browser.
- The PowerShell scripts need a SharePoint farm and can't be run here (no `pwsh` on the Mac either). Treat them as historical.

Verified 2026-12-20: the Python and JavaScript syntax checks pass.

## Rules

- Blog posts link to files in this repo. Don't rename or move existing files or folders; add new ones instead.
- A new sample gets its own folder and a `README.md` that says what it does, what it needs, and how to run it.
- Samples are meant to be read and copied: no secrets, no real resource IDs, least-privilege IAM in examples.
- Clean up local by-products (for example `__pycache__/`) before committing; `.gitignore` covers the common ones.
