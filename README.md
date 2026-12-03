# pq-census

> **Start with [FINDINGS.md](FINDINGS.md)**: what the census and its follow-up found, in plain language. The full write-up, with charts, is at [masonkimball.dev/projects/pq-census](https://masonkimball.dev/projects/pq-census/).

How much of the popular web negotiates a **post-quantum TLS key exchange**?

`pq-census` connects to the top sites on the [Tranco list](https://tranco-list.eu)
and records the key exchange each one picks, along with the TLS version, the
certificate issuer, and the CDN or platform that terminated TLS.

Go, standard library only.

## Why this matters

A key exchange recorded today can be decrypted later, once a large enough
quantum computer exists ("harvest now, decrypt later"). The fix is a hybrid key
exchange such as **X25519MLKEM768**, which pairs classic X25519 with ML-KEM, the
lattice-based KEM that NIST standardized in 2024 as FIPS 203. The session stays
secure unless *both* parts are broken.

> **Note, updated December 3, 2026.** On November 30 Anthropic published
> [four papers with a Lean formalization](https://github.com/anthropics/formal-math/tree/main/lattices).
> The main one gives a quasi-polynomial quantum algorithm for Module-LWE, the
> problem ML-KEM rests on. Its speedup is asymptotic. It grows with the ring
> degree, while ML-KEM fixes the degree at 256 and gets stronger by adding rank.
> The release itself says the algorithms "are not practical for the parameter sets of
> ML-KEM and ML-DSA." The [Cryptography Incident Review Group](https://cirg.org/statements/1/)
> found it needs vastly more computation than the best attacks already known.
> Even 2<sup>1000</sup> quantum operations would fall far short of breaking ML-KEM-512, the
> smallest set, so ML-KEM-768 in X25519MLKEM768 is further out of reach.
> Anthropic reported no improvement in classical attacks. The group expects the
> attack to be improved and recommends continuing the move to post-quantum
> cryptography, with hybrids like X25519MLKEM768. The measurements here are
> unaffected, since they record which key exchange each server chose, and the
> hybrid still adds the protection it was chosen for.
>
> Separately, on December 3 Cloudflare
> [moved its full post-quantum migration from 2029 to 2027](https://blog.cloudflare.com/project-quantum-leap/),
> citing a joint statement from NSA, CISA and the Office of the National Cyber
> Director that new, AI-accelerated discoveries affect "some cryptography currently
> in use." The concern there is RSA and elliptic curve cryptography, not ML-KEM,
> and it mostly affects certificates and signatures. No details are public yet.
> It doesn't change the key exchange results here, but it is another reason to
> finish the move.

Browsers already offer it. Whether you get it depends on the server, and so on
who runs the server. This measures that.

## How it measures

- The client is Go's default TLS stack, which offers `X25519MLKEM768` first
  and plain `X25519` alongside it, like current Chrome and Firefox. The
  negotiated group is the **server's choice**: post-quantum if it supports it,
  classical if not.
- One `HEAD https://<domain>/` per site, with redirects *not* followed: the
  measurement is the handshake with the domain itself. If the bare domain
  doesn't answer at all, it tries `www.<domain>`.
- The provider comes from response headers (`Server`, `Cf-Ray`,
  `X-Amz-Cf-Id`, `X-Served-By`, ...), so it's whoever terminated TLS. Sites that
  run their own edge (Amazon, Apple, Wikipedia, ...) show up as "Other".
- Domains that resolve to private or loopback addresses are skipped.
- The user agent names the project and links here.

### Limits

- A single vantage point (one US residential connection) and a single moment.
  Large sites can answer differently by region or by load balancer.
- Header-based provider detection misses sites that strip those headers.
  When the handshake succeeds but the HTTP request after it fails, the
  handshake still counts and the provider is recorded as "Unknown".
- Tranco ranks domains by DNS and traffic signals, not only websites, so many
  top entries are infrastructure with no HTTPS site (`akamaiedge.net`,
  `gtld-servers.net`, `windowsupdate.com`). They show up as unreachable, and
  percentages are over reachable sites only.
- **Content filters show up as resets.** About 6% of the top 10,000
  (mostly adult sites, plus a few video, proxy and SaaS domains) were reset
  mid-handshake from the network this was run on, from two different machines,
  with post-quantum and classical handshakes alike. That's a filter on the
  network, not the sites. They count as unreachable (`reset`), so they're
  left out of the percentages. Local security software (Malwarebytes Web
  Protection, for one) can do the same, and Windows Defender's machine-learning
  detection may quarantine the scanner itself, because it opens hundreds of
  connections a minute.

## Follow-up: can't, or won't?

The census showed *which* sites use post-quantum key exchange. The follow-up
asks why the rest don't: does a site that chose a classical key exchange lack
post-quantum support, or support it and prefer classical? It reconnects with a
client that offers **only** X25519MLKEM768, which a server without support
must refuse.

**Result (2026-10-01): it's almost always "can't".** Of 1,773 conclusive
sites, **1,771 (99.9%) have no post-quantum support**, and only 2 chose
classical over a post-quantum option they had. 18 had switched it on within a
day of the census. Method, cross-checks with OpenSSL and caveats (including
partly upgraded server fleets) are in
[data/2026-10-01-probe/](data/2026-10-01-probe/README.md).

## Usage

```bash
curl -LO https://tranco-list.eu/top-1m.csv.zip && unzip top-1m.csv.zip
go run . scan -list top-1m.csv -n 10000 -out results.jsonl -q
go run . report -in results.jsonl -md REPORT.md -json summary.json
```

Scans resume: stop with Ctrl-C and run the same command again, and domains
already in `results.jsonl` are skipped.

The follow-up study:

```bash
go run . probe -in results.jsonl -out probe.jsonl -q
go run . probe-report -in probe.jsonl -md PROBE.md -json probe-summary.json
```

## Layout

```
main.go                     scan and report subcommands
internal/scan               one site: TLS handshake, group, provider, issuer
internal/provider           CDN / platform detection from headers
internal/report             summary numbers and the Markdown report
internal/probe              the follow-up study: verdicts, summary and report
```

## Test

```bash
go test ./...
```

The scan tests run local TLS servers restricted to post-quantum or classical
groups and check what gets recorded.
