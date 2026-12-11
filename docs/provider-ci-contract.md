# Provider CI contract

Until the IaC Pipeline API is published, OCI Resource Manager, OTF and Terrakube must bootstrap the core from the full commit SHA recorded in their `.github/iac-core.sha` file. Maven CI and security scans must use the same lock. Never silently fall back to a branch. For coordinated changes, validate the core candidate first, then update each provider lock and compatible BOM in the same PR. After merging the core, use a reachable validated core commit. Once published, migrate all providers to an immutable released Maven version and remove the bootstrap together.
