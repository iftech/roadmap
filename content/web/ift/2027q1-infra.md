---
title: Web Infra
tags:
  - "2027q1"
  - "web"
  - "ift"
draft: false
description: Work with Infra to choose Hetzner or AWS for website images and videos, move logos.co assets out of Git and status.app assets off Cloudinary, and pilot Logos Storage for logos.co assets.
---

`ift-ts:web:ift:2027q1-infra`

## Description

Images and videos for logos.co are kept in Git, so the `logos-web` repository keeps growing. CMS uploads alone take up about 250 MB, and the CMS also depends on a copy on a single VM disk.

Most images and videos for status.app are served from Cloudinary, a centralized third-party service. It is expensive, and its costs have spiked with bandwidth use ([status-im/status-web#941](https://github.com/status-im/status-web/issues/941)).

Work with the Infra team to choose Hetzner or AWS, set up object storage and a CDN, and move the assets in stages. In parallel, run a Logos Storage pilot with the Storage team. The migration does not depend on the pilot's result.

**Coordination**

- **Web** provides the asset requirements, updates the CMS and websites, migrates the files, and checks the result.
- **Infra** advises on the provider, and agrees with Web who creates and maintains the buckets, CDN, domains, and credentials.
- **Storage** advises on the Logos Storage pilot.

## Task List

### Provider decision with Infra

- fully qualified name: `ift-ts:web:ift:2027q1-infra:provider-decision`
- owner: Jinho
- status: not started
- start-date: 2027/01/01
- end-date: 2027/01/15

#### Description

Compare Hetzner and AWS with Infra on cost, CDN and custom domain support, access control, and maintenance effort. Both need to work with the CMS through an S3-compatible API. For Hetzner, agree which CDN would sit in front of the storage.

#### Deliverables

- Expected storage size, traffic, and file types for both websites shared with Infra.
- Chosen provider and CDN, with the reasons and the Web and Infra responsibilities documented.

### Storage and CDN setup with Infra

- fully qualified name: `ift-ts:web:ift:2027q1-infra:storage-cdn-setup`
- owner: Jinho
- status: not started
- start-date: 2027/01/18
- end-date: 2027/01/29

#### Description

Set up the chosen storage and CDN with Infra and test them on staging before moving production files.

#### Deliverables

- Separate buckets for `logos-web` and `status-web`, each served over HTTPS through a CDN domain.
- Credentials that can only access the resources the Web team needs, stored through Infra's usual process.
- Agreed backup, cache, and cost monitoring settings.
- A test image and video uploaded from the CMS and loaded on a staging page.

### Logos website media migration

- fully qualified name: `ift-ts:web:ift:2027q1-infra:logos-web-media-migration`
- owner: Jinho
- status: not started
- start-date: 2027/02/01
- end-date: 2027/02/26

#### Description

Switch CMS uploads from Git and the VM disk to the new storage, then move the existing files. Reducing the existing Git history is out of scope. [logos-co/logos-web#528](https://github.com/logos-co/logos-web/issues/528)

#### Deliverables

- New CMS uploads saved to the bucket and no longer committed to the repository.
- Existing uploads moved to the bucket, with content references updated to CDN URLs.
- The uploads folder and CMS uploads volume removed after the migrated files are verified on logos.co.
- Updated CMS and website deployment docs.

### Status website media migration

- fully qualified name: `ift-ts:web:ift:2027q1-infra:status-web-media-migration`
- owner: Jinho
- status: not started
- start-date: 2027/03/01
- end-date: 2027/03/31

#### Description

Move status.app images and videos from Cloudinary to the new storage and CDN, starting with the ones that use the most bandwidth. Cloudinary also resizes and compresses these files on request, so the new setup needs a replacement for that.

#### Deliverables

- A `status-web` issue listing the files in scope, the migration steps, and how images and videos will be resized and compressed.
- Selected files served from the new CDN instead of Cloudinary.

### Logos Storage pilot

- fully qualified name: `ift-ts:web:ift:2027q1-infra:logos-storage-pilot`
- owner: Jinho
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Test serving a small set of logos.co assets from Logos Storage to regular browsers over HTTPS, using our own infrastructure. The pilot puts Logos technology to use on our own website and gives the Web team hands-on experience with it. Images have already been uploaded to a local node and retrieved by CID. The Storage team advises that small files currently have high lookup latency and that a longer-term approach would need a way to package website assets. [Storage team discussion](https://discord.com/channels/973324189794697286/1584629805444497460/1584630678635413534)

#### Deliverables

- Pilot goal, asset types, and serving approach agreed with the Storage team.
- A test page on a non-production site that loads the selected assets over HTTPS.
- A short report covering the setup steps, lessons learned, load times compared with the CDN, and a recommendation on next steps.
