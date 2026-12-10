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

Install is managed by Shopify: no OAuth redirect into Skysay. On the first open of the app page, Skysay exchanges the page's session token for an offline access token and creates one Skysay workspace for the store. The app asks for no access scopes yet. The `app/uninstalled` webhook switches the store's connection off and deletes its tokens.

Deploy a configuration with the [Shopify CLI](https://shopify.dev/docs/apps/build/cli-for-apps):

```sh
shopify app deploy                    # production
shopify app deploy --config staging   # staging
```

The client secret never goes in this repository. It is set in the Skysay API's environment.

## License

[Apache-2.0](LICENSE)
