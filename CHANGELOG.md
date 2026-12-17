# Changelog

## 0.2.3

### Changed
- Tested with Shopclass 7.2.

## 0.2.2

### Changed
- Admin pages are under Plugins → Promotions.

## 0.2.1

### Fixed
- The edit screen title shows once.

## 0.2.0

### Changed
- First-order offers no longer stack: only the larger one applies.
- Coupon messages and offer names use the shop's price format.

### Fixed
- Tax on a free delivery discount comes off the shipping, not the items.

## 0.1.1

### Changed
- Cart and order hooks use core's typed events; a refused checkout uses `CheckoutStarting::refuse()`.

## 0.1.0

### New
- Coupon codes: a percentage, a fixed amount or free delivery, with an optional cap.
- Automatic discounts that apply without a code and add up with one code.
- A first-order offer for signed-in shoppers.
- Minimum order, start and end dates, uses in all and uses per shopper.
- Clear refusals under the code field at checkout; a refused code blocks the order.
- Uses counted at placement without races, given back when an order is cancelled, fails or is refunded.
- Offers and coupons screen under Billing, with usage counts and Reset uses.
- First-order banner text for themes through `promotions_banner()`.
