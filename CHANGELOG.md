# Changelog

All notable changes to `n8n-nodes-sociahive` are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0] - 2026-12-28

- Post > Create: **Post Type** (feed post, reel or story) for Facebook and Instagram accounts.
- New resource **Facebook Post**: Get Many, Update and Delete.

## [0.3.0] - 2026-12-28

### Added

- YouTube Video: Get Many, Update and Add to Playlist, for any video of a connected channel.
- Post > Create: a **Cover URL** on each video, used as its cover on YouTube, Facebook, Instagram and Pinterest.

## [0.2.1] - 2026-10-20

### Changed

- Published through npm trusted publishing, with provenance. No changes to the node.

## [0.2.0] - 2026-10-20

First release.

- Credentials: API key sent as `X-API-Key`; base URL defaults to `https://www.sociahive.com/api/v1`; the credential test reads your connected accounts.
- Account: Get Many.
- Post: Create (save as draft, publish now or schedule, with images and videos), Get, Get Many.
- Media: Upload From URL.
- Flow: Get Many, Get, Activate, Deactivate, Get Stats.
- Analytics: Get Overview.
- Trigger: Post Published, Post Failed, Post Review Decision (a client approved a post, asked for changes or commented), Post Plug Fired, Automation Started and Automation Error. Every delivery's `X-SociaHive-Signature` is checked against the subscription's signing secret.
- Built with `@n8n/node-cli` and published from GitHub Actions with npm provenance.
