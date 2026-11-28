# Silo Contract v1

**Status:** Initial contract, extracted from the reference realization
(FlossWare/silo-python). The contract repository is the architectural
authority; realizations are peers.

## 1. Purpose

Silo answers two questions about a harvested knowledge corpus: "do we
still have everything?" (integrity) and "what exactly is covered?"
(coverage). It is the verification and indexing layer over harvest's
output; it never fetches.

## 2. Integrity baseline

- A baseline SHALL capture, per directory: file count, byte count, and a
  deterministic aggregate hash — computed over sorted relative paths and
  file content, independent of mtime and traversal order. Large directories MAY use a cheaper
  identity hash, provided the choice is recorded in the baseline.
- A baseline run MUST note anomalies (zero-byte files, sockets,
  symlinks, stat failures) rather than aborting on them.
- Baseline output MUST be written atomically (temporary file + rename)
  so a re-run can never truncate an existing baseline.
- Verification compares a fresh baseline against a stored one and
  reports added, removed, and changed entries.

## 3. URL master index

- The URL master SHALL be a JSONL index with exactly one record per
  unique URI, carrying that URI's provenance list (which corpus items
  referenced it).
- Rebuilding MUST merge with any existing master — never replace it.
- The merge key is the canonical URI under the harvest contract's
  canonical URI rule (harvest CONTRACT.md §2.1); provenance lists are
  unioned; entries are never pruned (deleted corpus items keep their
  master rows — coverage history is retained).
- The master MUST be written atomically (temporary file + rename in the
  same directory), like every other silo artifact.
- The master and its seed files MUST be excluded from the corpus scan
  so re-ingesting them can never tag false provenance.
- The master is the authoritative answer to "have we scraped this URI
  already?" before any new harvest launches.

## 4. PDF manifest

- The PDF manifest SHALL record one JSONL line per PDF: path, size,
  sha256, mtime, and a `%PDF` magic check (within a defined leading
  offset window) that detects content masquerading as PDFs, plus a
  `%%EOF` tail check as a truncation heuristic.
- Unreadable files produce `{path, error}` records instead of aborting
  the run. Output is atomic.

## 5. Query surface

A realization MAY expose a read-only query service over its artifacts;
it MUST NOT mutate corpus data through that service.

## 6. Conformance

The key words MUST, MUST NOT, SHALL, and SHALL NOT are to be interpreted
as normative (RFC 2119). A realization conforms when it satisfies all
normative requirements above and its baselines verify a corpus produced
under the harvest contract.
