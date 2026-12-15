---
id: ads
title: Advertising
description: Monetize your debate space
---

Logora allows you to insert ads into your debate space, with or without Google Ad Manager.

## Desktop

On desktop, insert your ad blocks around the debate space as you would on any other page of your site. No Logora configuration is required.

Example on Capital.fr:

![Desktop ads](/img/desktop_ads.png)

## Mobile

On mobile, ads are inserted **inside** the debate space, through the Logora configuration.

Two placements are available:

| Placement | Position | Format |
|-----------|----------|--------|
| **Article footer ad** | Between the poll and the featured contributions | 300×250 |
| **In-list ad** | Every *n* arguments (configurable via `threadFrequency`) | 300×250 |

![Ad on mobile](/img/article_ad.png)

### With Google Ad Manager

Go to `Administration > Configuration > Advertising`, check **Allow ads** and fill in for each placement:

- **Path** : GAM ad slot path (e.g. `/6355419/Logora/Article`)
- **ID** : unique container identifier
- **Targeting key** : custom targeting key name
- **Targeting value** : custom targeting value name

![Configure ads](/img/configure_ads.png)

The `path` and `id` fields are specific to each placement. The `targeting key` and `targeting value` fields can be identical across placements.

### Lazy loading

By default, Logora ad units are loaded as soon as the page opens. Lazy loading can be enabled on request from Logora support (`ads.lazyLoad` in the space configuration). Each Logora ad unit is then defined and requested only once, when it approaches the visible area of the screen.

This mechanism only applies to Logora ad units: it changes neither the global Google Ad Manager settings nor your ad server's placements. The `origine=logora` targeting is preserved. When `ads.refresh` is enabled, the refresh after a viewable impression starts only after the ad unit is first displayed.

Lazy loading is disabled by default to preserve immediate impressions.

### Without Google Ad Manager

If you use another ad provider, you can target the existing Logora ad containers.

To make the containers render, fill in the `path` and `id` fields — even with placeholder values. The containers use the ID `div-gpt-ad-{your-id}`.

Then target them with your script:

| Selector | Placement |
|----------|-----------|
| `#div-gpt-ad-{your-article-id}` | Article footer ad |
| `#div-gpt-ad-{your-thread-id}` | In-list ad |

```html
<script>
document.querySelectorAll('#logoraRoot [id^="div-gpt-ad-"]').forEach(function(el) {
  // Insert your ad provider code here
});
</script>
```