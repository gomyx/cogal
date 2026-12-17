# cogal design notes

These design notes explain why cogal keeps its issuer fix report sorted, small and free of runtime dependencies.

Covers issuer fix for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Wildcards cover exactly one label, not sub-subdomains, so this case is handled explicitly.
