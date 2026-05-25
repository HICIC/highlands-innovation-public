# Publication Boundaries

## Public Repository Boundary

This repository may contain only approved public-facing governance documents, rendered public outputs, public publication metadata, and public portal materials.

It must not contain private operational records or material that would expose unresolved governance work.

## Private Operational Boundary

The private operational repository remains the controlled source for:

- governance state;
- intake records;
- review queues;
- approval evidence;
- internal manifests;
- validators;
- restricted records;
- unresolved governance ambiguity;
- publication gating decisions.

## Source Of Truth

The public repository is never source-of-truth. Canonical source references in public manifests point back to the controlled operational source by repository, path, version, commit, and approval reference when a publication is approved.

## Exclusion Rule

If a file is needed to prove approval but contains internal review detail, it must remain in the operational repository and be referenced only through a publication-safe approval reference.
