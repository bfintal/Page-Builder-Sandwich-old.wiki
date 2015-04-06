<p align="center"><img src="images/tgm.jpg" width="400"/><br><cite>Recommend PB Sandwich in your theme</cite></p>

If you are a theme author and you find PB Sandwich useful and helpful, or if you have extended the functionality of PB Sandwich in your theme code, you may want to include the plugin directly into your theme.

# Do *NOT* include the plugin files directly into your theme/plugin.

The way to do this is to add a prompt to your theme for the user to install and activate PB Sandwich. One of the best ways to do this is using [Thomas Griffin's TGM Plugin Activation script](https://github.com/thomasgriffin/TGM-Plugin-Activation).

Here's how..

### 1. Add the TGM Plugin Activation class into your theme/plugin

Create a new file in your theme/plugin at `inc/class-tgm-plugin-activation.php`, copy and paste TGM's [`class-tgm-plugin-activation.php`](https://raw.githubusercontent.com/thomasgriffin/TGM-Plugin-Activation/master/class-tgm-plugin-activation.php) code in that.

Afterwards, include the script in your `functions.php` or main plugin file:

```
require_once( 'inc/class-tgm-plugin-activation.php' );
```

### 2. Declare PB Sandwich as a recommendation or requirement

All that's left to do is to tell TGM to recommend or require PB Sandwich in the admin.