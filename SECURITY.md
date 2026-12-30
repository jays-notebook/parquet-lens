# Parquet Lens Security Policy

## Supported versions

Security fixes target the [latest stable release](https://github.com/jays-notebook/parquet-lens/releases/latest)
of Parquet Lens for Windows and macOS. If you use an older version, upgrade to
receive fixes. Backports to older releases are not guaranteed.

## Reporting a vulnerability

**Keep vulnerability details out of public issues and pull requests.**

1. Check [Security and quality](https://github.com/jays-notebook/parquet-lens/security)
   for **Report a vulnerability**. If available, use it to send a private report.
2. If the button is missing, [request a private contact](https://github.com/jays-notebook/parquet-lens/issues/new?title=Request%20for%20a%20private%20security%20contact&body=How%20can%20I%20contact%20the%20maintainer%20privately%3F).
   This opens a **public** issue form. Submit only the prefilled request and
   wait for the maintainer to provide a private channel.

## What to include in a private report

- A short summary of the impact, such as unintended file access through a
  query or exposure of saved S3 credentials.
- The Parquet Lens version and your operating system version.
- Whether you opened a local file or used S3-compatible storage such as MinIO.
- Steps to reproduce the issue, including the expected and observed behavior.
  A minimal SQL query or a script that generates a synthetic Parquet file can
  help.

Remove credentials, tokens, signed URLs, and private endpoint or bucket names
from logs and screenshots. Never send production data or real access keys.

Please coordinate disclosure with the maintainer so affected users have time
to install a fix before technical details become public.
