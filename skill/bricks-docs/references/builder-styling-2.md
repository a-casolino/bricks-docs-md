# Global Class Manager

Source: https://academy.bricksbuilder.io/builder/styling/global-class-manager/

*Create, organize, and maintain CSS classes directly in Bricks with Global Class Manager.*

The Global Class Manager is the central place to maintain your reusable CSS classes in Bricks. It is different from the class selector on an element: the element panel is for assigning and editing classes while you work on a specific element; the Class Manager is for editing custom CSS, organizing, importing, exporting, locking, deleting, and reviewing the whole class library.

Use the Class Manager when your site has more than a few reusable classes or when you maintain a design system across pages, templates, and imported layouts.

For the element-level workflow of assigning and styling classes while editing an element, see [Global CSS Classes](https://academy.bricksbuilder.io/builder/styling/global-css-classes/).

## Accessing the class manager

To access the Class Manager, click the **Style Manager** icon in the builder toolbar. Then select the **Classes** tab.

![](https://academy.bricksbuilder.io/assets/bricks-2.2-style-manager-class-manager-scaled.png)

The Class Manager can be disabled under `Bricks > Settings > General > Disable global class manager`.

Access is also permission-based. A user may be able to use the builder without having permission to access the Class Manager, create classes, edit classes, delete classes, lock classes, or copy and paste class styles.

## What the Class Manager stores

A global class is a site-level record. It can contain:

- A class ID.
- A class name.
- Style settings.
- Breakpoint-specific custom CSS.
- Custom selectors and pseudo-state settings.
- A category.

Bricks also tracks lock state, trash/restore data, and import conflict metadata around those class records so the manager can protect classes and resolve imports safely.

Elements that use a class store a reference to the class. This is why class imports and conflicts matter: a class name is what you see, but Bricks also needs to keep element references mapped correctly.

## Class Manager vs element class selector

Use the element class selector when you want to:

- Add a class to the selected element.
- Remove a class from the selected element.
- Select the active class and edit its styles through element controls.
- Work with element-specific pseudo states and custom selectors.

Use the Class Manager when you want to:

- Create or rename classes without selecting a specific element.
- Edit custom CSS for one selected class.
- Organize classes into categories.
- Bulk rename or duplicate classes.
- Lock or unlock multiple classes.
- Move classes to trash, restore them, or delete them permanently.
- Export and import classes.
- Review usage, conflicts, and imported classes.

To generate names from element labels or review the classes used by one structure, use [Generate Classes](https://academy.bricksbuilder.io/builder/styling/generate-classes/) from the Structure panel's context menu.

## Create and edit classes

In the Class Manager, use the new-class input at the bottom of the class list to create a class.

You can also select one or more classes and use the editor column to:

- Rename one class.
- Bulk rename multiple classes with find/replace, prefix, or suffix.
- Duplicate classes with find/replace, prefix, or suffix.
- Assign selected classes to a category.
- Lock or unlock selected classes.

If you rename or duplicate a class, Bricks checks for duplicate class names and skips names that would conflict.

![](https://academy.bricksbuilder.io/assets/bricks-classes-manager.png)

## Edit custom CSS for a class

Starting in Bricks 2.4, you can edit a class's custom CSS directly in the Class Manager. You do not need to find an element that uses the class first.

Select one class to open its **Custom CSS** editor in the editor column. Use `%root%` to target the selected class:

```css
%root% {
  color: firebrick;
}
```

The breakpoint navigation above the editor lets you add CSS for each responsive breakpoint. An indicator shows which breakpoints contain a value. Changes appear in the canvas preview while you edit, and the indicator on the Class Manager save button shows that the class has unsaved changes.

![](https://academy.bricksbuilder.io/assets/global-class-manager-custom-css.webp)

Click the Class Manager save button to save the CSS with the class. Since Bricks 2.5, conflict checks for custom CSS and other class changes are always active.

Renaming or duplicating the class preserves its custom CSS. If the stored CSS contains the previous class root selector, Bricks updates that selector for the renamed or duplicated class. CSS written outside Bricks-managed class settings is not changed.

## Categories

Categories help you organize large class libraries. They do not change CSS output by themselves; they are an organizational layer in the builder.

You can:

- Create categories.
- Rename categories.
- Reorder categories.
- Filter the class list by category.
- Export categories with the classes that belong to them.

If a class has no category, or its stored category no longer exists, Bricks treats it as uncategorized.

## Search, sorting, and filters

Use the Class Manager header to reduce the class list before editing or exporting.

Available filters include:

- Text include/exclude filters.
- Alphabetical sorting.
- Used on this site.
- Unused on this site.
- Used on this page.
- Unused on this page.
- Has styles.
- Has no styles.
- Locked.
- Unlocked.

Usage filters are useful for cleanup, but review results carefully before deleting classes. A class can be unused on the current page and still be used elsewhere.

![](https://academy.bricksbuilder.io/assets/bricks-classes-manager-subheader.png)

## Lock classes

Locking protects classes from accidental changes. A locked class can still exist in the class library and can still be assigned where permissions allow, but its styles and custom CSS cannot be edited until it is unlocked.

If a selection contains a locked class, Bricks also blocks rename and delete actions for that selection. Unlock the class before renaming it, moving it to trash, or deleting it permanently.

Use locks for foundational design-system classes such as layout wrappers, button bases, typography classes, or generated utility classes that should not be changed casually.

Locking is permission-based. Users without lock/unlock permission cannot change the lock state.

## Trash, restore, and permanent delete

Deleting a class with an ID from the active list moves it to trash. Trashed classes can be restored from the trash view. Classes with a missing ID use the separate [recovery workflow](#classes-with-missing-names-or-ids).

When a class is restored, Bricks attempts to restore it to its previous position. If a class with the same name already exists, Bricks may rename the restored class to avoid the name conflict.

Permanent delete removes the class from the trash. Use permanent delete only after verifying that the class should not be restored.

> **Note**
>
> Moving a class to trash is not the same as removing a class from one element. Removing a class from an element only removes that element's assignment. Moving a class to trash removes the class from the active class library.

## Classes with missing names or IDs

A global class needs a name for its CSS selector and an internal ID for Bricks to track it. Imported class data can be missing either value. Starting in Bricks 2.5, affected classes show a **Missing class name** or **Missing class ID** badge in the Class Manager list. Empty values and values containing only whitespace count as missing.

If both values are missing, the class shows **Missing class ID**. These badges identify incomplete class records; they do not validate every possible CSS class name or guarantee that an import will reject invalid data.

### Restore a missing class name

A class with an ID but no name can be renamed without replacing its existing class record.

1. Open **Style Manager > Classes**.
2. Click the class marked **Missing class name**.
3. In the editor column, choose **Rename**, enter a name in the **Name** field, and click **Rename**.
4. Save your class changes with the Class Manager save button.

Until the class has a name, custom CSS editing, categorizing, locking, duplicating, exporting the selection, and drag reordering are unavailable for it. If a selection includes a class with a missing name, the corresponding selection actions are unavailable too.

If you do not need the class, use **Move to trash** in the class-list toolbar instead. Existing locks still block renaming and moving a class to trash.

![Class Manager with a class marked Missing class name selected and the Name field and Rename button visible.](https://academy.bricksbuilder.io/assets/global-class-manager-missing-class-name.webp)

### Remove a class with a missing ID

Click a class marked **Missing class ID** to open its recovery panel. The panel explains why other actions are unavailable and provides a **Remove** button.

Click **Remove**, then save your class changes. This removes the record directly from the active class library. It does not move it to trash, so it cannot be restored from the trash view.

Classes with a missing ID must be selected individually. **Select all** skips them. If you still need the class, create a replacement with a name and assign it to the relevant elements.

## Exporting and importing classes

The Global Class Manager facilitates the exporting and importing of CSS classes, making it easier to maintain a consistent styling framework across various Bricks projects.

### Exporting classes

You have two options for exporting classes:

1. **Export all:** Click the export button at the top of the manager to export the current class library.

![](https://academy.bricksbuilder.io/assets/bricks-classes-manager-export-all-1024x682.png)

2. **Export selected:** Select one or more classes and click the export-selected icon in the classes column.

![](https://academy.bricksbuilder.io/assets/bricks-classes-manager-export-selected-1024x682.png)

Exports include category metadata for classes that belong to a category.

### Importing classes

In the import popup, drag and drop a JSON file containing exported classes.

![](https://academy.bricksbuilder.io/assets/bricks-classes-manager-import-1024x682.png)

![](https://academy.bricksbuilder.io/assets/bricks-classes-manager-import-file.png)

## Import conflicts

When importing classes, Bricks checks for conflicts by class ID and class name.

A conflict can happen when:

- The imported class has the same ID as a local class but different data.
- The imported class has the same name as a local class.
- A template or pasted layout references a class that already exists locally.

Depending on the global class import setting, Bricks can:

- Add new classes automatically and show only conflicts for review.
- Ask you to review new classes.
- Skip conflicting classes.
- Ask you to review both new and conflicting classes.
- Map imported class IDs to existing local class IDs so inserted elements keep a valid class reference.

When reviewing an import, you can accept, reject, rename, duplicate, categorize, lock, or mark conflicting classes to override local classes.

If you're importing global classes and need to handle **conflicts** or organize new classes before they are added to your project, check out the [Global Class Import Manager](https://academy.bricksbuilder.io/builder/styling/global-class-import-manager/). This feature, introduced in Bricks 1.12, provides a structured way to resolve conflicts and categorize imported classes, ensuring a smooth and controlled workflow.

## Template and paste imports

Templates, remote templates, copied elements, and converted layouts can bring global classes with them.

When Bricks inserts content that references imported classes, it must keep the element's class references valid. If the imported class is identical to an existing class, Bricks can map the imported class to the existing one. If the class differs, Bricks can route the class through the import review workflow.

This is why reviewing class imports matters: accepting a class can change the class library, while mapping a class can make the inserted content reuse an existing local class.

## Generated CSS lifecycle

Bricks does not output every class record on every page just because it exists in the Class Manager.

Global class CSS is generated for classes that are used by elements in the current rendered context. Bricks also generates class CSS per element type so element-specific controls can output the correct selectors for that class.

Starting in Bricks 2.4, the **Output global class CSS in Class Manager order** setting under [Bricks settings](https://academy.bricksbuilder.io/builder/setup/settings/#miscellaneous) can make generated global class CSS follow the class order shown in the Class Manager. This affects same-specificity class overrides. It does not make unused classes output CSS.

This has a few practical effects:

- An unused class can exist in the Class Manager without producing frontend CSS on a page.
- A class with no styles can be assigned but may not output useful CSS.
- A class can output different generated rules depending on the element types that use it.
- If a site uses external CSS files, class changes may require Bricks to regenerate CSS files.

## Conflict detection while saving

Since Bricks 2.5, conflict-safe saving is always active. Changes to different classes merge when you save. If two Builder sessions change the same class differently, Bricks asks which version to keep before completing the save. This includes changes to the class's custom CSS and cases where one session deletes or trashes a class while another edits it.

Choose **Use saved version**, **Use my version**, or open **Overview changes** to compare the versions. See [Save & Publish](https://academy.bricksbuilder.io/builder/interface/save-publish/#save-conflicts) for the full conflict workflow and the different behavior of Force Save.

These save conflicts are separate from conflicts encountered when importing classes.

Resolve the notification before continuing. This protects shared class systems on teams.

## Recover an earlier class

Use [Global data revisions](https://academy.bricksbuilder.io/builder/interface/global-data-history/) to inspect recorded class changes or recover an earlier value, including after deletion. Select **Revisions** in the class editor, or open **Manage > Global data revisions** and select **Classes**. Restoring a recorded class changes that item, while other classes keep their current values. This is separate from restoring a class out of trash.

## Best practices

- Use clear class names that describe purpose, not only appearance.
- Keep foundational classes locked once they are stable.
- Use categories for large systems such as layout, typography, buttons, cards, utilities, and components.
- Avoid deleting classes based only on the current page's usage filter.
- Review imports before accepting them on client sites.
- Keep utility classes small and predictable.
- Avoid creating several classes that set the same property in conflicting ways.

## Troubleshooting

### A class is in the manager but has no visible effect

Check whether the class is assigned to an element, has styles, and is not overridden by element ID styles or custom CSS.

### I cannot edit a class

The class may be locked, your user role may not have the required permission, or the Class Manager may be disabled.

### I restored a class and its name changed

That can happen when a class with the same name already exists. Rename the restored class if you need a different convention.

### Imported content does not look like the source site

Check whether imported classes were accepted, mapped to local classes, or rejected. Also check whether required variables, color palettes, or theme styles were imported.

---

# Gradients & Overlays

Source: https://academy.bricksbuilder.io/builder/styling/gradients-overlays/

*Create gradients and overlays in Bricks to add layered backgrounds, image treatments, and color effects.*

Use gradients for element backgrounds, overlays, or text. Select an element and open **Style > Gradient / Overlay** to configure them.

https://youtu.be/U0x0vCAzuc0

## Available controls:

- **Apply to**: Select the type of content you want to add a gradient to (text, background, overlay).
- **CSS selector**: To target a specific HTML within an element.
- **Colors**: Define the color stops for a linear, radial, or conic gradient. Use transparent colors when an overlay should reveal the image beneath it.
- **Type**: Choose linear, radial, or conic. Since Bricks 2.5, **Custom** accepts a complete gradient value or a CSS variable that contains one.
- **Repeat**: Repeats a linear, radial, or conic gradient. Define color stops to control the repeating pattern. This control is hidden for **Custom**.

### Linear gradient controls:

- **Angle in °**: Set a specific angle for your linear gradient between 0 to 360°.

### Radial gradient controls:

- **Shape**: Choose between 'circle' or 'ellipse'.
- **Size**: Select from 'closest-side', 'farthest-side', 'closest-corner', 'farthest-corner'. For details on these settings, see the [Mozilla Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/radial-gradient#size).
- **Position**: Define the central point of the gradient.

### Conic gradient controls:

- **Starting angle in °**: Specify the starting angle of the gradient between 0 to 360°.
- **Position**: Set the gradient's center.

## Change one setting at a breakpoint {#responsive-overrides}

Since Bricks 2.5, you can change an individual Gradient / Overlay setting at another breakpoint without recreating the whole gradient. Settings you leave unset inherit from the preceding applicable breakpoint.

For example:

1. At the base breakpoint, create a linear gradient with two colors and **Angle in °** set to `90`.
2. Switch to Mobile portrait.
3. Set only **Angle in °** to `0`.

The mobile gradient uses the inherited colors with the new angle. You do not need to add those colors again. Reset the local angle to return to its inherited value.

A breakpoint-specific **Colors** list replaces the inherited list as a whole. If you want different colors at that breakpoint, define the complete color list there.

The local **Colors** list can appear empty at the selected breakpoint while the canvas still uses the inherited colors:

![Mobile portrait Builder canvas shows a gradient using inherited colors, with only Angle in degrees set locally to 0.](https://academy.bricksbuilder.io/assets/builder/release-2.5/gradient-mobile-context.webp)

<div className="screenshot screenshot--control-panel">

![Gradient / Overlay controls with a local angle of 0 and no colors repeated in the local Colors list.](https://academy.bricksbuilder.io/assets/builder/release-2.5/gradient-mobile-panel.webp)

</div>

## Custom gradients {#custom-gradients}

Choose **Type > Custom** to reuse a gradient from a CSS variable or paste a complete CSS gradient function.

The **Value** field expects the value of `background-image`, such as:

```css
var(--hero-gradient)
```

Or enter the gradient directly:

```css
linear-gradient(135deg, #152238 0%, #4263eb 100%)
```

Enter only the value, without `background-image:` or a trailing semicolon. Bricks uses this value directly instead of building a gradient from the color controls.

**Colors**, **Angle**, **Repeat**, and the radial or conic controls are hidden for **Custom**. Define the angle, stops, and repeating behavior in the value itself. **Apply to** and **CSS selector** remain available, so the same custom gradient can be used for a background, overlay, or text.

---

# Hover Styles

Source: https://academy.bricksbuilder.io/builder/styling/hover-styles/

*Style hover states in Bricks so links, buttons, cards, and other interactive elements respond consistently.*

Bring your site to life and boost visitor engagement by styling the hover state of any interactive element.

In the builder, select the element or class you want to style. Open the pseudo-class menu and choose `:hover`. Any styles you add while `:hover` is active are saved to that hover state instead of the default state.

Use the same pseudo-class workflow for global classes, element ID styles, and other supported states. Learn more in [Styling Element States & Parts](https://academy.bricksbuilder.io/builder/styling/pseudo-classes/).

---

# Global CSS Classes

Source: https://academy.bricksbuilder.io/builder/styling/global-css-classes/

*Use global CSS classes in Bricks to apply shared styles across multiple elements and keep designs easier to maintain.*

A global CSS class is a reusable Bricks style target. Instead of styling one element's ID only, you create a class, assign it to one or more elements, and edit the class visually with the same controls you use for element styling.

Use global classes for repeated design decisions: buttons, cards, grids, spacing wrappers, headings, badges, form rows, or any element pattern that should stay consistent across a page or site.

https://youtu.be/V9bzI6poe-Y

## The mental model

Every element in Bricks has an element ID. When no global class is selected, visual style controls apply to that element ID only.

When a global class is selected as the active selector, style controls apply to the class instead. Any element that uses that class can receive the same class styles.

Think of the selector field at the top of the element panel as the current styling target:

- `#my-element`: you are styling only that element.
- `.card`: you are styling the global class named `card`.
- `.card:hover`, `.card::before`, or another selector/pseudo state: you are styling that state or selector for the class.

The important part is the active class state. Adding a class to an element and selecting that class are related, but not identical:

- Assigned class: the element uses the class on the frontend.
- Active class: the builder controls currently write styles to that class.

If you add `.card` to an element, then deselect the class, you are back to styling the element ID. If you select `.card`, your style changes update the class.

## Class styles vs element ID styles

Element ID styles are more specific than global class styles. If the same CSS property is set on both the element ID and a global class, the element ID style usually wins.

Use that on purpose:

- Put shared defaults on the class.
- Put one-off overrides on the element ID.
- If a style is meant to be reusable, avoid leaving the same property on the element ID.

> **Note**
>
> If a class appears not to work, check whether the selected element already has the same property set on its element ID, page settings, or custom CSS.

## How to create a global class

![](https://academy.bricksbuilder.io/assets/adding-global-classes-bricks.png)

1. Select any element by clicking on it in the canvas or via the structure panel.
2. Click the selector input that shows the element's ID under its name in the left panel.
3. Type a class name in the class input.
4. Press `Enter` or click the save icon.
5. Select the class so it becomes the active selector.
6. Change style controls as needed.

Bricks accepts class names with or without a leading dot. The builder stores the class name without the dot and displays it as `.class-name`.

You can enter more than one class name separated by spaces or commas when creating classes. Bricks creates the missing classes and reuses existing classes with the same name.

## Generate classes from a structure

Starting in Bricks 2.5, right-click a parent element in the Structure panel and select **Generate classes** to propose class names for it and its descendants. You can add classes, move ID styles into them, or review existing names before choosing a global rename or a copy for the selected elements.

See [Generate Classes](https://academy.bricksbuilder.io/builder/styling/generate-classes/) for naming options, style transfer, and shared-class review.

## Assign an existing class to an element

1. Select the element.
2. Open the selector/class dropdown at the top of the element panel.
3. Search for the class name.
4. Click the class to add it to the element.

The class then appears in the element's active class list. Click the class chip to make it active for editing. Click the close icon on the chip to remove it from the element.

Removing a class from an element does not delete the global class. It only removes that class assignment from the selected element.

## Deselect a class before styling the element itself

When a global class is active, the style controls edit the class. To return to the element ID:

1. Click the active selector field.
2. Choose the element ID entry, or click the clear icon.
3. Confirm the selector field shows the element ID instead of the class name.

This is the safest way to avoid accidentally changing every element that uses the class.

## Multiple classes on one element

An element can have multiple global classes. This lets you separate responsibilities:

```text
.button
.button--primary
.margin-top-l
```

A common pattern is:

- One base class for structure and default styling.
- One modifier class for a variation.
- One utility class for a single property such as spacing or color.

When two classes set the same property with similar specificity, normal CSS cascade rules decide the final value. Avoid relying on conflicting class definitions as your main workflow. It is clearer to keep each class focused.

Starting in Bricks 2.4, admins can enable **Output global class CSS in Class Manager order** under [Bricks settings](https://academy.bricksbuilder.io/builder/setup/settings/#miscellaneous). When enabled, same-specificity global class rules follow the class order in the Class Manager. When disabled, Bricks uses the previous output order based on how classes are encountered on rendered elements.

## Classes within component variants {#component-variants}

While editing a component, select a variant other than **Base**, then activate a global class. Style changes apply to matching elements within that variant. Base instances and elements outside the variant keep the class's base styles.

These overrides are shared by instances using the same class and variant. See [Style a global class within a variant](https://academy.bricksbuilder.io/builder/features/components/#variant-classes) for the workflow and how duplicated components share these styles.

## Pseudo classes and custom selectors

Global classes can have pseudo-class and custom-selector styles.

Use pseudo classes for states such as:

```text
:hover
:focus
:active
```

Use custom selectors when you need to style a child or related selector from the class context. For example, you might style an icon inside a card class, or a nested heading inside a reusable wrapper.

When a selector starts with `:`, Bricks attaches it directly to the class selector. Other selectors are treated as nested selectors.

> **Tip**
>
> Use class selectors for reusable states and child styling. Use element ID selectors only for one-off exceptions.

## Dynamic class styles in query loops {#dynamic-data-in-query-loops}

Since Bricks 2.5, dynamic data in supported global-class style controls resolves for each query-loop item. A shared card class can use `{featured_image}` as its background while each card displays the image belonging to its own post.

For a post-card background:

1. Add a Block or Container and enable **Use Query Loop**. Configure a Posts query with posts that have featured images.
2. Assign a global class, such as `academy-demo-card`, to the repeated element. Select its class chip so the class is the active styling target.
3. Open **Style > Background** and choose **Featured image** from the background image's dynamic-data picker.
4. Give the card a height or padding so the background has visible space. Add a Heading using `{post_title}` if the cards need titles.
5. Save, reload the Builder, and check the frontend. Each card should show its own post's featured image, with the same shared class settings.

<div className="screenshot screenshot--control-panel">

![The academy-demo-card global class active on a Journal card, with featured_image selected as its background image.](https://academy.bricksbuilder.io/assets/builder/release-2.5/dynamic-class-panel.webp)

</div>

![Coastal notes, Studio materials, and Quiet forms cards showing different featured-image backgrounds through the same global class.](https://academy.bricksbuilder.io/assets/builder/release-2.5/dynamic-class-result.webp)

The value follows the current query context. In a nested loop, it resolves against the inner loop item, rather than the outer item or the page being edited. Reusing the class in another loop does not force both loops to use the same post's data. See [Dynamic data in nested loops](https://academy.bricksbuilder.io/builder/dynamic-content/query-loop/#dynamic-data-in-nested-loops).

Use the visual style controls, including their responsive and class-selector settings. This support does not make dynamic tags in a class's handwritten **Custom CSS** resolve separately for every loop item. Element-level style overrides still keep their normal priority over class defaults.

Bricks generates additional dynamic CSS for the styled loop items. Keep large loops and classes with many dynamic style values in mind when checking frontend output size. A post without a featured image still needs an intentional fallback or empty-state design.

## Copy, paste, reset, and rename class styles

The class selector actions let you work with styles without manually copying CSS:

- Copy styles from an element ID or class.
- Paste styles into an element ID or class.
- Reset styles on an element ID.
- Reset styles on a class.
- Rename the element CSS ID or the active class.

When a class is renamed, Bricks updates the class name and also updates custom CSS stored inside that class where the old class root selector is used.

Renaming a class does not rename unrelated CSS that you wrote outside Bricks-managed class settings.

## Locked classes

Locked classes cannot be edited until they are unlocked. This protects shared design-system classes from accidental changes while still allowing them to be assigned where permissions allow.

If a class is locked and you cannot edit it, check whether your user role has permission to lock, unlock, and edit global classes.

## Bulk editing

When multiple elements are selected, the global classes panel shows classes that all selected elements have in common. You can add or remove a class across the selected elements.

Bulk editing is useful for applying a shared utility or layout class to multiple elements. It is not the right place to do detailed per-element cleanup.

## Permissions and disabled interface

Administrators can control access to global class features. Depending on your permissions, you may be able to:

- Create global classes.
- Edit global classes.
- Assign or unassign classes.
- Delete global classes.
- Lock or unlock classes.
- Copy and paste global class styles.

Administrators can also disable the Global Class Manager under `Bricks > Settings > General > Disable global class manager`. That hides the manager tab. Element-panel class actions are controlled by the global-class permissions above.

## Classes in drafts

When you edit a class inside [a draft](https://academy.bricksbuilder.io/builder/interface/drafts/#shared-data), changes affecting live content stay held until publication. Classes that do not affect live content are saved to the site's class library immediately, ready to use on other pages and templates.

## Relationship to Class Manager

The element panel is where you apply a class and edit the active class while working on an element.

The Global Class Manager is where you maintain the class library: custom CSS for a selected class, categories, bulk renaming, locks, trash, import/export, usage filters, and conflict review.

You can create and use classes from either workflow, but they serve different jobs:

- Element panel: "Use or edit this class on this element."
- Class Manager: "Maintain the whole class system."

## Recover class changes

Since Bricks 2.5, [Global data revisions](https://academy.bricksbuilder.io/builder/interface/global-data-history/) record earlier class values and supports per-item recovery.

## Relationship to utility classes

Some Style Manager features can generate utility classes from colors or variable scales. Those utility classes are stored as global classes too, so they can appear in the class list and be assigned like other classes.

Generated utility classes are best used as small, single-purpose classes. Avoid editing them into large component classes unless that is intentional.

## Troubleshooting

### The class is assigned, but the style does not show

Check these first:

1. Is the class selected as the active selector when you edit it?
2. Does the element ID already set the same property?
3. Is the class locked?
4. Does the class have styles for the current element type?
5. Is the class output affected by custom CSS with higher specificity?

### I changed a class and many elements changed

A global class shares its styles across elements. For a change to one element, clear the active class and style the element ID, or create a modifier class. Within a [component variant](#component-variants), class overrides apply to matching elements using that variant.

### I cannot create or edit a class

Check your builder permissions and whether the Global Class Manager is disabled in Bricks settings.

### A class from an imported template conflicts with an existing class

Bricks tracks classes by ID and name. If an imported class has the same ID or name as a local class, Bricks may map it to the existing class or ask you to review the conflict, depending on your import settings.

Review conflicts before accepting imports on production sites, especially when classes are part of a design system.

### An imported class has no name or ID

Starting in Bricks 2.5, you can [recover classes with missing names or IDs](https://academy.bricksbuilder.io/builder/styling/global-class-manager/#classes-with-missing-names-or-ids) in the Class Manager. A class with a missing name can be renamed or moved to trash. A class with a missing ID has a separate **Remove** action and cannot be restored from trash.

---

# Masonry Layout

Source: https://academy.bricksbuilder.io/builder/styling/masonry-layout/

*Create masonry-style layouts in Bricks and understand the current options and constraints for staggered grids.*

Starting with version 1.11.1, you can easily apply a masonry layout to any layout element in Bricks.

The new Masonry Layout controls are available under `Style > Layout > Masonry` for all layout elements (Section, Container, Block, Div).

![](https://academy.bricksbuilder.io/assets/masonry-layout-controls.png)

Bricks utilizes the [IsotopeJS](https://isotope.metafizzy.co/) library to create the masonry layout, which it also uses for the **Image Gallery** and **Posts** elements, for optimal performance.

## How It Works {#how-it-works}

When the Masonry layout is enabled, all direct child elements become masonry items.

You can customize the number of columns and adjust spacing for different breakpoints to achieve a responsive layout.

> **Note**
>
> **Tip:** Ensure that no conflicting CSS styles are applied to the masonry-enabled element, as they may interfere with the masonry layout. It’s best to clear all custom styles for the element to allow the masonry effect to work smoothly.

You can also use the masonry layout to wrap items in a **query loop** for a dynamic grid effect. This is particularly useful for layouts with posts, products, or any repeated content, enabling you to display query items in a visually engaging, staggered grid format.

![](https://academy.bricksbuilder.io/assets/masonry-layout-example-query-loop.png)

## Use Bricks Interaction Animation

If you want to apply custom animations using the **Interactions** panel (e.g., setting an **Entry Viewport Trigger** and **Start Animation** for masonry children), you can disable the default masonry animations by setting **Transition: Duration** to `0`.

This prevents any overlap between the default masonry transitions and your custom animations, ensuring a smoother effect.

![](https://academy.bricksbuilder.io/assets/masonry-layout-disable-animation.png)

## Troubleshooting {#troubleshoot}

### Custom CSS Conflicts

If the masonry columns don’t align with your settings, inspect the CSS styles applied to the child elements. Styles such as **width**, **flex-basis** or **align-self** within flex layouts can override the masonry column settings. Adjust or remove these styles to ensure the masonry layout functions as expected.

### Dynamic Content Updates via Custom JavaScript/AJAX

If you have custom code/plugins that adds masonry child nodes via JavaScript or AJAX, it’s likely that the masonry layout may not update correctly. To fix this, you can manually refresh the masonry instance by running the following JavaScript.

```php
bricksUtils.updateIsotopeInstance('BRICKS_ID');

```

Replace `'BRICKS_ID'` with the specific ID of your masonry element. This function will reinitialize the masonry layout to accommodate the new nodes, ensuring the layout remains intact.

![](https://academy.bricksbuilder.io/assets/masonry-copy-bricks-id-2.png)

---

# Understanding The Layout

Source: https://academy.bricksbuilder.io/builder/styling/layout/

*Understand the Bricks layout model so you know when to use sections, containers, blocks, divs, flexbox, and grid.*

Bricks has four layout elements (since 1.5) to group & lay out your content in a fast, predictable, and streamlined approach:

- **Section**: Use to structure/divide your page (think: one topic per section)
- **Container**: Contain elements at 1100px width (centered)
- **Block**: Flexbox with 100% width (e.g. column)
- **Div**: Plain, unstyled div (grows according to inner elements)

![](https://academy.bricksbuilder.io/assets/bricks-layout-elements-1024x626.png)

<figcaption>

Two-column layout inside a section

</figcaption>

If you are new to web design, we recommend using the Section, Container, and Block element. As they come with presets that work well out-of-the-box without having to configure commonly used settings for every layout element.

![](https://academy.bricksbuilder.io/assets/Bricks-1.5-Layout-Elements.png)

**The Section, Container, & Block element are just Divs with some presets**. By default they use the [flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox) layout model. So you can easily direct, align, and space out elements inside of them.

**The Div element is the most basic element to group & lay out your content.** In Bricks the Div is plain (no predefined styles). So you can style it any way you want.

All layout elements expose a **Display** control. You can keep the flex defaults, switch to `grid` to use CSS grid controls, or use `block`, `inline-block`, `inline`, or `none` when the layout calls for it.

You can customize the defaults of any layout element in your [Theme Styles](https://academy.bricksbuilder.io/builder/styling/theme-styles/).

Quick overview of the main properties of each layout element:

| **Element ** | ** Tag** | **Display** | **Width** | **Where To Use** |
| --- | --- | --- | --- | --- |
| Section | `section` | flex | 100% | Root level |
| Container | `div` | flex | 1100px | Inside Section |
| Block | `div` | flex | 100% | Inside Section or Container |
| Div | `div` | No Bricks display preset | - | Anywhere |

## Section {#section}

Use sections as the outermost building block. To separate & space out individuals parts of your page.

A section takes up 100% of the available width. It adjusts in height according to its content. Sections are stacked on top of one another.

When adding a new Section, a "Container" element is automatically added inside the section.

You can remove this Container if you don't need to "contain" any other elements inside of it. As we did in the following hero section example:

![](https://academy.bricksbuilder.io/assets/bricks-hero-section-1024x576.jpg)

<figcaption>

Example: Hero Section (height: 100vh)

</figcaption>

You can overwrite the section defaults under Style Manager → Theme Styles → Element - Section.

To space out your sections, you can set the `margin` or `padding` to your liking. You can also change the default `display` and `height` values.

*Learn more: [Section element](https://academy.bricksbuilder.io/builder/elements/layout/section/)*

## Container {#container}

A Container is automatically centered, and has a default width of 1100px. Which you can customize under Style Manager → Theme Styles → Element - Container.

Place your Container inside a Section. And Block / Div elements inside your Container for a multi-column or multi-row layout.

The following screenshot shows a Container (with 60px `padding`) inside a Section (with `background-image`):

![](https://academy.bricksbuilder.io/assets/bricks-container-inside-section-1024x576.jpg)

*Learn more: [Container element](https://academy.bricksbuilder.io/builder/elements/layout/container/)*

## Block {#block}

The Block element provides the same controls as the Container (layout, query loop, etc.). The difference is that the Block uses a default width of 100% instead of a predefined 1100px width like the Container.

Use the Block element to create equal column/row layouts inside a Section or Container.

*Learn more: *[Block element](https://academy.bricksbuilder.io/builder/elements/layout/block/)

### How To Create Multi-Column Layouts {#columns}

To create a three-column layout inside a Container:

1. Select the Container
2. Change "Direction" to "Horizontal"
3. Click the little "+" icon on the canvas 3x to insert 3 Block elements.

The result should look like this:

![](https://academy.bricksbuilder.io/assets/bricks-blocks-inside-container-1024x459.jpg)

<figcaption>

Section > Container > 3 Blocks: 3-column-layout

</figcaption>

The fastest way to create a multi-column layout is to select the Container, click the little "column" layout icon on the canvas, and select the pre-defined column layout of your choice:

![](https://academy.bricksbuilder.io/assets/bricks-insert-layout-tool-1024x293.jpg)

<figcaption>

"Insert Layout" Tool

</figcaption>

[By default](#default), the inserted layout consists of "Block" elements. The "Column" label is just that: a label. It's still a Block element. Visible by the icon in the structure panel. You can also see the element name when you hover over the element icon in the structure panel:

![](https://academy.bricksbuilder.io/assets/bricks-3-column-block-layout-1024x256.jpg)

## Div {#div}

The Div element is the most generic element to group and lay out your content.

In contrast to the other layout elements, **the Div element in Bricks is completely unstyled**. Giving you 100% freedom regarding its markup & styling.

When used inside one of the other layout elements the Div grows and shrinks according to the elements it contains.

*Learn more: *[Div element](https://academy.bricksbuilder.io/builder/elements/layout/div/)

## Flowing content into CSS columns {#css-columns}

Since Bricks 2.5, **Style > Layout > Columns** lets text and other flowing content continue from one column into the next. This is useful for a long text passage. The [Block layout above](#columns) creates separate elements that you arrange beside each other; CSS columns divide the content inside one element.

Select the element containing the content and enter a column count, preferred column width, or both:

| Columns value | Result |
| --- | --- |
| `3` | Divide the available width into three columns. |
| `20rem` | Fit as many columns as the available width allows, using a preferred width of 20rem. |
| `3 20rem` | Use up to three columns, reducing the count when the available width cannot accommodate them at the preferred width. |
| `auto` | Let the browser use the automatic column layout. |

Use **Column gap** to set the space between columns. **Columns** also accepts CSS variables.

For example, add several paragraphs to a Text element, set **Columns** to `2`, and set **Column gap** to `2rem`. At a narrow breakpoint, set **Columns** to `1` so readers can follow the text without moving between short columns.

![Columns set to 2 and Column gap set to 2rem in the Layout settings, with text flowing into two columns on the canvas.](https://academy.bricksbuilder.io/assets/builder/layout/css-columns.webp)

For an element using flex or grid, change **Display** to `block` or `inline-block` before using CSS columns. Section, Container, and Block elements use flex by default. Use [CSS Grid](https://academy.bricksbuilder.io/builder/styling/css-grid-layout/) or flexbox when you need to position individual cards or other independent items in rows and columns.

## How to Insert, Wrap, and Convert layout elements {#actions}

You can right-click on any layout element to reveal the context menu. From there you can "Insert", "Wrap", and "Convert" layout elements with one click.

The screenshot below shows how to convert a root Container to a Section by right-clicking on the "Hero" Container in the structure panel, and then selecting the "Section" icon under "Convert":

![](https://academy.bricksbuilder.io/assets/bricks-1.5-context-menu-convert-to-section-1024x550.jpg)

<figcaption>

Context menu: Convert "Container" into a "Section"

</figcaption>

When editing a layout element, you can insert any other layout element by hovering over the "+" icon on the canvas, which provides you with "Container", "Block", "Div" options.

Hold down "CMD / CRTL" to insert an element after the active element.

![](https://academy.bricksbuilder.io/assets/bricks-1.5-element-action-insert.png)

### Element actions: Setting the default element {#default}

Under "Bricks → Settings → Builder → Element actions" you can change the layout element that's being used by default for "Insert", "Wrap", and the "Layout" tool:

![](https://academy.bricksbuilder.io/assets/bricks-1.5-setting-element-actions-1024x363.png)

### Optional: Converting your Container-based layout

To convert your existing "Container"-based site to use the new "Section" & "Block" elements, you can run the Converter with the **'Convert "Container" to new "Section" & "Block" elements'** option enabled:

![](https://academy.bricksbuilder.io/assets/bricks-1.5-convert-container-to-section-block-1024x192.png)

<figcaption>

Located under: Bricks > Settings > General > Converter

</figcaption>

## Masonry layout {#masonry}

Starting at Bricks 1.11.1 you can enable the "Masonry layout" for all layout elements under `Style > Layout > Masonry`. Learn more at [/builder/styling/masonry-layout/](https://academy.bricksbuilder.io/builder/styling/masonry-layout/)

---

# Styling Element States & Parts

Source: https://academy.bricksbuilder.io/builder/styling/pseudo-classes/

*Style different element states and parts in Bricks with pseudo-classes, pseudo-elements, and responsive variants.*

Bricks lets you apply different styles to an element depending on its state (such as on mouse `:hover` or a `:visited` link) via pseudo-classes.

You can also apply different styles to specific parts of an element via pseudo-elements. Such as the `::first-letter` or the `::first-line`.

The video below shows how to work with pseudo-classes & pseudo-elements in Bricks (1.3.5+) and how you can add pseudo keywords yourself to Bricks:

https://youtu.be/38tXZSkw40U

<figcaption>

How to work with pseudo-classes & pseudo-elements in Bricks.

</figcaption>

> **Note**
>
> You can style pseudo-classes and pseudo-elements on individual elements, global classes, and in Theme Styles.

## How to edit a specific element state or part of an element

Click the cursor icon (**Selectors**) next to the selector field in the Element panel to toggle the pseudo-class menu:

![](https://academy.bricksbuilder.io/assets/toggle-pseudo-classes-1.png)

Click the text input to reveal all available pseudo-classes & pseudo-elements:

![](https://academy.bricksbuilder.io/assets/default-pseudo-classes.png)

## How to create your own pseudo-classes & pseudo-elements

By default, Bricks shows `:hover`, `:active` and `:focus` pseudo-classes, but you can add other pseudo-classes or pseudo-elements yourself.

Simply type out the pseudo-class or pseudo-element you want to create (such as `:visited`) and press enter or click the little save icon:

![](https://academy.bricksbuilder.io/assets/adding-other-pseudo-classes.png)

## Edit styles for element states or parts

Click the **Selectors** icon next to the selector field to open the pseudo-class menu. Another click inside the text input reveals all available pseudo-classes & -elements. Select the one you want to edit.

![](https://academy.bricksbuilder.io/assets/edit-styles.png)

The "active" pseudo keyword will now show highlighted in the right corner. The **Selectors** icon will appear highlighted as well, indicating you're now editing the styles for a pseudo-class or pseudo-element:

![](https://academy.bricksbuilder.io/assets/edit-states-styles.png)

In Bricks 2.5, use `%selector%` in an element’s **Style > CSS > Custom CSS** field to include the active pseudo-class. With `:hover` selected, for example, `%selector% { opacity: 0.8; }` changes the opacity on hover. See [Element-Specific Custom CSS](https://academy.bricksbuilder.io/builder/features/custom-code/#custom-css) for an example that also targets a child selector.

At this point, changing the styles controls will only affect the active pseudo-class or pseudo-element. To leave the state, open the Selectors menu and click it again. Avoid using X if you want to keep editing the active global class: X also deselects the class, so further changes apply to the element ID.

After that, you'll notice the input will show a little indicator of how many pseudo-classes or pseudo-elements are configured to this element or theme style:

![](https://academy.bricksbuilder.io/assets/pseudo-classes-assigned.png)

To clear the styles associated with a pseudo-class or a pseudo-element, open the dropdown list where you'll notice a little dot indicator for the states that have styles associated with them. To clear the styles of a specific state, click the dot indicator:

![](https://academy.bricksbuilder.io/assets/clear-styles-pseudo-classes.png)

## Deleting pseudo keywords

You can delete custom-added pseudo-classes or pseudo-elements (except the ones Bricks adds by default).

To do so, open the pseudo-class menu, reveal the dropdown, hover with your mouse over the pseudo keyword you want to delete. Then click the "bin" icon.

![](https://academy.bricksbuilder.io/assets/delete-pseudo-class.png)

> **Note**
>
> Deleting a custom pseudo keyword removes it from the list site-wide. Existing styles are kept. Add the keyword again to edit those styles.

## Example 1: Style a child class when a parent is hovered

Let's say there's a Div having a Heading element and that the heading has a class called `text--blue` with blue color text. Now you want to change the heading text to a different color when the Div is hovered.

For this:

1. Set a padding of say 40px all around for the Div element so the end result can be seen.
2. Select the Div.
3. Click the **Selectors** icon.
4. Click in the input field.
5. Type `:hover .text--blue` and hit return or click the Save (floppy) icon.
6. With the Div element still as the current element that is selected, go to STYLE → TYPOGRAPHY, click the Color control's circle and set your desired color.

Save and check the frontend. Hovering the Div should change the heading color.

Resources (list of available pseudo keywords):

[https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)

[https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)

---

# Global Variables Manager

Source: https://academy.bricksbuilder.io/builder/styling/global-variables-manager/

*Manage reusable design tokens in Bricks with Global Variables Manager for consistent spacing, sizing, and color values.*

The Global Variables Manager lets you create and maintain reusable CSS custom properties in Bricks.

Use global variables for values that should stay consistent across controls, classes, templates, and pages: spacing sizes, typography sizes, radii, layout widths, color values, shadows, or any repeated design token.

For example, instead of typing `clamp(1rem, 2vw, 1.5rem)` into several controls, create a variable named `text-m` and use `var(--text-m)` wherever that value is needed.

https://www.youtube.com/watch?v=K-c6OFHVhpQ

## Accessing the Variable Manager

To access the Variable Manager, click the **Style Manager** icon in the builder toolbar. Then select the **Variables** tab.

The **Categories** column lists your variable categories next to **All** and **Uncategorized**. Color palettes from the [Color Manager](https://academy.bricksbuilder.io/builder/features/color-manager/) appear there too, marked with a **COLORS** badge, because every palette color is also a CSS variable (for example `moss` for `var(--moss)`).

![Style Manager Variables tab with the categories All, Uncategorized, Radius, Shadows, Layout and two color palettes, next to the variable list.](https://academy.bricksbuilder.io/assets/bricks-style-manager-variables-categories.webp)

You can disable the Variable Manager under `Bricks > Settings > General > Disable CSS variables manager`.

The variable picker value display can be hidden under `Bricks > Settings > Builder > Variable dropdown: Hide value`.

## The mental model

Global variables are stored as site-level Bricks data. A variable has:

- An internal ID.
- A name, stored without the leading `--`.
- A value.
- An optional category.

On the frontend, Bricks outputs variables as CSS custom properties with the `--` prefix:

```css
:root {
  --text-m: clamp(1rem, 2vw, 1.5rem);
}
```

In a Bricks control or CSS field, use the variable like this:

```css
var(--text-m)
```

Bricks only outputs variables that have a name and a non-empty value.

## Create a variable

1. Open **Style Manager > Variables**.
2. Optional: select the category the variable belongs to. A new variable is added to the selected category. To create a category, type its name into **New category name** below the list and press `Enter`; the new category is selected right away.
3. In the **New variable name** field, enter a name without the leading `--`, such as `space-m`. Bricks adds the `--` prefix for you.
4. In the **Value** field, enter the value, such as `clamp(1rem, 2vw, 2rem)`.
5. Press `Enter` or click the save icon at the end of the row.
6. Click **Save** in the Style Manager toolbar to store your changes.

If you paste a name that starts with `--` or `var(--...)`, Bricks normalizes it to the stored variable name.

Variable names must be unique. Bricks also prevents duplicate variable names that conflict with variable-based colors in the Color Manager.

![](https://academy.bricksbuilder.io/assets/bricks-css-variables-manager.png)

## Use variables in controls

Many builder controls include a variable picker: the small CSS icon at the end of the field. Open the picker and select a variable to insert it into the active control.

The picker has a search field and groups the variables by category, including **Uncategorized** and your color palettes. Open a group to see its variables.

The picker inserts a `var(--name)` reference. If the sides of a control are linked, such as the four corners of **Border > Radius**, picking a variable for one side sets all linked sides. You can also type `var(--name)` manually in controls that accept CSS values.

<div className="screenshot screenshot--control-panel">

![Border settings of an image. The radius fields show var(--radius-card), and the open variable picker lists the groups Uncategorized, Radius, Shadows, Layout, Default and Fernlow.](https://academy.bricksbuilder.io/assets/bricks-variable-picker-categories.webp)

</div>

Variables are useful in:

- Element ID styles.
- Global class styles.
- Theme Styles.
- Page settings.
- Custom CSS fields.
- Other Bricks-managed style settings that accept CSS values.

## Update, rename, duplicate, and delete variables

Click a variable in the list to select it. A selected variable's name and value become editable in place: change them and press `Enter`. Clicking the same row again clears the selection.

To select several variables, click the first one and `Shift`-click the last one, or use the select-all checkbox in the list header. With more than one variable selected, an **Edit** panel opens next to the list with three tabs:

- **Rename**: rename the selected variables at once with **Find** and **Replace with**, **Add prefix**, or **Add suffix**. The **Preview** shows the new names before you click **Rename**.
- **Categorize**: move the selected variables into a category. Choose it under **Category** and click **Update**. This tab appears once at least one category exists.
- **Duplicate**: create copies of the selected variables.

The list header also has icons to export the selected variables, move them to the trash, and clear the selection. You can reorder variables by drag and drop.

![Variables tab with card-shadow and card-shadow-hover selected. The Edit panel shows the Rename tab with Find card-shadow, Replace with shadow-card, and the preview of the new names.](https://academy.bricksbuilder.io/assets/bricks-variables-bulk-rename.webp)

When a variable is renamed, Bricks updates Bricks-managed references from `var(--old-name)` to `var(--new-name)` in builder data. This update runs in the builder and again on save.

> **Note**
>
> Variable rename updates apply to Bricks-managed data. A `var(--old-name)` typed into an element's **Custom CSS** field keeps the old name, and so does CSS written outside Bricks-managed settings. Update those references manually.

### If a rename cannot finish {#rename-recovery}

In Bricks 2.5, updating variable references can continue across several save requests. Wait for **Save** to finish before leaving the Builder. If Bricks reports that a pending rename or stylesheet update was retained, save again to retry the remaining work.

A repair notice can list affected locations as `site:post` IDs. Keep those IDs and the full message when investigating the affected pages or contacting support. Bricks retains compatibility aliases while some references still need repair, so old names can continue resolving during recovery.

Until repair or compatibility-stylesheet cleanup completes, Bricks may block adding, removing, or renaming variables or palette colors, and imports that include those resources. Existing value changes and unrelated edits can still be saved when the repair notice permits them. Finish the retained work before attempting another identity change. **Force Save** is not a way to bypass this recovery guard.

## Categories

Categories organize variables in the manager and picker. They do not change the variable name by themselves.

You can:

- Create categories.
- Rename categories.
- Reorder categories.
- Filter variables by category.
- Export categories with selected variables.

If a variable has no category, or its category no longer exists, Bricks treats it as uncategorized.

## Search, sorting, and usage filters

Use the manager header to narrow the variable list:

- **Name (Include)** shows only variables whose names contain the text.
- **Name (Exclude)** hides variables whose names contain the text. Combine both, for example `shadow` included and `hover` excluded.
- **Sort** orders the list alphabetically.
- **Filter** shows only the variables **Used on this page** or **Unused on this page**. A selected filter appears as a tag in the field; click its remove icon to clear it.

![](https://academy.bricksbuilder.io/assets/bricks-css-variables-manager-subheader.png)

Usage filters are helpful for cleanup, but review before deleting. A variable can be unused on the current page and still be used elsewhere.

## Scales and utility classes

Style Manager scales use variable categories. A typography or spacing scale is stored as a variable category with scale settings.

A scale can generate variables such as:

```text
text-xs
text-s
text-m
text-l
space-xs
space-s
space-m
space-l
```

Scale categories can also define utility class patterns. For example:

```text
Class name: text-*
CSS property: font-size
```

For a variable named `text-m`, Bricks can generate:

```css
.text-m {
  font-size: var(--text-m);
}
```

If a class pattern does not contain `*`, Bricks appends the scale step name to the class pattern.

Generated utility classes are part of the Style Manager CSS output and are also reflected in the builder preview.

## CSS output

Global variables with non-empty values are output as `:root` CSS custom properties.

Bricks also generates a Style Manager CSS file when relevant Style Manager data changes. That file can contain:

- Color palette variables.
- Color utility classes.
- Variables from scale categories.
- Utility classes generated from scale categories.

If the Style Manager CSS file exists, Bricks enqueues it on the frontend. If file generation fails because of filesystem permissions, cache configuration, or another environment issue, regenerate Bricks CSS files and check the site's file permissions.

## Exporting and importing variables

Export and import variables to reuse the same set across Bricks sites.

### Exporting variables

You have two options for exporting variables:

1. **Export all:** Click the export button at the top of the manager to export all variables and categories.

![](https://academy.bricksbuilder.io/assets/bricks-css-variables-manager-export-all.png)

2. **Export selected:** Select one or more variables and click the export-selected icon in the variables column.

![](https://academy.bricksbuilder.io/assets/bricks-css-variables-manager-export-selected-1024x682.png)

Selected exports include the categories used by the selected variables.

### Importing variables

You can import variables in three ways:

**Importing via JSON file:** In the import popup, drag and drop a JSON file containing exported variables.

![](https://academy.bricksbuilder.io/assets/bricks-css-variables-manager-import-1024x682.png)

![](https://academy.bricksbuilder.io/assets/bricks-css-variables-manager-import-file-1024x682.png)

When importing a JSON file, Bricks adds variables that do not already exist by name. If the file includes categories, Bricks can also import categories that do not already exist by name.

**Manual text entry:** You can manually enter variables into a textarea. This is useful for quickly importing variables from a child theme, custom plugin, stylesheet, or snippet.

The expected format is a semicolon-separated list of CSS variable definitions:

```css
--bricks-color-primary: #ffd64f;
--bricks-color-secondary: #fc5778;
--bricks-text-dark: #212121;
```

![](https://academy.bricksbuilder.io/assets/bricks-css-variables-manager-import-textarea-1024x682.png)

Manual imports add variables that do not already exist by name.

**Importing from remote templates:** When inserting a remote template, Bricks can offer to import variables from the remote source. Remote template variables are matched by name. New variables can be imported; existing local variables with the same name are not duplicated.

Remote template variable categories are not imported with the template variables, so imported variables may appear uncategorized.

## Best practices

- Name variables by purpose: `space-m`, `radius-card`, `text-step-2`.
- Use variables for repeated values, not every one-off value.
- Keep values valid CSS for the controls where you plan to use them.
- Prefer scale-generated variables for typography and spacing systems.
- Avoid renaming variables casually on production sites with lots of custom CSS.
- After large variable changes, regenerate Bricks CSS files and review important templates.

## Troubleshooting

### A variable does not appear in the picker

Check whether the variable exists, has a valid name, and whether the current control supports variable insertion.

### A variable exists but does not output CSS

Check whether it has a non-empty value. Bricks skips variables with empty values.

### A renamed variable still appears in custom CSS

Bricks updates Bricks-managed `var(--old-name)` references. External stylesheets, child theme CSS, custom plugin CSS, or manually written code outside Bricks-managed data may still need manual updates.

### Imported variables are uncategorized

Remote template variable imports do not import variable categories. JSON imports can import categories when the file includes them and you confirm the category import.

### Utility classes are missing

Check that the variable category is a scale, that utility classes are configured for that scale, and that Bricks can generate and enqueue the Style Manager CSS file.

---

# Scroll Snap

Source: https://academy.bricksbuilder.io/builder/styling/scroll-snap/

*Use CSS Scroll Snap in Bricks to create scroll-controlled sections, sliders, and other snapping layouts.*

With the introduction of scroll snapping in Bricks 1.9.3, enhancing your web pages with sophisticated scrolling effects has never been easier.

In our latest video, we provide a step-by-step guide on using scroll snap in Bricks, including how to set it up on a page and fine-tune it for individual elements.

https://www.youtube.com/watch?v=LoKCda8uDNw

## Page-level scroll snap

Open the page settings and use the **Scroll snap** controls to set the page scroll snap **Type**. Bricks applies `scroll-snap-type` to `html` and, by default, applies snap alignment to `.brxe-section`.

You can change the **Snapping elements selector** if your snap items are not sections. The **Align**, **Margin**, **Padding**, and **Stop** controls let you fine-tune the snapping behavior.

## Element-level scroll snap

Layout elements also expose scroll snap controls under their layout settings. Use these when a specific element should become its own scroll snap container or when you need element-level snap alignment, margin, or stop behavior.

> **Note**
>
> Scroll snap is disabled inside the builder preview. Check the page on the frontend to verify the actual snapping behavior.

For an in-depth look at the CSS properties behind this feature, such as `scroll-snap-align`, `scroll-snap-type`, and more, please visit [https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap)

---

# Shape Dividers

Source: https://academy.bricksbuilder.io/builder/styling/shape-dividers/

*Add and style shape dividers in Bricks to separate sections with SVG-based visual transitions.*

Give your design an edge by adding an unlimited number of shape dividers such as tilts, drops, grids, clouds, strokes, triangles, waves, etc. to layout elements: Section, Container, Block, and Div.

Shape dividers are available in the element style panel under **Shape Dividers**. You can add multiple dividers, choose a bundled shape or custom SVG, and control fill color, front/back placement, flipping, overflow, size, rotation, alignment, and offsets.

https://youtu.be/rXhgQ5fsKDc

---

# Theme Styles

Source: https://academy.bricksbuilder.io/builder/styling/theme-styles/

*Set up Bricks theme styles so colors, typography, buttons, forms, and other defaults stay consistent across the site.*

Theme Styles are site-level style defaults in Bricks. Use them to define the baseline look for pages, templates, and elements: typography, links, colors, contextual spacing, buttons, forms, images, layout elements, popups, and other element defaults.

Theme Styles are not a replacement for global classes or element styles. They are the broadest styling layer. More specific styles can override them.

Use Theme Styles for defaults that should apply to a context. Use global classes for reusable patterns. Use element ID styles for one-off exceptions.

## Access Theme Styles

Open the builder, click the **Style Manager** icon, and select **Theme Styles**.

To create a Theme Style:

1. Open the Theme Styles selector.
2. Type a name.
3. Press `Enter` or click the save icon.
4. Select the Theme Style.
5. Add conditions.
6. Configure the style groups.

https://youtu.be/SgTBp34J3CQ

## The mental model

A Theme Style has two important parts:

- Conditions: where the Theme Style applies.
- Settings: which defaults it outputs.

On each frontend request, Bricks checks the Theme Style conditions against the current context. Matching Theme Styles become active. Bricks then generates CSS from the active Theme Style settings.

The builder also calculates the active Theme Style for the page you are editing, so the Theme Styles panel can show active styles separately from other styles.

## Style hierarchy

Theme Styles are baseline styles. They are output before more specific Bricks-managed CSS such as global classes, page settings, template content, element settings, and popup styles.

Practical result:

- Theme Style sets the default.
- Global class styles can override matching Theme Style defaults.
- Page settings can override matching Theme Style defaults.
- Element ID styles can override matching Theme Style defaults.
- Custom CSS with stronger selectors or later output can override Theme Styles.

Example:

1. Theme Style sets all buttons to black text.
2. A global class `.button--primary` sets button text to white.
3. A specific button ID sets text to red.

The specific button ID wins for that button because it is more specific and output later.

## Conditions {#conditions}

Open the **Conditions** control group to tell Bricks where on your site this Theme Style should be used.

To apply a Theme Style to your entire website, open **Conditions**, click **Add Condition**, and select **Entire website**. When you create the first Theme Style on a site, Bricks adds the **Entire website** condition for you.

You can set as many Theme Style conditions as you want.

For example, to apply a Theme Style to two specific landing pages and your home page:

1. Add a condition for the individual landing pages.
2. Add another condition for **Front page**.

The Theme Style matches when any non-excluded condition matches the current context.

### Exclude condition {#exclude}

Since Bricks 1.3.6 you can set exclude conditions for any Theme Style. To exclude a specific condition, toggle the exclude control. If the exclude condition applies, Bricks does not use that Theme Style for the current context.

![](https://academy.bricksbuilder.io/assets/theme-style-exclude-condition.png)

<figcaption>

Use this Theme Style everywhere except for the Privacy Policy page

</figcaption>

## Active Theme Style resolution

When multiple Theme Styles match a page, Bricks scores the matching conditions by specificity.

Common specificity order:

- Entire Website: broadest match.
- Archive or generic archive conditions.
- Post type conditions.
- Specific archive, term, search, error, or child conditions.
- Front page.
- Specific post/page IDs: most specific common match.

The exact match can depend on the current request, preview context, archive type, taxonomy, post type, multilingual translation, and custom condition filters.

By default, Bricks loads only the most specific matching Theme Style.

For example:

- Theme Style A targets **Entire Website**.
- Theme Style B targets **Pages**.
- Theme Style C targets a specific page.

On that specific page, Theme Style C is the most specific match and is the one Bricks loads by default.

## Loading Method {#loading-method}

Configure the Theme Styles loading method under `WordPress Admin > Bricks > Settings > General > Theme Styles: Loading Method`.

Options:

- **Most specific**: Default. Bricks loads only the most specific matching Theme Style.
- **Load all matching theme styles**: Bricks loads every Theme Style whose conditions match the current page.

Use **Most specific** when each context should have one complete Theme Style.

Use **Load all matching theme styles** when you intentionally stack Theme Styles, such as:

- A global typography Theme Style for the entire site.
- A blog Theme Style for posts.
- A landing-page Theme Style for a small set of pages.

When loading all matching Theme Styles, Bricks keeps the matching styles ordered by condition specificity. If multiple active Theme Styles set the same property, the normal CSS cascade decides the final result. Avoid accidental overlaps by keeping each Theme Style focused.

## Style groups

The available groups depend on the active Bricks version, registered elements, and integrations. Core groups include:

- **Conditions:** where the Theme Style applies.
- **Stylesheet:** custom CSS for this Theme Style.
- **General:** broad site defaults.
- **Colors:** default color values.
- **Links:** link defaults and optional additional link selectors.
- **Contextual spacing:** spacing rules and default margin/padding cleanup.
- **Content:** content margin defaults.
- **Typography:** HTML and text defaults.
- **Popup:** popup defaults.
- **Elements:** defaults for supported elements such as Section, Container, Block, Div, Button, Heading, Image, List, Nav Menu, Post Content, Text, Video, and others.

Integrations can register additional Theme Style groups.

> **Note**
>
> If a group does not appear, the related element or integration may not be registered in your installation.

## WooCommerce form fields (since 2.5)

With WooCommerce active, open **Style Manager > Theme Styles > WooCommerce: Form fields** to set shared defaults for checkout, cart, and account forms in both the classic and v2 workflows.

The group includes field typography, padding, background, borders, placeholder and label styling, checkbox and radio indicators, and Select2 dropdown options. The option controls also cover the v2 Payment options and Shipping options elements; their indicators use the Radio settings.

These are defaults. State, element, and global class settings can override them. Quantity inputs are excluded, and the group does not style the regular Bricks Form element. Floating labels retain their reserved space above the input text.

![WooCommerce: Form fields Theme Styles with padding set to 14px vertically and 16px horizontally, a white background, and border controls.](https://academy.bricksbuilder.io/assets/builder/release-2.5/woo-form-controls.webp)

The shared defaults style the checkout fields on the frontend:

![Checkout billing fields use the shared padding, white background, and light border.](https://academy.bricksbuilder.io/assets/builder/release-2.5/woo-form-result.webp)

## Stylesheet group

The **Stylesheet** group lets you add custom CSS as part of a Theme Style.

This CSS is output with that Theme Style. It is not breakpoint-aware in the same way as generated control CSS, so use normal CSS and media queries when needed.

Use the Stylesheet group for CSS that belongs to the same Theme Style context. Use global custom CSS for site-wide code that should not depend on Theme Style conditions.

## Links and Buttons in WordPress content {#links-and-buttons}

The **Links** group styles ordinary text links in supported content elements. Its default selector excludes Bricks Buttons inside WordPress-sourced Post Content, including Buttons rendered as component blocks or shortcodes. Those Buttons keep their Button and component styles.

Use **Elements > Button** or the Button's own style controls and global classes to style Buttons. If a site deliberately needs Link styles on Buttons, add an explicit selector under **Links > Link: CSS selectors**, or use the [`bricks/link_css_selectors` filter](https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-link_css_selectors/).

When upgrading a site that previously relied on Link typography for these Buttons, review their appearance. If the site uses [external CSS files](https://academy.bricksbuilder.io/builder/setup/settings/#css-loading-method), regenerate Bricks CSS files after updating.

## Typography notes

Theme Styles can set typography defaults for HTML, body text, headings, links, and element-specific typography controls.

When multiple typography controls apply, Bricks orders the generated typography CSS so more specific heading settings can override broader heading settings.

If Style Manager scales are configured, the Style Manager can use the Theme Style HTML font size as the auto value for rem-based scale calculations unless Style Manager settings override it.

## Pseudo classes

Theme Styles can store pseudo-class settings, such as hover or focus states, for supported style groups.

Use pseudo-class settings for broad defaults. Use global classes when the state belongs to a reusable component pattern. Use element ID styles when the state is unique to one element.

## Export {#export}

1. Inside the builder, open **Style Manager > Theme Styles**.
2. Select the Theme Style you want to export.
3. Click the export icon.
4. Download the generated JSON file.

## Import {#import}

1. Inside the builder, open **Style Manager > Theme Styles**.
2. Click the import icon.
3. Select the Theme Style JSON file.
4. Upload it.

If a Theme Style with the same ID already exists in your installation, Bricks skips the import for that style. Rename or duplicate the source Theme Style before exporting if you need to import it as a separate style.

## Page Settings and Theme Styles

Page Settings apply to the current page or template and are output after Theme Styles. Use Page Settings for page-specific settings such as one-page navigation, page-level code, SEO/social values, or page-specific styling.

If a style should become the default for a group of pages, use Theme Styles. If it should affect one page or template, use Page Settings.

## Style Manager and Theme Styles

Theme Styles are one part of the Style Manager. They work alongside:

- Color Manager.
- Global Variables Manager.
- Global Class Manager.
- Style Manager settings and scales.

Theme Styles define broad defaults. Variables and color palettes provide reusable values. Global classes provide reusable patterns.

## Best practices

- Always add conditions. A Theme Style without conditions will not become active.
- Start with an Entire Website Theme Style for baseline typography, links, and broad element defaults.
- Use more specific Theme Styles only when a context really needs different defaults.
- Avoid setting the same property in many stacked Theme Styles unless you understand the cascade.
- Keep component-specific styling in global classes when the style belongs to a reusable pattern.
- Use the Stylesheet group for context-specific CSS, not unrelated global CSS.
- Test specific pages, archives, templates, and multilingual versions after changing conditions.

## Troubleshooting

### A Theme Style is not active

Check whether it has at least one condition, whether an exclude condition applies, and whether another Theme Style is more specific under the **Most specific** loading method.

### A broad Theme Style disappeared on a specific page

That is expected in **Most specific** mode when a more specific Theme Style matches the page. Switch to **Load all matching theme styles** only if you want styles to stack.

### A Theme Style control does not affect an element

Check whether the element has a global class, element ID style, page setting, or custom CSS overriding the same property.

### A group or control is missing

Theme Style groups depend on registered elements and integrations. If an element or integration is unavailable, its Theme Style group may not be shown.

### Custom CSS in the Stylesheet group is not responsive

The Stylesheet group is plain CSS. Add your own media queries if the CSS needs breakpoint-specific behavior.
