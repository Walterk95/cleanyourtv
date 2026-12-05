# Permanent repository guidance — cleanyourtv

Read README.md and CONTRIBUTING.md before making changes. Preserve device compatibility, documented recovery procedures and the small launcher size target.

## Resource-conscious CI and delivery (2026-12-05)

- Group related edits and review fixes, run local checks before publishing, reuse compatible branches/PRs. Prefer targeted tests during development; validate the exact final merge content with the required full checks. No paid services, secret changes, resource or data deletion, or merges without the applicable authorization. Stop repeated attempts when a quota is reached.
- This is a public Android/Python tools project, not a Vercel/Neon/Supabase/Cloudflare application. Do not add hosting, databases or deployments merely to test it. Standard public GitHub-hosted CI is not comparable to the private repository Actions allowance; avoid waste nonetheless.
- CI: cancel obsolete PR runs, cache Python dependencies by requirements file, keep Gradle caching and JDK/Android SDK compatibility. Retain list, README table and shell helper tests, strict mode on main, Android unit tests, lint, release APK build and size under 400 KiB. Markdown and device examples are validated inputs; do not blanket-skip documentation. Do not remove post-merge checks without evidence of exact tree equivalence and branch protections.
- Use fictitious test fixtures; do not perform device changes or irreversible operations as part of CI. Preserve recovery instructions and security checks. If real-device validation is necessary, obtain applicable authorization and verify only the target device.
- Record SHA, tests actually run and intentionally omitted, measured/estimated savings, blockers and independent review. No release without successful required checks.
