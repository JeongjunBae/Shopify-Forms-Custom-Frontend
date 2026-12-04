# A custom frontend for [Shopify Forms](https://apps.shopify.com/shopify-forms)

These examples use custom HTML, CSS, and JavaScript for the storefront. Each proxy copies the visitor’s answers into the active Shopify Forms widget and submits through that widget. After Shopify confirms receipt, the proxy shows its confirmation. The submission appears in Shopify Forms in the store’s admin.

For the design rationale and a step-by-step walkthrough, read [How I Built a Custom Frontend for Shopify Forms](https://medium.com/@bjjun970/how-i-built-a-custom-frontend-for-shopify-forms-0559b2473835) on Medium.

## How it works

![The custom form sends the visitor’s answers to the matching Shopify Forms fields when they click Submit.](https://cdn.shopify.com/s/files/1/0566/7572/9602/files/field-transfer-slideshow.gif)

1. **Show the custom form.** The original Shopify Forms app block stays active on the same page. The proxy hides its form card and keeps Shopify’s verification prompts accessible.
2. **Transfer the submission.** When the visitor clicks **Submit**, the proxy copies the answers into the widget’s matching controls and checks that they transferred. For attachments, the returns example opens Shopify’s file picker from the custom form.
3. **Submit through Shopify.** The proxy clicks the widget’s **Submit** button once and displays its confirmation when the widget reports success. The saved entry appears under **View submissions** in Shopify Forms.

## Examples

| Example                               | Custom form                                      | Shopify Forms reference                                | Live page                                                                 | Screenshots                                  |
| ------------------------------------- | ------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------- | -------------------------------------------- |
| Lumi K Med Spa appointment request    | [Proxy HTML](usage1/lumikmedspa_proxy_form.html) | [Form snapshot](usage1/lumikmedspa_original_form.html) | [Booking](https://lumikmedspa.com/pages/booking)                          | [Compare forms](#appointment-request-multi-step-form)        |
| OTA Orders dealer application         | [Proxy HTML](usage2/otaorders_proxy_form.html)   | [Form snapshot](usage2/otaorders_original_form.html)   | [Dealer application](https://otaorders.com/pages/contact)                 | [Compare forms](#dealer-application-basic-use-case)         |
| LED Scopic return or exchange request | [Proxy HTML](usage3/ledscopic_proxy_form.html)   | [Form snapshot](usage3/ledscopic_original_form.html)   | [Return or exchange](https://ledscopic.com/pages/return-exchange-request) | [Compare forms](#return-or-exchange-request-file-handling) |

## Adapt an example

1. Create and activate an inline Shopify Form. Add its Forms app block to the page where you want the proxy.
2. Paste the proxy HTML into a Custom Liquid section on that page. Update the form ID, any app block selector, and the field mappings to match your form. Match each field’s type, options, and required setting.
3. Send a test submission and verify the saved answers in Shopify Forms. Check dates, selections, and attachments for any fields your form uses.

Use the `*_original_form.html` snapshots to inspect the original controls and field IDs. The snapshots omit the rendered Shop lead capture and hCaptcha markup. The active Forms app block provides the live widget and verification controls.

The proxy depends on the rendered Shopify Forms controls. Recheck the mapping after changing form fields or updating the widget.

## Form comparisons

Open a screenshot to view the form at full size.

### Dealer application (Basic use case)

| Original Shopify form                                                                                                                      | Custom proxy form                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| <a href="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage2_original.png"><img src="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage2_original.png" alt="Original Shopify dealer application form" width="260"></a> | <a href="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage2_proxy.png"><img src="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage2_proxy.png" alt="Custom dealer application proxy form" width="420"></a> |

### Return or exchange request (File handling)

| Original Shopify form                                                                                                                              | Custom proxy form                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| <a href="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage3_original.png"><img src="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage3_original.png" alt="Original Shopify return or exchange request form" width="300"></a> | <a href="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage3_proxy.png"><img src="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage3_proxy.png" alt="Custom return or exchange request proxy form" width="386"></a> |

### Appointment request (Multi-step form)

| Original Shopify form                                                                                                                       | Custom proxy form                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| <a href="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage1_original.png"><img src="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage1_original.png" alt="Original Shopify appointment request form" width="260"></a> | <a href="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage1_proxy.png"><img src="https://cdn.shopify.com/s/files/1/0566/7572/9602/files/usage1_proxy.png" alt="Custom appointment request proxy form" width="420"></a> |
