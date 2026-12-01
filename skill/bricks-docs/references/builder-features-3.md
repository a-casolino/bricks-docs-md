# Components

Source: https://academy.bricksbuilder.io/builder/features/components/

*Create reusable Bricks components, customize each instance through properties, and manage them from the Components library.*

Components let you create reusable elements. Each instance can be customized through properties.

While templates serve as blueprints for pages, components serve as blueprints for a specific element or group of elements, such as a button, card, navigation, or hero section. You can reuse a component throughout your site and customize each instance only where needed.

Any change to the main component automatically applies to every instance of that component. This keeps repeated structures and styles consistent across your website while still letting each instance use its own content, query, variant, or slot content.

https://www.youtube.com/watch?v=nNvcrK-vDDs

## How Components Work

A component is a saved element tree with one root element. Bricks stores the component definition separately from the page content. Each instance on a page points to that definition through its component ID and stores only its own instance-specific values, such as property overrides, a selected variant, and slot children.

When Bricks renders the page, it expands the referenced component definition into the page and applies the instance values. If an instance points to a component that no longer exists, that instance is skipped on the frontend.

## How to Create a Component

Create a component from most elements, except Template and Query Filter elements, by right-clicking the element and selecting the `Save as component` action. You need the **Create components** builder permission to create new components.

