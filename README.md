# verifiers-signing
Calls the stake attestation builder's signing workflow for the Verifiers sites. Holds those callers and nothing else:

- `stake-attestation-site-build.yml`: verifiers.verdikta.org.
- `stake-attestation-site-build-v2.yml`: test.verifiers.verdikta.org, the v2 test site.

Each is `stake-attestation/builder/caller/stake-attestation-site-build.yml` from verdikta-applications with every
`BUILDER_COMMIT` replaced by the commit it runs.
