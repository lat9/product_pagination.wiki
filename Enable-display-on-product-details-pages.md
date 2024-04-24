To enable the plugin's display on the various product types' details pages, you'll need to make a tiny override to your active template's version of `/templates/tpl_products_next_previous.php`. Simply add the following PHP code to the very top of that module, before the first `?>`:
```php
//-bof-product_pagination-lat9  *** 1 of 1 ***
// -----
// If the "Product Pagination" plugin is installed and enabled, use that plugin's version of the next/previous display formatting.
//
if (isset($product_pagination_active)) {
    require $template->get_template_dir('/tpl_pp_products_next_previous.php', DIR_WS_TEMPLATE, $current_page_base, 'templates') . '/tpl_pp_products_next_previous.php';
    return;
}
//-eof-product_pagination-lat9  *** 1 of 1 ***
```