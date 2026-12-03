# Domain Reference Library and Refresh Policy

**Status:** Design specification. References must be individually verified for current version, license, and applicability before use.

## Reference record
Reference ID; domain; title; publisher/maintainer; canonical URI; document/version; publication/update date; retrieval date; license/terms; source class; scope; known limitations; checksum where stored; sensitivity; freshness window; superseded-by reference.

## Preferred source hierarchy
1. Official standards, specifications, legislation, and primary vendor documentation.
2. Peer-reviewed research and original technical papers.
3. Official security advisories, vulnerability databases, and recognized incident-response guidance.
4. Maintained project documentation and release notes.
5. Reputable technical books and structured courses.
6. Community discussions as supporting context, never sole authority for high-impact claims.

## Domain collections
- Cybersecurity: NIST publications, CISA advisories/KEV, MITRE ATT&CK, CWE/CVE, OWASP standards, vendor security baselines.
- Software engineering: language/runtime official docs, standards/RFCs, database docs, testing/build tool docs, secure coding standards.
- AI/ML: framework documentation, model cards, dataset cards, evaluation papers, AI risk/evaluation standards.
- Cloud/systems: OS/vendor documentation, networking standards, CNCF project docs, OpenTelemetry specifications, backup/recovery guidance.
- Business: official statistical agencies, regulatory sources, company filings, primary market research, customer evidence with consent.
- Research/science: Crossref/OpenAlex metadata, journal/publisher primary articles, preprints labeled as such, research-method standards.

## Refresh policy
Security advisories and rapidly changing provider/API documentation: event-driven and frequent review. Tool docs and model cards: on version change and scheduled review. Standards and books: review on new edition or material revision. Market and regulatory sources: date-specific refresh before consequential analysis. Stale sources remain available as history but are labeled stale.

## Governance
No citation is accepted solely because it appears in a generated answer. Verify title, author/publisher, version/date, locator, and claim support. Preserve contradictory sources and uncertainty. Respect licenses and access restrictions; do not scrape or redistribute restricted content.
