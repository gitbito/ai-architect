# Bito AI Architect — License

Copyright (c) 2026 Bito Inc. All rights reserved.

This repository, the installer and upgrade scripts, and the packages published in its Releases, including the Docker Compose files, the Helm chart, the Kustomize package, the `bitoarch` CLI and the plugins they contain (together, the "Package"), are proprietary software of Bito Inc. ("Bito"). The Package is licensed, not sold.

## 1. Who may use the Package

You may use the Package in one of these ways:

1. **Personal or team deployment.** For up to five developers, with your own LLM provider keys, as the README describes, under Bito's [Terms of Use](https://bito.ai/terms-of-use/).
2. **Under an agreement with Bito.** With a current Bito Enterprise Plan subscription or another written agreement with Bito for self-hosted AI Architect (the "Agreement"). This is required for more than five developers, for Bito-hosted LLM access, and to use AI Architect with Bito AI Code Review Agent.

If the Agreement has terms that differ from this file, the Agreement applies.

## 2. What you may do

For your organization's internal use, you may:

1. Download the Package and install it on infrastructure that you own or control.
2. Copy and change the configuration files, the Helm values, the example overlays and patches, and write your own overlay, to set up and run your installation (your "Configuration").
3. Keep the Package and your Configuration in your private repositories, and make copies for backup, testing and disaster recovery.
4. Let your employees and contractors do these things on your behalf. You are responsible for what they do.

## 3. What you may not do

Unless Bito agrees in writing, you may not:

1. Give, sell, rent, publish or sublicense the Package, or a changed copy of it, to anyone outside your organization.
2. Change the Package's scripts, Helm chart, Kustomize base (`base/`) or components (`components/`), except as its documentation describes.
3. Reverse engineer, decompile or disassemble the Bito container images, except where the law allows it despite this limit.
4. Change, copy or share license keys, remove, disable or work around the license checks, or use the Package for more developers than your license allows.
5. Remove or change copyright, license or trademark notices.
6. Use the Package to build a product that competes with Bito.

## 4. Your Configuration and your data

Your Configuration settings, your code and the data you process with the Package, including the indexes it builds from your repositories, belong to you. Bito keeps all rights in the Package and in the license keys it issues.

## 5. Documentation

Anyone may read the documentation in this repository (`README.md` and `docs/`). You may copy it within your organization to install and run the Package.

## 6. Third-party software

The Package uses third-party open-source software, which stays under its own license. See [COPYRIGHT.txt](COPYRIGHT.txt). Nothing in this file limits your rights under those licenses.

## 7. End of the license

This license ends when your right to use the Package under section 1 ends, or if you break this license and do not fix the breach within 30 days after Bito tells you. When it ends, stop using the Package and delete your copies, except for copies the law requires you to keep.

## 8. No warranty and limit of liability

Except as the Agreement states, the Package is provided "AS IS", without warranty of any kind, express or implied, including the warranties of merchantability, fitness for a particular purpose and non-infringement. Except as the Agreement states, Bito is not liable for any claim, damages or other liability arising from the Package or its use.

## 9. Contact

Questions about this license: [support@bito.ai](mailto:support@bito.ai).
