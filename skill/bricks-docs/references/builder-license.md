# License, updates, and your account

Source: https://academy.bricksbuilder.io/builder/license/license-and-updates/

*Update Bricks safely, manage your license and sites, and understand staging and local URLs.*

For first-time installation and activation, follow [Installation and setup](https://academy.bricksbuilder.io/getting-started/installation-setup/).

This article covers **automatic updates**, **staging and safe updates**, **which URLs count toward your license**, and **managing activations** in your Bricks account.

## Define the license key in wp-config.php {#constant}

Starting with Bricks 2.4, you can define your Bricks license key as a PHP constant in `wp-config.php`:

```php
define( 'BRICKS_LICENSE_KEY', 'your-license-key' );
```

Add the constant above the line that says `/* That's all, stop editing! Happy publishing. */`.

Use this when you manage WordPress sites from a blueprint, clone sites for development, or prefer to keep the raw license key out of the WordPress options table.

When `BRICKS_LICENSE_KEY` is defined, Bricks uses it as the active license key. The license screen at **Bricks > License** shows that the key is defined by the constant and provides a **Re-validate license** button.

If a license key is also saved in the database, Bricks keeps using `BRICKS_LICENSE_KEY` while the constant is active. The license screen shows a notice and a **Remove saved database key** button. This removes the local `bricks_license_key` option only. It does not remotely deactivate the license.

To use a different key, update the constant value and re-validate the license. To return to a database-stored key, remove the constant and activate the license from **Bricks > License**.

## How to update Bricks {#how-to-update}

If you have activated your Bricks license key on your site, you'll automatically receive update notifications in your WordPress dashboard. You can then perform the update to the latest version of Bricks with one click from your WordPress dashboard.

![](https://academy.bricksbuilder.io/assets/bricks-wp-dashboard-how-to-update.png)

For a manual update, open [Downloads](https://my.bricksbuilder.io/#/downloads) in your Bricks account and download the latest ZIP file. To download an older release, go to **Previous versions** and click **Download ZIP** next to the version you need.

When a **Testing release** is available, you’ll find it under **Additional downloads**. Install it only on a test site.

### Test on staging & read the changelog

We recommend to perform updating a mission-critical software like Bricks first on a staging server. Especially if your website is live, receives a lot of traffic, you are running marketing campaigns, offers, etc. Once you confirmed that everything is working as expected you can update your live site.

Every noticeable host offers, mostly free of charge, an easy one-click staging solution. Please reach out to your host if you are not sure how this works.

Every update is accompanied by an in-depth release changelog. Please take the time to go over it at [https://bricksbuilder.io/changelog/](https://bricksbuilder.io/changelog/) before you perform the update.

This way you know exactly what changed, if any adjustments or steps need to be performed on your end, which new features are available, and so on.

### Local, staging & intranet installations don't count against your license limit {#local}

These rules are enforced by the Bricks account/licensing service. During license activation, validation, and update checks, the Bricks theme sends the current site/license data, including the site URL/domain and Bricks version, to the licensing service. The service then decides whether a URL counts toward your license limit.

On [Activated sites](https://my.bricksbuilder.io/#/sites), Bricks labels each site **Live**, **Staging**, or **Local**. Only active live sites use a license slot.

Bricks checks the hostname only. It matches complete parts of the hostname separated by dots and ignores the URL path. For example, `staging.yoursite.com` qualifies as staging, but `example.com/staging` does not.

**Local URLs:**

- `192.168.x.x` (IP addresses only)
- `127.0.0.1`
- `localhost` and its subdomains, such as `shop.localhost`. A domain like `mylocalhost.com` does not qualify.
- `.local` (top-level domain)
- `ddev.site` and its subdomains (e.g. `shop.ddev.site`)
- `.test` (top-level domain)
- `.wip` (top-level domain)

<span id="staging"></span>

**Staging URLs:**

- `dev`, `test`, or `stage` as a complete subdomain label, as in `dev.yoursite.com`, `test.yoursite.com`, or `stage.yoursite.com`. A domain like `mydev.com` does not qualify.
- `staging` as a complete label anywhere in the hostname, as in `shop.staging.yoursite.com`
- Numbered copies of `dev`, `test`, `stage`, and `staging`, as many hosts create them: the label followed by one to three digits, with or without a hyphen, as in `staging2.yoursite.com`, `staging-2.yoursite.com`, `dev3.yoursite.com`, or `test-1.yoursite.com`. The numbered label must be a subdomain of your domain, so `dev2.com` does not qualify. Other text after the label does not qualify either: `staging-shop.yoursite.com`, `staging2024.yoursite.com`, and `devops.yoursite.com` count as live sites.
- BlogVault: `.wpstage.net`
- Cloudways: `.cloudwaysapps.com` & `.cloudwayssites.com`
- DreamHost / DreamPress: `.stage.site`, `.dream.press`, and subdomains of `dreamhosters.com`
- Flywheel: `.mysites.io` & `.flywheelsites.com`
- GoDaddy: `.myftpupload.com`
- Hostinger: `.hostingersite.com`
- InstaWP: `.instawp.site` & `.instawp.xyz` & `instawp.com` & `.instawp.co` & `.instawp.link`
- Kinsta: `.kinsta.cloud`
- Lando Pantheon: `.lndo.site`
- Nexcess: `.nxcli.net` & `.nxcli.io`
- Pantheon: `.pantheonsite.io`
- Plesk: `.plesk.page`
- Pressable: `.mystagingwebsite.com`
- Raidboxes: `.myrdbx.io`
- Rocket.net: `.onrocket.site` & `.wpdns.site`
- Runcloud: `.temp-site.link`
- SiteGround: `.sg-host.com`
- SpinupWP: `.spinupwp.site`
- TasteWP: `.tastewp.com`
- WP Engine: `.wpenginepowered.com` & `.wpengine.com`
- WP Stagecoach: `.wpstagecoach.com` & `.wpsc.site`
- wp-space.de: `.wpspace.partners`
- xCloud: `1wp.site`, `.wp1.site`, `wp1.sh`, `wp1.host`
- ZipWP: `.zipwp.link`

<span id="intranet"></span>

**Intranet (top-level domains):**

- `.intranet`
- `.internal`
- `.private`
- `.corp`
- `.home`
- `.lan`

**With a Bricks Starter license (1 active site limit), you can build your site locally with Bricks & use your Starter license on your live site simultaneously.**

To use your license on another site, deactivate it in your WordPress dashboard under **Bricks > License**, then activate it on the new site.

On [Activated sites](https://my.bricksbuilder.io/#/sites), both **Manage > Remove** and **Manage > Block** free up the slot used by an active live site.

- **Remove** takes the site off the list. If the key is still entered on the site, it can reappear at its next license check.
- **Block** prevents the domain from activating again with that license. Removing a blocked site from the list leaves the block in place.

To restore access, choose **Manage > Unblock**. If you’ve reached your live site limit, free up a slot before unblocking a live site. See [Restrict License Key Usage](https://academy.bricksbuilder.io/builder/license/restrict-license-key-usage/).

We monitor any potential misusage (attempts to avoid purchasing a sufficient plan) and reserve the right to limit further license activations.

---

# Restrict License Key Usage

Source: https://academy.bricksbuilder.io/builder/license/restrict-license-key-usage/

*Restrict where a Bricks license key can be used so updates stay available only on approved production, staging, or local sites.*

By default, you can activate your key on any site running Bricks, subject to your [license limit](https://bricksbuilder.io/pricing/). You can set separate activation rules for each license that supports them.

## Set activation rules

1. Open [Licenses](https://my.bricksbuilder.io/#/licenses) in your Bricks account.
2. Open the license card and select **Activation rules**. This tab appears only if the license supports activation rules.
3. Enter the [site address](#using-the-correct-site-url) in the appropriate list and click **Add**.

- **Whitelist – Only these sites can activate** limits activation to the sites you add. Leave the whitelist empty to allow any site that isn’t blacklisted.
- **Blacklist – These sites can't activate** prevents the listed sites from activating this license.

If a site appears on both lists, the blacklist takes precedence.

Enter each site separately. Wildcards (`*`) aren’t supported. To remove an entry, click the **×** next to its address.

![](https://academy.bricksbuilder.io/assets/bricks-account-sites-whitelist-blacklist-urls.png)

## Block an activated site

On [Activated sites](https://my.bricksbuilder.io/#/sites), choose **Manage > Block** to add the domain to that license’s blacklist. Blocking an active live site frees up its license slot. Bricks keeps running and visitors can still view the site, but the builder and updates are disabled.

Choose **Manage > Unblock** to restore access. If there aren’t enough free slots for the live sites on that domain, free up the required slots and try again.

**Manage > Remove** takes a site off the list and frees any slot it used. If the key is still entered on an unblocked site, the site can reappear at its next license check.

Removing a blocked site leaves the domain on the blacklist. If you’ve already removed the site, open **Licenses**, select the license, and remove the domain from the blacklist under **Activation rules**.

You may see a notice on [Activated sites](https://my.bricksbuilder.io/#/sites) that sites on licenses from the previous store can’t be blocked or removed there yet.

## Using the correct site URL

In your WordPress dashboard, go to **Settings > General** and copy **Site Address (URL)**.

By default, activation rules ignore the protocol, the `www.` prefix, and the path. For example, blocking `https://www.example.com/shop` also blocks `https://example.com` and any other installation on that host using the same license. A subdomain such as `shop.example.com` needs its own entry.

For some older licenses, Bricks checks the full URL, including `http://` or `https://` and the path. The **Activation rules** tab tells you when this applies.

![](https://academy.bricksbuilder.io/assets/bricks-account-whitelist-site-address.png)

If you don't have access to the backend of the site, use the home page URL of the site, but without any trailing slash at the end.
