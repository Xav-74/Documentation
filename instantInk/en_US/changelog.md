---
layout: default
title: HP instantInk Plugin - Changelog
lang: en_US
pluginId: instantInk
---

# Important—please read!

**Below are the release notes, additions, and fixes for each version of the plugin**

**Note**: If an update is not listed here, it is because it contains only minor changes of the type documentation updates or minor bug fixes.


# 2026-12-19 [+]

Corrections:
 - Widget: error with the getHistory command


# 2026-12-19 [+]

What's New:
 - Minor adjustments to the widget


# 2026-12-13 [+]

What's New:
 - New widget design


# 2026-09-21 [+]

Release of the stable version from beta 2026-08-28 - First stable version of the plugin!

Please note: The minimum required version of Jeedom is v4.4, and Debian 11 is required!


# 2026-08-28 [~]

The following corrections:
 - Setting the "expired shellSessionId" log entry to ERROR mode for notification in the Jeedom message center
 - Pre-removal of tokens when refreshing the shellSessionId


# 2026-06-07 [~]

First version of the HP instantInk plugin (instantInk)
 - Sign in to your HP Smart account via API (cloud)
 - Local connection to the printer (if supported)
 - Retrieving plan information: plan period, number of pages included in the plan, number of pages carried over, number of additional pages, plan price, price for pages outside the plan, 12-month history
 - Checking the ink levels of the black, cyan, magenta, and yellow cartridges
 - Custom widget
