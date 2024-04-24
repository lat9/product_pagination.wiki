Welcome to the _**Products' Pagination**_ wiki!

These articles apply to _**v3.0.0 and later**_ of the Zen Cart plugin. It's designed to work with the Zen Cart 1.5.8 and 2.0.x distributions _only_ and supports the built-in `responsive_classic` and [Bootstrap](https://github.com/lat9/ZCA-Bootstrap-Template/) templates.

**Note:** A template-override is required for the product-information pages' display.  See [this](../Enable-display-on-product-details-pages) Wiki article for additional information.

This plugin replaces the default previous/next navigation for your store’s product information pages:

*   `document_general_info`
*   `document_product_info`
*   `product_free_shipping_info`
*   `product_info`
*   `product_music_info`

and optionally (via admin configuration) the previous/next navigation for these other pages in your store:

*   `account_history`
*   `search_result` (for Zen Cart versions prior to 1.5.8, known as `advanced_search_result`)
*   `featured_products`
*   `index` (a.k.a. the product listing page)
*   `product_reviews`
*   `products_all`
*   `products_new`
*   `reviews`
*   `specials`

The updated display looks similar to

![image](https://github.com/lat9/product_pagination/assets/2685585/ba9abb78-b467-4fc5-a485-c09f5a9ae461)

Links to the first and last products in the category (or page groups for the "other" pages) are always displayed and you control the maximum number of links to be shown. When you hover over a link on a product-information page, the name of the product associated with that link is displayed by the browser.

There are optional (default: _false_) controls in your admin's _**Configuration :: Products Pagination**_ that enable you to display a page-select drop-down where your visitors can choose which page of the display to go to next and/or an item-count drop-down where your visitors can choose how many items to view per display page. These controls appear _only_ on the "Other pages to link" and look similar to

![image](https://github.com/lat9/product_pagination/assets/2685585/96948331-e98b-49d7-b796-4f1afab06a80)

Starting with v2.0.0, you also control whether the plugin's pagination links are active when your site is viewed by a _mobile_ device. To enable that handling, the plugin makes use of the **_presumed preexisting_** file `/includes/classes/Mobile_Detect.php` and is also aware of the `layoutType` handling provided by Zen Cart's `responsive_classic` template.
