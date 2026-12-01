# Creating Your First Template

Source: https://academy.bricksbuilder.io/builder/features/create-template/

*Create your first Bricks template, choose the right template type, and prepare it for conditions and reusable content.*

Templates let you design parts of your site once and let Bricks render them in the right place. A header template can render above your content, a footer template below it, and a single template can replace the main layout for posts, pages, or custom post types.

This article walks through the first three templates most sites need:

- A site header
- A site footer
- A single post layout

The same workflow applies to archive, search, error, popup, password protection, WooCommerce product archive, and WooCommerce single product templates. The important decisions are usually the same: choose the right template type, build the layout, set the preview content, decide where the template should render, then publish and test it on the frontend.

Other WooCommerce route templates, such as cart, checkout, thank-you, and account templates, use the same create-build-publish flow, but Bricks renders them automatically on the matching WooCommerce route. Those route templates do not use the normal Conditions or Populate Content controls.

https://youtu.be/bLZDN9UcUyo

## Create a template

You can create templates from the WordPress dashboard or from inside the builder.

From the WordPress dashboard:

1. Go to **Bricks > Templates**.
2. Click **Add New Template**.
3. Enter a clear name, such as "Main Header", "Main Footer", or "Single Post".
4. Select the **Template type** in the sidebar.
5. Publish the template.
6. Click **Edit with Bricks**.

From inside the builder:

1. Open the **Templates** popup from the folder icon in the toolbar.
2. Open **My Templates**.
3. Click **New template**.
4. Enter a title and select the template type.
5. Create the template, then start editing it.

The template type controls how Bricks treats the template. For example, a **Header** template is stored and rendered as the site header area, while a **Single** template is stored and rendered as the main content area for matching pages.

## Create a header template

Use a header template for the site area that appears before the main content. A normal header usually contains a logo, navigation, call-to-action button, search, account links, or similar site-wide elements.

1. Create a new template named "Main Header".
2. Set **Template type** to **Header**.
3. Publish it and open it with Bricks.
4. Build the header layout on the canvas.
5. Open **Settings > Template Settings > Populate Content**.
6. Select content that makes sense for previewing the header, such as a page or single post.
7. Open **Settings > Template Settings > Conditions**.
8. Add **Entire website** if the header should appear everywhere.
9. Save the template and test a normal frontend page.

By default, Bricks can use a published header template even if it has no conditions. This default-template behavior is controlled from **Bricks > Settings > Templates & components > Disable default templates**.

If default templates are enabled and you have a published header without conditions, Bricks can use it as the site header. If default templates are disabled, set template conditions explicitly.

## Header settings

Header templates have an additional **Header** settings group under **Settings > Template Settings**.

Use it to control:

- **Header location:** top, left, or right.
- **Header width:** available for left and right headers.
- **Sticky header:** available for top headers.
- **Sticky on scroll:** keeps the header in normal flow on page load, then makes it sticky after scrolling.
- **Slide up after:** lets a sticky header hide after a scroll distance.
- **Scrolling styles:** text color, hover color, background, box shadow, and transition while the sticky header is in its scrolling state.

Left and right headers affect the layout beside the content and footer. Top headers are the usual choice for most websites.

## Create a footer template

Use a footer template for the site area that appears after the main content. A normal footer contains copyright text, footer navigation, contact links, social links, newsletter forms, or legal links.

1. Create a new template named "Main Footer".
2. Set **Template type** to **Footer**.
3. Publish it and open it with Bricks.
4. Build the footer layout.
5. Use **Populate Content** to preview the footer with a real page or post.
6. Add a condition, usually **Entire website**.
7. Save and test the frontend.

Like headers, published footer templates can be used by default when no conditions are set, unless default templates are disabled in Bricks settings.

## Create a single post template

Use a **Single** template when you want Bricks to control the layout for posts, pages, or custom post type entries. For a blog post template, the canvas usually contains elements such as Post Title, Featured Image, Post Content, Author, Date, Terms, Comments, and related content.

1. Create a new template named "Single Post".
2. Set **Template type** to **Single**.
3. Publish it and open it with Bricks.
4. Open **Settings > Template Settings > Populate Content**.
5. Set **Content type** to **Single (Post/Page/CPT)**.
6. Select a real post to preview.
7. Build the post layout using dynamic data and post elements.
8. Open **Settings > Template Settings > Conditions**.
9. Add **Post type** and select **Posts**.
10. Save and test several published posts on the frontend.

The preview post only controls what you see while editing the template. The condition controls where the template is used on the frontend.

## Conditions or default templates?

For production sites, set conditions deliberately. Conditions make the template assignment visible and predictable.

Default templates are useful while getting started because Bricks can automatically use published templates of certain types when no conditions are set. This is most common for headers and footers, but Bricks also supports default behavior for archive, search, error, and supported WooCommerce route templates.

Disable default templates when you want every rendered template to be controlled by explicit conditions. You can do this in **Bricks > Settings > Templates & components > Disable default templates**.

## Disable a header or footer on one page

Landing pages and campaign pages often need no global header or footer.

To disable the header or footer for a specific page:

1. Open the page with Bricks.
2. Open **Settings > Page Settings > General**.
3. Enable **Disable header** or **Disable footer**.
4. Save the page.

This page setting applies to the page being rendered. It does not delete or change the template.

## Preview content vs frontend output

