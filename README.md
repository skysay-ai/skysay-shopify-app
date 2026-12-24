# Skysay for Shopify

Skysay for Shopify: AI confirmation calls for cash-on-delivery orders. Phone numbers in 100+ countries, pay as you go, no platform fee.

## Status

Early development. Not yet available on the Shopify App Store.

Learn more at [skysay.ai](https://skysay.ai).

## Configuration

This repository holds the Shopify app configuration. The app itself is served by Skysay: Shopify admin opens the app page inside the store's admin, and Shopify sends the app's webhooks to the Skysay API.

| File | Use |
|---|---|
| `shopify.app.toml` | Production app |
| `shopify.app.staging.toml` | Staging app; its two `example.invalid` addresses are placeholders to set before a deploy |

Shopify manages installation. On first open, Skysay exchanges the session token for an expiring offline access token and creates a workspace for the store. The app requests `read_orders` and `write_orders` to check orders and record call outcomes. The configuration subscribes to order creation and cancellation. The uninstall webhook disconnects the store and clears its tokens.

Both configurations send Shopify's [mandatory privacy requests](https://shopify.dev/docs/apps/build/compliance/privacy-law-compliance) to the same signed webhook endpoint as order events. Skysay records the request and notifies the team for manual handling. Receipt does not mean that data has been exported or erased. When preparing staging, replace every occurrence of the placeholder hosts, including the privacy subscription URI.

Validate each configuration with `shopify app config validate` and `shopify app config validate --config staging`. Validation does not register subscriptions. After an authorized rollout, check the active version in Shopify and verify delivery of all three privacy topics with synthetic data before submitting for review.

Deploy a configuration with the [Shopify CLI](https://shopify.dev/docs/apps/build/cli-for-apps):

```sh
shopify app deploy                    # production
shopify app deploy --config staging   # staging
```

The client secret never goes in this repository. It is set in the Skysay API's environment.

## License

[Apache-2.0](LICENSE)
