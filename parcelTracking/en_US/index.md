---
layout: default
title: Package Tracking Plugin - Documentation
lang: en_US
pluginId: parcelTracking
---

# Overview

This plugin lets you track your packages from major French and international carriers (La Poste, Mondial Relay, Relais Colis, Colis Privé, AliExpress, Shein, Amazon, eBay, FedEx, UPS, etc.) through your [**17Track**](https://www.17track.net/) account.

The free 17Track account lets you track up to **40 packages at once**, with no monthly limit: each archived package frees up a slot. The plugin automatically archives packages 15 days after they are delivered.

Some carriers (Mondial Relay, Colis Privé, etc.) require a **zip code** to provide tracking, which the 17Track account does not allow you to enter. For these carriers, the plugin can also use the [**Ship24**](https://www.ship24.com) API (optional; free for 10 packages per month).

> **Tip**
>
> The **minimum version of Jeedom** required for the plugin to work properly is **version 4.4**
> The plugin is already compatible with **version 4.6** of Jeedom as well as **Debian 12**

# Installation

The plugin installs just like any other plugin on Jeedom, via the Market.

# Setup

## 17track Settings

1. Create a free account at [www.17track.net](https://www.17track.net/), or use your existing account
2. On the plugin's configuration page, enter the **email** and **password** for your 17Track account
3. Click the **Check** button: the plugin will test the connection and display the number of active tracked packages in your account (up to 40)
4. The **list of carriers** comes directly from 17Track. It is updated daily during the daily cron job, and you can refresh it at any time using the dedicated button

## Ship24 settings (optional)

Ship24 is used only for carriers that require a ZIP code (Mondial Relay, Colis Privé, etc.). All other packages are tracked via 17Track.

1. Create a free account at [www.ship24.com](https://www.ship24.com) and activate the free offer in the **Tracking API** tab (10 packages per month, API included)
2. Copy your API key from your [Ship24 dashboard](https://dashboard.ship24.com/) and paste it into the plugin settings
3. Click the **Check** button: the plugin will test the key and display the number of Ship24 packages used this month
4. The **Ship24 carrier list** is automatically loaded when the configuration is saved and then updated daily. The plugin automatically links it to the 17Track carriers. You can update it at any time using the dedicated button

> **Tip**
>
> Only the initial tracking request uses up your Ship24 quota; subsequent updates are free. Once your monthly quota is reached, new packages are automatically tracked via 17Track (without a ZIP code, tracking may be incomplete).

## Optional plugin settings

- **Default Parent Object**: Automatically adds the specified object when creating new packages
- **Equipment retention period after delivery (in days)**: Equipment is automatically removed X days after delivery

## Notification Settings

Enter these settings if you want to be notified whenever there is a new update regarding your packages.

- The first two lines concern sending notifications via a message-type action command

Option: You can customize the message using the following tags: `#name#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#`, and `#url#`

You can test whether it's working properly by sending a test notification
- The last two lines pertain to sending notifications via a scenario

You can use the following tags: `#name#`, `#object#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#`, and `#url#`

Here's how they work: `tracked_name=#name#`, where `tracked_name` is the tag name and `#name#` is the tag value

## Widget settings

4 options:

- No widgets (you'll only receive notifications)
- One widget per package
- A single widget for all packages
- One widget per package + the single widget

Be sure to **save** the configuration.

![Set up parcel tracking](../images/config_parcelTracking.png)

> **Tip**
>
> To make it easier to request remote assistance, we recommend setting the logs to **debug mode**.

# Usage

1. Launch the plugin located in the **Organization** category of the **Plugins** menu
2. Add a package, just like any other device in Jeedom, or directly from the widgets (icon <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">)
3. Enter your package name, tracking number, and, if known, the carrier. To find the carrier, type at least 2 characters in the search field: a list of matching carriers will appear (a pin icon indicates carriers that require an additional parameter)
4. If the carrier requests a ZIP code and a Ship24 key has been entered, the **ZIP Code** field will appear: enter the recipient's ZIP code
5. Before recording, the **Tracking** line tells you which service will be used to track the package (17Track or Ship24) and, for Ship24, the number of packages already used this month
6. Save and then start a **recording** so that the package is tracked, and verify that the action was successful (green notification). The **Current Source** line then indicates the service that is actually tracking the package

> **Tip**
>
> If the carrier requests a parameter other than a ZIP code (last 4 digits of the phone number, shipping date, etc.), or if no Ship24 key is entered, a warning will appear: the package is tracked via 17Track, and tracking may not be successful.

> **Tip**
>
> If, after the first **successful** registration, you need to change the carrier, you can do so using the update button. If you add or change the ZIP code, simply restart the **registration** process: the package will be transferred to Ship24. Please note that sometimes, after an update, the tracking information may not appear immediately. Please wait 1 to 2 hours. After that time, it’s best to delete the package and recreate it **with all parameters updated from the very first registration**

![Eqt Parcel Tracking](../images/eqt_parcelTracking.png)

# Commands

There are currently several commands, which are described below.

> **Tip**
>
> If the command returns "unavailable," it means that the corresponding information is not available in the package tracking system.

## Info

| Command | Description |
|---|---|
| **Package Status** | package status: NotFound (not found), InfoReceived (received), InTransit (in transit), OutForDelivery (out for delivery), AvailableForPickup (available for pickup), DeliveryFailure (delivery failed), Delivered (delivered), Exception, Expired (expired) |
| **Carrier** | name of the primary carrier |
| **Origin** | country of origin of the package |
| **Destination** | country of destination for the package |
| **Stages** | list of all delivery stages |
| **Latest Event** | Date and time of the latest event sent by the carrier. Used for sending notifications |
| **Latest Status** | Latest status sent by the carrier. Used for sending notifications |
| **Delivery Date** | available only after the package has been delivered |
| **Tracking source** | service that tracks the package: 17track or ship24 |

> **Tip**
>
> The **InfoReceived** and **OutForDelivery** statuses are only provided for packages tracked via Ship24. The 17Track account does not report these statuses.

## Action

| Command | Description |
|---|---|
| **Refresh** | updates all package information |

# Dashboard

The plugin includes two custom widgets that display all package information. You can choose either:

- One widget per package: carrier, route, shipping and delivery dates, stages and progress, latest event, and complete history

![widget](../images/widget.png)

- A single widget for all packages, with filters by status (in progress, ready for pickup, issues, delivered)

![global widget](../images/widget_global.png)

- the widgets above running in parallel

On each widget, the tracking service logo (17Track or Ship24) opens its dashboard directly. On the single widget, this logo is also displayed on each package.

In any case, you can delete packages (icon <img src="../images/trash-solid.svg" class="inline-img" width="15" height="15">) or add a new one (icon <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">) directly from the widgets.

> **Please note**
>
> The single widget is visible on the plugin's devices page. Under no circumstances should it be deleted. If it is deleted by mistake, simply force a reinstallation of the plugin (no data will be lost), and it will be recreated.

# Refresh

## Automatic

- Package information is updated **every 10 minutes**
- A daily CRON job archives packages delivered within the last 15 days (17Track and Ship24), deletes packages based on the configured retention period, and updates the carrier lists and 17Track and Ship24 counters

## Manual

You can use the **Refresh** command at any time to update the package information.

# Roadmap & Support

This plugin will evolve over time based on your requests and the capabilities of the 17Track and Ship24 APIs.

> **Tip**
>
> You can submit a feature request by creating an "enhancement" issue on [GitHub](https://github.com/Xav-74/parcelTracking/issues/new).
> Feel free to join the discussion about this plugin on the Jeedom Community!

If a problem occurs, you can create a thread directly in the Community from the plugin’s main page. Relevant information from Jeedom and the plugin is automatically included. Feel free to copy the parcelTracking logs (debug mode) as well to help resolve the issue more quickly!

![Community](../images/community.png)
