# Installation and setup

Source: https://academy.bricksbuilder.io/getting-started/installation-setup/

*Install Bricks, activate the theme, configure the basic WordPress setup, and prepare your site for the rest of the Academy walkthrough.*

https://youtu.be/sUgx3lg6Jko

Let's get Bricks installed on your WordPress site.

Before you install, confirm your host meets [Bricks requirements](https://academy.bricksbuilder.io/builder/setup/requirements/) (PHP, database, memory, upload size, and a modern browser). Most hosting does; use that article if you need to raise limits or troubleshoot.

## Install the Bricks theme

Installing Bricks works exactly like any other WordPress theme.

### Download Bricks

Log in to [my.bricksbuilder.io](https://my.bricksbuilder.io/), open [Downloads](https://my.bricksbuilder.io/#/downloads), and download the latest version of Bricks as a ZIP file. You need an eligible active license to download Bricks.

On the same page, find the child theme under **Additional downloads**. For an older release, select **Download ZIP** next to the version you need under **Previous versions**.

![](https://academy.bricksbuilder.io/assets/download-bricks.png)

### Upload to WordPress

> **Theme, not plugin**
>
> Install Bricks as a **theme** (**Appearance > Themes > Upload**), not under **Plugins**. Uploading the ZIP as a plugin will not work.

1. In your WordPress dashboard, go to **Appearance > Themes**
2. Click **Add New**
![](https://academy.bricksbuilder.io/assets/wordpress-add-theme.png)
3. Click **Upload Theme**
![](https://academy.bricksbuilder.io/assets/wordpress-upload-theme.png)
4. Select the `bricks.zip` file from your computer
5. Click **Install Now**
6. After the upload completes, click **Activate** (or go to **Appearance > Themes** and activate **Bricks**)

**If the upload fails**, it is usually because your WordPress site does not allow large enough uploads. See [Requirements](https://academy.bricksbuilder.io/builder/setup/requirements/) (max file upload size) or, as a last resort, unzip the file on your computer and upload the `bricks` folder via FTP to `/wp-content/themes/`.

## Activate your license

Once Bricks is installed, you'll see a new **Bricks** menu item in your WordPress dashboard, along with a notification prompting you to activate your license.

Click **Bricks > License** (or the notification link). This opens the license activation screen.
![](https://academy.bricksbuilder.io/assets/bricks-license-tab.png)

### Steps to activate

1. Open [Licenses](https://my.bricksbuilder.io/#/licenses) in your Bricks account and click the copy button next to **License key** on your license card. If the card can’t show the key, use the key from your purchase email.
2. Paste it into the license field
3. Click **Activate License**

You should see a confirmation that your license is **active**.

For blueprint sites, cloned sites, or code-managed setups, you can also define the license key in `wp-config.php` with the `BRICKS_LICENSE_KEY` constant. See [Define the license key in wp-config.php](https://academy.bricksbuilder.io/builder/license/license-and-updates/#constant) for the full workflow and database-key behavior.

That's it, Bricks is ready to use!

For license limits, staging URLs, managing activations, automatic updates, and updating safely, see [License, updates, and your account](https://academy.bricksbuilder.io/builder/license/license-and-updates/).

## What you've accomplished

You now have Bricks installed and licensed.
