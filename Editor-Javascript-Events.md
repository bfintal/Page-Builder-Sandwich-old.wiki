Editor events are helpful for modifying editor behavior when certain actions are performed. For example toolbar button styles can be changed to reflect the state of the content. 

Editor events require are Javascript events and are done within the scope of TinyMCE. Your functions and code should be inside a TinyMCE plugin for them to be applied.

> These events work great in tandem with the article on [Adding Toolbar Buttons](https://github.com/gambitph/Page-Builder-Sandwich/wiki/Adding-Toolbar-Buttons)

# `show-toolbar`

This event is fired when the toolbar appears.

**Event object properties**

| Property | Type | Description |
|----------|------|-------------|
| editor | object | The current TinyMCE editor instance |
| target | DOM element | The element which the toolbar belongs to |
| shortcode | string | The name of the shortcode that triggered the toolbar |
| toolbar | DOM element | The toolbar that got shown |

**Example**

*Changing a toolbar button's class depending on whether the shortcode has a class*

```
editor.on('show-toolbar', function(e) {
    var $ = jQuery;
    $(e.toolbar).find('.my-toolbar-button').removeClass('foo bar');
    if ( $(e.target).hasClass('fooed') ) {
        $(e.toolbar).find('.my-toolbar-button').addClass('foo');
    }
});
```

# `toolbar-{action}`

This event gets fired when a toolbar button is clicked. See [Adding Toolbar Buttons](https://github.com/gambitph/Page-Builder-Sandwich/wiki/Adding-Toolbar-Buttons) for more information on creating toolbar buttons.

**Event object properties**

| Property | Type | Description |
|-----------|------|-------------|
| action | string | The name of the action called |
| editor | object | The editor instance where the toolbar button event was fired |
| shortcode | string | The name of the shortcode that triggered the toolbar button event. This can be used to perform different actions depending on the shortcode. |
| target | object | The element inside the editor that represents the shortcode |

**Example**

*Display an alert when `my-button` toolbar button is clicked*

```
editor.on('toolbar-my-button', function(e) {
    alert( 'Hello Sandwich' );
});
```