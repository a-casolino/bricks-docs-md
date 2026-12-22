# Filter: bricks/render_query_loop_trail

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-render_query_loop_trail/

*Control whether Bricks renders the query loop trail node that frontend JavaScript uses to read query settings.*

The `bricks/render_query_loop_trail` (@since 1.11.1) filter controls the output of the query loop trail node in Bricks. This node is automatically added to each query loop and records the loop's settings, which are then accessed by frontend JavaScript to manage various query-related tasks. Once these settings are read by Bricks, the node is removed from the DOM.

For some third-party plugins, this node may not be needed—especially if they use custom AJAX endpoints to update query results independently of Bricks. Using this filter, you can control whether or not the query loop trail node is rendered.

```php
// Return true = render the query loop trail node
// Return false = skip the query loop trail node
add_filter( 'bricks/render_query_loop_trail', function( $render, $element, $query ) {
  // Do not render query loop trail node if my-custom-param parameter exists
  if ( isset( $_GET['my-custom-param'] ) ) {
    $render = false;
  }

  return $render;
}, 10, 3 );
```

In this example, if the `my-custom-param` parameter is detected in the URL, the query loop trail node will not be rendered. This can be useful for third-party plugins with custom AJAX endpoints that handle query configurations independently.

---

# Filter: bricks/screen_conditions/scores

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-screen_conditions-scores/

*Bricks selects the template & theme style for a specific page according to the conditions you've defined.*

Bricks selects the template & theme style for a specific page according to the conditions you've defined.

Internally this is done via a scoring system from 0 to 10. 0 is the least specific. 10 being the most specific (e.g. specific post ID).

For each template/theme style condition that could apply to a certain context, the template/theme style earns a specific score. After analyzing all templates/theme styles, Bricks chooses the one with the highest score.