Template editing needs a preview context. For example, a single post template needs one post to show dynamic data on the canvas. An archive template needs an archive context. A header or footer may need a page or post behind it so you can judge spacing and overlap.

Preview content does not assign the template to that content. It only changes the canvas context while editing.

Use conditions to control frontend assignment.

## Common mistakes

**The template is published but not visible:** Check whether it has matching conditions. If default templates are disabled, a template without conditions will not be used automatically.

**The wrong template appears:** Look for a more specific matching template. Individual conditions outrank broad conditions such as Entire website. Exclude conditions can also disqualify a template.

**The canvas looks empty or the dynamic data is wrong:** Set **Populate Content** to a real page, post, archive, or search context that matches the template you are building.

**A header or footer is missing on one page:** Check that page's **Page Settings > General** for **Disable header** or **Disable footer**.

**A Single template does not affect posts:** Make sure the template type is **Single**, the template is published, and the condition targets the correct post type or individual entries.

**A Section template does not update inserted copies:** Section templates are reusable library items. They do not sync inserted content between pages. Use Components for linked reusable structures.

---

# Color Manager

Source: https://academy.bricksbuilder.io/builder/features/color-manager/

*Manage saved colors in Bricks with Color Manager so you can organize, reuse, and maintain consistent color values.*

The Color Manager is where you create and maintain the reusable colors for a Bricks site. Use it to turn repeated color values into a color system: named variables, optional dark-mode values, generated shades, and utility classes that can be reused throughout the builder.

Instead of setting isolated hex, RGB, or HSL values on individual elements, save the color once and then select it from color controls. When you later update the saved color, every control that references that color can use the updated value.

https://youtu.be/u8p8olaPXY8

## How Color Manager works

Color Manager stores colors in palettes. A palette is a named group of colors, and each color has:

- A generated internal ID.
- A CSS variable name, such as `var(--primary)` or `var(--brand-blue)`.
- A light-mode value, such as `#0057ff`, `rgb(0, 87, 255)`, or `hsl(220 100% 50%)`.
- Optional dark-mode value.
- Optional generated shade entries.
- Optional utility-class settings.

Bricks outputs color palette values as CSS custom properties. Modern Color Manager colors use the variable name you provide, so a color named `primary` is output as `--primary`. Older saved colors can still use the legacy `--bricks-color-{id}` variable format until you convert them.

Dark-mode values are output separately under `:root[data-brx-theme="dark"]`. Utility classes and Color Manager variables are also written into the generated Style Manager CSS file, so utility classes can be used consistently on the frontend.

> **Note**
>
> Color Manager access depends on the **Access color manager** builder permission. Users without this permission cannot open the Color Manager or manage palettes from color controls.

## Getting started

To access the Color Manager:

1. Open the builder
2. Click the **Styles** icon in the builder toolbar (or press `CMD + .` / `CTRL + .`) to open the Style Manager
3. Open the **Colors** tab

