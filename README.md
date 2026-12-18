# Mage2Expert Order Editor – Hyvä Compatibility

Makes [Mage2Expert Order Editor](https://magentoexpert.co.in/extensions/order-editor.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: which orders can be edited and for how long, the edit
rules, totals preview, payment and shipping recalculation, saving, emails, the admin order editor, Quick Edit
and the APIs. This module gives the customer-facing pages a Hyvä version without RequireJS or jQuery:

- **My Orders**: the "Edit Order" column with the time left, styled for the Hyvä orders table.
- **Order view**: the "Edit Order" button next to Reorder / Print Order, and the "order was updated" notice.
- **Edit Order page**: the full editing form in Tailwind with a small vanilla JavaScript port of the base
  widget. It posts the same fields to the base module's controllers, so all rules and validation stay in the
  base module:
  - change quantities, remove items, search and add products (including product options);
  - shipping and billing address with country / region switching, your name on the order;
  - shipping and payment method with live rates and payment fields, discount code, special instructions;
  - live "New Order Total" preview with the difference to the original total;
  - the countdown, the "editing time is almost up" dialog with Extend Time / Exit Without Saving,
    Save Changes and Cancel Editing.
- Responsive tables and forms for mobile.
- The base module's Luma stylesheet and RequireJS widget are not loaded on Hyvä.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Order Editor](https://magentoexpert.co.in/extensions/order-editor.html) (`mage2expert/module-order-editor`) 1.x
- Hyvä Theme 1.3 or later

## Installation

```bash
composer require mage2expert/hyva-compat-order-editor
bin/magento setup:upgrade
bin/magento cache:flush
```

Rebuild your Hyvä theme's styles afterwards (`npm run build` in `web/tailwind` of your theme) so the classes
used by this module are included.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
