# Cybersecurity portfolio setup

[**christianbermudez.io**](https://christianbermudez.io/) is where I share what I build and verify in my home lab. The first write-up covers the lab’s foundation, including how I verified that Palo Alto firewall events reached Wazuh. GitHub Pages hosts the portfolio independently of the Palo Alto firewall, Proxmox host, and Wazuh instance. Publishing requires no inbound access to the lab.

## Repositories and publishing

| Repository | Purpose |
| --- | --- |
| [caberm.github.io](https://github.com/caberm/caberm.github.io) | Static portfolio site, maintained in `index.html` on `main` |
| [caberm](https://github.com/caberm/caberm) | GitHub profile README |
| [homelab-public](https://github.com/caberm/homelab-public) | Project write-ups and sanitized evidence, starting with the [foundation build log](2026-11-foundation-status.md) |

The site publishes from the root of `main` in GitHub Pages. Review the HTML and CSS changes before committing, then check the live site after Pages finishes deploying.

## Custom domain and HTTPS

1. Register the domain in Cloudflare. In GitHub account **Settings → Pages**, add the apex domain and use the TXT record GitHub generates to verify ownership. Keep the verification record in DNS.
2. In the site repository’s **Settings → Pages**, save `christianbermudez.io` as the custom domain. The repo’s `CNAME` file records that hostname.
3. In Cloudflare DNS, set the routing records to **DNS only** with Auto TTL.

| Type | Name | Target |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `caberm.github.io` |

Compare public DNS answers with the table when GitHub reports a DNS error. If the correct records are present, check for cached answers before changing them. After GitHub issues the certificate, enable **Enforce HTTPS** and check that both hostnames load securely, `www` redirects to the apex domain, and HTTP upgrades to HTTPS. See the [GitHub Pages custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

At the November 29, 2026 launch checkpoint, GitHub had verified domain ownership and the primary DNS configuration. Public DNS returned the expected routing records, and `www` redirected to the primary hostname over HTTP. Final TLS validation and HTTPS enforcement were still pending at that checkpoint.

## Portfolio design

- **Color.** Use the existing secondary blue (`--blue: #28578d`) for my name in the hero and reuse that accent for links and focus indicators.
- **Hero.** Keep the faded dot grid in the hero band. It is strongest toward the upper right and softens on small screens. CSS draws the pattern.
- **Typography.** Use Georgia for the main headline and section headings. Use the system sans-serif stack for subheadings, body text, navigation, and labels. Both use locally available fonts.
- **Alignment.** Use the shared content container for navigation, hero copy, sections, and footer. The hero background extends across the viewport, and the content uses the same desktop and mobile gutters as the rest of the page.

## Writing about lab work

Explain the project’s goal, design decisions, validation steps, and observed results. Label planned work and open checks. Publish original or sanitized examples and keep credentials, employer material, private addressing, and live lab configurations out of the public repo.
