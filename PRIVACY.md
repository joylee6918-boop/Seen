# Public snapshot and privacy

This publication contains the iOS source tree and two illustrated app icons.
It does not import the former development repository's Git history, branches,
pull requests, releases or user-specific Xcode state.

## Publication boundary

- Generic UI labels replace personal names in source and comments.
- Apple Development Team settings are empty. Bundle IDs and the shared App Group
  use `com.example` placeholders, including both the app and widget readers.
- Cloud configuration is an example only. Real configuration, credentials,
  databases, records, logs, signing files, personal media and handoffs are excluded.
- Published commit author and committer use the repository owner's GitHub handle
  and GitHub noreply address, not a private mailbox.
- The two retained icons are illustrations, not private photos or screenshots.
- The README describes the client that is actually present; it does not claim a
  private backend implementation is included.

## Checks before each publication

1. Start from this public repository, not a private development branch or its
   `.git` directory. Export only reviewed source changes.
2. Review all staged paths and changes, plus every branch/tag being published.
   Check commit author, committer, messages and asset metadata as well as source.
3. Run a credential scanner such as `gitleaks git . --log-opts="--all" --redact`,
   and separately check personal identifiers, deployment addresses, signing
   settings and Xcode user files. Credential scanners do not catch all prose PII.
4. Inspect binary assets visually and check their metadata; exclude real records,
   screenshots, audio and database files rather than trying to mask them.
5. Build the unsigned simulator target after source/configuration changes. This
   does not verify HealthKit, real cloud services, widgets or device signing.
6. Check releases, attachments, PR refs, issues, Pages, wiki and Actions artifacts
   before changing visibility. Deleting a file or force-pushing main does not
   remove every copy from a hosting platform or someone else's clone.

`.gitignore` is preventative, not a history scrubber. If a credential is ever
published, revoke or rotate it first and then handle affected history and caches.
Never publish an audit report containing the original confidential values.

## Runtime limits

Source sanitization does not make users' runtime data public or anonymous. Health
and diary records stay sensitive. Review the optional cloud upload settings,
local credential storage, weather service and backup handling described in the
README before connecting real data. This release is not a claim of a complete
independent security audit or proof that no historical third-party copies exist.
