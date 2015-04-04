# Viewing the sample shortcode

_We've included a **Hello Dolly** sample shortcode to help you through, you'll be able to see this shortcode if you have your `WP_DEBUG` set to `true`_

#### Hello Dolly shortcode file of interest:

* [`lib/shortcode/hello-dolly.php`](https://github.com/gambitph/Page-Builder-Sandwich/blob/master/lib/shortcode/hello-dolly.php)

# Creating a shortcode

* Create a new shortcode file in `lib/shortcode/myshortcode.php`
* Use the shortcode template file [`lib/shortcode/template.php`](https://github.com/gambitph/Page-Builder-Sandwich/blob/master/lib/shortcode/template.php) as reference. 
* Jetpack shortcodes being ported should follow the [`lib/shortcode/template-jetpack.php`](https://github.com/gambitph/Page-Builder-Sandwich/blob/master/lib/shortcode/template-jetpack.php) as reference.
* All translatable strings should be wrapped in `__( 'Some text', 'pbsandwich' )`
* Use **Shortcake UI** to build its add/edit interface. This means:
  * Shortcode output should be echoed out
  * Call `ob_start();` before the echo
  * Call `return ob_get_clean();` after the echo
  * Use `shortcode_ui_register_for_shortcode` to create the Shortcake UI
  * More info in the *template files* or in the [Shortcake UI repo](https://github.com/fusioneng/Shortcake)
* Include your shortcode by editing `pb-sandwich.php` and adding a `require_once( PBS_PATH . 'lib/shortcode/myshortcode.php' );` to include your new shortcode.

---

# All Jetpack shortcodes must...
* register a **Shortcake UI**
* have the default form of the Jetpack shortcode in working condition
* reuse as much Jetpack code as possible if the shortcode is somehow modified

# All shortcodes must...
* register a **Shortcake UI**
* be in a separate `.php` file in **lib/shortcode**
* be prefixed with `pbs_` *(e.g. `pbs_toggle`)*
* have its output wrapped in a `<div class="sandwich">`
* `require_once`d in `pb-sandwich.php`
* have styles placed in their designated `scss` files *(see below)*

---

# Shortcode style convention

*Use CodeKit, the `config.codekit` file is in the repo.*

#### Frontend styles *(For CSS that style the shortcode in the frontend)*

* Make the output look as simple as possible.
* Use Bootstrap basic styles
* The current theme's styles should take care of the rest

**Files to optionally create/edit**

`scss/_frontend-myshortcode.scss` 
* Put your shortcode styles here, do not include any Bootstrap stuff
* Be sure to namespace/wrap your styles with the `.sandwich` selector to avoid conflicts

`scss/frontend.scss`
* Import all *required* Bootstrap files here. The Bootstrap source is already in the repo, all you need is to `@import` them

---

#### Editor styles *(For CSS that style the shortcode in the visual editor/TinyMCE)*

* The editor style is different from the frontend styles
* Mimic the frontend styles as much as possible
* The editor should **not** be functional. (e.g. For a toggle shortcode, the shortcode should be the toggle shortcode with the contents open)

**Files to optionally create/edit**

`scss/_editor-myshortcode.scss`
* Put your shortcode styles here, do not include any Bootstrap stuff
* Be sure to namespace/wrap your styles with the `body#tinymce.wp-editor .sandwich` selector to properly target the shortcode

`scss/editor.scss`
* Import all *required* Bootstrap files here. The Bootstrap source is already in the repo, all you need is to `@import` them

---

#### Admin styles *(For CSS that is used in the admin)*

* Styles here are for the administration screen
  * Modal window styles
  * Shortcake UI styles
  * **Not for visual editor styles**

**Files to optionally create/edit**

`scss/_admin-myshortcode.scss`
* If you have any special admin UI changes, put them here