Section templates assigned to action hooks use a separate condition evaluator. Since Bricks 2.5, use [`bricks/section_template/run_on_hook`](https://academy.bricksbuilder.io/developer/hooks/filters/bricks-section_template-run_on_hook/) to change their injection decisions.

If you need to add new template conditions using the filter [`builder/settings/template/controls_data`](https://academy.bricksbuilder.io/developer/hooks/filters/filter-builder-settings-type-controls_data/) or `bricks/theme_styles/controls` for theme styles, you then need to hook into the scoring logic to score the templates/theme styles based on the custom conditions.

This is where the `bricks/screen_conditions/scores` filter comes in handy, like so:

```php
add_filter( 'bricks/screen_conditions/scores', function( $scores, $condition, $post_id, $preview_type ) {
  // Run custom logic to score the template/theme style $condition
  // $scores[] = 5;

  return $scores;
}, 10, 4 );
```

**Example 1: Add the score for a specific author role in an author archive template**

After adding the control using the [`builder/settings/template/controls_data`](https://academy.bricksbuilder.io/developer/hooks/filters/filter-builder-settings-type-controls_data/) (check example 1), we now need to hook in `bricks/screen_conditions/scores` to score the template based on the condition, like so:

```php
add_filter( 'bricks/screen_conditions/scores', function( $scores, $condition, $post_id, $preview_type ) {
  if ( is_author() && $condition['main'] === 'archiveType' && isset( $condition['archiveType'] ) && in_array( 'author', $condition['archiveType'] ) && isset( $condition['archiveAuthorRoles'] ) ) {
    $user = get_queried_object();

    if ( ! empty( $user->roles ) && is_array( $user->roles ) ) {
      foreach ( $user->roles as $role_name ) {
        if ( in_array( $role_name, $condition['archiveAuthorRoles'] ) ) {
          $scores[] = 9;
        }
      }
    }
  }

  return $scores;
}, 10, 4 );
```

---

# Filter: bricks/search_form/home_url

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-search_form-home_url/

*The bricks/searchform/homeurl filter allows developers to customize the action URL of the search form within the Bricks theme. This filter provides the.*

The `bricks/search_form/home_url` filter allows developers to customize the action URL of the search form within the Bricks theme. This filter provides the flexibility to redirect search queries to a different URL than the default WordPress home URL.

By using this filter, developers can integrate custom search solutions or direct the search form submissions to a specific page, enhancing the search functionality tailored to specific needs.

### Example Usage:

```php
<code>add_filter( 'bricks/search_form/home_url', function( $home_url ) {</code><code>    // Custom logic to determine the action URL</code><code>    $custom_action_url = 'https://example.com/custom-search-page/'; </code>
<code>    return $custom_action_url;</code><code>});</code>
```

In this simple example, the search form action URL is changed to a custom page. This is particularly useful for websites with specialized search requirements or for integrating with external search platforms.

### Parameters:

- `$home_url` (string): The default URL to which the search form points, typically the home URL.

### Return:

- (string): The modified URL for the search form action.

---

# Filter: bricks/element/set_root_attributes

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-set_root_attributes/

*Bricks 1.4 with its improved & slimmer DOM structure now requires to add the element ID, root classes, and other element root HTML attributes directly inside.*

Bricks 1.4 with its improved & slimmer DOM structure now requires to add the element ID, root classes, and other element root HTML attributes directly inside the `render()` function. You can programmatically manipulate the returns element root attributes like so:

```php
add_filter( 'bricks/element/set_root_attributes', function( $attributes, $element ) {
    // Add CSS class 'heading-bg' to every heading element
    if ( $element->name === 'heading' ) {
        $attributes['class'][] = 'heading-bg';
    }

    return $attributes;
}, 10, 2 );
```

The filter callback receives 2 arguments:

- `$attributes` – an associative array of the element root attributes, grouped by the attribute name (e.g. "class", "data-animation", ...)
- `$element` - the Bricks element [object](https://academy.bricksbuilder.io/developer/elements/create-your-own-elements/)

**NOTE**: This filter doesn't work in builder & already possible with *[bricks/element/render_attributes](https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-element-render_attributes/)*

---

# Filter: bricks/setup/control_options

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-setup-control_options/

*Bricks offers a WordPress filter to add or remove control options. The control options are used throughout Bricks and allow you to manage the options of the:*

Bricks offers a WordPress filter to add or remove control options. The control options are used throughout Bricks and allow you to manage the options of the:

- Template Types (e.g. Header, Footer, Single, Section...)
- Background position, repeat, attachment or size
- Button sizes
- Button or Heading styles
- Border styles
- Font weight and style
- CSS position
- Query types (e.g. Posts, Terms, Users, ..)
- Query order by, compare, operator and value type
- Image Sizes
- Taxonomies
- User roles

To manage any of these options or add new ones, use the WP hook `bricks/setup/control_options` like so:

```php
add_filter( 'bricks/setup/control_options', function( $control_options ) {
    $control_options['templateTypes']['my_template_type'] = esc_html__( 'My Template Type', 'my-plugin' );

    return $control_options;
} );
```

Note: the above example adds a new template type. To learn about other Bricks controls, visit the [Controls section](https://academy.bricksbuilder.io/developer/controls/).

---

# Filter: bricks/terms/query_vars

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-terms-query_vars/

*Bricks terms query variables can be manipulated before the query runs like so:*

Bricks terms query variables can be manipulated before the query runs like so:

```php
add_filter( 'bricks/terms/query_vars', function( $query_vars, $settings, $element_id, $element_name ) {
    $query_vars['exclude'] = 23; // Exclude term id 23

    return $query_vars;
}, 10, 4 );
```

The filter callback receives three arguments:

- `$query_vars` an associative array used to feed the [WP_Term_Query](https://developer.wordpress.org/reference/classes/wp_term_query/) class
- `$settings` an associative array containing the element settings set in the builder
- `$element_id` is a string containing the unique element ID
- `$element_name` is a string containing the element name (`@since 1.11.1`)

## Example 1: Exclude the current term from the query {#exclude-current-term}

Inside a term archive page, to exclude the current term from the query:

```php
// Exclude current term from the terms query loop on term archive pages.
add_filter( 'bricks/terms/query_vars', function( $query_vars, $settings, $element_id, $element_name ) {
    if ( $element_id !== 'uxtkgn' ) {
        return $query_vars;
    }

    $query_vars['exclude'] = get_queried_object_id();

    return $query_vars;
}, 10, 4 );
```

where `uxtkgn` is the Bricks ID of the element on which query loop is enabled.

## Example 2: Get terms assigned to a post {#get-terms-assigned-to-a-post}

In this example, we would like to get only the terms assigned to a specific post ID (the same as the WordPress function [`wp_get_object_terms()`](https://developer.wordpress.org/reference/functions/wp_get_object_terms/) output):

```php
add_filter( 'bricks/terms/query_vars', function( $query_vars, $settings, $element_id, $element_name ) {
    if ( $element_id !== 'mjvhur' ) {
        return $query_vars;
    }

    $query_vars['object_ids'] = get_the_ID();

    return $query_vars;
}, 10, 4 );
```

---

# Filter: bricks/use_duplicate_content

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-use_duplicate_content/

*Duplicate content is available for all users with the editpost capability. Use this feature to duplicate any post or page containing Bricks data to ensure.*

Duplicate content is available for all users with the `edit_post` capability. Use this feature to duplicate any post or page containing Bricks data to ensure Bricks IDs are not duplicated. The duplicate option is also available for posts without Bricks data, allowing you to duplicate standard posts without the need for a third-party plugin.

![](https://academy.bricksbuilder.io/assets/bricks-duplicate-content-setting-example.png)

In **Bricks > Settings**, you can configure the duplicate content behavior:

![](https://academy.bricksbuilder.io/assets/bricks-duplicate-content-setting.png)

**Enable**: Duplicate content is available for all posts.
**Disable globally**: Duplicate content is disabled for all posts.
**Disable for WordPress Data**: Duplicate content is disabled for posts that do not use Bricks data.

This `bricks/use_duplicate_content` hook provides an additional layer of customization, enabling you to implement more complex logic based on your specific requirements. `(@since 1.12)`

## Parameters

**`$use`** *(bool)*

- The current decision on whether duplicate content is allowed. Default is based on settings and user capabilities.

**`$post_id`** *(int)*

- The ID of the post being checked.

**`$setting`** *(string)*

- The value in Bricks > Settings. Which can be `enable`, `disabled_all`, or `disable_wp`

## Return Value

This filter expects a boolean value:

- `true` to allow duplicate content for the particular post.
- `false` to disallow duplicate content for the particular post.

## Example Usage

Follow setting logic + ensure the user is admin

```php
add_filter( 'bricks/use_duplicate_content', function( $use, $post_id, $settings ) {
  // Only allow if current has user administrative privileges
  $has_admin_cap = current_user_can( 'manage_options' );

  // Fulfilled the condition
  return $use && $has_admin_cap;
}, 10, 3 );
```

Follow setting logic + exclude post type for ACF or MB

```php
add_filter( 'bricks/use_duplicate_content', function( $use, $post_id, $settings ) {
  // Check if the post type is 'acf-field-group' or 'mb-post-type
  $post_type = get_post_type( $post_id );
  $exclude_post_types = [ 'acf-field-group', 'mb-post-type' ];

  // Fulfilled the condition
  return $use && ! in_array( $post_type, $exclude_post_types, true );
}, 10, 3 );
```

---

# Filter: bricks/users/query_vars

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-bricks-users-query_vars/

*Bricks users query variables can be manipulated before the query runs like so:*

Bricks users query variables can be manipulated before the query runs like so:

```php
add_filter( 'bricks/users/query_vars', function( $query_vars, $settings, $element_id, $element_name ) {
    $query_vars['exclude'] = [ 2, 5 ]; // Exclude users id 2 and 5

    return $query_vars;
}, 10, 4 );
```

The filter callback receives three arguments:

- `$query_vars` an associative array used to feed the [WP_User_Query](https://developer.wordpress.org/reference/classes/wp_user_query/) class
- `$settings` an associative array containing the element settings set in the builder
- `$element_id` is a string containing the unique element ID
- `$element_name` is a string containing the element name (`@since 1.11.1`)

---

# Filter: builder/settings/{type}/controls_data

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-builder-settings-type-controls_data/

*Register custom controls for the Bricks Page Settings or Template Settings panels in the builder.*

This filter allows you to add new controls to the Page Settings or Template Settings panels in the builder.

To manage the **Template Settings** controls use the `builder/settings/template/controls_data` hook like so:

```php
add_filter( 'builder/settings/template/controls_data', function( $data ) {
  // Do something

  return $data;
} );
```

To manage the **Page Settings** controls use the `builder/settings/page/controls_data` hook like so:

```php
add_filter( 'builder/settings/page/controls_data', function( $data ) {
  // Do something

  return $data;
} );
```

**Example: Add a control to select the user roles in the author archive template type template condition**

```php
add_filter( 'builder/settings/template/controls_data', function( $data ) {
  // Get all the site user roles
  $all_roles = wp_roles()->roles;

  $roles = [];

  foreach ( $all_roles as $role => $role_data ) {
    $roles[ $role ] = $role_data['name'];
  }

  // Add control to select the user roles for an author archive template type
  $data['controls']['templateConditions']['fields']['archiveAuthorRoles'] = [
    'type'        => 'select',
    'label'       => esc_html__( 'Author roles', 'bricks' ),
    'options'     => $roles,
    'multiple'    => true,
    'placeholder' => esc_html__( 'Select role', 'bricks' ),
    'description' => esc_html__( 'Leave empty to apply template to all roles.', 'bricks' ),
    'required'    => [ 'archiveType', '=', 'author' ],
  ];

  return $data;
} );
```

---

# Filter: bricks/builder/color_palette

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-color-palette/

*Place and customize the following filter to display a different default color palette for the color control.*

Place and customize the following filter to display a different default color palette for the color control.

```php
add_filter( 'bricks/builder/color_palette', function( $colors ) {
  // Option #1: Add an individual color
    $colors[] = [
      'hex' => '#3ce77b',
      'rgb' => 'rgba(60, 231, 123, 0.56)',
    ];

  // Option #2: Override entire color palette
  $colors = [
    ['hex' => '#3ce77b'],
    ['hex' => '#f1faee'],
    ['hex' => '#a8dadc'],
    ['hex' => '#457b9d'],
    ['hex' => '#1d3557'],
  ];

  return $colors;
} );
```

---

# Filter: bricks/builder/standard_fonts

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-standard-fonts/

*Place and customize the following filter to display a different set of web-safe fonts in the typography control.*

Place and customize the following filter to display a different set of web-safe fonts in the typography control.

```php
add_filter( 'bricks/builder/standard_fonts', function( $standard_fonts ) {
  // Option #1: Add individual standard font
  $standard_fonts[] = 'Verdana';

  // Option #2: Replace all standard fonts
  $standard_fonts = [
    'Georgia',
    'Times New Roman',
    'Verdana',
  ];

  return $standard_fonts;
} );
```

---

# Filter Hooks

Source: https://academy.bricksbuilder.io/developer/hooks/filters/

*Documented Bricks filter hooks for builder settings, rendering, queries, authentication, code execution, and frontend behavior.*

These are all documented Bricks filter hooks:

---

# Filter: bricks/builder/save_messages

Source: https://academy.bricksbuilder.io/developer/hooks/filters/filter-save-messages/

*Place and customize the following filter to display different save message every time you manually save your progress when editing with Bricks.*

Place and customize the following filter to display different save message every time you manually save your progress when editing with Bricks.

```php
add_filter( 'bricks/builder/save_messages', function( $messages ) {
  // Option #1: Append individual save message to existing message collection
    $messages[] = 'Yasss';

  // Option #2: Replace all existing builder save messages
    $messages = [
      'Done',
      'Cool',
      'High five!',
    ];

  return $messages;
} );
```

---

# Action: bricks/query/after_loop

Source: https://academy.bricksbuilder.io/developer/hooks/actions/action-bricks-query-after_loop/

*If you are creating a custom query loop or a custom plugin, you might want to perform some additional tasks like setting/resetting specific data after the loop.*

If you are creating a custom query loop or a custom plugin, you might want to perform some additional tasks like setting/resetting specific data after the loop runs. (`@since 1.7.2`)

```php
// Perform certain action after the loop of query element oklvcq
add_action( 'bricks/query/after_loop', function( $query, $args ) {
  if ( $query->element_id !== 'oklvcq' ) {
    return;
  }
  // $args is an array of the element settings
  // Perform your own logic here

}, 10, 2 );
```

---

# Action: bricks/generate_css_file

Source: https://academy.bricksbuilder.io/developer/hooks/actions/action-bricks-generate_css_file/

*If your CSS loading method is set to External files, this hook will be triggered when a CSS file is generated in Bricks. Developers can use this hook to trigger.*

If your CSS loading method is set to **External files**, this hook will be triggered when a CSS file is generated in Bricks. Developers can use this hook to trigger other actions related to CSS file generation. It's useful for instructing a cache plugin to clear the cache when a CSS file is generated. (`@since 1.9.5`)

```php
/**
  * $type : 'global-color-palettes' | 'global-elements' | 'theme-styles' | 'global-custom-css' | 'post'
  * $file_name : The generated CSS file name
*/
add_action( 'bricks/generate_css_file', function( $type, $file_name ) {
  error_log( 'Generated CSS file: ' . $type . ' - ' . $file_name );
}, 10, 2 );
```

**Parameters:**

- `$type` (string): Possible strings `global-color-palettes` `global-elements` `theme-styles` `global-custom-css` `post`
- `$file_name` (string): The generated CSS file name

---

# Action: bricks/query/before_loop

Source: https://academy.bricksbuilder.io/developer/hooks/actions/action-bricks-query-before_loop/

*If you are creating a custom query loop or a custom plugin, you might want to perform some additional tasks like setting/resetting specific data before the loop.*

If you are creating a custom query loop or a custom plugin, you might want to perform some additional tasks like setting/resetting specific data before the loop runs. (`@since 1.7.2`)

```php
// Perform certain action before the loop of query element oklvcq
add_action( 'bricks/query/before_loop', function( $query, $args ) {
  if ( $query->element_id !== 'oklvcq' ) {
    return;
  }
  // $args is an array of the element settings
  // Perform your own logic here

}, 10, 2 );
```

---

# Action: bricks_after_footer

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-after_footer/

*Runs after Bricks renders the footer and before the site wrapper closes.*

Runs after Bricks renders the footer and before the site wrapper closes. Use it when custom output needs to appear immediately after the footer template.

## Example usage

```php
add_action( 'bricks_after_footer', function() {
    echo '<div class="after-footer-note">Footer add-on output</div>';
} );
```

---

# Action: bricks_after_header

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-after_header/

*Runs after Bricks renders the header template.*

Runs after Bricks renders the header template. Use it for output or setup that should happen directly after the site header.

## Example usage

```php
add_action( 'bricks_after_header', function() {
    echo '<div class="after-header-banner">Announcement</div>';
} );
```

---

# Action: bricks_after_site_wrapper

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-after_site_wrapper/

*Runs in footer.php after the footer render action and before wp_footer(). Bricks uses it to close the builder wrapper.*

Runs in `footer.php` after `bricks_after_footer` and before `wp_footer()`.

In the builder, Bricks uses this hook to close the `.brx-body` wrapper. On the frontend, Bricks also uses this position for one page navigation output when that page setting is enabled.

## Example usage

```php
add_action( 'bricks_after_site_wrapper', function() {
    echo '</div><!-- .before-site-wrapper -->';
} );
```

---

# Action: bricks/archive_product/after

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-archive_product-after/

*Runs after the Bricks content is rendered on a WooCommerce product archive page when a Bricks template is used. This action is specific to WooCommerce archives.*

Runs after the Bricks content is rendered on a WooCommerce product archive page when a Bricks template is used. This action is specific to WooCommerce archives rendered by Bricks.

## Parameters

- `$bricks_data` (*array*): The Bricks data for the template being rendered.
- `$post_id` (*int*): The ID of the post/archive being rendered.

## Example usage

```php
add_action( 'bricks/archive_product/after', function( $bricks_data, $post_id ) {
    // Output custom content after the product archive
    echo '<div class="custom-archive-footer">End of product list</div>';
} );
```

---

# Action: bricks/archive_product/before

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-archive_product-before/

*Runs before the Bricks content is rendered on a WooCommerce product archive page when a Bricks template is used. This action is specific to WooCommerce archives.*

Runs before the Bricks content is rendered on a WooCommerce product archive page when a Bricks template is used. This action is specific to WooCommerce archives rendered by Bricks.

## Parameters

- `$bricks_data` (_array_): The Bricks data for the template being rendered.
- `$post_id` (_int_): The ID of the post/archive being rendered.

## Example usage

```php
add_action( 'bricks/archive_product/before', function( $bricks_data, $post_id ) {
    // Output custom content before the product archive
    echo '<div class="custom-archive-header">Welcome to our shop</div>';
} );
```

---

# Action: bricks_before_footer

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-before_footer/

*Runs before Bricks renders the footer template.*

Runs before Bricks renders the footer template. Use it to output markup or run logic immediately before footer rendering.

## Example usage

```php
add_action( 'bricks_before_footer', function() {
    echo '<div class="before-footer-cta">Need help?</div>';
} );
```

---

# Action: bricks_before_header

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-before_header/

*Runs before Bricks renders the header template.*

Runs before Bricks renders the header template. Use it to output markup or run logic immediately before header rendering.

## Example usage

```php
add_action( 'bricks_before_header', function() {
    echo '<div class="top-strip">Free shipping this week</div>';
} );
```

---

# Action: bricks_before_site_wrapper

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-before_site_wrapper/

*Runs in header.php before the header render action. Bricks uses it to open the builder wrapper.*

Runs in `header.php` after `bricks_body` and before `bricks_before_header`.

In the builder, Bricks uses this hook to open the `.brx-body` wrapper around the builder frame. On the frontend, it is a general position before the header render flow.

## Example usage

```php
add_action( 'bricks_before_site_wrapper', function() {
    echo '<div class="before-site-wrapper">';
} );
```

---

# Action: bricks_body

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-body/

*Runs after the document head closes. Bricks uses it to print the opening body tag and body-start output.*

Runs in `header.php` after the document head closes and before the site-wrapper and header hooks.

Bricks attaches its opening `<body>` tag callback to this hook at priority `1`. Default-priority callbacks run after the opening body tag and after Bricks has printed body-start scripts and skip links.

## Example usage

```php
add_action( 'bricks_body', function() {
    echo '<div id="body-integration-root"></div>';
} );
```

---

# Action: bricks/builder/switch_locale

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-builder-switch_locale/

*Runs when Bricks switches the builder locale.*

Runs when Bricks switches the builder locale. Use it to synchronize integration state when the builder language changes.

## Parameters

- `$locale` (string): The locale Bricks is switching the builder to.

## Example usage

```php
add_action( 'bricks/builder/switch_locale', function( $locale ) {
    // Switch integration language context to match the builder.
}, 10, 1 );
```

---

# Action: bricks/database/get_all_templates_by_type/after_query

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-database-get_all_templates_by_type-after_query/

*Runs after Bricks queries templates by type.*

Runs after Bricks performs the uncached `get_posts()` query for all published Bricks templates. Use it to restore integration query context after Bricks has fetched template IDs.

This action does not run when Bricks returns templates from object cache or the in-memory `Database::$all_templates` cache.

## Parameters

- `$template_ids` (array): Template IDs returned by the query.
- `$args` (array): The query arguments used to fetch templates.

## Example usage

```php
add_action( 'bricks/database/get_all_templates_by_type/after_query', function( $template_ids, $args ) {
    // Restore custom query or language context here.
}, 10, 2 );
```

---

# Action: bricks/dynamic_data/after_do_action

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-dynamic_data-after_do_action/

*Runs after the dynamic data {doaction:myhook} tag is processed. This allows you to execute code after a specific doaction tag has been rendered.*

Runs after the dynamic data `{do_action:my_hook}` tag is processed. This allows you to execute code after a specific `do_action` tag has been rendered.

## Parameters

- `$action` (*string*): The action name specified in the tag (e.g. `my_hook` in `{do_action:my_hook}`).
- `$filters` (*array*): Array of filters applied to the tag.
- `$context` (*string*): The context in which the tag is being rendered (e.g., 'text').
- `$post` (*WP_Post|null*): The current post object, or null.
- `$value` (*string*): The rendered output of the action (captured via output buffering).

## Example usage

```php
add_action( 'bricks/dynamic_data/after_do_action', function( $action, $filters, $context, $post, $value ) {
    if ( $action === 'my_custom_hook' ) {
        // Code to run after 'my_custom_hook' is processed via dynamic data
        error_log( 'Finished processing my_custom_hook' );
    }
}, 10, 5 );
```

---

# Action: bricks/dynamic_data/before_do_action

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-dynamic_data-before_do_action/

*Runs before the dynamic data {doaction:myhook} tag is processed. This allows you to execute code before a specific doaction tag is rendered.*

Runs before the dynamic data `{do_action:my_hook}` tag is processed. This allows you to execute code before a specific `do_action` tag is rendered.

## Parameters

- `$action` (_string_): The action name specified in the tag (e.g. `my_hook` in `{do_action:my_hook}`).
- `$filters` (_array_): Array of filters applied to the tag.
- `$context` (_string_): The context in which the tag is being rendered (e.g., 'text').
- `$post` (_WP_Post|null_): The current post object, or null.

## Example usage

```php
add_action( 'bricks/dynamic_data/before_do_action', function( $action, $filters, $context, $post ) {
    if ( $action === 'my_custom_hook' ) {
        // Code to run before 'my_custom_hook' is processed via dynamic data
        error_log( 'Starting processing my_custom_hook' );
    }
}, 10, 4 );
```

---

# Action: bricks/dynamic_data/tag_value_parsed

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-dynamic_data-tag_value_parsed/

*Runs after Bricks parses a dynamic data tag value.*

Runs after Bricks resolves a dynamic data tag through its provider rendering path. This action is for observing or reacting to the parsed value; it does not change the returned value.

Since Bricks 2.5, a matching [tag-specific render hook](https://academy.bricksbuilder.io/developer/hooks/filters/bricks-dynamic_data-render_tag-tag/) bypasses that provider path. This action does not run for its result unless the callback explicitly delegates back to provider rendering.

## Parameters

- `$value` (mixed): The parsed dynamic data value.
- `$tag` (string): The parsed tag name.
- `$original_tag` (string): The original dynamic data tag before parsing.
- `$args` (array): Parsed tag arguments.
- `$post` (WP_Post|int|null): The post context used while parsing.
- `$context` (string): The render context, such as text, link, or image.
- `$provider` (string|null): The provider that resolved the tag, when available.

## Example usage

```php
add_action( 'bricks/dynamic_data/tag_value_parsed', function( $value, $tag, $original_tag, $args, $post, $context, $provider ) {
    // Log or inspect parsed dynamic data values.
}, 10, 7 );
```

---

# Action: bricks_execute_filter_index_job

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-execute_filter_index_job/

*Runs before a query filter index job is executed.*

Runs before a query filter index job is executed. Bricks uses this point so integrations can prepare context, such as switching language, before indexing starts.

## Parameters

- `$job` (array): The index job data that is about to be processed.

## Example usage

```php
add_action( 'bricks_execute_filter_index_job', function( $job ) {
    // Prepare integration context before this index job runs.
}, 10, 1 );
```

---

# Action: bricks/filter_element/before_set_data_source_from_custom_field

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-filter_element-before_set_data_source_from_custom_field/

*Runs before setting the data source for a filter element that uses a custom field. This hook allows you to modify the filter element instance before the custom.*

Runs before setting the data source for a filter element that uses a custom field. This hook allows you to modify the filter element instance before the custom field data is processed.

## Parameters

- `$filter_element` (*Bricks\Filter_Element*): The filter element instance.

## Example usage

```php
add_action( 'bricks/filter_element/before_set_data_source_from_custom_field', function( $filter_element ) {
    // You can access $filter_element properties here, for example:
    // $settings = $filter_element->settings;
    
    // Example: modify settings before processing
    // $filter_element->settings['customFieldKey'] = 'modified_key';
} );
```

---

# Action: bricks/dynamic_data/tags_registered

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-dynamic_data-tags_registered/

*Runs after all core dynamic data tags have been registered. This is the recommended hook for registering custom dynamic data providers or adding logic that.*

Runs after all core dynamic data tags have been registered. This is the recommended hook for registering custom dynamic data providers or adding logic that depends on registered tags.

## Parameters

None.

## Example usage

```php
add_action( 'bricks/dynamic_data/tags_registered', function() {
    // Register custom dynamic data tags or providers here
    // Example: Bricks\Integrations\Dynamic_Data\Providers::register( 'my_custom_provider', $provider_instance );
} );
```

---

# Action: bricks/form/custom_action

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-form-custom_action/

*Runs when a form with a \"Custom\" action is submitted. This allows you to execute custom PHP logic to handle the form submission.*

Runs when a form with a "Custom" action is submitted. This allows you to execute custom PHP logic to handle the form submission.

## Parameters

- `$form` (*Bricks\Form*): The form instance.

## Example usage

```php
add_action( 'bricks/form/custom_action', function( $form ) {
    // Get form fields
    $fields = $form->get_fields();
    
    // Get form settings
    $settings = $form->get_settings();
    
    // Get submitted data
    $form_data = $fields['formId'] ?? []; // Or retrieve specific field values
    
    // Perform custom logic, e.g., send to external API
    $name = isset( $fields['form-field-name'] ) ? $fields['form-field-name'] : '';
    
    if ( $name === 'Specific Name' ) {
        // Do something
        $form->set_result( [
            'type' => 'success', // or 'danger', 'info', 'warning'
            'message' => esc_html__( 'Custom action executed successfully.', 'bricks' ),
        ] );
    }
} );
```

---

# Action: bricks/frontend/after_render_data

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-frontend-after_render_data/

*Runs after the Bricks\\Frontend::renderdata method has finished generating the HTML for a set of elements. This action is undocumented in the official docs but.*

Runs after the `Bricks\Frontend::render_data` method has finished generating the HTML for a set of elements. This action is undocumented in the official docs but useful for re-adding plugin actions/filters that were removed in `bricks/frontend/before_render_data` or performing cleanup.

## Parameters

- `$elements` (_array_): The array of elements that were rendered.
- `$area` (_string_): The area being rendered (e.g., 'content', 'header', 'footer').

## Example usage

```php
add_action( 'bricks/frontend/after_render_data', function( $elements, $area ) {
    // Restore actions/filters removed in before_render_data
    // add_filter( 'the_content', 'my_plugin_content_filter' );

    // Example: Log render completion
    // error_log( "Finished rendering area: $area" );
} );
```

---

# Action: bricks/frontend/before_render_data

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-frontend-before_render_data/

*Runs before the Bricks\\Frontend::renderdata method starts generating the HTML for a set of elements. This action is undocumented in the official docs but useful.*

Runs before the `Bricks\Frontend::render_data` method starts generating the HTML for a set of elements. This action is undocumented in the official docs but useful for removing plugin actions/filters that might interfere with Bricks rendering.

## Parameters

- `$elements` (*array*): The array of elements to be rendered.
- `$area` (*string*): The area being rendered (e.g., 'content', 'header', 'footer').

## Example usage

```php
add_action( 'bricks/frontend/before_render_data', function( $elements, $area ) {
    // Remove actions/filters that interfere with Bricks rendering
    // remove_filter( 'the_content', 'my_plugin_content_filter' );
    
    // Example: Log render start
    // error_log( "Starting rendering area: $area" );
} );
```

---

# Action: bricks/get_templates/query_after

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-get_templates-query_after/

*Runs after Bricks queries templates.*

Runs after Bricks performs the uncached `WP_Query` inside `Templates::get_templates_query()`. Use it to restore integration context after the internal template query has run.

This action does not run when Bricks returns the template query from object cache.

## Parameters

- `$query` (WP_Query): The template query object.
- `$merged_args` (array): The query arguments after Bricks merges custom and default values.

## Example usage

```php
add_action( 'bricks/get_templates/query_after', function( $query, $merged_args ) {
    // Restore custom query context after template lookup.
}, 10, 2 );
```

---

# Action: bricks_indexer

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-indexer/

*Triggers the Bricks query filter indexer job runner.*

Triggers the Bricks query filter indexer job runner. Bricks schedules this action with WP-Cron every five minutes and also triggers it from the background indexing AJAX endpoint.

The core callback processes pending jobs until the queue is empty or server resource limits are reached. From Bricks 2.5, workers and full-reindex requests share a database lock. The worker exits when another index operation holds that lock.

This action continues existing jobs. To request a full rebuild, use [`bricks/query_filters/reindex`](https://academy.bricksbuilder.io/developer/hooks/actions/bricks-query_filters-reindex/) (Bricks 2.5). Running `bricks_indexer` with an empty queue does not create new indexing work.

## Example usage

```php
add_action( 'my_plugin_run_bricks_indexer', function() {
    do_action( 'bricks_indexer' );
} );
```

---

# Action: bricks/load_elements/after

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-load_elements-after/

*Runs after Bricks loads element classes.*

Runs after Bricks loads element classes. Use it to restore integration state after element labels, controls, or classes are initialized.

## Example usage

```php
add_action( 'bricks/load_elements/after', function() {
    // Restore state after Bricks loads element classes.
} );
```

---

# Action: bricks/load_elements/before

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-load_elements-before/

*Runs before Bricks loads element classes.*

Runs before Bricks loads element classes. Use it to prepare integration state before element labels, controls, or classes are initialized.

## Example usage

```php
add_action( 'bricks/load_elements/before', function() {
    // Prepare state before Bricks loads element classes.
} );
```

---

# Action: bricks/query/query_api_response

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-query-query_api_response/

*Runs after a Query API request is performed. This action allows you to inspect or process the response from the API query.*

Runs after a Query API request is performed. This action allows you to inspect or process the response from the API query.

## Parameters

- `$response` (*array|WP_Error*): The response from the API request.
- `$element_id` (*string*): The element ID associated with the query.

## Example usage

```php
add_action( 'bricks/query/query_api_response', function( $response, $element_id ) {
    if ( is_wp_error( $response ) ) {
        error_log( 'Query API Error for element ' . $element_id . ': ' . $response->get_error_message() );
        return;
    }
    
    // Process successful response
    // $data = $response;
    // Do something with $data
}, 10, 2 );
```

---

# Action: bricks_meta_tags

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-meta_tags/

*Runs in the document head before wp_head().*

Runs in the document head before `wp_head()`. Use it to output meta tags that should be controlled through the Bricks header template flow.

## Example usage

```php
add_action( 'bricks_meta_tags', function() {
    echo '<meta name="theme-color" content="#111111">';
} );
```

---

# Action: bricks/query_filters/index_post/before

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-query_filters-index_post-before/

*Runs before a post is indexed for Query Filters. This action is triggered during the indexing process for a specific post.*

Runs before a post is indexed for Query Filters. This action is triggered during the indexing process for a specific post.

## Parameters

- `$post_id` (*int*): The ID of the post being indexed.

## Example usage

```php
add_action( 'bricks/query_filters/index_post/before', function( $post_id ) {
    // Perform actions before indexing a post, e.g., logging or checking conditions
    // error_log( "Starting indexing for post ID: $post_id" );
    
    // Maybe register custom dynamic data providers if needed for indexing
} );
```

---

# Action: bricks/query_filters/index_user/before

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-query_filters-index_user-before/

*Runs before a user is indexed for Query Filters. This action is triggered during the indexing process for a specific user.*

Runs before a user is indexed for Query Filters. This action is triggered during the indexing process for a specific user.

## Parameters

- `$user_id` (*int*): The ID of the user being indexed.

## Example usage

```php
add_action( 'bricks/query_filters/index_user/before', function( $user_id ) {
    // Perform actions before indexing a user
    // error_log( "Starting indexing for user ID: $user_id" );
    
    // Maybe register custom dynamic data providers if needed for indexing
} );
```

---

# Action: bricks/query_filters/reindex

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-query_filters-reindex/

*Rebuild the Query Filters index from PHP after an import or on a recurring WP-Cron schedule.*

Starting with **Bricks 2.5**, use `bricks/query_filters/reindex` to request a full rebuild of the [Query Filters index](https://academy.bricksbuilder.io/builder/dynamic-content/query-filters/#filter-index) from PHP. This is useful after a bulk import or a third-party update that bypasses the WordPress hooks Bricks uses to keep indexed values current.

Enable **Bricks > Settings > Query filters > Enable query sort / filter / live search** first. The action is registered only when Query Filters are enabled. Call it after Bricks has loaded, such as from an import-completion callback or a WP-Cron event.

## Parameters and Return Value

The action accepts no parameters. It requests a rebuild for the current site's indexable global filter definitions and standalone filter elements. Standalone filters must belong to published or private content. Linked elements reuse their global filter's index.

`do_action()` does not return the reindex result. Use the [PHP method](#php-result) below when your integration needs a status or error.

## Request a Rebuild {#request}

Run this inside your importer's completion callback, after it has saved the content:

```php
do_action( 'bricks/query_filters/reindex' );
```

A new rebuild clears the filter value index and queues background jobs. Filter values and counts can be incomplete until those jobs finish. The request returning does not mean indexing has finished.

If jobs are already queued, Bricks preserves their progress and requests continued processing. It does not clear the index or restart those jobs. A request made while another worker holds the index lock also leaves that work intact.

The full rebuild uses registered filter settings. If the stored filter-element metadata itself is missing or stale, use **Fix corrupted database** under **Bricks > Settings > Query filters** before requesting a rebuild.

## Read the PHP Result {#php-result}

Call `\Bricks\Query_Filters::get_instance()->reindex()` when you need to inspect the result. This example belongs inside an integration callback that runs after Bricks has loaded:

```php
if ( class_exists( '\Bricks\Query_Filters' ) ) {
    $result = \Bricks\Query_Filters::get_instance()->reindex();

    if ( is_wp_error( $result ) ) {
        error_log(
            sprintf(
                'Query filter reindex failed (%s): %s',
                $result->get_error_code(),
                $result->get_error_message()
            )
        );
    } else {
        $status = $result['status'];
        $queued_jobs = $result['queued_jobs'];
    }
}
```

Successful results contain `status` and `queued_jobs`:

| Status | Meaning |
| --- | --- |
| `started` | Bricks initialized a new rebuild and queued indexing jobs. |
| `in_progress` | Pending jobs or a running index operation prevented a new rebuild. Existing work is preserved. |
| `complete` | The rebuild required no indexing jobs. |

`queued_jobs` counts queued jobs, not indexed posts, terms, or users. If another operation holds the lock, the method returns `in_progress` with `queued_jobs: 0` without inspecting the queue. That zero does not mean indexing is complete.

The method can return these `WP_Error` codes:

| Code | Meaning |
| --- | --- |
| `bricks_query_filters_disabled` | Query Filters are disabled. |
| `bricks_query_filters_lock_unavailable` | Bricks could not acquire a safe database lock because the locking operation failed. A busy lock returns `in_progress` instead. |
| `bricks_query_filters_tables_unavailable` | Required filter tables are still unavailable after Bricks attempted to create or update them. |

The action and PHP method are intended for trusted server-side code. A custom HTTP endpoint that calls them must perform its own authorization and nonce checks. The built-in admin action still requires `manage_options` and a valid nonce.

## Schedule a Daily Rebuild {#daily}

Bricks does not automatically schedule recurring full rebuilds. Add this example to your [child theme's](https://academy.bricksbuilder.io/developer/guides/child-theme/) `functions.php` if an external import requires a daily refresh:

```php
add_action( 'init', function() {
    if ( ! has_action( 'bricks/query_filters/reindex' ) ) {
        return;
    }

    if ( ! wp_next_scheduled( 'mysite_daily_query_filter_reindex' ) ) {
        wp_schedule_event(
            time() + DAY_IN_SECONDS,
            'daily',
            'mysite_daily_query_filter_reindex'
        );
    }
} );

add_action( 'mysite_daily_query_filter_reindex', function() {
    do_action( 'bricks/query_filters/reindex' );
} );

add_action( 'switch_theme', function() {
    wp_clear_scheduled_hook( 'mysite_daily_query_filter_reindex' );
} );
```

The first rebuild is scheduled for about 24 hours after the code first runs. The `wp_next_scheduled()` check prevents duplicate recurring events. The theme-switch callback removes the schedule when you switch away from this theme.

If you remove the snippet while keeping the theme active, also clear `mysite_daily_query_filter_reindex` once with `wp_clear_scheduled_hook()` or a cron management tool. For plugin-based integrations, clean up the event on plugin deactivation instead. See [WordPress's scheduling guidance](https://developer.wordpress.org/plugins/cron/scheduling-wp-cron-events/).

## Background Processing {#background}

Bricks processes jobs in bounded batches. Authenticated admin requests can start a background AJAX worker. Requests without browser authentication cookies, such as WP-Cron and CLI calls, register a processing pass at shutdown. Bricks also schedules a one-time WP-Cron wake-up and retains the regular five-minute indexer event to continue pending work.

These background events continue queued jobs. They do not schedule another full rebuild. Keep the custom daily event above only while your integration needs it.

WP-Cron depends on WordPress being able to run due events. On a low-traffic site, events can run later than their scheduled time. If page-load cron is disabled, configure a server scheduler to run WordPress cron. See the [WordPress WP-Cron documentation](https://developer.wordpress.org/plugins/cron/).

For indexing that remains pending, check **Continue index job** under **Bricks > Settings > Query filters** and the [indexer troubleshooting notes](https://academy.bricksbuilder.io/builder/setup/known-issues/#query-filter-indexer-no-progress).

## Reindex or Continue Jobs? {#continue}

Use `bricks/query_filters/reindex` to request a full rebuild. Use [`bricks_indexer`](https://academy.bricksbuilder.io/developer/hooks/actions/bricks-indexer/) to process jobs that are already queued. Running `bricks_indexer` with an empty queue does not create a new rebuild.

## Abilities API {#abilities}

The existing `bricks/reindex-filters` ability uses the same reindex method and still requires `manage_options`. In Bricks 2.5, its `reindexed` value is `false` when existing work is preserved, with `pending` and `progress` describing the asynchronous queue. This is not an indexing failure. A `true` value means a new rebuild was requested successfully, including an immediate `complete` result; check `pending` before treating it as finished.

---

# Action: bricks/render_query_page/start

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-render_query_page-start/

*Runs at the start of the AJAX query page rendering process (loadquerypage endpoint - used for infinite scroll/pagination). This action allows you to execute.*

Runs at the start of the AJAX query page rendering process (`load_query_page` endpoint - used for infinite scroll/pagination). This action allows you to execute custom logic before the query page content is generated.

## Parameters

- `$request_data` (*array*): The request data parameters (e.g., queryElementId, postId, page, queryVars, etc.).

## Example usage

```php
add_action( 'bricks/render_query_page/start', function( $request_data ) {
    // Access request data
    // $page = $request_data['page'] ?? 1;
    
    // Example: Switch language for multilingual plugins
    // if ( isset( $request_data['lang'] ) ) {
    //     // Switch language logic
    // }
} );
```

---

# Action: bricks/render_query_result/start

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-render_query_result-start/

*Runs at the start of the AJAX query result rendering process (queryresult endpoint - used for filters, live search, etc.). This action allows you to execute.*

Runs at the start of the AJAX query result rendering process (`query_result` endpoint - used for filters, live search, etc.). This action allows you to execute custom logic before the query result content is generated.

## Parameters

- `$request_data` (*array*): The request data parameters (e.g., queryElementId, postId, filters, etc.).

## Example usage

```php
add_action( 'bricks/render_query_result/start', function( $request_data ) {
    // Access request data
    // $filters = $request_data['filters'] ?? [];
    
    // Example: Switch language for multilingual plugins
    // if ( isset( $request_data['lang'] ) ) {
    //     // Switch language logic
    // }
} );
```

---

# Action: bricks/render_popup_content/start

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-render_popup_content-start/

*Runs at the start of the AJAX popup content rendering process (loadpopupcontent endpoint). This action allows you to execute custom logic before the popup.*

Runs at the start of the AJAX popup content rendering process (`load_popup_content` endpoint). This action allows you to execute custom logic before the popup content is generated and returned.

## Parameters

- `$request_data` (*array*): The request data parameters (e.g., postId, popupId, etc.).

## Example usage

```php
add_action( 'bricks/render_popup_content/start', function( $request_data ) {
    // Access request data
    // $post_id = $request_data['postId'] ?? 0;
    
    // Example: Switch language for multilingual plugins (Polylang/WPML integration uses this)
    // if ( isset( $request_data['lang'] ) ) {
    //     // Switch language logic
    // }
} );
```

---

# Action: bricks_sendgrid_double_opt_in_handler

Source: https://academy.bricksbuilder.io/developer/hooks/actions/bricks-sendgrid_double_opt_in_handler/

*Runs before the SendGrid form action adds a new contact.*

Runs before the SendGrid form action adds a new contact. Use it to trigger a custom double opt-in flow with the subscriber data Bricks collected.

## Parameters

- `$new_subscriber_data` (array): Subscriber data prepared for SendGrid, including the email address and optional first or last name.

## Example usage

```php
add_action( 'bricks_sendgrid_double_opt_in_handler', function( $new_subscriber_data ) {
    // Send a custom double opt-in email here.
}, 10, 1 );
```

---

# Action Hooks

Source: https://academy.bricksbuilder.io/developer/hooks/actions/

*Documented Bricks action hooks for running custom code at specific points in the builder and frontend lifecycle.*

These are all documented Bricks action hooks:

---

# Action: render_footer

Source: https://academy.bricksbuilder.io/developer/hooks/actions/render_footer/

*Runs at the footer render position. Bricks attaches its default footer renderer to this action.*

Runs in `footer.php` between `bricks_before_footer` and `bricks_after_footer`.

Bricks attaches its frontend footer renderer to this action by default. Use this hook only when you need to add low-level output at the footer render position. To modify the generated footer HTML, use the `bricks/render_footer` filter instead.

## Example usage

```php
add_action( 'render_footer', function() {
    echo '<div class="after-render-footer"></div>';
}, 20 );
```

---

# Action: render_header

Source: https://academy.bricksbuilder.io/developer/hooks/actions/render_header/

*Runs at the header render position. Bricks attaches its default header renderer to this action.*

Runs in `header.php` between `bricks_before_header` and `bricks_after_header`.

Bricks attaches its frontend header renderer to this action by default. Use this hook only when you need to add low-level output at the header render position. To modify the generated header HTML, use the `bricks/render_header` filter instead.

## Example usage

```php
add_action( 'render_header', function() {
    echo '<div class="after-render-header"></div>';
}, 20 );
```
