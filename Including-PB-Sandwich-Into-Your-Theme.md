<p align="center"><img src="images/tgm.jpg" width="450"/><br><cite>Recommend PB Sandwich in your theme</cite></p>

If you are a theme author and you find PB Sandwich useful and helpful, or if you have extended the functionality of PB Sandwich in your theme code, you may want to include the plugin directly into your theme.

**Do *NOT* include the plugin files directly into your theme/plugin.** I can't emphasize this enough, if you include the files directly in your theme, then you lose the ability for plugin security, bug and feature updates!

The better way is to add a prompt in your theme that tells the user to install and activate PB Sandwich. One of the best ways to do this is using [Thomas Griffin's TGM Plugin Activation script](https://github.com/thomasgriffin/TGM-Plugin-Activation).

Here's how..

### 1. Add the TGM Plugin Activation class into your theme/plugin

Create a new file in your theme/plugin at `inc/class-tgm-plugin-activation.php`, copy and paste TGM's [`class-tgm-plugin-activation.php`](https://raw.githubusercontent.com/thomasgriffin/TGM-Plugin-Activation/master/class-tgm-plugin-activation.php) code in that.

Afterwards, include the script in your `functions.php` or main plugin file:

```
require_once( 'inc/class-tgm-plugin-activation.php' );
```

### 2. Declare PB Sandwich as a recommendation or requirement

All that's left to do is to tell TGM to recommend or require PB Sandwich in the admin. You can do this with TGM's `tgmpa_register` action hook:

```
add_action( 'tgmpa_register', 'recommend_sandwich' );

function recommend_sandwich() {
 
    $plugins = array(
        array(
            'name' => 'Page Builder Sandwich',
            'slug' => 'page-builder-sandwich',
            'required' => false,
        ),
    );
	
    /**
     * Array of configuration settings. Amend each line as needed.
     * If you want the default strings to be available under your own theme domain,
     * leave the strings uncommented.
     * Some of the strings are added into a sprintf, so see the comments at the
     * end of each line for what each argument will be.
     */
    $config = array(
        'default_path' => '',                      // Default absolute path to pre-packaged plugins.
        'menu'         => 'tgmpa-install-plugins', // Menu slug.
        'has_notices'  => true,                    // Show admin notices or not.
        'dismissable'  => true,                    // If false, a user cannot dismiss the nag message.
        'dismiss_msg'  => '',                      // If 'dismissable' is false, this message will be output at top of nag.
        'is_automatic' => false,                   // Automatically activate plugins after installation or not.
        'message'      => '',                      // Message to output right before the plugins table.
        'strings'      => array(
            'page_title'                      => __( 'Install Required Plugins', 'tgmpa' ),
            'menu_title'                      => __( 'Install Plugins', 'tgmpa' ),
            'installing'                      => __( 'Installing Plugin: %s', 'tgmpa' ), // %s = plugin name.
            'oops'                            => __( 'Something went wrong with the plugin API.', 'tgmpa' ),
            'notice_can_install_required'     => _n_noop( 'This theme requires the following plugin: %1$s.', 'This theme requires the following plugins: %1$s.' ), // %1$s = plugin name(s).
            'notice_can_install_recommended'  => _n_noop( 'This theme recommends the following plugin: %1$s.', 'This theme recommends the following plugins: %1$s.' ), // %1$s = plugin name(s).
            'notice_cannot_install'           => _n_noop( 'Sorry, but you do not have the correct permissions to install the %s plugin. Contact the administrator of this site for help on getting the plugin installed.', 'Sorry, but you do not have the correct permissions to install the %s plugins. Contact the administrator of this site for help on getting the plugins installed.' ), // %1$s = plugin name(s).
            'notice_can_activate_required'    => _n_noop( 'The following required plugin is currently inactive: %1$s.', 'The following required plugins are currently inactive: %1$s.' ), // %1$s = plugin name(s).
            'notice_can_activate_recommended' => _n_noop( 'The following recommended plugin is currently inactive: %1$s.', 'The following recommended plugins are currently inactive: %1$s.' ), // %1$s = plugin name(s).
            'notice_cannot_activate'          => _n_noop( 'Sorry, but you do not have the correct permissions to activate the %s plugin. Contact the administrator of this site for help on getting the plugin activated.', 'Sorry, but you do not have the correct permissions to activate the %s plugins. Contact the administrator of this site for help on getting the plugins activated.' ), // %1$s = plugin name(s).
            'notice_ask_to_update'            => _n_noop( 'The following plugin needs to be updated to its latest version to ensure maximum compatibility with this theme: %1$s.', 'The following plugins need to be updated to their latest version to ensure maximum compatibility with this theme: %1$s.' ), // %1$s = plugin name(s).
            'notice_cannot_update'            => _n_noop( 'Sorry, but you do not have the correct permissions to update the %s plugin. Contact the administrator of this site for help on getting the plugin updated.', 'Sorry, but you do not have the correct permissions to update the %s plugins. Contact the administrator of this site for help on getting the plugins updated.' ), // %1$s = plugin name(s).
            'install_link'                    => _n_noop( 'Begin installing plugin', 'Begin installing plugins' ),
            'activate_link'                   => _n_noop( 'Begin activating plugin', 'Begin activating plugins' ),
            'return'                          => __( 'Return to Required Plugins Installer', 'tgmpa' ),
            'plugin_activated'                => __( 'Plugin activated successfully.', 'tgmpa' ),
            'complete'                        => __( 'All plugins installed and activated successfully. %s', 'tgmpa' ), // %s = dashboard link.
            'nag_type'                        => 'updated' // Determines admin notice type - can only be 'updated', 'update-nag' or 'error'.
        )
    );
 
    tgmpa( $plugins, $config );
	
}
```

It's a bit long, but the majority of the code above are standard TGM label strings. The most important part is specifying the slug `page-builder-sandwich`.

After you put that code in, you can try deactivating and activating your theme, and you should be able to see the notice: **This theme recommends the following plugin: Page Builder Sandwich.**