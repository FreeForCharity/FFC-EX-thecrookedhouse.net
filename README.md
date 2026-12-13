# FFC-EX-thecrookedhouse.net

This repository contains the static website for The Crooked House project at Homecoming Park.

> 👀 **Looking for what's happening?** See **[PROJECT.md](PROJECT.md)** — the live status dashboard, what just shipped, what's next, and how the owner can get involved.

## Manage this site

The "Manage this site" link in the website footer points here. Anyone on the charity's team who
wants to change the website starts with this section.

### Site owners: the charity's staff and board

You decide what the site says. You do not need to know any code. You describe a change in plain
English to an AI assistant, check the preview, and approve it.

1. **Get access.** Create a free GitHub account with two-factor sign-in turned on, then ask FFC
   to add you to this repository. Then
   [accept the repository invitation](https://ffcadmin.org/site-owner/accept-invitation/).
2. **Set up your AI assistant once.** Follow
   [Edit your charity's website](https://ffcadmin.org/site-owner/). It covers the one-time AI assistant and GitHub
   setup. When it asks which repository to use, give it `FreeForCharity/FFC-EX-thecrookedhouse.net`.
3. **Take the training.** [Site owner training](https://ffcadmin.org/site-owner/training/) covers making a first edit,
   previewing it and publishing it safely.
4. **Look up common changes.** The [common edits cookbook](https://ffcadmin.org/site-owner/common-edits/) shows how to update
   contact details, add an event, or swap a photo.

The optional FFC helper skills give your assistant FFC's rules and steps:

- Claude: <https://github.com/FreeForCharity/FFC-IN-Claude-Plugins>
- Gemini: <https://github.com/FreeForCharity/FFC-IN-Gemini-Gems/releases/download/latest/free-for-charity-helper.zip>

### Site managers: volunteers who make larger changes

You work in this repository directly, with an AI coding assistant or by hand.

- [Web developer training](https://ffcadmin.org/training/web-developer/)
- [Developer environment setup](https://ffcadmin.org/developer-environment-setup/), with separate guides for each AI coding
  tool
- [All FFC guides](https://ffcadmin.org/guides/)

### Getting help

The help section of [Edit your charity's website](https://ffcadmin.org/site-owner/) explains how to reach FFC,
including by text message. Please don't post personal details in GitHub issues; this repository
is public.

## About

The Crooked House is a sculpture by Benjamin Fehl, preserving the façade of a historic house in Milesburg in concrete as a permanent art installation at Homecoming Park.

## Repository

- **Repository URL**: [https://github.com/FreeForCharity/FFC-EX-thecrookedhouse.net](https://github.com/FreeForCharity/FFC-EX-thecrookedhouse.net)
- **Organization**: FreeForCharity
- **Website**: [https://thecrookedhouse.net](https://thecrookedhouse.net)

## Development

This is a static HTML website hosted on GitHub Pages.

### Deployment

The site is automatically deployed to GitHub Pages via GitHub Actions when changes are pushed to the `main` branch.

See `.github/workflows/static.yml` for deployment configuration.

## Structure

- `index.html` - Main homepage
- `cookie-policy.html` - Cookie policy page
- `cookie-consent.js` - Cookie consent management system
- `cookie-consent.css` - Cookie consent styling
- `become-a-friend/` - Information about becoming a Friend of The Crooked House
- `donors/` - Donor information and recognition
- `press/` - Press and media information
- `.github/workflows/` - GitHub Actions workflows for deployment and security

## Features

### Cookie Consent Management

The website includes a GDPR-compliant cookie consent system that:

- Allows users to accept, decline, or customize cookie preferences
- Supports necessary, functional, analytics, and marketing cookies
- Provides conditional loading of third-party scripts based on user consent
- Stores preferences in localStorage for 12 months
- Includes a detailed cookie policy page

**Third-party services** (loaded only with user consent):

- Google Analytics (analytics)
- Microsoft Clarity (analytics)
- Meta Pixel (marketing)

### Security

- CodeQL security scanning
- Static site deployment via GitHub Pages
- See [SECURITY.md](SECURITY.md) for security policies

## Privacy

For information about cookies and privacy, see:

- [Cookie Policy](https://thecrookedhouse.net/cookie-policy.html)

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting changes.

See also [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community guidelines.

## License

All content is copyright The Crooked House project and FreeForCharity.
