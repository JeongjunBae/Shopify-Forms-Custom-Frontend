# A custom frontend for [Shopify Forms](https://apps.shopify.com/shopify-forms)

These examples use custom HTML, CSS, and JavaScript for the storefront. Each proxy copies the visitor’s answers into the active Shopify Forms widget and submits through that widget. After Shopify confirms receipt, the proxy shows its confirmation. The submission appears in Shopify Forms in the store’s admin.

## Examples

| Example                               | Custom form                                      | Shopify Forms reference                                | Live page                                                                 |
| ------------------------------------- | ------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------- |
| Lumi K Med Spa appointment request    | [Proxy HTML](usage1/lumikmedspa_proxy_form.html) | [Form snapshot](usage1/lumikmedspa_original_form.html) | [Booking](https://lumikmedspa.com/pages/booking)                          |
| OTA Orders dealer application         | [Proxy HTML](usage2/otaorders_proxy_form.html)   | [Form snapshot](usage2/otaorders_original_form.html)   | [Dealer application](https://otaorders.com/pages/contact)                 |
| LED Scopic return or exchange request | [Proxy HTML](usage3/ledscopic_proxy_form.html)   | [Form snapshot](usage3/ledscopic_original_form.html)   | [Return or exchange](https://ledscopic.com/pages/return-exchange-request) |

## Adapt an example

1. Create and activate an inline Shopify Form. Add its Forms app block to the page where you want the proxy.
2. Paste the proxy HTML into a Custom Liquid section on that page. Update the form ID, any app block selector, and the field mappings to match your form. Match each field’s type, options, and required setting.
3. Send a test submission and verify the saved answers in Shopify Forms. Check dates, selections, and attachments for any fields your form uses.

Use the `*_original_form.html` snapshots to inspect the original controls and field IDs. The snapshots omit the rendered Shop lead capture and hCaptcha markup. The active Forms app block provides the live widget and verification controls.

The proxy depends on the rendered Shopify Forms controls. Recheck the mapping after changing form fields or updating the widget.
