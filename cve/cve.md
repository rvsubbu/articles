# Prioritizing CVEs: osv-scanner vs grype, and what a raw alert count hides

## Why I looked at CVEs

This started in April 2026, when the news about Anthropic's Mythos model landed. Engineers who build, deploy and fix production services suddenly became much more aware of security issues, and I was one of them.

I was already seeing Snyk and Dependabot alerts on the services I work on, so I began there. I worked through the Dependabot warnings, focusing on critical and high severity alerts in the repos with the most of them, and cut the count by roughly 40 percent.

That left me curious. How many of these alerts are actually exploitable? And how can I automate the triage, using open source tools?

This article is a short introduction to those questions, plus a small experiment.

## A primer on prioritizing

A raw alert count treats every finding as equal. Three signals help separate them:

- **KEV** is CISA's catalog of vulnerabilities known to be exploited in the wild. If it's on the list, someone has exploited it.
- **EPSS** is a score from FIRST estimating the probability that a vulnerability will be exploited in the next 30 days.
- **CVSS** rates severity if exploited. It says nothing about how likely exploitation is.

A sensible working order is KEV first, then EPSS, then CVSS. A "critical" CVSS with a near-zero EPSS and no KEV entry can reasonably wait behind a "medium" that is actively exploited.

## The tools

On code repos (not containers), I've used Dependabot heavily and Snyk less. Dependabot opens alerts and automatic fix PRs for vulnerable dependencies, and its alerts now show CVSS and EPSS. In my experience, though, the PRs themselves don't come ordered by exploit likelihood, and I didn't see KEV status on them.

I found Snyk hard to use effectively, but that's my experience, not a judgment on the product. I haven't tried Trivy or OWASP Dependency-Check, so I'm only naming them.

This article looks at three tools I hadn't used before:

- **syft** builds a software bill of materials (SBOM), an inventory of what's in your code or image. It doesn't find vulnerabilities itself.
  `syft dir:./repo -o cyclonedx-json=sbom.json`
- **osv-scanner** is Google's scanner. It checks your lockfiles and manifests against the OSV.dev database.
  `osv-scanner scan source -r ./repo`
- **grype** is Anchore's vulnerability scanner. It scans a directory, an image, or a syft SBOM.
  `grype dir:./repo`

On a Mac, all three install with Homebrew (`brew install syft osv-scanner grype`). For Linux and Windows, use each project's install docs.

## The test repos

I ran osv-scanner and grype on two repos:

- **juice-shop**, the open source project that is deliberately full of security issues (https://github.com/juice-shop/juice-shop). It's a Node.js application, so osv-scanner reads its `package-lock.json`.
- **go-playground**, my own small public API server (https://github.com/rvsubbu/go-playground).

## Results on juice-shop

- **osv-scanner** reported 54 findings: 4 Critical, 20 High, 22 Medium, 2 Low and 6 with no severity. 51 had a fix available. It took about 2.3 seconds.
- **grype** reported 51 findings: 7 Critical, 19 High, 24 Medium and 1 Low. 48 had a fix available. It took about 12 seconds.
- **KEV hits:** none in either tool's output.
- **EPSS:** grype shows it out of the box, with a score and percentile, and sorts its results by a risk score. osv-scanner's JSON report carries no EPSS or KEV data.

The two tools found nearly the same set, but they disagree on severity. Counts alone tell you little. The speed difference is not a like-for-like comparison either: grype inventories every package and file in the directory, while osv-scanner reads lockfiles and queries OSV.dev over the network.

## Adding the missing signal

To get a prioritized list from osv-scanner, I wrote a small Python script. It joins the report with the CISA KEV catalog and FIRST's EPSS scores, converts CVSS vectors to numeric scores, and sorts by KEV, then EPSS, then CVSS.

The result was instructive:

- Only two findings had an EPSS above 10 percent: an older lodash command injection (about 21 percent) and a moment ReDoS (about 10 percent).
- The four Critical findings by CVSS all had low EPSS, at most about 5 percent. Three of them sat around the 45th percentile or below.
- Some "High" CVSS findings are very unlikely to be exploited, while an old jsonwebtoken verification bypass with no CVSS score sat in the 96th EPSS percentile.

Severity is not risk. The top of a CVSS-sorted list and the top of an exploit-likelihood-sorted list were different lists.

## Results on go-playground

- **grype** cataloged 43 packages and reported 2 findings (1 Medium, 1 with no severity). Both had a fix available, and none were in KEV. It took about 2.5 seconds.
- **osv-scanner** reported the same two findings, with the same severity split. It took about 4.6 seconds, so the speed ranking flipped: on this small Go project grype was the faster tool.

The two findings were:

- A memory-exhaustion bug in quic-go's HTTP/3 handling (CVE-2026-40898), fixed in 0.59.1. It appears under both a GitHub and a Go advisory ID, and osv-scanner groups them.
- The `golang.org/x/crypto/openpgp` package, which the Go advisory describes as unmaintained and unsafe by design. It has no CVE and no severity score.

That second finding is the interesting one. EPSS and KEV are keyed by CVE, so a CVE-based prioritization script can't see it at all. The real fix is probably to stop using the package, not to bump a version.

## Takeaways

1. **Counts mislead.** 54 findings sounds alarming. None were in KEV, and only two had a meaningful chance of exploitation.
2. **"Fix available" and KEV are the useful filters.** Almost everything had a fix, so the real question is what to fix first.
3. **Pick the tool for the output you can act on.** Grype prioritizes for you out of the box. osv-scanner gives you the raw findings and fix versions, and you add the prioritization.
4. **Don't skip findings with no CVE.** They fall outside the usual exploit-likelihood signals, so they need a human look.

## What I'm building next

Scanning and prioritizing is only half the job. Someone still has to make the fix.

I've started a small open source project, **grype-remediator**, to automate that step for Go projects. The idea is simple: take a project's `go.mod` plus a simplified grype report, and produce an updated `go.mod` that fixes the findings, as an automatic pull request. The longer-term goal is to explain which CVEs each change fixed.

It's very early. It's a starting point, not a finished tool. If you work with Go, security tooling or CI automation and this sounds useful, feedback and ideas are very welcome, and so are issues and pull requests.

https://github.com/rvsubbu/grype-remediator

#cybersecurity #devsecops #opensource #golang #vulnerabilitymanagement
