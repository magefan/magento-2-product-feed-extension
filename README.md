# [Magento 2 Product Feeds](https://magefan.com/magento-2-product-feed-extension) by Magefan

<img align="right" width="120" height="120" src="https://cm.magefan.com/mf_webp/jpg/media/catalog/product/cache/f904ae26da69ff97072bdbc8e8885f51/i/c/icon-feed.webp">

[Magento 2 Product Feeds](https://magefan.com/magento-2-product-feed-extension) is an extension that creates ready-to-submit data files for Google Shopping, Meta, ChatGPT, TikTok, Pinterest, Amazon, Walmart, and other channels. You can create as many feeds as you need for each store view, currency, or campaign, and prepare your custom files alongside preset templates.

The extension allows you to keep the pre-mapped attributes or adjust them to your requirements, update attribute values specifically for the feed using modifiers, and select which products have to appear in the feed. Set a feed generation schedule, push feeds to a remote server over FTP, FTPS, or SFTP, and add UTM tags to see which channel brings revenue.

Compatibility: Magento 2.3.0 - 2.4.x (CE, EE, ECE, B2B)

> **Note:** Best for Magento stores that sell through several advertising channels and marketplaces and need accurate, up-to-date feeds without manual exports.

<a href="https://magefan.com/blog/join-our-donations"><img align="right" width="120" height="70" src="https://magefan.com/media/wysiwyg/made_in_ukraine.jpg"></a>

<a href="https://magefan.com/magento-2-ai-agent"><img width="190" height="70" src="https://cm.magefan.com/wysiwyg/products/download-magefan-extensions.png"></a>

---
TL;DR: 
Magefan Magento 2 Product Feed extension generates product feeds from 22 channel templates or a fully custom layout. It supports attribute and category mapping, value modifiers, product filters with a live preview, scheduled generation by cron, FTP/SFTP upload to remote servers, GA4 UTM tagging, and CLI command generation.

## Do You Need to Use the Product Feeds Extension in Magento 2?

A product feed is a structured file that lists your products with titles, prices, stock status, images, and links. Shopping engines, social networks, and marketplaces expect different field names, formats, and rules, and Magento doesn’t provide such files out of the box. 

If you sell through more than your own storefront, you are most likely dealing with various challenges:

* Building feeds by hand in spreadsheets or with custom scripts is slow and difficult to keep up to date
* Every channel requires different fields, categories, and file formats, so one export doesn’t fit them all
* Products that are missing from a feed are hard to identify, because the reason is rarely obvious

Magefan Magento 2 Product Feeds extension handles all of this in the admin panel. It offers pre-mapped templates for the popular channels, regenerates files on a schedule so data stays fresh, and shows exactly why a product is or isn't included. It also tags links for analytics, so you can see which channels perform best.

## Channels Magento 2 Product Feeds Extension Supports

The Product Feeds extension provides 22 feed templates out of the box. Every template arrives with the required fields already mapped, so a new feed is valid from the first save. There is an option to create a custom feed in the CSV, TXT, or XML format if the listed templates aren’t suitable.

<table>
  <thead>
    <tr>
      <th><strong>Group</strong></th>
      <th><strong>Templates</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Search and AI</td>
      <td>Google Shopping, OpenAI (ChatGPT), Microsoft</td>
    </tr>
    <tr>
      <td>Socials</td>
      <td>Meta (Facebook and Instagram), TikTok, Pinterest, Snapchat, Reddit</td>
    </tr>
    <tr>
      <td>Marketplaces</td>
      <td>Amazon, eBay, Walmart</td>
    </tr>
    <tr>
      <td>Price comparison</td>
      <td>Idealo, Kelkoo, PriceRunner, Shopzilla (Connexity)</td>
    </tr>
    <tr>
      <td>Affiliate and retargeting</td>
      <td>Awin, CJ Affiliate, Rakuten Advertising, Webgains, impact.com, Criteo</td>
    </tr>
    <tr>
      <td>Email and CRM</td>
      <td>Klaviyo catalog</td>
    </tr>
  </tbody>
</table>

Formats vary by template. Several channels let you choose between XML, CSV and TXT, while others use one required format, for instance JSON for Amazon and Walmart or CSV for Awin.

## Features of Magento 2 Product Feeds

* Unlimited feeds for sales channels, store views and currencies
* 22 channel templates and a custom feed with free structure
* Field-by-field mapping to attributes, dynamic values, images, or manual text
* Value modifiers for text, cleanup, length, prices, multi-value attributes, URLs and fallbacks
* Google product category mapping
* Product filters by any attribute condition, stock status and product type
* Product preview that explains why a SKU is or isn't in the feed
* Cron generation daily, weekly or monthly, at a chosen time in the store view's time zone
* FTP, FTPS and SFTP upload to remote servers
* Google Analytics UTM source, medium, campaign, term and content
* One-click feed duplication
* CLI command for manual generation

## Benefits of the Magento 2 Product Feeds Extension
### Create Feeds with Ready-Made Templates

Setting up a feed for a new channel usually means reading its specification and working out how to map your attributes. This is a time-consuming task, where it’s easy to make a mistake that invalidates the feed. Product Feeds extension for Magento 2 solves this problem.

Here, sales channel templates already contain the required fields and the recommended optional ones. Required rows are protected so they can't be deleted by accident. Thus, a first working feed can be ready in a few minutes instead of an afternoon.

<p align="center">
  <img width="700" height="349" src="https://cm.magefan.com/mf_webp/png/media/wysiwyg/products/product_feed/magento-2-product-feed-templates.webp">
</p>

### Build a Custom Feed from Scratch
Some comparison sites or regional marketplaces often have their own layout, and you may not find them in the template list. The extension’s custom feed type lets you define the structure yourself, starting with a few common fields. 

You decide the format, XML root and item tags for XML, and the delimiter and enclosure for CSV or TXT. Every field is filled from an attribute, a calculated value, or fixed text, which makes it possible to match any specification.

<p align="center">
  <img width="700" height="349" src="https://cm.magefan.com/mf_webp/png/media/wysiwyg/products/product_feed/magento-custom-feed-xml-csv-txt.webp">
</p>

### Choose Which Values Get into the Feed
The Magefan Magento 2 Product Feeds extension offers a mapping table for every pre-made and custom template, where you can pick a source for each field and then specify modifiers that clean it up before it’s written in the feed.

You can strip tags, cut a title at a word boundary, add VAT, round a price, replace a word or fall back to another value when the first one is empty. Child products can inherit values from their parent only when they have none of their own, and you get to map your store category with Google taxonomy.

<p align="center">
  <img width="700" height="349" src="https://cm.magefan.com/mf_webp/png/media/wysiwyg/products/product_feed/magento-feed-attribute-category-mapping.webp">
</p>

### Define Which Products to Include
A single catalog often feeds several campaigns, and you rarely want the same items in all of them. The Product Feeds extension’s filters let you build conditions on any attribute, such as category, brand, price, or attribute set, and decide whether to include out-of-stock items. 

Configurable, grouped, and bundle products each have their own switches for the parent and for the child items, so you can match what the channel expects. If there are items you don’t want advertised, you can exclude them individually on the product or category page, and that choice applies to every feed.

<p align="center">
  <img width="700" height="349" src="https://cm.magefan.com/mf_webp/png/media/wysiwyg/products/product_feed/magento-product-feed-filter-conditions.webp">
</p>

### Keep Channels in Sync Automatically
Discrepancies between the feeds and actual product pages cause disapproved listings. Thus, for each feed, you can set a daily, weekly, or monthly schedule, and the extension's cron job regenerates it on time. Large catalogs are processed in batches, so generation doesn't stall on PHP time limits, and the same process can be started from the command line whenever you need it.

Some marketplaces and affiliate networks don't fetch your URL but expect a file in their FTP inbox. The Product Feeds extension allows you to connect over FTP, FTPS, or SFTP, sign in with a password or an SSH private key, point to an upload folder, and test the connection before saving. After that, every generation delivers the new file without manual monitoring.

<p align="center">
  <img width="700" height="349" src="https://cm.magefan.com/mf_webp/png/media/wysiwyg/products/product_feed/magento-feed-generation-schedule-ftp.webp">
</p>

### Learn Which Channel Actually Sells
Traffic from shopping feeds can look identical in analytics unless links are tagged. The Product Feeds extension allows you to switch on GA tracking in a feed and set the UTM source, medium, campaign, term, and content. 

The defined parameters are then added to every product link in the corresponding file. So, you can compare Google, Pinterest, TikTok, or Meta side by side in Google Analytics, then move budget toward the ones that bring orders.

<p align="center">
  <img width="700" height="349" src="https://cm.magefan.com/mf_webp/png/media/wysiwyg/products/product_feed/magento-product-feed-utm-tracking.webp">
</p>

## Frequently Asked Questions about Magento 2 Product Feeds
### Does Magento 2 create product feeds by default?
No. Magento provides product export to CSV, but not channel-specific feeds with the field names, categories, and formats that Google, Meta, or marketplaces require. An extension like Magefan Magento 2 Product Feeds adds this capability.

### Which channels and formats are supported in the extension?
There are 22 ready-made templates for Google Shopping, Meta (Instagram/Facebook), OpenAI, Pinterest, TikTok, Microsoft, Snapchat, Reddit, PriceRunner, Shopzilla, Criteo, Idealo, Kelkoo, Awin, eBay, Walmart, Amazon, Rakuten Advertising, Webgains, CJ Affiliate, Klaviyo, impact.com, plus a Custom Feed. Depending on the channel, you can export the file in XML, CSV, TXT (tab-separated), JSON, or JSON Lines.

### Where is the feed file stored?
Files are saved in pub/media/mffeed/ and served from your media URL. The filename you set stays the same after each regeneration, so the URL submitted to a channel remains valid. Note that by deleting a feed in the admin you also delete its files, and channels fetching that URL would then get an error.

### How do I create feeds for several languages or currencies?
A feed covers one store view and one currency, so create one feed for each combination. You can duplicate an existing feed, change the Store View or the currency, and give the copy its own filename. Prices are converted from the base currency using your Magento currency rates.

### When are feeds updated?
The feeds are updated according to the schedule you set: daily, weekly, or monthly, at a chosen time. Generation relies on Magento cron, and you can also start it from the admin with the Generate Feed button or from the CLI.

### How can I control which products are added to the feed?
Each feed has separate options for including the parent and its children for configurable, grouped, and bundle products, along with the out-of-stock items. You can also use product attribute conditions to narrow the list of products to include. In addition, you can exclude specific items on the product or category edit page. This setting applies to all feed types.

## Demo

Try out our open demo and if you like our extension **please give us some star on Github ★**
<table>
  <tbody>
    <tr>
      <td align="center" valign="middle">
        Storefront Demo
      </td>
      <td align="center" valign="middle">
        Admin Panel Demo
      </td>
    </tr>
    <tr>
      <td align="center" valign="middle">
        <a href="https://pf.demo.magefan.top/">
          <img
            src="https://magefan.com/static/version1520969775/frontend/Magefan/new/en_US/images/product-tab-demo-1.jpg"
            alt="Magento 2 Error Log Demo"
            height="220"
          >
        </a>
      </td>
      <td align="center" valign="middle">
        <a href="https://pf.demo.magefan.top/admin/magefan_feeds/feeds/">
          <img
            src="https://cs.magefan.com/version1732118579/frontend/Magefan/next/en_US/Magefan_CssOptimizer/images/product-tab-demo-2.jpg"
            alt="Magento 2 Error Log Admin Panel Demo"
            height="220"
          >
        </a>
      </td>
    </tr>
    <tr>
      <td align="center" valign="middle">
        <a href="https://pf.demo.magefan.top/">
          view
        </a>
      </td>
      <td align="center" valign="middle">
        <a href="https://pf.demo.magefan.top/admin/magefan_feeds/feeds/">
          view
        </a>
      </td>
    </tr>
  </tbody>
</table>

## Support
If you have any issues, please [contact us](mailto:support@magefan.com)
then if you still need help, open a bug report in GitHub's
[issue tracker](https://github.com/magefan/magento-2-product-feed-extension/issues).

## Need More Features?
Please contact us to get a quote
https://magefan.com/contact

## License
The code is licensed under [EULA](https://magefan.com/end-user-license-agreement).

## Best Selling [Magento Extensions](https://magefan.com/magento-2-extensions) by Magefan

* [Magento 2 Blog Extension](https://magefan.com/magento2-blog-extension)
* [Magento 2 Translation Extension](https://magefan.com/magento-2-translation-extension)
* [Magento 2 Google Tag Manager Extension](https://magefan.com/magento-2-google-tag-manager)
* [Magento 2 SEO Extension](https://magefan.com/magento-2-seo-extension)
* [Magento 2 Security Extension](https://magefan.com/magento-2-security-extension)
* [Magento 2 Extended Product Grid](https://magefan.com/magento-2-product-grid-inline-editor)
* [Magento 2 Google Page Speed Optimizer](https://magefan.com/magento-2-google-page-speed-optimizer)

## New Magento Extensions by Magefan

* [Magento 2 Bot Blocker](https://magefan.com/magento-2-bot-blocker)
* [Magento 2 AI Assistant](https://magefan.com/magento-2-ai-agent)
* [Magento 2 OpenAI Ads Conversion Tracking](https://magefan.com/magento-2-openai-ads-conversion-tracking)
* [Magento 2 Agentic Commerce](https://magefan.com/magento-2-agentic-commerce)
* [Magento 2 Banner Slider Extension](https://magefan.com/magento-2-banner-slider-extension)
* [Magento 2 Error Log Extension](https://magefan.com/magento-2-error-log-extension)

## [Shopify Apps](https://magefan.com/shopify/apps) by Magefan

* [Shopify Login As Customer](https://apps.shopify.com/login-as-customer)
* [Shopify Blog](https://apps.shopify.com/magefan-blog)
* [Shopify Persistent Cart](https://apps.shopify.com/magefan-persistent-cart)
* [Shopify Better Blog](https://apps.shopify.com/better-blog)
* [Shopify Blog Import](https://apps.shopify.com/blog-import)
* [Shopify Google Indexer](https://apps.shopify.com/magefan-google-indexing)
* [Shopify Shop by Brand](https://apps.shopify.com/shop-by-brand-1)
