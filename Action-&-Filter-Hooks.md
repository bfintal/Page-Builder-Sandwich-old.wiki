# Toolbar hooks

## `pbs_column_toolbar_pre` filter

Prepend HTML to add in the column toolbar

##### Example

```
add_filter( 'pbs_column_toolbar_pre', 'test_add_button' );
function test_add_button( $toolbarHtml ) {
	$toolbarHtml .= '<div class="dashicons dashicons-images-alt" data-column-action="clone-area" data-mce-bogus="1" title="\' + pbsandwich_column.clone_area.replace( /"/g, \'\\"' ) + \'"></div>';
	return $toolbarHtml;
}
```

## `pbs_column_toolbar_post` filter

Append HTML to add in the column toolbar

##### Example

```
add_filter( 'pbs_column_toolbar_post', 'test_add_button' );
function test_add_button( $toolbarHtml ) {
	$toolbarHtml .= '<div class="dashicons dashicons-images-alt" data-column-action="clone-area" data-mce-bogus="1" title="\' + pbsandwich_column.clone_area.replace( /"/g, \'\\"' ) + \'"></div>';
	return $toolbarHtml;
}
```