![](https://academy.bricksbuilder.io/assets/bricks-2.2-color-manager-scaled.png)

On a new site, the Colors tab shows a palette named **Default** with generic variable names such as `var(--bricks-color-grey-100)`. To use names that fit your project, create your own palette. A new, empty palette asks you to add its first color.

## Palettes

A palette is only an organizational group. It does not limit where colors can be used. Any saved palette color can be selected from color controls throughout the builder.

### Create a palette

1. Click the **Add Palette** button (plus icon)
2. Enter a palette name, such as `Brand`, `Neutral`, or `Client colors`
3. Click **Create**

### Select, rename, and delete palettes

- Use the palette dropdown to switch between palettes.
- Click the edit icon to rename the active palette.
- Click the trash icon while editing the palette name to delete it.

Deleting a palette removes the saved colors in that palette. Existing element settings that referenced deleted colors may no longer resolve to the expected palette value, so review important templates before deleting a production palette.

Bricks remembers the last active palette in your browser, so the same palette is selected the next time you open Color Manager on that machine.

## Adding colors to your palette

Each saved color needs a variable name and a color value.

1. Open a palette.
2. Enter a variable name, such as `primary`, `surface`, or `brand-blue`.
3. Enter a color value or choose one from the color picker.
4. Click **Add color**.

You can enter the variable name as `primary`, `--primary`, or `var(--primary)`. Bricks normalizes it to `var(--primary)`. If you leave the variable name empty, Bricks generates a variable name in the `var(--bricks-color-{id})` format.

Bricks blocks duplicate variable names across Color Manager palettes and Global Variables. This prevents two different tokens from fighting for the same CSS custom property name.

### Editing existing colors

Click the edit icon on a color to edit its variable name, light value, dark value, shades, or utility classes.

To see a change on the page while you edit, turn on **Toggle canvas preview** (eye icon) in the Style Manager header. The canvas preview appears next to the palette and updates as soon as you change a color value.

When you rename a color variable, Bricks also updates the generated shade variable names for that color. For example, if `var(--primary)` has light shades, those shades use names such as `var(--primary-l-1)`. Renaming the base variable updates those shade names to match.

### Adding a color from a color control

Color controls include a palette popup. When a control has a custom value, users with Color Manager access can add that current value to the active palette directly from the color control.

This is useful when you discover a useful color while designing, but the better long-term workflow is to create intentional color names in Color Manager and then select them from the palette.

## Selecting palette colors in controls

Most color controls can open the color palette popup. The popup lets you:

- Choose the active palette.
- Switch between list view and grid view. List view shows each color's variable name and value, with its generated shades below it.
- Select root colors and generated shades.
- Add the current color value to a palette if you have permission.
- Open Color Manager from the settings icon if you have permission.

When you select a palette color, the element stores a reference to that saved color instead of only storing a raw color value. This is what lets later palette edits update the visual result across the site.

If a saved color cannot be found anymore, Bricks can no longer resolve that palette reference. This usually happens when a color or palette was deleted after being used.

## Using dark mode

Dark mode lets a single color variable use one value in light mode and another value in dark mode.

1. Click the "Edit" icon on any color
2. Enable **Dark mode**
3. Adjust the generated dark value or enter your own
4. Save the builder when you are done

When you enable dark mode, Bricks generates an initial dark value from the light value. Treat that value as a starting point, not as final design guidance. Review contrast manually, especially for text and interactive states.

![](https://academy.bricksbuilder.io/assets/bricks-2.2-style-manager-color-manager-dark-mode-scaled.png)

When you disable dark mode for a color, Bricks asks for confirmation and removes the dark value. Dark-mode shade values for that color are also removed.

## Creating color shades

Shades are generated child colors that stay connected to a root color. A root color can have three shade groups:

- **Light shades**: mixed toward white.
- **Dark shades**: mixed toward black.
- **Transparent shades**: same hue with varying opacity.

To generate shades:

1. Click the "Edit" icon on any color
2. Enable a shade type
3. Set the number of steps
4. Adjust individual generated shade values if needed

![](https://academy.bricksbuilder.io/assets/bricks-2.2-style-manager-color-manager-shades-scaled.png)

Bricks supports 1 to 20 steps per shade group. When you change the root light or dark color, Bricks regenerates the enabled shades for that mode. If you manually fine-tuned a shade, changing the root color or shade step count can replace that manual adjustment.

Shade variables follow the base variable name:

- `var(--primary-l-1)` for light shades
- `var(--primary-d-1)` for dark shades
- `var(--primary-t-1)` for transparent shades

The number at the end is the shade step.

Shades are useful for interaction states. For example, set a button's **Background color** to `var(--primary)` and its `:hover` background to `var(--primary-d-1)`. When you later change `primary`, the hover color is regenerated from the new value.

Disabling a shade group removes the generated shade entries for that root color.

## Generating color harmonies

Color harmonies create additional root colors from a selected base color.

1. Select a base color
2. Click the **Harmony** icon
3. Choose a harmony model
4. Review the previewed colors
5. Edit generated variable names if needed
6. Click **Generate colors**

- **Analogous**: Colors next to each other on the color wheel
- **Monochromatic**: Different shades of the same color
- **Complementary**: Colors opposite each other
- **Split Complementary**: One complementary color split into two
- **Triadic**: Three colors evenly spaced
- **Tetradic**: Four colors in a rectangle pattern

Harmony colors are added to the current palette as normal root colors. They are not automatically linked to the source color after generation.

## Setting up utility classes

Utility classes generate reusable class names from your saved colors. Enable them per root color and per CSS property.

1. Edit a color
2. Scroll to **Utility classes**
3. Enable one or more utility types

Available utility types:

| Utility type | CSS property | Example class |
| --- | --- | --- |
| Background | `background-color` | `.bg-primary` |
| Text | `color` | `.text-primary` |
| Border | `border-color` | `.border-primary` |
| Outline | `outline-color` | `.outline-primary` |
| Fill | `fill` | `.fill-primary` |
| Stroke | `stroke` | `.stroke-primary` |

Utility classes are generated for the root color and for that color's shades. If `primary` has light shades and you enable the Text utility, Bricks can generate classes such as `.text-primary` and `.text-primary-l-1`.

Bricks also creates or updates matching global class records for generated utility classes. The CSS rules for those classes are written to the generated Style Manager CSS file.

If you rename a color variable, Bricks updates the generated global class names for that color. If you disable a utility type after assigning its classes to elements, review those elements because the generated CSS for that utility type will no longer be produced.

![](https://academy.bricksbuilder.io/assets/bricks-2.2-style-manager-color-utility-classes-scaled.png)

## Importing and exporting palettes

### Import palettes

1. Click the **Import** icon
2. Drop or select a JSON file
3. Review the import result messages

Imported palette files must contain the expected palette shape: `id`, `name`, and `colors`. Bricks blocks imports when a palette with the same name already exists.

Imported color data should still be reviewed before using it on a production site. Bricks checks the file shape and palette name conflict, but the imported palette may still contain naming conventions or utility-class choices that do not match your site.

### Export palettes and CSS

There are two export options:

- Export the active palette as JSON for use on another Bricks site.
- Open **Generated CSS** and export the active palette CSS.

The generated CSS preview includes variable declarations and utility classes for the active palette. Use this as an inspection or handoff tool. Do not manually edit the generated Style Manager CSS file, because Bricks regenerates it from saved Color Manager data.

## Saving and generated output

Color Manager data is global builder data. Normal palette edits are saved when you save the builder. Importing a palette also persists the updated palette data after the import completes.

When Color Manager data is saved, Bricks regenerates the Style Manager CSS file. That generated file contains:

- Color variables from palettes.
- Utility classes from colors with enabled utility types.
- Scale utility classes from Global Variables categories when those are configured.

Color variables are also included in Bricks generated CSS so selected palette colors can resolve on the frontend.

## Troubleshooting

### A color does not update everywhere

Check whether the elements use the saved palette color or a raw color value. A manually typed `#0057ff` does not stay linked to `var(--primary)`.

### A variable name cannot be saved

The name may already exist in another Color Manager palette or in Global Variables. Use one unique variable name per token.

### A dark-mode value is not visible

Dark-mode values are output for `:root[data-brx-theme="dark"]`. Confirm that the page is actually using the dark-theme attribute and that the color has a dark value.

### Utility classes exist but have no visible effect

Confirm that the utility type is still enabled for the root color. Also check that the generated CSS file was regenerated after the change and that the class is assigned to the element you are inspecting.

### Imported palettes look correct but behave unexpectedly

Review variable names, duplicate naming conventions, dark-mode values, shade groups, and utility-class settings after import. Imported palettes are not automatically adapted to your existing naming system.

---

# Custom Attributes

Source: https://academy.bricksbuilder.io/builder/features/custom-attributes/

*Add custom HTML attributes in Bricks for integrations, JavaScript hooks, accessibility, and advanced frontend behavior.*

Bricks 1.3 introduces the possibility to add your own custom HTML attributes to any element.

You can add custom attributes under "Style > Attributes". Set a "Name" and a "Value" and your attribute(s) will be added to the elements' most relevant node. By default, your attributes are added to the element root node. Besides manually entered values you can populate custom attribute values with dynamic data, too.

In there you'll be able to insert multiple attributes (name and value). Dynamic Data is rendered for attribute values on the frontend.

![](https://academy.bricksbuilder.io/assets/feature-custom-attributes.png)

<figcaption>

Container: Custom Attributes

</figcaption>

Let's say you want to add an ARIA **role** and **label** to a container that contains multiple images that should be [considered as a single image](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/Role_Img). You'd add the following two attributes when editing your container:

- Attribute #1 name: **role**
- Attribute #1 value: **img**
- Attribute #2 name: **aria-label**
- Attribute #2 value: **Description of the overall image**

This results in the following container HTML:

```html
<div id="brxe-sfglik" class="brxe-sfglik brxe-container" role="img" aria-label="Description of the overall image">
... Container elements ...
</div>
```

Custom attributes take precedence over default attributes. So if you set a custom **alt** attribute when editing your image, this custom attribute will be used instead of the default image **alt** attribute.

Elements where custom attributes are added to the following specific HTML tags:

| **Bricks Element** | **HTML tag** |
| --- | --- |
| Nav Menu | `<nav>` |
| Heading | `<h1>` or any other heading tag |
| Text | `<div>` |
| Button | `<button>` or `<a>` depending if there is a link |
| Image | `<img>` |
| SVG | `<svg>`, including when linked |
| Video | `<div>` |
| Form | `<form>` |

For a linked SVG, custom attributes apply to the `<svg>`, not its surrounding `<a>`. To label the link directly, use the SVG element's **Link > aria-label** field. See [Label a linked SVG](https://academy.bricksbuilder.io/builder/elements/media/svg/#label-a-linked-svg) for a File-source example linking to the homepage.

### How To Add Tooltips {#tooltips}

Bricks comes with built-in (CSS-only) tooltips that you can set via custom attributes.

Make sure to set the attribute "Name" to `data-balloon` and the value to whatever you want your tooltip text to be. You also have to set a second HTML attribute named `data-balloon-pos` and then set the value to whatever you want your tooltip to be positioned like:

- top | top-right | top-left
- right
- bottom | bottom-right | bottom-left
- left

For a full list of all available tooltip HTML attributes please visit the official website of the Balloon.css library Bricks uses for its tooltips: [https://kazzkiq.github.io/balloon.css/](https://kazzkiq.github.io/balloon.css/)

> **Note**
>
> If you are planning to add tooltips on the Icon element, please wrap the Icon element in a Div element and set the attribute on the Div element. Otherwise, balloon library CSS will overwrite the Icon element's CSS and cause it invisible in the frontend.

#### Resources:

- HTML attribute reference: [https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes)

---

# Custom Authentication Pages

Source: https://academy.bricksbuilder.io/builder/features/custom-authentication-pages/

*Build custom login, registration, lost-password, and reset-password flows in Bricks instead of relying on default WordPress screens.*

Since Bricks 1.9.2, you can assign custom Bricks-built pages for WordPress authentication flows. This lets you replace the default WordPress screens for login, registration, lost password, and reset password with pages that match your site design.

![Bricks custom authentication settings screen showing options to assign custom pages for login, registration, lost password, and reset password. The "WordPress authentication page access" dropdown is set to "Error page", and the "Disable custom authentication page bypass" toggle is enabled.](https://academy.bricksbuilder.io/assets/bricks-custom-authentication-settings.png)

> **Note**
>
> Custom authentication pages change where visitors are sent, but the form actions still use WordPress authentication functions such as login, registration, password reset email generation, and password reset validation.

## How to set custom authentication pages

1. Navigate to the WordPress dashboard
2. Navigate to **Bricks** > **Settings** > **General**
3. Scroll down to **Custom authentication pages**

Here, you can choose a custom page for the following processes:

- Login
- Registration
- Lost Password
- Reset Password

If WooCommerce handles the current authentication page, Bricks leaves that page to WooCommerce and skips its custom authentication redirect handling.

## Setting up your custom pages

Each custom page should contain a [Form element](https://academy.bricksbuilder.io/builder/elements/general/form/#actions) with the matching authentication action selected under the Form element's **Actions** control group.

| Page | Required form action | Typical fields |
| --- | --- | --- |
| Login | User login | Login, password, optional remember me |
| Registration | User registration | Email, optional username, optional password, optional first/last name |
| Lost password | Lost password | Email or username |
| Reset password | Reset password | New password |

### Login page

Add a form with the **User login** action. Map the login field, password field, and optional remember-me field in the **User Login** control group.

Since Bricks 2.5, you can select the login field under **Content > Fields > Auto-focus field** to request focus on page load. Test the frontend with saved credentials and keyboard submission in the browsers your visitors use. See [Auto-focus field](https://academy.bricksbuilder.io/builder/elements/general/form/#auto-focus-field) for eligible fields and focus behavior.

If your custom login URL receives a `redirect_to` query parameter, Bricks adds it as a hidden field and redirects there after successful login when your form does not already use an explicit Redirect action.

For better privacy and security, set a generic login error message. Otherwise, the default WordPress login error can reveal why the login failed.

### Registration page

Add a form with the **User registration** action. Map at least the email field. Username and password can be auto-generated if they are not mapped or submitted.

The **Role** setting cannot be set to Administrator or Super Admin. If either is selected by data manipulation, Bricks falls back to the site's default role.

If [User activation](https://academy.bricksbuilder.io/builder/features/user-activation/) is enabled, the Form element's **Auto log in user** setting is hidden and registration does not auto-login immediately. Activation controls the post-registration login flow instead.

### Lost password page

Add a form with the **Lost password** action and map the **Email or username** field.

For privacy, Bricks returns a success response even when the submitted account does not exist. If the account exists, WordPress sends the password reset email.

### Reset password page

Add a form with the **Reset password** action and map the new password field.

When a user clicks a WordPress reset link, Bricks redirects the reset URL to your custom reset password page and preserves the reset query parameters. The Form element then renders hidden `key` and `login` fields from the URL so WordPress can validate the reset key on submission.

## WordPress authentication page access {#wp-auth}

As of Bricks 1.11, you have control over what happens when someone visits a default WordPress authentication URL (such as `wp-login.php`), provided custom authentication pages are set.

To manage this:

1. Navigate to **Bricks** > **Settings** > **General** > **Custom authentication pages**.
2. Under **WordPress authentication page access**, select one of the following options:
- **Redirect to custom authentication page (default)**: The user will be redirected to the corresponding custom authentication page you have set.
- **Error page**: Bricks returns the site's 404 error page for matching default auth URLs.
- **Home URL**: Redirects visitors to the homepage.
- **Redirect to specific page**: Allows you to choose a specific page on your site to redirect visitors to.

This setting only changes behavior for a default auth URL when the corresponding custom page has been set. For example, the login behavior applies when a custom login page is selected.

If **Redirect to specific page** is selected and no valid published page is selected, Bricks falls back to the home URL.

Bricks preserves query parameters when redirecting from the default auth URL to a custom auth page. This is important for reset-password keys and login redirects.

### Logout behavior

For logged-in users, Bricks lets WordPress process logout first. If WordPress would send the user back to the default login page after logout and you have a valid custom login page, Bricks redirects to the custom login page with `?logged_out=true`.

## Bypassing custom login (since 1.9.4):

By default, when visiting any authentication page on your site, you can access the default WordPress login page by adding `brx_use_wp_login` as a URL parameter, for example:

```text
https://example.com/wp-login.php?brx_use_wp_login=1
```

This feature allows site owners to bypass the custom login page if needed.

Adding this parameter sets a bypass cookie for 5 minutes. During that window, Bricks lets the default WordPress authentication page load instead of redirecting to the custom page.

In Bricks settings, you can disable this feature:

1. Navigate to **Bricks > Settings > General > Custom authentication pages**.
2. Enable **Disable custom authentication page bypass**.

When disabled, the `brx_use_wp_login` URL parameter no longer sets the bypass cookie.

> **Note**
>
> Before disabling the bypass and blocking default auth URLs, make sure your custom login page works and that you know its URL. Otherwise you can lock yourself out of the normal login screen.

## Developer filters

Bricks exposes filters for custom redirect logic:

- `bricks/auth/custom_redirect_url`: Override the redirect URL based on the current auth URL path.
- `bricks/auth/custom_login_redirect`: Change the selected custom login page.
- `bricks/auth/custom_registration_redirect`: Change the selected custom registration page.
- `bricks/auth/custom_lost_password_redirect`: Change the selected custom lost password page.
- `bricks/auth/custom_reset_password_redirect`: Change the selected custom reset password page.

Use these filters when a multilingual, membership, or custom routing setup needs more control than the global page selectors provide.

---

# Create & Update Posts on the Frontend

Source: https://academy.bricksbuilder.io/builder/features/create-update-posts-on-the-frontend/

*Build frontend forms in Bricks that create or update WordPress posts without sending users into wp-admin.*

Bricks 2.1 introduced the **Create post** and **Update post** form actions. They let a frontend Form element create a new WordPress post or update an existing one without sending the user to wp-admin.

Use these actions for workflows such as property listings, classifieds, member-submitted posts, profile pages, or client portals. The examples below use a custom post type named `property`, but the same rules apply to any public post type that exists on your site.

> **Note**
>
> **IMPORTANT:** By default, Bricks checks permissions twice: when rendering the form and again when processing the submission.
>
> - **Create post** requires the current user to have the selected post type's `edit_posts` capability.
> - **Update post** requires the current user to have `edit_post` for the target post.
>
> Do not enable **Disable capability checks** unless the form is protected another way. When disabled, non-logged-in or unauthorized visitors can create or edit content through that form.

https://www.youtube.com/watch?v=c9JcrLEVbnM

## Before you start

Decide these things before building the form:

- Which post type the form creates or updates.
- Which users are allowed to submit the form.
- Whether new posts should be saved as draft, pending review, published, or another available post status.
- Which core post fields, custom fields, and taxonomies the form may change.
- Whether uploads should be saved to the Media Library. Featured images, attachment posts, and many ACF/Meta Box media fields need attachment IDs.

## How to create or update posts via form submission

The create and update workflows use the same pattern: add fields, choose the form action, then map the fields to the WordPress data that should change.

### Step 1: Add form fields for post data

Create form fields for all the post data that you want to save when creating or updating a post through the Form element:

| Post data | Recommended field type |
| --- | --- |
| Post title | Text |
| Post content | Rich text |
| Post excerpt | Textarea |
| Featured image | Image |
| Post meta | The most suitable field type for the custom field |
| Taxonomy terms | Checkbox, radio, or select |

#### Post meta

Make sure to select the most suitable field type for every piece of post meta data you want to modify. Bricks stores mapped meta through ACF, Meta Box, or `update_post_meta()` depending on the meta key and the integrations available on the site.

For checkbox, radio, and select fields, Bricks can automatically load choices from ACF or Meta Box when:

- The field is mapped to a matching meta key.
- The form field has no manual options.
- ACF or Meta Box can resolve that field for the post or post type.

If you add manual options to the form field, Bricks uses your manual options instead.

#### Taxonomy

Use checkbox, radio, or select fields for taxonomies such as categories, tags, or custom taxonomies. You can leave the form field options empty. When the field is mapped in the **Taxonomies** repeater, Bricks automatically populates the field with terms from the selected taxonomy.

If you manually add options, use term IDs as the submitted values. On submission, Bricks stores taxonomy terms by ID. If the mapped taxonomy field is empty, Bricks clears the terms for that mapped taxonomy.

### Step 2: Select the form action

Edit the Form element and select **Create post** or **Update post** in the **Actions** control group.

![](https://academy.bricksbuilder.io/assets/bricks-form-action-create-update-post.png)

The order of actions matters. If an action returns an error, Bricks stops processing the remaining actions. The **Redirect** action is always moved to the end of the action list so other selected actions can run first.

### Step 3: Configure the action

When creating a new post, select the post type that you want to create a new post for under the "Create post" control group:

![](https://academy.bricksbuilder.io/assets/CleanShot-2025-09-16-at-14.07.14@2x.png)

<figcaption>

Create new post for post type "Property" on form submission

</figcaption>

When updating an existing post, select the specific post that you want to update under the "Update post" control group:

![](https://academy.bricksbuilder.io/assets/bricks-form-update-post-control-group.png)

Leave **Post to update** empty to update the current post. If the form is inside a query loop, Bricks uses the submitted loop object ID so each repeated form can update its own loop item.

Both actions include a **Post status** setting. For **Create post**, leaving it empty lets WordPress use its default insert behavior. For **Update post**, leaving it empty keeps the current post status.

When **Create post** runs for a logged-in user, that user becomes the post author. If you disable capability checks and allow anonymous submissions, Bricks falls back to the site's first super admin user when assigning the author.

## Step 4: Field mapping

The last, and most important step is to map/connect your form fields with the post data that should be modified when the form is submitted. The mapping controls are also located within the "Create post" and "Update post" control groups.

### Mapping simple post data

For simple post data such as the Post title, Post content, Post excerpt, and Featured image you just have to select the corresponding form field from the select dropdown:

![](https://academy.bricksbuilder.io/assets/bricks-form-create-post-field-mapping-simple-post-data.png)

For featured images and attachment posts, use fields that save uploads to the Media Library so Bricks can work with the uploaded attachment ID.

Bricks verifies that the mapped featured image value is an image attachment ID before calling WordPress' featured image logic. If the mapped field has no value, Bricks removes the featured image.

### Mapping post meta

When updating post meta via a form field, add an item under **Post meta** and provide:

- **Meta key**: The custom field key to update. Bricks sanitizes this key before saving.
- **Meta value**: The form field whose submitted value should be saved.
- **Sanitization method**: How Bricks should sanitize the submitted value before saving it.

![](https://academy.bricksbuilder.io/assets/bricks-form-create-post-field-mapping-post-meta.png)

Available sanitization methods include text, integer, float, email, URL, and post-safe HTML. Values that are not handled by ACF or Meta Box fall back to WordPress post meta.

#### Date and time meta {#date-and-time-meta}

In Bricks 2.5, a **Datepicker** field with **Enable time** and **Disable calendar** turned on collects a time without a date. See the [Form date and time picker settings](https://academy.bricksbuilder.io/builder/elements/general/form/#timepicker) for the field configuration.

To save an appointment time:

1. Add a mapping under **Post meta** in the **Create post** or **Update post** action.
2. Set **Meta key** to your custom field key, such as `appointment_time`.
3. Set **Meta value** to the time-only form field.
4. Set **Sanitization method** to **Text (sanitize_text_field)** so the colon and minutes are preserved.

For ordinary WordPress post meta, selecting `14:30` saves `14:30`. **Update post** preserves time-only values instead of converting them to a date. Datepicker fields that include a calendar retain their existing `Ymd` conversion in **Update post**, so a date-only selection of October 15, 2026 is saved as `20261015`.

The **24-hour time** setting changes the picker's hour display. It does not change the submitted `H:i` time format. If the meta key belongs to an ACF or Meta Box field, choose a field type that accepts the submitted value; integration-specific handling still applies.

#### ACF and Meta Box handling

When possible, Bricks updates ACF fields through `update_field()` and Meta Box fields through `rwmb_set_meta()` instead of writing raw post meta only. This matters for field types that expect a specific value shape.

For media fields, file upload fields should save files to the Media Library. Bricks processes those uploads before the create/update action so mapped fields can receive attachment IDs.

For ACF group fields, Bricks can resolve nested meta keys and update the parent group value so nested data remains structured correctly.

### Taxonomies

Mapping a form field to a taxonomy is straightforward. Under **Taxonomies**, select the taxonomy to update and the corresponding form field.

There is no need to manually enter taxonomy terms unless you want to limit the choices. Bricks will automatically populate the form field with the selected taxonomy's terms when the mapped form field has no manual options.

## Security and validation details

Bricks still runs the normal form submission checks before the create/update action:

- The AJAX submission must include a valid Bricks form nonce.
- Submitted field IDs must match fields that exist in the form settings. Unexpected or duplicate field IDs are rejected.
- Required field validation, max-length validation, honeypot checks, and enabled captcha checks run before actions.
- The action repeats capability checks server-side unless you disabled them.

The form is not rendered for unauthorized users when capability checks are enabled. If you set a custom error message in the Create post or Update post control group, Bricks displays that message instead.

## Common setups

### Let users submit posts for review

Use **Create post**, keep capability checks enabled for trusted logged-in users, and set **Post status** to **Pending** or **Draft**. Map only the fields users should control.

### Let authors edit their own posts

Use **Update post**, leave **Post to update** empty on a single post template, and keep capability checks enabled. WordPress will allow the update only if the current user can edit that post.

### Update items inside a query loop

Place the update form inside the query loop and leave **Post to update** empty. Bricks submits the loop object ID and updates the matching loop item.

### Create attachment posts from uploads

Set **Post type** to **Attachment** and use a file upload field that saves to the Media Library. Bricks uses the first uploaded attachment it finds and can update its title, content, excerpt, status, meta, and terms through the mapped fields.

## Filters

Bricks supports many ACF and Meta Box field types out of the box, but every custom setup is different. You can adjust mapped meta values before they are saved with these filters:

- [`bricks/form/create_post/meta_value`](https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-form-create_post-meta_value/)
- [`bricks/form/update_post/meta_value`](https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-form-update_post-meta_value/)

---

# Custom Code

Source: https://academy.bricksbuilder.io/builder/features/custom-code/

*Add custom CSS, JavaScript, and PHP in Bricks, understand where each code type runs, and manage it safely.*

Bricks allows you to add custom code (CSS, JavaScript, HTML, and PHP) to different parts of your website.

https://www.youtube.com/watch?v=oJNm1AFgAGU

## Where custom code can be added

Bricks has several custom-code locations. Choose the smallest location that matches what you need:

- **Global CSS and scripts**: Use this for code that should load across the entire site.
- **Page-specific CSS and scripts**: Use this for code that should load only on one page or template.
- **Element-specific CSS**: Use this for CSS tied to one element or global class.
- **Code element**: Use this when you need to place PHP/HTML, CSS, or JavaScript at a specific point in the page output.

Executable PHP and SVG code are security-sensitive. They only run when code execution is enabled, the current user has code execution capability, and the saved code has a valid code signature.

## Global CSS and JavaScript

You can add global **Custom CSS** and **Custom JavaScript** under **Bricks > Settings > Custom code**.

Global Custom CSS is added at the end of the document `<head>`.

Custom scripts can be added in three document locations:

- **Header scripts**: Added right before the closing `</head>` tag.
- **Body (header) scripts**: Added right after the opening `<body>` tag.
- **Body (footer) scripts**: Added right before the closing `</body>` tag.

Wrap JavaScript entered in the global script fields in `<script>` tags. These fields are intended for items such as analytics snippets, third-party embeds, and other site-wide scripts.

## Page-Specific CSS and JavaScript

To apply custom CSS and JavaScript to a specific page or template, edit it with Bricks and open **Settings > Page Settings > Custom Code**. Code entered there is scoped to the page or template you are editing instead of the entire site.

## Element-Specific Custom CSS {#custom-css}

![](https://academy.bricksbuilder.io/assets/bricks-1.9.1-custom-css-root-placeholder-591x1024.png)

Extend the styles of any element and global class by adding your own custom CSS to it.

First, select the element you want to style. Then open the **Style** tab and expand the **CSS** control group.

Use the `%root%` placeholder to target the element or global class you are currently editing. Bricks automatically converts `%root%` to the element ID or global class selector.

Keyboard shortcut to insert `%root%`: type `r` and press `TAB`.

Example:

```css
%root% {
  border: 1px solid red;
}
```

### CSS code completion via Emmet

You can use CSS abbreviations to write your CSS faster. Instead of writing `margin: 10px`, type `m10` and press `TAB`.

[https://docs.emmet.io/css-abbreviations/](https://docs.emmet.io/css-abbreviations/)

## Bi-directional CSS Sync

Introduced in Bricks 2.4, Bi-directional CSS Sync keeps an element's or global class's Custom CSS synchronized with the corresponding Bricks style controls.

https://www.youtube.com/watch?v=jZZA42hcS-U

Enable this experimental feature under **Bricks > Settings > Builder > CSS Sync**.

Change a supported property in the CSS editor, and its corresponding style control updates automatically. Changes made through a style control are written back to Custom CSS. Unrelated or unsupported CSS remains untouched.

CSS Sync respects the active breakpoint and pseudo-class. If the same property is defined in Custom CSS and a style control, Custom CSS takes precedence in the builder and on the frontend.

## Code Element (PHP, HTML, CSS, JS) {#code-element}

The **Code** element lets you place PHP/HTML, CSS, and JavaScript at a specific location in the page output.

By default, code entered in the Code element is displayed as a formatted code snippet. To execute PHP/HTML output instead, enable the element's **Execute code** setting.

The Code element has separate editors for:

- **PHP and HTML**: Can be rendered as a code snippet or executed when **Execute code** is enabled.
- **CSS**: Automatically wrapped in `<style>` tags when executed, unless you already include style tags.
- **JavaScript**: Automatically wrapped in `<script>` tags when executed, unless you already include script tags.

### Enable code execution

To execute Code element PHP/HTML, first enable **Code execution** under **Bricks > Settings > Custom code**.

Code execution has two layers:

- The global **Enable code execution** setting must be enabled.
- The user must have the Bricks **Execute code** capability, either through their role or an individual user-profile override.

If code execution is disabled, or if your user does not have the capability, Bricks does not show the executable controls and displays a "Code execution not allowed" notice.

![](https://academy.bricksbuilder.io/assets/bricks-builder-code-execution-1024x803.png)

<figcaption>

Code execution enabled for the Administrator role

</figcaption>

Make sure to only enable code execution for users and roles you trust.

Code execution can also be disabled by code using the `bricks/code/disable_execution` filter. Older sites may still use the deprecated `bricks/code/allow_execution` filter set to `false`; that also disables execution.

### Code signatures

Executable code only runs when code execution is enabled and the saved code has a valid code signature. Regenerate code signatures whenever your WordPress salts or secret keys change.

Code signatures apply to executable Bricks code such as Code element PHP/HTML, SVG element source code, Query editor code, component query properties, and global query records. Changing signed code invalidates the old signature until the code is signed again.

See [Code signatures](https://academy.bricksbuilder.io/builder/features/code-signatures/) for signing workflows, global regeneration, and the dangerous automatic signing constants.

### How to add PHP and HTML code to your element {#execute}

![](https://academy.bricksbuilder.io/assets/bricks-builder-code-element-execution.png)

<figcaption>

Code Element: Executing HTML and PHP code

</figcaption>

1. Add a **Code** element to the canvas.
2. Enter PHP/HTML in the **PHP and HTML** editor.
3. Enable **Execute code**.
4. Review the code.
5. Click the **Sign code** icon at the top-right of the code editor, or use `CMD/CTRL + R`.
6. Save the page.

When **Execute code** is enabled, Bricks verifies the code signature before running the PHP/HTML. If the signature is missing or invalid, Bricks renders an error placeholder instead of executing the code.

The Code element also has optional execution settings:

- **Parse dynamic data**: Parses Bricks dynamic data inside the executable PHP/HTML.
- **Suppress PHP errors**: Hides caught error diagnostics for the element. Adding `brx_code_errors=1` overrides suppression only for an authorized user; it does not grant diagnostic access. See [Inspect PHP execution errors](https://academy.bricksbuilder.io/builder/elements/general/code/#php-errors) for permissions and frontend behavior.
- **Render without wrapper**: Outputs the executed result without the Code element wrapper on the frontend.

## Security checklist

Before enabling or signing executable code:

- Grant code execution to the fewest trusted users possible.
- Prefer page-specific or element-specific CSS/JS when PHP is not needed.
- Review the code before signing it.
- Re-sign code after editing it.
- Regenerate signatures after changing WordPress salts.
- Run a Code review before global signature regeneration.

### HTML Code Completion via Emmet

You can use abbreviations to generate your HTML structures much faster via a familiar CSS-based syntax.

**Abbreviation:** `#header` (+ TAB key)

**Generates:**

```html
<div id="header"></div>
```

**Abbreviation:** `h$[title=item$]{Header $}*3`

**Generates:**

```html
<h1 title="item1">Header 1</h1>
<h2 title="item2">Header 2</h2>
<h3 title="item3">Header 3</h3>
```

[https://docs.emmet.io/cheat-sheet/](https://docs.emmet.io/cheat-sheet/)
