# Security Policy

## Scope

This repository is a public overview of the LENS project. It should not contain private research records, credentials, personal information, or sensitive datasets.

## Reporting a security issue

Do not post credentials, tokens, private information, or details that could expose a security weakness in a public issue or discussion.

For a vulnerability affecting this repository or its associated infrastructure, use GitHub's private vulnerability reporting feature if it is enabled. If it is unavailable, contact the repository owner privately before sharing technical details.

## If a secret is committed

1. Revoke or rotate the credential immediately with the service that issued it.
2. Remove it from the working directory and prevent it from being committed again.
3. Check repository history and logs for exposure.
4. Remember that deleting a secret in a later commit does not remove it from earlier Git history.

Deleting an exposed file is not a substitute for revoking an exposed credential.
