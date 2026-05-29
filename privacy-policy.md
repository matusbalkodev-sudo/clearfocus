# Privacy Policy — Clear Focus

*Last updated: May 29, 2026*

## Overview

Clear Focus is a browser extension that helps users build healthier browsing habits through time tracking and intentional friction. **It does not collect, transmit, or share any personal data with the developer or any third party.**

## What data is stored

The extension stores the following data locally on your device:

- Daily time spent on tracked websites (YouTube and user-added sites)
- Video IDs of watched videos (used by the feed limiter to count unique videos)
- User preferences and settings (time limits, active days, profiles, theme)
- Achievement and streak progress
- Weekly goal state and reflection entries

## Where data is stored

All data is stored exclusively on your device using Chrome's built-in storage API (`chrome.storage.local`). No data is sent to any external server, database, or cloud service.

## Third-party services

None. The extension makes no network requests and contains no analytics, telemetry, advertising, or tracking of any kind.

## Permissions used

| Permission | Purpose |
|------------|---------|
| `storage` | Save settings and usage data locally on your device |
| `alarms` | Schedule daily resets, weekly reports, and timer expirations |
| `tabs` | Detect active tab to start/stop time tracking |
| `notifications` | Deliver local usage reports and digest summaries |
| `scripting` | Inject content scripts into user-added custom sites |
| `host_permissions` (youtube.com) | Run the extension on YouTube pages |
| `optional_host_permissions` | Requested only when user adds a custom site to track |

## Data sharing

Your data is never shared with:
- The developer
- Third-party services
- Advertisers
- Analytics providers
- Any external server

## Data deletion

- Uninstalling the extension automatically removes all stored data.
- You can reset your data at any time from within the extension.

## Children's privacy

The extension does not knowingly collect any data from children under 13. Since no data leaves the device, no age-related data processing occurs.

## Changes to this policy

If this privacy policy is updated, the changes will be reflected on this page with an updated date.

## Contact

If you have questions about this privacy policy, contact me at:

**Email:** matus.balko.dev@gmail.com