![](https://academy.bricksbuilder.io/assets/bricks-save-as-components.png)

In the popup, enter a name (required), category (optional), and description (optional) for your new component. Click `Create` to finish creating the component.

![](https://academy.bricksbuilder.io/assets/bricks-create-component-popup.png)

Once created, the selected element becomes a component instance. Bricks moves the original element tree into the component definition, replaces the page element with an instance that points to that component, and adds the component to the Components library.

## Components Library

![](https://academy.bricksbuilder.io/assets/bricks-components-panel.png)

You can access your components from the `Components` tab, located next to the `Elements` panel tab.

From here you can add a component to the canvas or structure panel via drag and drop or click, the same as any other element.

In Bricks 2.4, you can also manage components from the Builder Browser. Open the Browser from the folder icon in the builder toolbar, then select **Components**.

You can perform the following actions from the Components tab:

- **Import:** Import component JSON or ZIP files from another installation.
- **Export:** Export all components of your site as a JSON file. To export a specific component, hover over it and click the export action icon.
- **Delete:** Click the delete icon to enter delete mode. Once activated, hover over the component you want to delete and click the delete icon.
- **Edit:** Open the component properties panel from the component action icons.
- **Duplicate:** Create a copy of an existing component.
- **Use in block editor:** Toggle whether a component can be used as a block in the WordPress block editor, when the block editor integration is enabled.

Component actions are permission-gated. Inserting components, creating components, deleting components, editing component definitions, setting instance property values, and importing/exporting components are separate builder permissions.

Imported components with duplicate IDs are skipped. Exported component JSON also includes global classes used by the component's element settings and class properties.

## Component Manager in the Builder Browser

The Browser's Components view gives you a wider management screen for existing components.

From there you can:

- Search components.
- Filter by category.
- Show and filter components by element type (Bricks 2.5).
- Filter by usage: all usage, used on current page, used elsewhere, or unused.
- Switch between grid and list view.
- Import component JSON or ZIP files.
- Edit, duplicate, export, delete, or generate a screenshot for a component.
- Generate screenshots for the currently filtered component list.

Generating component screenshots requires the **Edit components** builder permission. Component import and export require the **Import/export components** builder permission. The **Used elsewhere** filter only shows components that are not used on the current page but are used on another page or template.

**Component screenshots** are enabled by default on new installations under **Bricks > Settings > Templates & components**. Disable the setting to stop automatic and manual generation and hide stored local thumbnails. Disabling it does not delete existing screenshot files. Use **Delete screenshots** in the same settings section to remove all generated component screenshots.

![](https://academy.bricksbuilder.io/assets/bricks-browser-component-manager.webp)

### Element types

Since Bricks 2.5, the Components browser can show each component's element type and filter the library by it. The element type is the component's root, its outermost element, such as a Section, Container, Block, Div, or Heading. Check it before inserting a component to see what kind of element you are adding.

Element types are hidden by default. To show them, click **More** (the three-dot icon) in the toolbar and enable **Show element type**. Bricks remembers this choice in your current browser.

![More menu in the Components browser with Show element type enabled. Element type labels appear on the component cards and the Element type filter shows All (25).](https://academy.bricksbuilder.io/assets/components-browser-show-element-type.webp)

With the setting enabled:

- Each component shows its element type as a label in the top-left corner of the card in grid and masonry views, or at the end of the row in list view.
- An **Element type** dropdown appears in the toolbar. Select a type, or choose **All** to remove the type filter.

![Components browser in list view with the Element type menu open, listing each type with its component count, and element type labels at the end of each row.](https://academy.bricksbuilder.io/assets/components-browser-element-type-filter.webp)

The menu lists the types available in the current results, with a component count for each. Search, category, and local usage filters narrow these options and counts. For example, select your page-section category, then choose **Section** to find components whose outermost element is a Section.

Changing the type returns to the first page of results. If another filter removes every component of the selected type, the type filter returns to **All**. Disabling **Show element type** also resets the filter to **All**, so a hidden filter never narrows your results.

Remote components use the element type supplied by their source site. If that information is unavailable, the component has no type label and appears under **All**, but not under a specific type.

### Sorting and importing components

Since Bricks 2.5, use **Sort by** in the Components browser toolbar to choose **Newest**, **Oldest**, **Title A–Z**, or **Title Z–A**. **Newest** is the default. Date sorting uses creation dates, including for remote components.

Click **Import** in the toolbar to import component JSON or ZIP files into the local library. This action requires the **Import/export components** builder permission. When an import switches you from a remote source to the local library, the usage filter is cleared so it does not hide the imported components.

![Components browser with the sort menu open and arrows pointing to the sorting control and Import button.](https://academy.bricksbuilder.io/assets/builder/browser-sorting/components-browser-sorting-import.webp)

### Organize components into categories {#component-categories}

Since Bricks 2.5, the Components browser has a **Categories** sidebar. It lists **All components**, **Uncategorized**, and each category with its component count. Click a row to filter the library. Drag the sidebar edge to resize it, or use the arrow button to collapse it.

Each component belongs to one category at a time. You can assign categories in three ways from **My components**:

- **Drag and drop:** Drag a component card onto a category in the sidebar. If the card is selected, Bricks moves every selected component, including selections on other pages. An unselected card moves on its own. Drop onto **Uncategorized** to remove the category. If the sidebar is collapsed, hold the dragged card over the expand button to open it.
- **Assign category:** Select components with their checkboxes. In the selection toolbar, click **Assign category**, choose a category, and click **Apply**. To create a category, type a new name in the picker and choose the `Create "name"` option before you apply it.
- **Create category:** With components selected, enter a name in the **New category name** field below the category list and click **Create category**. Bricks assigns the selected components to it. If a category with the same name already exists, ignoring letter case, Bricks uses that category instead of adding a duplicate.

Each assignment is a single undo step. Click the info icon in the sidebar header to show a short version of these instructions.

Categories exist only while at least one component uses them. If you move the last component out of a category, the category disappears from the sidebar.

Category labels are hidden on component cards by default. To show them, open the **More** (three dots) menu in the toolbar and enable **Show category**. Bricks stores this choice in your browser. Click a category label on a card to filter the library to that category.

Assigning categories requires the **Edit components** permission. Remote libraries and users without that permission can browse categories, but cannot change them. Save in the Builder to keep the changes.

![Components browser with two selected components. The Categories sidebar shows counts, the help text, and a New category name field filled with Hero sections above the Create category button.](https://academy.bricksbuilder.io/assets/builder/release-2.5/component-category-sidebar.webp)

![Assign category picker with Uncategorized, Atelier North, and Studio essentials options, plus Cancel and Apply buttons.](https://academy.bricksbuilder.io/assets/builder/release-2.5/component-category-picker-detail.webp)

### Instance Count and Location

![](https://academy.bricksbuilder.io/assets/bricks-components-panel-instances-count.png)

Below the name of the component is the instance count. For example, `Instances: 3/6` means the component is used three times on the page you are currently editing and six times across the site.

In the Components panel, hover over the component and click the globe icon to see all instances of this component on the current page, plus a list of other pages where the component is used.

In the Builder Browser's Components view, click the instance badge to open the usage popover. The popover separates **Current page** instances from **Other pages**. Current-page items take you to the matching instance in the builder. Other-page items open the matching page or template in Bricks in a new browser tab.

## Instances: How to Reuse a Component

Every time you add a component to a page, Bricks creates an instance of that component.

Changes to the main component automatically reflect in all instances of this component throughout your site. Instance-specific property values, variants, and slot content affect only the selected instance.

The following screenshot shows three instances of the same Card component:

![](https://academy.bricksbuilder.io/assets/bricks-components-panel-instances.png)

## Editing the Main Component

To view and edit the elements of the main component, which is the source of truth for all its instances, right-click any instance and select `Edit component`.

![](https://academy.bricksbuilder.io/assets/bricks-component-edit-context-menu.png)

Alternatively, click the gear icon in the control panel header of the instance to enter component editing mode:

![](https://academy.bricksbuilder.io/assets/bricks-component-instance-edit-component.png)

You are now editing the main component, indicated by the purple color in the control panel header.

As mentioned before, any change you perform on the main component applies to all instances of this component on your site.

![](https://academy.bricksbuilder.io/assets/bricks-components-editing-main-component.png)

The main component header contains the following actions:

- **Description** (info icon): Show or hide the component description.
- **Category** (folder icon): Show or hide the component category.
- **Block editor** (WordPress icon): Show or hide block editor settings when the component is enabled as a block.
- **Variants** (drop icon): Open the Variants panel.
- **Properties** (box icon): Open the component properties panel.
- **Instance** (arrow icon): Exit component edit mode and return to the instance you were editing before, or to the Components library. Pressing the Escape key also exits the main component.

When editing the main component, you can see and edit all elements of this component in the structure panel:

![](https://academy.bricksbuilder.io/assets/bricks-components-main-component-structure-panel.png)

To edit the title of a Card component, select the Heading element inside the component and change its text to `Just a card`.

All instances of the Card component automatically reflect this change:

![](https://academy.bricksbuilder.io/assets/bricks-components-edit-component-heading.png)

This is useful for shared structure and design. The real power of components comes from combining shared structure with properties that can be customized per instance.

## Recover an earlier component {#history}

Since Bricks 2.5, use **Revisions** on a component row in the Components panel, or on a component in the Browser, to open that component's earlier versions. Component revisions include a rendered preview and changed values named by element label. Restoring one component keeps unrelated components at their current versions. See [Global data revisions](https://academy.bricksbuilder.io/builder/interface/global-data-history/) for permissions, deleted-item recovery, and the behavior inside drafts.

## Properties {#properties}

Properties let you expose controls for customization on each instance.

For example, a Card component can expose a card title property and a card image property. Each Card instance can then use different content while still sharing the same component structure and styling.

To connect a property directly to a control, follow these two steps:

1. Create a property.
2. Connect that property to one or more compatible controls inside the component.

Creating and editing property definitions requires the **Edit components** [builder permission](https://academy.bricksbuilder.io/builder/interface/builder-access/#components). Setting property values on an instance requires the **Edit properties (Instance)** permission.

### 1. Creating a Property

To access the properties panel, select any instance of the component you want to edit. Then click the edit icon in the properties control panel on the left-hand side:

![](https://academy.bricksbuilder.io/assets/bricks-components-instance-edit-property-1.png)

If there are no instances of the component on the current page, go to the Components library, hover over the component, and click the edit icon.

If you are already editing the main component, you can access the Properties panel by clicking the box icon in the panel header.

### Property Types {#property-types}

You can choose from these property types and connect them to compatible controls inside your component:

| **Property type**             | **Connectable to**                             | **Example**                       |
| ----------------------------- | ---------------------------------------------- | --------------------------------- |
| Text                          | Text and textarea controls                     | Heading or Basic text             |
| Rich text                     | Rich text controls                             | Rich text or Accordion content    |
| Icon                          | Icon controls                                  | Icon or Icon Box element          |
| Image                         | Image controls                                 | Image or Logo element             |
| Image gallery                 | Image gallery controls                         | Image gallery or Carousel element |
| Link                          | Link controls                                  | Button or Heading link            |
| Select _(@since 2.0)_         | Select, text, textarea, and rich text controls | HTML tag, Button style            |
| Toggle _(@since 2.0)_         | Checkbox and toggle controls                   | Hide element toggle               |
| Query loop                    | Query controls                                 | Layout elements                   |
| Repeater _(@since 2.5)_       | Native repeater controls and Array queries      | Testimonials, FAQ or card lists    |
| Global classes _(@since 2.0)_ | Global classes controls                        | Element global classes            |

![](https://academy.bricksbuilder.io/assets/bricks-2.0-components-create-property-form.png)

The **property name** is mandatory. Choose a descriptive name, especially for complex components with many properties.

The **property description** is optional, but it helps other builders understand how the property should be used.

The **property group** is optional and helps organize properties inside the instance panel.

The **default property value** is optional. It is used when an instance has not set its own value. If an instance value is cleared or reset, Bricks removes the override so the default value can apply again. Repeater properties distinguish an intentionally empty row list from a reset; see [instance rows and defaults](#repeater-instance-defaults).

### Creating Properties from Content {#create-properties-from-content}

Since Bricks 2.5, **Create properties from content** creates and connects several properties in one step. Use it after building a component's content, such as a card with a heading, image, and button.

Open the component's **Properties** panel and click **Create properties from content**. Bricks detects these controls in the main component:

| Element | Detected content |
| --- | --- |
| Heading, Basic Text | Text |
| Rich Text | Rich text |
| Image | Image and alternative text |
| Button | Text and link |
| Icon | Icon |

The scan stops at nested component instances. Edit a nested component's own properties separately.

1. Review the detected rows and deselect content that should stay fixed. Hover a row to locate its element on the canvas and in the Structure panel.
2. Give each property a clear name. Open its **More** menu to edit its description, default value, and group. The element's existing content supplies the initial default.
3. Drag rows to change their order. Use **Groups** to create or edit groups, then assign rows with the group selector or drag them into a group.
4. Click **Create and connect** to apply the selected properties and their connections. If you are only editing existing properties, the button reads **Save**.
5. Save in the Builder, then select an instance to customize the new properties.

Search and group filters help narrow the list. **Select all** applies to the unconnected rows in the current search and group. Existing connected properties retain their connections while you edit their names, defaults, descriptions, groups, or order.

Closing and reopening **Groups** keeps your pending changes while you remain in the creation panel. **Cancel** or the back arrow leaves the creation panel without applying the pending changes.

<div className="screenshot screenshot--control-panel">

![Create properties panel with six selected properties, condition icons, and the Create and connect button.](https://academy.bricksbuilder.io/assets/bricks-components-create-properties-from-content.webp)

</div>

#### Hide If Empty {#hide-if-empty}

For newly selected content, enable **Hide if empty** from the row's condition icon or **More** menu. This requires access to element conditions. Bricks adds a connected **Dynamic data → is not empty** condition to the element. You can inspect or edit it in the element's [Conditions](https://academy.bricksbuilder.io/builder/features/element-conditions/) panel afterward.

For a Button, both its text and link must resolve to non-empty values. Image alternative text is not used to decide whether an Image should render. If the element already has multiple condition groups, the presence check is added to each group so the existing OR logic is retained.

The check uses the resolved property value, including its default. Clearing an instance's text or rich-text value restores the default. If that default contains content, the element stays visible. For an optional text field, clear its property default too, then enter text only on the instances that need it.

Rich-text markup such as `<p><br></p>` still counts as content for this comparison. Remove the markup as well if the field should be empty. Check the frontend result: element conditions keep elements available for editing in the Builder.

### 2. Connecting a Property to a Control

After creating a property, connect it to the control that should be editable on the instance.

Unconnected properties show a broken-link icon next to their name:

![](https://academy.bricksbuilder.io/assets/bricks-components-unconnected-properties.png)

To connect a text property to a Heading element:

1. Edit the main component.
2. Select the Heading element inside the component.
3. Find the text control.
4. Click the purple `+` property icon.
5. Select the property you want to connect.

![](https://academy.bricksbuilder.io/assets/bricks-components-control-property-indicator.png)

Clicking the `+` icon reveals a list of properties that can connect to this control:

![](https://academy.bricksbuilder.io/assets/bricks-components-control-property-options.png)

> **Note**
>
> **Workflow boost:** Quickly create a new property by clicking the `+` icon at the top right of the "Connect property" dropdown.

Once selected, the control shows the name of the property that is connected:

![](https://academy.bricksbuilder.io/assets/bricks-components-control-property-connected.png)

When an instance changes that property, Bricks applies the instance value to every connected control. For nested components, Bricks can also connect a child component property to a property from the parent component.

Most connected controls can use one non-class property. Global class properties are the exception and can be combined with other class property connections.

### Disconnecting a Property

To disconnect a property from a setting, click the connected property setting, hover over the connected property name, and click the unlink icon.

![](https://academy.bricksbuilder.io/assets/bricks-component-disconnect-property.png)

#### Disconnect All Connections {#disconnect-all}

Since Bricks 2.5, you can disconnect a property everywhere it is used inside the main component:

1. Open the component's **Properties** panel.
2. Find the connected property and click **Disconnect all** on its row.
3. Confirm the dialog, then save in the Builder.

The property, its default value, and its group remain available, so you can connect it again later. The action removes that property's control connections and connections forwarded to nested component instances inside the main component. Other properties keep their connections.

Disconnected controls return to their own saved settings. Inline references such as `{prop.title}` are replaced with the property's default value, rather than the value of the instance you happen to be editing. Review the affected content and conditions before saving, especially if the component's instances had different values.

If Bricks cannot safely replace a reference, it leaves the component unchanged and identifies the reference to resolve first. Fix or remove that reference, then try **Disconnect all** again. Choosing **Cancel** in the confirmation dialog also leaves the connections intact.

![The FAQ items property row with the Disconnect all button highlighted and its tooltip visible.](https://academy.bricksbuilder.io/assets/bricks-components-disconnect-all.webp)

## Repeater Properties {#repeater-properties}

Since Bricks 2.5, a **Repeater** property lets each component instance manage a list of structured items. Use it for FAQs, testimonials, pricing features, or cards whose layout stays the same while their content and number of items change.

A repeater property can supply an element's native repeater control or an Array query loop inside the component.

### Define fields and default items

1. Edit the main component and open **Properties**.
2. Create a property with **Type** set to **Repeater** and name it `Cards`.
3. Under **Fields**, add `Title` (Text), `Image` (Image), and `Link` (Link).
4. Use **Add item** in the default-value editor to enter the initial rows.
5. Save the property, then connect it to the content it should control.

Supported field types are **Text**, **Rich text**, **Image**, **Link**, **Select**, **Toggle**, and **Repeater**. For Select fields, enter one option per line. A nested Repeater contains another set of fields; Bricks supports two repeater levels in total.

<div className="screenshot screenshot--control-panel">

![Cards has Title, Image, and Link fields and two default items, Lake Bohinj and Soča Valley.](https://academy.bricksbuilder.io/assets/component-repeater-cards-fields.webp)

</div>

### Repeat a custom layout

Use a query loop to design each item with ordinary Bricks elements.

1. Inside the main component, create a Block containing a Heading, Image, and Button. This Block is the layout for one card.
2. Enable **Query loop** on the Block.
3. Open the property connection control for its **Query** and select `Cards`. Bricks supplies an Array query from the repeater rows.

   ![The Card Block’s Query is connected to Cards, and two destination cards appear on the canvas.](https://academy.bricksbuilder.io/assets/component-repeater-cards-query.webp)

4. Select each child element and use its property connection control to connect the Heading text to the Title field, the Image to the Image field, and the Button link to the Link field of Cards.

   ![The selected destination Heading is connected to Cards.Title and displays Lake Bohinj in the first card.](https://academy.bricksbuilder.io/assets/component-repeater-title-connection.webp)

5. Exit component editing and edit the Cards rows on the instance.

The loop repeats the Block for each row. Compatible Array-query options, including offset, results conditions, and pagination, remain available. A repeater property can supply multiple queries, but each query takes its rows from one source property.

#### Use field tags in text

Each field exposes a copyable **Field tag**. For a field whose key is `title`, the tag is:

```text
{query_array @key:'title'}
```

Use the copied tag inside the matching repeater query loop. It also works in mixed text, such as `Read more about {query_array @key:'title'}`. Copy the actual tag from the field editor: changing a field's display name does not change its saved key.

Image and Link field tags include the field type so Bricks can resolve their structured values in compatible image and link controls:

```text
{query_array @key:'image' @field-type:'image'}
{query_array @key:'link' @field-type:'link'}
```

For general Array-query syntax and nested loops, see [Query Type: Array](https://academy.bricksbuilder.io/builder/dynamic-content/query-loop/#array).

### Connect a native repeater

For elements that already have an item list, such as Testimonials, connect the property directly to that repeater control.

To start from existing content, open the repeater's property connection menu and create a new property there. Bricks creates supported fields, default rows, and mappings from the native items.

To use an existing Repeater property, connect it to the item list, then open the visible template item and connect its compatible controls to the repeater fields. Field names do not need to match the element's control names. For example, a field named `Quote` can supply the testimonial content control.

Unconnected controls keep the fixed values from the first native item. Unsupported field types, such as Number and Icon, can remain fixed this way. **Auto create and populate properties** adds missing supported fields and connections without replacing existing mappings or row values.

### Edit instance rows and defaults {#repeater-instance-defaults}

Select an instance to add, edit, duplicate, remove, or drag rows into a different order. These changes affect that instance only.

An instance without its own rows uses the property's default rows. Deleting every row creates an intentionally empty list; it does not restore the defaults. Reset the property to inherit its defaults again. Repeater properties also support row editing in [Components as Blocks](https://academy.bricksbuilder.io/integrations/gutenberg/components-as-blocks/).

### Change fields and forward nested properties

Renaming a field keeps its key and existing values. Deleting a field removes it from the editable schema, so update copied tags and nested connections that reference it.

Changing a saved field to an incompatible type creates a new key and clears its default. Existing instance values are not converted. Changes between Text, Rich text, and Select preserve the field key.

When forwarding a Repeater property through a nested component, the parent and child definitions must have matching field keys and types, including nested fields. Creating the parent property from the child's connection control copies its field definitions. Disconnect the forwarding before making incompatible changes to either definition.

## Properties as Dynamic Data {#property-dynamic-data}

Since Bricks 2.5, insert a component property into dynamic-data-enabled content with `{prop.key}`. Combine a property with surrounding text, use it in a condition, or reuse it in a supported field without connecting the entire control to that property.

### Copy a property reference

Open the main component's **Properties** panel and edit a property. Its **Reference key** identifies it within that component. Use the copy button to copy its tag, such as `{prop.title}`.

Choose the key when creating the property. It must be unique within the component and contain lowercase letters, numbers, and underscores, starting with a letter or underscore. Once created, the key is read-only. Renaming the property label does not break its references.

<div className="screenshot screenshot--control-panel">

![The Title property has the reference key title and a button to copy its tag.](https://academy.bricksbuilder.io/assets/component-property-reference-key.webp)

</div>

### Mix property values with text

For a promotion component with Text properties using the keys `title` and `price`, enter this in a Basic Text element inside the main component:

```text
Book {prop.title} for {prop.price}.
```

Each instance supplies its own title and price. An instance without an override uses the property default. Clearing a text override restores the default; `0` and Toggle `false` remain explicit values.

In supported text controls, type `{prop.` to see property suggestions, or select a property from the dynamic data picker. Bricks also flags incomplete, missing, or unsupported references in the Builder.

### Images, links, and conditions

Use a full Image or Link property in a compatible image or link control. To use a single value in text, select a supported field:

| Property | Example | Value |
| --- | --- | --- |
| Image | `{prop.photo.url}` | Image URL |
| Image | `{prop.photo.id}` | Attachment ID, when available |
| Image | `{prop.photo.alt}` | Image alternative text |
| Link | `{prop.cta.url}` | Resolved link URL |

Replace `photo` and `cta` with your actual reference keys. A whole structured Image or Link value cannot be printed as ordinary text.

For a conditional offer label, add a **Dynamic data** [element condition](https://academy.bricksbuilder.io/builder/features/element-conditions/), enter `{prop.offer}`, and compare it with the value you want to match. The condition uses the current instance's resolved value, including its default when no override is present.

### Scope and supported output

Property keys belong to their component. The same key can exist in different components without sharing values. A reference outside a component instance cannot read a property from an unrelated component on the page. To pass values into a nested component, connect its properties to the parent properties.

Property references are intended for content and supported settings. They do not substitute editable values into CSS, JavaScript, executable PHP source, or executable HTML attributes such as `onclick` and `style`.

A [Code element](https://academy.bricksbuilder.io/builder/elements/general/code/#component-properties) inside a component can render property tags in its HTML output when **Execute code** and **Parse dynamic data** are enabled. PHP code can read typed values with `bricks_get_component_property()`.

Deleting a property can leave unresolved references. Review the locations shown in the deletion warning and replace or remove those references before saving. Unlinking a component replaces supported references with resolved instance values; Bricks stops the unlink operation when a reference cannot be replaced safely.

## Customizing an Instance

Select a component instance to customize the properties exposed by the main component. Properties used through control connections or [dynamic data references](#property-dynamic-data) appear in the instance controls.

![](https://academy.bricksbuilder.io/assets/bricks-components-instances-custom-values.png)

For example:

- One Card instance can use a custom heading.
- Another Card instance can use a different image.
- Another Card instance can keep the default property values.

![](https://academy.bricksbuilder.io/assets/bricks-components-instance-default-property-values-2.png)

Instance changes do not affect the main component or other instances. They only affect the selected instance.

## Components as Loops and Inside Loops {#loops}

Components are compatible with query loops. You can enable a loop on the component root or place a query loop inside the component.

In the following screenshot, the Card component is used inside a loop. The Card title uses the `post_title` dynamic data tag and the Card image uses the `featured_image` tag to render the post title and featured image of the loop results.

![](https://academy.bricksbuilder.io/assets/bricks-component-inside-query-loop.png)

There is also a `Query loop` property type, which allows each component instance to customize an in-component query loop.

<span id="variations" aria-hidden="true"></span>

## Component Variants {#variants}

https://youtu.be/BIjKNV_4W_Q

Variants give one component more than one look. All variants share the same content, structure, and properties. Only the styles differ. Each instance then picks the variant it uses, so a page that needs a different look does not need a second component.

Examples:

- Primary and secondary button styles.
- Card layouts with different spacing.
- Light and dark versions of the same component.
- A standard and a more prominent page hero.

Variant styles are saved on the component definition. The selected variant is saved on the instance.

### Add a Variant {#add-variant}

1. Edit the main component.
2. In the control panel header, click **Variants** (drop icon). The tooltip shows how many variants the component has.
3. The first row is the base look. Naming it is optional. Without a name, it shows as **Base**.
4. Click **Add Variant**. Bricks adds a variant named `Variant 1` (the next one is `Variant 2`, and so on) and makes it the active variant. Rename it in place, for example to `Prominent`.
5. Close the Variants panel.

<div className="screenshot screenshot--control-panel">

![Variants panel of the Page hero component in edit mode, with the Base row, a variant named Prominent, and the Add Variant button.](https://academy.bricksbuilder.io/assets/bricks-component-variants-panel.webp)

</div>

With more than one variant, drag a variant by its handle to change the order.

### Style a Variant {#style-variant}

When you close the Variants panel, a **Variant** select appears at the top of the control panel. It shows which variant you are styling. It is hidden while the Variants panel is open.

With a variant selected, select any element of the component and change its style settings, such as background, spacing, or typography. Bricks saves these settings for the selected variant only, including settings on other breakpoints.

Content, structure, and properties stay shared. If you edit a text or add an element while a variant is selected, the change applies to every variant.

To edit the base look again, set the Variant select back to **Base**.

### How Variants Inherit From the Base {#variant-inheritance}

A variant stores only the settings you change while it is selected. Everything else comes from the base.

When you later change the base, the change reaches every variant that does not set the same setting itself. For example, if you center the content in the base, both looks are centered, because the variant does not set the alignment. If you change the title color in the base, a variant that sets its own title color keeps it.

### Choose a Variant on an Instance {#instance-variant}

Select an instance on a page. If its component has variants, a **Variant** select appears above the properties. Leave it on **Base** or pick a variant. The choice applies to this instance only. Other instances of the same component keep their own variant.

When a component is enabled as a block, the component block in the block editor has the same **Variant** select.

![Page hero instance selected in the Builder, with the Variant select above Properties set to Prominent and the dark Prominent look on the canvas.](https://academy.bricksbuilder.io/assets/bricks-component-instance-variant-select.webp)

### Delete a Variant {#delete-variant}

Open the Variants panel and click the trash icon next to the variant. After you confirm, Bricks removes all styles of that variant, and instances that used it switch back to the base.

### Variants, Properties, or Global Classes {#variants-or-properties}

- Use a variant when instances need a different look of the whole component, with several style changes that belong together.
- Use a property when each instance needs its own value, such as a text, an image, a link, a query, or a toggle. See [Properties](#properties).
- Use a global class when the same style should apply to elements in different components and pages. To let each instance choose classes, use the [Global classes property](#global-classes).

## Property-Based Variation Patterns {#property-based-variations}

The following patterns use component properties to customize each instance. They are useful when you want instance-level choices without creating formal component variants.

### Show or Hide Elements {#visibility}

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-toggle-hide-element.png)

Bricks 2.0 introduces a Hide element feature, available by clicking the eye icon in the element panel header or from the context menu.

You can create a `Toggle` property and connect it to the **Builder: Hide element** and/or **Frontend: Hide element** controls to show or hide elements inside your component on an instance basis.

The frontend hide control is not just a visual CSS helper. Hidden frontend component elements are excluded from the frontend render/settings output.

### Global Classes {#global-classes}

The `Global classes` property type, available since Bricks 2.0, lets you create styling variations through global classes. Assign a collection of default and/or custom classes on the instance for any element of your component.

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-global-classes-connectable-property.png)

In the following example, we create a global classes property with the custom options `Small`, `Medium`, and `Large`. Each option has a different global class assigned to it. You can also assign multiple classes.

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-global-classes-custom-options.png)

Once you have created the new `Heading size` property, connect it to the global classes control of the element of your choice. In this example, it is connected to the Heading:

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-global-classes-connect-property.png)

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-global-classes-connected-property.png)

Once connected, the property becomes available on every instance. In the following screenshot, the `Large` option adds the global class `prop-text-lg` to the Heading element of the instance.

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-global-classes-instance-scaled.png)

You can connect as many global class properties to an element as needed.

When defining custom options, you can leave the label empty to show the selected global class names instead. User-friendly labels are usually the preferred option.

You can change the global class selection of an option any time. The newly selected global classes are added to the instance if the corresponding option is selected.

### Local Classes {#local-classes}

If you are not working with global classes, you can use the `Select` property type to define custom options that users can choose from, then apply those class names through an attributes control inside the component.

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-select-local-classes.png)

Next, create a `Select` property with class name options:

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-select-custom-options.png)

Once you create and connect this select property to the attributes value, it becomes available on the instance. You can then apply the local class with one click, which adds the `color-red` class to the Heading element inside the component.

![](https://academy.bricksbuilder.io/assets/bricks-2.0-component-property-type-select-instance-scaled.png)

You can also connect a `Text` control to the attributes value if you want users to enter plain class names directly instead of choosing from predefined options.

## Slots {#slots}

https://youtu.be/OiCHwfRSiLY

The Slot element lets a component define a placeholder for instance-specific children. Add a Slot inside the main component where instance content should appear, then add elements to that slot from a component instance.

A Slot element in the main component is a placeholder. When you select an instance, Bricks exposes virtual slot areas where you can add instance-specific children. Those children are saved on the instance and rendered inside that slot for that instance only.

To add a slot, edit the main component and select the element that should hold the instance content. While you edit a component, the Elements panel shows the `Slot` element in the `Component` group. Click it to add the slot. To name the slot, double-click it in the Structure panel, for example `Actions`. Every instance shows this name for its slot.

<div className="screenshot screenshot--control-panel">

![Elements panel in component edit mode with the Slot element in the Component group.](https://academy.bricksbuilder.io/assets/bricks-component-slot-element.webp)

</div>

To fill a slot, select the instance. In the Structure panel, select its slot row and click an element in the Elements panel, drag an existing element onto the slot row, or right-click the slot row and select `Paste`. Elements in a slot are regular elements of the page, so you can edit and style them like any other element.

<div className="screenshot screenshot--control-panel">

![Structure panel with a component instance, its Actions slot and two elements inside the slot.](https://academy.bricksbuilder.io/assets/bricks-component-instance-slot-structure.webp)

</div>

> **Shared text styles for slot content**
>
> New elements start with the default element styles. Set shared typography, such as text color and font size, on an outer element of the component. Elements you add to a slot then inherit it on every instance.

- A slot adds no wrapper element. Bricks renders only the instance's elements in its place.
- An empty slot outputs nothing. A slot has no default content.
- If you delete a slot from the main component, the elements that instances added to it are no longer rendered.
- Component blocks in the block editor do not support slots. See [Components as Blocks](https://academy.bricksbuilder.io/integrations/gutenberg/components-as-blocks/).

## Components as Blocks

Components can be used as blocks in the WordPress block editor if the Gutenberg integration is enabled.

To use a component as a block:

1. Enable the Gutenberg integration in Bricks settings.
2. Enable the component for the block editor.
3. Configure the component block title, category, icon, and preview image.
4. Insert the component from the WordPress block editor.

Block editor controls are generated from component properties that are connected to controls inside the component, including direct and nested property connections.

For the full setup, see [Components as Blocks](https://academy.bricksbuilder.io/integrations/gutenberg/components-as-blocks/).

## Unlinking a Component {#unlink}

To unlink an instance from a component, right-click the instance and select the `Unlink component` icon under the `Edit component` menu item.

Once unlinked, the instance is no longer tied to the main component and can be edited independently, like any other element.

## Global Element to Component Converter

Global elements are deprecated since Bricks 2.0. You cannot create new global elements, but you can convert existing global elements to components from `Bricks > Settings > General > Global elements`.

## Component Data Model

These details explain how Bricks stores and renders component instances:

- Component definitions live in Bricks component data, not as ordinary copied children on every page instance.
- A component must have one root element. The root element ID is the component ID.
- A page instance references its component through the component ID.
- Instance-specific property values are stored on the instance by property ID.
- Component properties are definitions. A property exposes an instance value when it is connected to compatible controls or used through a supported dynamic data reference inside the component.
- Variant selections live on the instance. Variant-specific settings live on the component definition.
- Slot children live on the instance, not in the main component definition.
- A missing component reference should be treated as invalid. Bricks skips instances whose component definition no longer exists.

## Notes & Tips

- Components are best for repeated design patterns.
- Properties are best for values that change per instance.
- Use categories to keep the component library organized.
- Use descriptions to make components easier to understand for teams and future maintenance.
- Use variants for design presets.
- Use slots for flexible inner content.
- Use component properties instead of duplicating components for small content differences.
- Export important components before deleting or heavily changing them.
- Keep components simple and focused. Very large components can become harder to maintain.

---

# Element Conditions

Source: https://academy.bricksbuilder.io/builder/features/element-conditions/

*Use Bricks element conditions to show or hide content based on post data, user state, query results, and other runtime rules.*

Element Conditions let you define one or multiple conditions for any element. Only if those conditions are met is the element rendered on the front end.

Conditions are validated server-side and are meant to filter out/not load an element based on data (post, user, dynamic data, date & time, etc.).

Not rendering an element means **the element HTML doesn't exist in the source code**.

https://youtu.be/w8DW0VH-4pc

This is perfect for restricting content to logged-in users or users with a specific role (e.g., membership sites) to hide time-sensitive information according to a certain weekday/date/time, according to dynamic data, etc.

Element conditions are display logic. They are useful for hiding interface, marketing, membership, or product-state content, but they are not a replacement for server-side permissions around truly sensitive data, downloads, or actions. For example, hiding a download button removes the link from the page, but anyone who already has the file URL can still open the file. Protect private files and actions with your membership, file protection, or permission setup.

If you need full programmatic power to define your element conditions, use the [bricks/element/render](https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-element-render/) Bricks filter.

## Accessing conditions

When editing an element, click the "Conditions" (toggle) icon in the panel header to open/close the element conditions interface. You'll see the "Conditions" toggle icon in the structure panel if an element has conditions. Click the icon to jump right into the conditions interface for this element.

![](https://academy.bricksbuilder.io/assets/bricks-render-conditions-toggle.png)

## How element conditions work

At least one set of conditions must be fulfilled to render the element. This means all conditions inside a condition "set" must be evaluated to be true.

So there is an OR relationship between condition sets and an AND relationship between conditions inside a set.

> **Note**
>
> Element conditions are evaluated when each element renders on the frontend. In the builder dynamic area, Bricks renders elements even when their conditions would fail, so you can keep editing them. Inside a query loop, conditions run with the current loop object, so they can show or hide that element per loop item. Use query settings or filters when you need to remove items from the query result set itself.

To add your first set of conditions, click the "+" icon next to the "Conditions" title:

![](https://academy.bricksbuilder.io/assets/bricks-render-conditions-add-condition.png)

We now have one set with one condition. Every condition consists of the following three properties:

- **Key** (post ID, user role, date, dynamic data, etc.)
- **Comparison operand** (==, !=, >, &lt;, contains, before, after, etc.)
- **Value** (numeric, text, checkbox, select option(s), etc.)

Built-in condition groups include:

- **Post**: post ID, title, parent, status, author, date, and featured image.
- **User**: login state, user ID, registration date, and role.
- **Date & time**: weekday, date, time, and datetime. These use the WordPress site timezone.
- **WooCommerce**: product type, sale/new/stock states, stock quantity, stock management, sold individually, purchased by current user, featured status, rating, product categories, and product tags. This group is available when WooCommerce is active.
- **Other**: cookie, inner content, dynamic data, browser, operating system, current URL, and referrer URL.

The **Current URL** condition includes query parameters. Browser, operating system, and referrer checks depend on request headers, so treat them as convenience targeting rules rather than trusted security checks.

Let's say we want to show an element only to logged-in users. We'd create the following condition:

![](https://academy.bricksbuilder.io/assets/bricks-render-conditions-user-is-logged-in.png)

This element is only rendered when the person viewing this page is logged in.

Non-logged-in guests, bots, crawlers, etc., will not be able to see this element (as it's not in the source code).

## Conditions indicator

Notice the highlighted "Conditions" icon in the screenshot above. It's a great indicator to see at a glance if the element you are editing has any conditions (without having to open the conditions interface).

The "Conditions" (toggle) icon is also visible next to an element in the structure panel to quickly scan for element conditions on your page. A click on it brings you right into the conditions interface.

## Checking multiple conditions

Between a set of conditions exists an **OR** relation. And conditions within a set have an **AND** relation.

Let's create a second set of conditions (by clicking the "+" icon at the top-right again) to illustrate this.

The condition in this new set is fulfilled (true) if the post title is "Account".

As there is an OR relation between condition sets, the element is rendered if (1) the user is logged in **OR** (2) the title of the post/page being viewed is "Account".

![](https://academy.bricksbuilder.io/assets/bricks-render-conditions-groups.png)

## Combining AND & OR conditions

Let's extend the conditions for this element by checking if the logged-in user has been registered before the 1st of Jan 2022.

As there is an AND relation between conditions inside a set, click the "+" button on the bottom-right of the first condition to add another condition to this first set:

![](https://academy.bricksbuilder.io/assets/bricks-render-conditions-and-or.png)

You'll also notice the vertical "**AND**" label between conditions inside a set.

And the horizontal "**OR**" label between condition sets.

This visualizes the element conditions logic.

### Repeat shared conditions in every set {#repeat-shared-conditions}

Bricks checks each set on its own. Inside a set, it stops at the first condition that fails and moves on to the next set. A condition in one set does not apply to the other sets.

If a requirement applies in every case, add it to each set. For example, a "Download recipe card" button should appear for logged-in visitors, or on recipes that are free for everyone, but only when the recipe actually has a card file:

- **Set 1**: User login **is** Logged in, AND Dynamic data `{acf_recipe_card}` **is not empty**
- **Set 2**: Dynamic data `{acf_card_access}` **==** `Everyone`, AND Dynamic data `{acf_recipe_card}` **is not empty**

Without the card check in the second set, a free recipe without a card file would still render the button.

## Show content only when a field has a value {#empty-fields}

A single post template often contains sections that only some posts can fill, such as a video, a download, or a "Chef's tip" box. Without a condition, posts that leave the field empty still render the section's heading and an empty player or box.

Add a **Dynamic data** condition to the section, pick the field, and set the comparison to **is not empty**. Leave the value empty. The section then renders only on posts where the field has content.

<div className="screenshot screenshot--control-panel">

![Conditions panel for a Section named Video with one condition: Dynamic data, {acf_recipe_video}, is not empty.](https://academy.bricksbuilder.io/assets/element-conditions-dynamic-data-is-not-empty.webp)

</div>

**is empty** and **is not empty** are available for the **Dynamic data** condition. They check whether the rendered output of the tag is an empty string, so a field that was never filled in counts as empty, the same as a field that was cleared. Use **is empty** to show fallback content in the posts that have no value.

## Comparison behavior

Except for [Cookie conditions](#cookie), `==` and `!=` comparisons use PHP-style loose comparison and convert common boolean-like values such as `true`, `false`, `1`, `0`, and empty strings before comparing. Numeric comparisons (`>`, `<`, `>=`, `<=`) compare the resolved values directly.

For multi-select values such as user roles, post statuses, WooCommerce product categories, and product tags, `is` matches if any selected value overlaps. `is not` matches when there is no overlap.

The `contains` and `does not contain` comparisons are string checks. Use them for text-like values such as post titles, dynamic data output, URLs, and referrers. Both return false when the checked value is empty, so a `does not contain` condition hides the element on posts where the field has no value. Add a separate set with **is empty** if those posts should still show the element.

If you leave the comparison empty, the condition uses `==`.

### How to compare dynamic data against the value {#dynamic-data}

> **Note**
>
> The element conditions, by default, compare against the label.

Certain dynamic data provider fields allow you to specify the value & label (e.g., [ACF true false](https://academy.bricksbuilder.io/builder/dynamic-content/dynamic-data/#acf), Metabox checkbox list, radio, select, etc.).

To compare against the value instead, you can use the `:value` filter like this:

![](https://academy.bricksbuilder.io/assets/bricks-1.5.7-dynamic-data-value-filter.png)

In the example above, the condition is fulfilled when the Metabox checkbox list has the `blue` value selected. Without the `:value` filter, the condition would compare against the checkbox option label.

### Hide empty component content

In Bricks 2.5, the component **Create properties from content** workflow can add connected **Dynamic data → is not empty** conditions for selected content. The check uses the resolved property value, including its default. Clearing an instance's text value therefore does not hide the element if its default still contains text. See [Hide If Empty in Components](https://academy.bricksbuilder.io/builder/features/components/#hide-if-empty) for setup and button, image, and rich-text behavior.

## Hide a wrapper when its content is empty {#inner-content}

Since Bricks 2.5, use **Inner content** to show or hide a parent based on the rendered output of a selected descendant. For example, hide a Related posts section, including its heading and background, when its query has no results.

1. Build the wrapper and add the query element inside it. Give the query a clear label in the Structure panel, such as **Related posts**.
2. Select the outer wrapper and open **Conditions**.
3. Add a condition and choose **Inner content** from **Other**.
4. Choose **is not empty** to show the wrapper when content is available, or **is empty** to show an empty state.
5. Under **Select element**, choose the descendant whose output should control the wrapper.
6. Save and check the frontend with both matching and empty query results.

<div className="screenshot screenshot--control-panel">

![The Related posts wrapper with Inner content set to is not empty and targeting its Journal card descendant.](https://academy.bricksbuilder.io/assets/builder/release-2.5/inner-content-panel.webp)

</div>

Only descendants are available, including nested children and content placed in component slots. To target an element inside a component definition, edit that component. The condition does not select unrelated elements elsewhere on the page.

### What counts as empty?

Bricks evaluates the selected element's final rendered HTML after its own conditions and render filters. No output, whitespace-only output, and a single empty wrapper such as `<div></div>` count as empty. Empty query-pagination markers and the Posts element's empty layout scaffolding are ignored.

An image, text, a no-results message, or nested HTML can make the result non-empty. This is an output check, not a visibility check: hiding content with CSS does not make its HTML empty. If a query has a no-results message, that message counts as content, so clear it when you want the outer wrapper to disappear completely.

If the selected target repeats in a query loop, **is not empty** passes when any rendered instance produces content. Other conditions in the same set still use **AND**, and separate sets still use **OR**.

### Moving, copying, and previewing

The Builder keeps the wrapper visible and editable. Check the frontend to confirm the condition's effect.

If the selected target is deleted or moved outside the wrapper, Bricks treats it as empty and the selector shows an element-not-found entry. Select another descendant to repair the condition. Duplicating or pasting a complete structure updates its target references. When pasting conditions alone, the target is retained only if it is still a descendant of the destination.

## Cookie conditions {#cookie}

Since Bricks 2.5, the **Cookie** condition can check whether a named cookie is present or compare its value. Use it to tailor content to a visitor preference already stored by your site.

1. Select the element and open **Conditions**.
2. Add a condition and choose **Cookie** in the **Other** group.
3. Enter the exact **Cookie name**, such as `audience`. Enter the name itself, without dynamic data tags.
4. Choose a comparison. For **is** or **is not**, enter the value to compare, such as `returning`.

| Comparison | The condition passes when |
| --- | --- |
| **exists** | The named cookie is present, including an empty value or `0`. |
| **does not exist** | The named cookie is absent. |
| **is** | The cookie exists and its value exactly matches the comparison value. |
| **is not** | The cookie exists and its value differs from the comparison value. |

Cookie value comparisons are case-sensitive: `returning` and `Returning` are different values. **is not** does not match a missing cookie. To include visitors without that cookie, add a separate OR condition set using **does not exist**.

For example, a welcome-back message with **Cookie**, name `audience`, comparison **is**, and value `returning` renders only when the request contains that value. The condition reads the cookie; it does not create or update it.

<div className="screenshot screenshot--control-panel">

![Cookie condition with the cookie name audience, comparison is, and value returning.](https://academy.bricksbuilder.io/assets/builder/element-conditions/cookie-condition.webp)

</div>

Bricks evaluates the cookie on the server when rendering the page. After changing a browser cookie, load the page again to evaluate the new value. As with other element conditions, the Builder keeps the element visible for editing.

If a full-page cache serves the page, configure it to vary by the relevant cookie or exclude that page from caching. Otherwise visitors can receive cached content produced for a different cookie value. Cookie conditions are for content targeting; use login and permission checks to protect restricted content.

## WooCommerce checkout and order conditions {#woocommerce}

Bricks 2.4 adds WooCommerce conditions for checkout and order-aware layouts:

- **Checkout : Login step needed**
- **Checkout : Needs shipping**
- **Checkout : Needs shipping address**
- **Checkout : Order has status**
- **Order : Needs shipping address**
- **Order : Has downloads**

Use these conditions inside WooCommerce v2 checkout, pay, thank-you, order receipt, account view-order, and other order-aware layouts when content should only appear for a matching checkout or order state.

**Checkout : Login step needed** is **Yes** only for a logged-out customer when **WooCommerce > Settings > Accounts & Privacy > Enable log-in during checkout** is enabled. The generated [Checkout v2 multistep structure](https://academy.bricksbuilder.io/integrations/woocommerce/multistep-checkout-v2/#account-login-step-visibility) uses it to keep the Account Login navigation item, step, and Customer info Back button in sync.

**Checkout : Needs shipping** checks whether the non-empty cart contains products that require shipping. Use it for shipping methods and any Checkout v2 section or step that customers need to access to choose a shipping method.

**Checkout : Needs shipping address** checks whether WooCommerce needs a separate shipping address. This can return **No** when WooCommerce is set to force shipping to the billing address, even though the cart still requires shipping and customers still need to choose a shipping method.

For a Checkout v2 layout, apply **Checkout : Needs shipping** to the Shipping options wrapper. In a multistep layout, apply the same condition to both the Shipping step and its matching navigation item. Apply **Checkout : Needs shipping address** only to the **Ship to another address** control and shipping-address fields.

See [WooCommerce v2 query loops and dynamic tags](https://academy.bricksbuilder.io/integrations/woocommerce/woocommerce-v2-query-loops-dynamic-tags/#conditions) for the related WooCommerce v2 data reference.

### Order withdrawal screen

With advanced modular elements and WooCommerce Order Withdrawal enabled, use **Order withdrawal screen** inside the [Account Page v2 withdrawal state](https://academy.bricksbuilder.io/builder/elements/woocommerce/account-page-v2/#order-withdrawal). Compare with **Your details**, **Review**, or **Confirmation** using **is** or **is not**. The generated structure includes these conditions. They control frontend output; all three sections remain visible in the builder.

## Element Conditions API {#api}

The following information is intended for developers who wish to extend the default element conditions interface programmatically (`@since 1.8.4`).

The custom element condition should resemble the following example:

![](https://academy.bricksbuilder.io/assets/custom-condition-in-bricks.png)

<figcaption>

Builder: New condition group with "Post type" option

</figcaption>

### Step 1: Add condition group via filter:  bricks/conditions/groups {#bricks-conditions-groups}

```php
add_filter( 'bricks/conditions/groups', 'add_my_condition_group' );
function add_my_condition_group( $groups ) {
  // Ensure your group name is unique (best to prefix it)
  $groups[] = [
    'name'  => 'my_group',
    'label' => esc_html__( 'My Group', 'my-plugin' ),
  ];

  return $groups;
}
```

### Step 2: Add condition options via filter: bricks/conditions/options {#bricks-conditions-lists}

In this example, create a new condition to compare the current page post type with the user's value. The compare control is a dropdown with "is" and "is not" options. The value field type is a `text` input.

```php
add_filter( 'bricks/conditions/options', 'add_my_custom_condition' );
function add_my_custom_condition( $options ) {
  // Ensure key is unique, and that group exists
  $options[] = [
    'key'   => 'my_post_type',
    'label' => esc_html__( 'Post Type (New)', 'my-plugin' ),
    'group' => 'my_group',
    'compare' => [
      'type'        => 'select',
      'options'     =>  [
        '==' => esc_html__( 'is', 'my-plugin' ),
        '!=' => esc_html__( 'is not', 'my-plugin' ),
      ],
      'placeholder' => esc_html__( 'is', 'my-plugin' ),
    ],
    'value'   => [
      'type'        => 'text',
    ],
  ];

  return $options;
}
```

![](https://academy.bricksbuilder.io/assets/custom-condition-in-bricks-example01.png)

<figcaption>

Expected result: New condition in the builder

</figcaption>

### Step 3: Execute your logic to return a Boolean result via filter: bricks/conditions/result {#bricks-conditions-result}

Based on your custom logic, return `true` or `false` for your condition. Bricks take care of the `OR` and `AND` conditions.

In this example, we check if the current post type matches the user value.

If the condition is met, return `true`.

You can access the `$condition` variable, which has been set inside the builder.

```php
add_filter( 'bricks/conditions/result', 'run_my_custom_condition', 10, 3 );
function run_my_custom_condition( $result, $condition_key, $condition ) {
  // If $condition_key is not 'my_post_type', we return the $render as it is
  if ( $condition_key !== 'my_post_type' ) {
    return $result;
  }

  // Now you can perform your logic by using the $condition variable
  // $condition['compare'] is the compare operator, might be empty
  // $condition['value'] is the user value, might be empty

  // In my example, if compare is empty, we set it to '==' as default
  $compare    = isset( $condition['compare'] ) ? $condition['compare'] : '==';
  $user_value = isset( $condition['value'] ) ? $condition['value'] : '';

  $condition_met = false;

  // Get the current post type of the page
  $current_post_type = get_post_type();

  switch( $compare ) {
    case '==': // "is"
      $condition_met = $current_post_type === $user_value;
      break;
    case '!=': // "is not"
      $condition_met = $current_post_type !== $user_value;
      break;
  }

  return $condition_met;
}
```

If you have added multiple options under the same group, you can target them like this:

```php
add_filter( 'bricks/conditions/result', 'run_my_custom_condition', 10, 3 );
function run_my_custom_condition( $result, $condition_key, $condition ) {

  $condition_options = \Bricks\Conditions::$options;
  $registered_condition = null;

  foreach ( $condition_options as $option ) {
    if ( isset( $option['key'] ) && $option['key'] === $condition_key ) {
      $registered_condition = $option;
      break;
    }
  }

  if ( ! $registered_condition || $registered_condition['group'] !== 'my_group' ) {
    return $result;
  }
  // Now you can perform your logic by using the $condition variable
  // $condition['compare'] is the compare operator, might be empty
  // $condition['value'] is the user value, might be empty

  $condition_met= false;

  switch( $condition_key ) {
    case 'my_condition_option_1':
      // Example
      $condition_met = execute_my_logic_1( $condition );
      break;
    case 'my_condition_option_2':
      // Example
      $condition_met = execute_my_logic_2( $condition );
      break;
  }

  return $condition_met;
}
```

---

# Global Elements

Source: https://academy.bricksbuilder.io/builder/features/global-elements/

*Review legacy global elements in Bricks, convert them to components, and understand why new reusable work should use Components instead.*

> **Note**
>
> **Global elements are deprecated since Bricks 2.0. Use Components for new reusable builder structures, and convert existing global elements as soon as possible.**

Global elements remain visible for sites that already use them, but they are now a legacy feature. New reusable work should be created as [Components](https://academy.bricksbuilder.io/builder/features/components/), not as global elements.

## Review existing global elements

To find existing global element instances:

1. Go to `Bricks > Settings > General`.
2. Scroll to **Global elements** under the **Convert** section.
3. Start the global-elements review to retrieve a list of global element instances.

From there, review the affected pages and templates before converting, unlinking, or deleting anything.

## Convert to components

Use the converter under `Bricks > Settings > General > Convert` to convert global elements to components.

Bricks can convert global elements individually or in bulk. Nestable global elements cannot always be converted directly to components; in those cases, unlink them manually in the builder or use the converter flow that unlinks nestable global elements.

After conversion, delete the remaining global elements from the builder's elements panel.

## When to use templates instead

If you need to reuse a larger section or layout pattern without linked shared editing, save it as a template and insert it where needed. For linked reusable structures, use Components.

---

# Global Import / Export

Source: https://academy.bricksbuilder.io/builder/features/global-import-export/

*Move Bricks global builder data between sites with one ZIP package, including styles, structure, templates, settings, and related dependencies.*

Global Import / Export lets you move selected Bricks global data between sites through one ZIP package.

Use it when you want to transfer a starter design system, reuse global classes and variables across projects, move components or templates with their dependencies, or back up global builder data before major changes.

https://www.youtube.com/watch?v=YTsRaQ8-Q-Y

## Where to Open It

In the builder, open **Settings** and click **Import / Export**.

You can also open the command palette and run **Manage: Import / Export**.

## What You Can Transfer

Global Import / Export supports these data types:

| Type           | What is included                                                                 |
| -------------- | -------------------------------------------------------------------------------- |
| Theme styles   | Selected theme styles                                                            |
| Classes        | Selected global classes and class categories                                     |
| Variables      | Selected global variables and variable categories                                |
| Color palettes | Selected colors and their palette categories                                     |
| Breakpoints    | The breakpoint configuration, including default and custom breakpoints           |
| Components     | Selected components                                                              |
| Templates      | Selected templates                                                               |
| Custom fonts   | Selected custom font families                                                    |
| Icons          | Selected custom icon sets, their SVG files, and disabled state for exported sets |
| Queries        | Selected global queries and query categories                                     |
| Filters (Bricks 2.5) | Selected global filter definitions and their categories                    |
| Settings       | Supported Bricks settings tabs from the WordPress dashboard                      |

Supported settings tabs include **General**, **Templates**, **Builder**, **Performance**, **Maintenance mode**, **API keys**, **Custom code**, and **WooCommerce**.

Settings transfer is limited to supported, non-security or sensitive settings. It does not replace the full WordPress database or every Bricks option.

## Before You Export

Before creating a package, decide what the target site should receive.

For a starter site or design system, you may want to export shared color palettes, theme styles, global classes, variables, fonts, custom icon sets, breakpoints, and reusable components. For a smaller handoff, select only the specific templates, components, queries, or settings needed for that project.

Review names before exporting. Clear labels for classes, variables, templates, components, and categories make the import review easier to understand on the target site.

If the target site already has a design system, be careful with shared items such as global classes, variables, breakpoints, and theme styles. Replacing them can affect existing layouts.

![](https://academy.bricksbuilder.io/assets/bricks-global-import-export-screen.webp)

## Export a Package

1. Open **Import / Export**.
2. Make sure **Export** is selected.
3. Select one or more data types from the left sidebar.
4. Select the items you want to include.
5. Click **Export bundle**.

Bricks downloads a ZIP package. The ZIP contains a `manifest.json` file, JSON files for the selected data, and supported assets for selected custom fonts or custom icon sets.

Use the search field, categories, and select/deselect controls to narrow large lists before exporting.

## Import a Package

1. Open **Import / Export**.
2. Select **Import**.
3. Upload or drag in a Bricks transfer ZIP package.
4. Review the package contents.
5. Select the data types and items to import.
6. Review conflicts, warnings, and dependencies.
7. Click **Import bundle**.

![](https://academy.bricksbuilder.io/assets/bricks-global-import-mode.webp)

Bricks inspects the package before applying changes. The review screen shows which items are ready to import, which items conflict with existing data, and which selected conflicts will be skipped or replaced.

Nothing is imported until you click **Import bundle**. Use the review step to deselect items you do not need, check warnings, and decide how conflicts should be handled.

Bricks only imports selected items that your current user is allowed to import. If a package contains data types you cannot access, those items are not available to import.

The unified importer also accepts supported JSON exports from individual managers, such as classes, variables, global queries, global filters (Bricks 2.5), color palettes, theme styles, components, templates, settings, and icon manager data. Bricks wraps those JSON files into the same review flow so you can check conflicts before applying the import.

## Conflict Handling

When imported data matches existing data on the site, Bricks marks it as a conflict.

The default behavior is **Keep existing**. In that case, the conflicting item is skipped and the existing local item remains unchanged.

Choose **Replace** only for items you intentionally want to overwrite. You can set the conflict behavior for selected conflicts in bulk or per item.

![](https://academy.bricksbuilder.io/assets/bricks-global-import-conflict-resolution.webp)

Common conflicts include:

- A color with the same variable name.
- A theme style with the same label.
- A global class or variable with the same name.
- A custom font with the same ID or family.
- An icon set with the same name or ID.
- Breakpoints that differ from the current site configuration.
- A global query, global filter, or component with the same ID.
- A template with the same title and template type.

## Dependencies

Components and templates can depend on global classes, variables, and other components. Bricks adds those dependencies to the package manifest and marks them in the import review.

Before importing a component or template, check its dependency preview. Select the dependency classes, variables, and components that should come with it, especially when the target site does not already have the same design system.

If a dependency already exists on the target site, review the conflict before replacing it. Replacing a shared class or variable can affect existing layouts on that site.

![](https://academy.bricksbuilder.io/assets/bricks-global-import-dependencies.webp)

Dependencies can be included even when you did not select the full **Classes**, **Variables**, or **Components** type for export. This helps components and templates keep the styles and component definitions they rely on without forcing you to transfer every global class, variable, or component from the source site.

When a template uses Bricks components, Bricks includes the required component definitions in the template export. If the package does not include a separate **Components** transfer type, Bricks imports missing embedded component definitions while importing the template and keeps existing local components unchanged.

## Global Filters {#global-filters}

Starting with **Bricks 2.5**, select **Filters** to transfer [global filter definitions](https://academy.bricksbuilder.io/builder/dynamic-content/query-filters/#global-filters) and their categories. Generated filter indexes stay on their own site. Check the destination's taxonomies, fields, and plugin data, then allow any required indexing to finish.

An imported definition with an existing ID is a conflict. Use **Keep existing** to skip it or **Replace** to update the saved definition. Replacing a definition's type is blocked while elements still use it.

Definitions can be transferred separately, but templates, components, and cross-site clipboard content that still reference a global filter are blocked. Unlink the filter elements on the source site and save before exporting or copying them. Import the destination definitions, select them on the imported elements, and check each element's target query.

The Filter manager also accepts JSON and ZIP files, but imports there stay unsaved until you save the builder. In the manager, same-ID definitions of the same type replace the current definitions; same-ID definitions with a different type are skipped. The unified **Import bundle** action applies the selected imports through its conflict review flow.

![Global Import / Export reviewing a Product categories filter conflict, with Keep existing and Replace choices available before importing.](https://academy.bricksbuilder.io/assets/global-filters-import-review.webp)

## Template Images

When importing templates, Bricks can import supported image assets into the Media Library.

Select **Import images** when you want template images copied into the target site. Leave it disabled when the target site should keep the image references from the package.

Template image import only applies to supported images referenced by the imported templates. It is not a full Media Library migration.

## Settings Notes

Settings are transferred by supported Bricks settings tab. This makes settings transfer useful for copying builder configuration between similar sites, but it is not a replacement for a site backup or migration tool.

Review imported settings carefully on production sites. **API keys** are hidden in the preview, and **Custom code** settings can affect the frontend or builder as soon as they are applied.

Settings and custom builder access capabilities require the WordPress `manage_options` capability.

## Permissions and Sensitive Data

Global Import / Export follows [builder permissions](https://academy.bricksbuilder.io/builder/interface/builder-access/).

Access depends on the data type:

- Color palettes require **Edit color palettes**.
- Theme styles require **Access theme styles**.
- Classes require **Access class manager**. Importing classes also requires permission to create or edit global classes.
- Variables require **Access variable manager**.
- Custom fonts require **Access font manager**. Importing custom fonts also requires permission to upload files.
- Icon manager requires **Access icon manager**. Importing custom icon sets also requires permission to upload files and upload SVGs.
- Breakpoints require **Access breakpoints manager**.
- Global queries require **Access query manager**.
- Global filters require **Access filter manager** (Bricks 2.5).
- Components require **Import/export components**.
- Templates require **Import/export templates**.
- Settings and custom capabilities require the WordPress `manage_options` capability.

Sensitive data needs extra care. Settings such as API keys and custom code are marked during review, and API key values are hidden in the preview. Code-bearing component and template data is also guarded by code execution permissions.

Only import a package from a source you trust. Review settings, custom code, templates, components, and dependencies before replacing existing data.

### Importing executable code {#executable-code}

Since Bricks 2.5, the manual **Global Import / Export** flow can import executable template, component, and global-query data when:

- Your user has the Bricks **Execute code** capability as well as the permissions for the selected data types.
- **Enable code execution** is active under **Bricks > Settings > Custom code**, and execution is not disabled by a filter.
- Code signature generation is unlocked.

The authenticated Builder import verifies the request and signs supported imported code on the destination site. This applies to code-bearing fields such as executable Code elements and PHP Query Editors; it does not make untrusted code safe. Review the selected package before importing it. See [Code signatures](https://academy.bricksbuilder.io/builder/features/code-signatures/) for signature settings and restrictions.

Page-level header and body scripts have a separate WordPress **`unfiltered_html`** requirement. Execute code permission alone does not authorize importing those scripts.

An AI or MCP import uses a separate authorization path. The connected user's Execute code capability alone does not allow PHP authoring. Supported PHP imports also require the PHP abilities opt-in and its additional safeguards, including `BRICKS_ENABLE_PHP_ABILITIES`, application-password authentication, `manage_options`, enabled code execution, and unlocked signing. See [Enable PHP abilities](https://academy.bricksbuilder.io/builder/features/ai-abilities-and-skills/#optional-enable-php-execution). Enabling PHP abilities is not required merely to use the manual Builder import flow.

## After Importing

Check the imported data in its manager:

- Open the [Style Manager](https://academy.bricksbuilder.io/builder/features/style-manager/) for theme styles, classes, variables, and colors.
- Open the [Font Manager](https://academy.bricksbuilder.io/builder/styling/font-manager/) for custom fonts.
- Open the [Icon Manager](https://academy.bricksbuilder.io/builder/features/icon-manager/) for custom icon sets.
- Open the breakpoint manager for breakpoints.
- Open [Query Manager](https://academy.bricksbuilder.io/builder/dynamic-content/global-queries-query-manager/) for global queries.
- Open **Browser > Filter manager** for global filters (Bricks 2.5).
- Open [Components](https://academy.bricksbuilder.io/builder/features/components/) for imported components.
- Open [Templates](https://academy.bricksbuilder.io/builder/templates/) for imported templates.
- Open **Bricks > Settings** for imported settings.

For templates and components, also check whether global classes, variables, custom fonts, custom icon sets, images, queries, and site-specific data exist on the target site. A package can move Bricks data, but it cannot create missing post types, taxonomies, API credentials, or third-party plugin data.

## Troubleshooting

### I Do Not See a Data Type or Item

The current user may not have permission to access that data type, or the source site may not have any exportable items of that type.

### An Item Was Skipped

Skipped items are usually caused by conflicts set to **Keep existing**, deselected items, or unavailable permissions. Reopen the package, review the item, and choose **Replace** only when you want to overwrite the existing local item.

### An Imported Template Looks Different

Check whether the target site has the required global classes, variables, custom fonts, images, queries, custom fields, post types, taxonomies, and plugin data. Importing the template does not automatically recreate everything the source site used outside the supported Bricks data.

### The ZIP Is Not Accepted

Use a ZIP package created by Bricks Global Import / Export. The package must contain the expected manifest and data files, and it must fit within the server upload limits for the target site.

If you are importing an older JSON export from an individual manager, upload the original JSON file in the relevant import flow. Bricks supports selected legacy manager JSON formats, but unsupported or edited JSON files are rejected.

---

# Icon Manager

Source: https://academy.bricksbuilder.io/builder/features/icon-manager/

*Manage icon sets in Bricks, add custom packs, and control which icons are available inside the builder.*

Bricks 2.0 introduces the **Icon Manager**, a new feature for uploading and managing your own custom SVG icon sets directly inside the builder. The Icon Manager makes it easy to create and maintain a consistent icon system across your site.

![](https://academy.bricksbuilder.io/assets/bricks-icon-manager.png)

## Accessing the Icon Manager

To open the Icon Manager, go to **Settings > Icon Manager** in the builder toolbar, or click the **gear icon** within any icon control.

This opens a popup where you can manage both built-in and custom icon sets.

Access to the Icon Manager depends on the `Access icon manager` builder permission. Uploading SVG icons also requires SVG upload capability, and uploaded SVG files are sanitized. If an SVG cannot be sanitized, WordPress will reject the upload.

## Core functionalities

### Upload and manage custom icon sets

You can create your own icon sets by uploading a collection of SVG files. Each icon set is organized by name and can include as many icons as needed.

- **Create a new icon set** by entering a new name in the "Create icon set" field and click save
- **Upload SVG files** individually or in bulk from the WordPress media library
- Each icon in the set becomes available in all icon controls

#### Enable or disable icon sets

To keep your icon selection streamlined, you can disable any icon set, including built-in ones (i.e. FontAwesome). Disabled sets won't appear in the icon picker, but any icons already used on the page will still display and render as expected.

---

# HTML & CSS to Bricks

Source: https://academy.bricksbuilder.io/builder/features/html-css-to-bricks/

*Convert existing HTML and CSS into Bricks layouts more efficiently by using the builder structure, classes, and styling tools.*

Building a layout in Bricks based on a web layout library or AI-generated layouts usually means building it from scratch, element by element. This feature changes that workflow. You can now paste HTML or CSS directly into the builder to create native elements and styles instantly.

https://www.youtube.com/watch?v=Jxib7wc_1SU

## Configuration

You can control how Bricks handles pasted code in the settings.

**Path:** `Bricks > Settings > Builder > HTML & CSS to Bricks`

- **Enabled (confirm on paste):** A dialog appears asking for permission to convert the code on paste.
- **Enabled (no confirm on paste):** Bricks converts the code automatically on paste.
- **Disabled**

## Paste requirements

HTML & CSS to Bricks reads your clipboard through the browser Clipboard API. Open the builder in a secure context, such as HTTPS or a local origin that your browser recognizes as trustworthy.

If you use LocalWP or another local domain, enable and trust its SSL certificate, then open the builder over HTTPS before testing the paste action. If pasting has no visible effect, allow clipboard access for the site in your browser settings, reload the builder, and retry with the HTML example below.

## How it works

When you paste HTML or CSS, the builder identifies the content type and initiates a conversion process.

### HTML conversion

Bricks parses the HTML and maps standard tags to native elements.

- `<section>` becomes a Section element.
- `<div>` becomes a Div.
- `<h1>` through `<h6>` become Headings.
- `<img>` becomes an Image.

### Global classes & variables

The converter identifies classes in your code and creates corresponding Bricks global classes and global variables.

- **Mapped styles:** Properties like margin, padding, and typography are applied directly to the Bricks UI controls.
- **Custom CSS:** Properties that do not have a dedicated UI control are added to the element's Custom CSS area.
- **Variables:** Any variables defined in `:root` are converted into Bricks Global Variables.

### Responsive class styles

When a class uses a simple `@media (max-width: ...)` rule that exactly matches a configured Bricks breakpoint, supported declarations can become native controls at that breakpoint. For example, a `.card` padding rule at the site's mobile breakpoint can appear under that breakpoint's padding controls. Declarations without a matching control remain in Custom CSS. Compound or nested media conditions, unmatched widths, and rules whose source order cannot be represented by Bricks breakpoint order stay in Custom CSS rather than being applied at the wrong breakpoint.

## Example: HTML with a global class

Copy both the HTML and CSS, then paste them into the builder:

```html
<section class="feature">
  <h2>Built for client work</h2>
  <p>Start with a native Bricks structure, then refine it in the builder.</p>
</section>

<style>
  :root {
    --feature-space: 2rem;
  }

  .feature {
    padding: var(--feature-space);
    background-color: #f4f4f4;
  }
</style>
```

Bricks creates native Section, Heading, and text elements. It also creates the `feature` global class and the `--feature-space` global variable. Supported declarations are mapped to builder controls; remaining declarations stay in custom CSS.

## Example: CSS-only paste

Paste CSS by itself when the structure already exists and you only need classes or variables:

```css
:root {
  --card-radius: 12px;
}

.card {
  border-radius: var(--card-radius);
  padding: 1.5rem;
}
```

Bricks creates the variable and global class. Apply the new `card` class to an element from the builder.

## Security

Bricks will not execute JavaScript or load external stylesheets automatically upon pasting until reviewed.

Any detected scripts or external links are placed inside a **Code** element. You must manually review, sign, and save these elements before they are executed.

For example, pasting `<script>console.log('Ready')</script>` creates a Code element. The script remains inactive until a user with permission reviews and signs it.

### Imports through AI abilities

When an AI client imports HTML or CSS through Bricks abilities, Bricks checks the target and the connected user's permissions. Disallowed content is omitted automatically. A one-call import can apply the retained content and returns a prominent partial result with every omitted element and the reason it was omitted. An explicit preview is also available.

If the retained tree is empty or invalid, the import is rejected. A nonempty replacement is also rejected when source content was omitted or invalid, because it could remove existing content incompletely.

HTML and CSS imports do not grant PHP access. Without `unfiltered_html`, HTML is limited to WordPress safe post HTML (KSES). CSS follows the relevant style and resource permissions. JavaScript requires WordPress `unfiltered_html` and permission to edit the target. Code elements keep their existing **Execute code** permission, global code execution setting, and signing requirements. The abilities do not bypass those requirements. PHP in supported Code fields requires the separate PHP abilities opt-in and its signing safeguards. See [AI Abilities and Skills](https://academy.bricksbuilder.io/builder/features/ai-abilities-and-skills/#optional-enable-php-execution).

## Notes

- **Refinement:** The conversion provides a structural foundation. Because your site has existing theme styles and theme or plugin CSS, the output may require further manual adjustments to match the source perfectly.
- **Permissions:** You must have the [user permission](https://academy.bricksbuilder.io/builder/interface/builder-access/#custom) to "Create global classes" for the converter to generate styles correctly.
- **CSS-only paste:** If you paste only CSS, Bricks will generate the global classes and variables.
- **Missing class styles:** Confirm that your role can create global classes. Without that permission, the converter cannot create the class records used by the imported CSS.

---

# Features

Source: https://academy.bricksbuilder.io/builder/features/

*Explore Bricks features such as components, interactions, popups, templates, custom code, search criteria, and workflow tools.*

Bricks features extend the core page-building workflow with reusable systems, interaction tooling, template workflows, and advanced frontend and content capabilities.

## Featured areas

- [Drafts](https://academy.bricksbuilder.io/builder/interface/drafts/) and [Site Versions](https://academy.bricksbuilder.io/builder/interface/site-versions/) for pending changes, [Review Links](https://academy.bricksbuilder.io/builder/interface/review-links/), and [Explore and Compare](https://academy.bricksbuilder.io/builder/interface/explore-alternatives/)

- [Lazy Loading](https://academy.bricksbuilder.io/builder/features/lazy-loading/) for background, image, page, and site-level loading controls
- [Templates](https://academy.bricksbuilder.io/builder/templates/) for the main template workflow and related reference pages
- [Global Data Revisions](https://academy.bricksbuilder.io/builder/interface/global-data-history/) for recovering recorded shared-item changes

- [Components](https://academy.bricksbuilder.io/builder/features/components/) for reusable structures and nested component workflows
- [Interactions](https://academy.bricksbuilder.io/builder/features/interactions/) for triggers, animations, and action-based behaviors
- [Popup Builder](https://academy.bricksbuilder.io/builder/features/popup-builder/) for modal, slide-in, and notification-bar patterns
- [Custom Code](https://academy.bricksbuilder.io/builder/features/custom-code/) for adding and organizing custom code in Bricks
- [Search Criteria](https://academy.bricksbuilder.io/builder/features/search-criteria/) for frontend search configuration
- [Menu Builder](https://academy.bricksbuilder.io/builder/features/menu-builder/) for custom desktop and mobile navigation
- [Maintenance Mode](https://academy.bricksbuilder.io/builder/features/maintenance-mode/) for maintenance and coming-soon screens
- [Password Protection](https://academy.bricksbuilder.io/builder/features/password-protection/) for gated frontend content
- [Nestable Slider](https://academy.bricksbuilder.io/builder/features/nestable-slider-instance/) for per-instance slider customization
