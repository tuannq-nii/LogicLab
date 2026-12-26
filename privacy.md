---
title: Privacy Policy
layout: default
permalink: /privacy/
---

# LogicLab – Privacy Policy

**Last updated:** December 27, 2026

## 1. About LogicLab

LogicLab is a personal academic research project maintained by Nguyen Quoc Tuan. Its Google Drive integration supports the management and synchronization of research data, experimental artifacts, source files, checkpoints, and results across authorized research computing environments.

Website: [LogicLab](https://portal.nqtuan0192.me/LogicLab)

## 2. Google account and Drive data

LogicLab uses the Google Drive API through rclone. When the account owner authorizes the integration, it may access:

- Google Drive files and folders, including their contents and metadata (such as file names, sizes, modification times, and folder structure).
- Account information returned as part of authorization, where needed to identify the authorized account.
- OAuth access and refresh tokens required to maintain the connection.

The integration may request permission to read, create, update, move, and delete Drive files. This broad permission supports file synchronization operations; access is intended to be limited in practice to the files and folders selected by the account owner.

## 3. How data is used

Google Drive data is used to provide the requested research file management features, including:

- Uploading, downloading, and synchronizing research files.
- Backing up datasets, experimental outputs, checkpoints, and logs.
- Restoring research data across computing environments.
- Comparing files and verifying transfer integrity.

LogicLab does not use Google user data for advertising, sell it, or use it to train or improve generalized AI or machine learning models.

## 4. Storage, processing, and sharing

Files may remain in the owner's Google Drive account and may also be copied to computing environments explicitly selected by the owner, such as local research servers, Google Colab, or authorized high-performance computing systems. The providers of these environments may process or store the data under their own service terms and privacy policies.

The integration is intended for the account owner's research use. It does not independently make files public or share Google user data with unrelated third parties. When the owner explicitly transfers or shares research files, those operations are performed according to the destination and permissions selected by the owner.

## 5. Credential handling and data security

OAuth credentials and tokens are intended to be stored in access-restricted rclone configuration files or other credential storage controlled by the account owner. They should not be published in source repositories or shared with unauthorized parties.

Access to downloaded data is controlled by the permissions and security settings of the selected computing environment. The account owner is responsible for protecting these environments and removing credentials from temporary or shared systems when they are no longer needed.

## 6. Data retention, deletion, and revocation

Research files are retained in Google Drive or the selected local and remote storage locations until the owner removes them or the relevant computing environment expires.

The account owner can delete synchronized files from the applicable storage locations and remove the integration's local configuration. To revoke access to Google Drive, the owner can remove LogicLab's connection through [Google Account Connections](https://myaccount.google.com/connections).

Revoking OAuth access prevents subsequent authorized access but does not automatically delete copies of data already downloaded to other computing environments.

## 7. Google API Services User Data Policy

LogicLab's use and transfer of information received from Google APIs is intended to comply with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.

## 8. Changes to this policy

This policy may be updated when LogicLab's data access or processing practices change. Material changes to the use of Google user data will be disclosed and any additional consent required by Google will be obtained before the new use begins.

## 9. Contact

For privacy or Google Drive integration questions, contact the LogicLab maintainer:

**Nguyen Quoc Tuan**  
**Email:** [Insert a public contact email before publishing]
