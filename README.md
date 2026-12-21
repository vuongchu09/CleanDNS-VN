# CleanDNS-VN

A consolidated Vietnamese-focused DNS blocklist for AdGuard Home and other compatible DNS filtering solutions.

CleanDNS-VN combines selected advertising, tracking, mobile-advertising, and threat-domain lists into one maintained list. The build process uses [AdGuard Hostlist Compiler](https://github.com/AdguardTeam/HostlistCompiler) to normalize rules, validate entries, and remove duplicates.

## What it blocks

Depending on the rules provided by upstream sources, the list is intended to help block:

- Advertising and ad-serving domains
- Tracking and analytics domains
- Mobile application advertising endpoints
- Known malicious or threat-related domains

This is a DNS-level blocklist. It cannot remove cosmetic page elements, block first-party ads served from the same domain as a website, or apply browser-specific cosmetic rules. A browser extension with cosmetic filtering may provide additional coverage.

## Sources

The compiled list currently combines these upstream sources:

| Source | Focus |
| --- | --- |
| [AdGuard DNS filter](https://adguardteam.github.io/HostlistsRegistry/assets/filter_1.txt) | General DNS-level ad and tracker blocking |
| [AdAway Default Blocklist](https://adaway.org/hosts.txt) | Advertising and tracking domains |
| [ABPVN Hosts](https://abpvn.com/android/abpvn.txt) | Vietnamese-focused advertising and tracking rules |
| [hostsVN – Ad servers](https://github.com/bigdargon/hostsVN) | Advertising domains, with Vietnamese relevance |
| [hostsVN – Threat](https://github.com/bigdargon/hostsVN) | Threat-related domains |
| [AdGuard Mobile Ads – ad servers](https://adguardteam.github.io/AdguardFilters/MobileFilter/sections/adservers.txt) | Mobile advertising servers |

CleanDNS-VN is an aggregation project. The upstream lists remain the original sources and retain their own licenses, policies, and maintenance schedules. Please refer to each source project for its terms.

## Use with AdGuard Home

Add the following URL under **Filters → DNS blocklists → Add blocklist → Add a custom list**:

```text
https://raw.githubusercontent.com/vuongchu09/CleanDNS-VN/main/blocklist.txt
```

Then save the list and trigger an update in AdGuard Home.

## How it is built

The list is generated from `configuration.json` with AdGuard Hostlist Compiler:

```bash
npx -y @adguard/hostlist-compiler -c configuration.json -o blocklist.txt
```

The compiler applies these transformations:

- Remove comments and unsupported modifiers
- Compress and validate rules
- Deduplicate entries
- Trim lines and ensure a final newline

GitHub Actions rebuilds the list daily at 20:00 UTC, when `configuration.json` changes on the `main` branch, or when the workflow is manually triggered. The generated `blocklist.txt` is committed only when its contents change.

## Notes and limitations

- Blocking coverage depends on the upstream lists and their update cadence.
- DNS filtering does not provide browser cosmetic filtering and may not block ads delivered from the same domain as the requested content.
- False positives are possible. If a required service is blocked, inspect the matching rule and add an appropriate allowlist entry in your DNS filtering software.
- For best results, review query logs after enabling the list and verify that essential websites and applications continue to work.

## Repository

- Configuration: [`configuration.json`](configuration.json)
- Compiled blocklist: [`blocklist.txt`](blocklist.txt)
- Automated build: [GitHub Actions](.github/workflows/update.yml)
