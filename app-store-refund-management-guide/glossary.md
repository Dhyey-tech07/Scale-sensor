# Glossary

Every term used in these guides, in plain language.

[A](#a) · [C](#c) · [D](#d) · [E](#e) · [N](#n) · [P](#p) · [R](#r) · [S](#s) · [V](#v)

## A

**App Store Server Notifications.** Messages Apple sends to your server when something happens to a purchase, such as a renewal or a refund. Version 2 notifications are signed.

**App Store Server API.** Apple's API for looking up purchases and sending information, such as consumption data, from your server.

## C

**Chargeback.** When a customer disputes a payment with their bank or card issuer instead of asking the store.

**Consumption information.** Details you can send Apple about how much of a purchase was used, after Apple sends a consumption request.

**CONSUMPTION_REQUEST.** An Apple notification asking whether you have information that helps decide a refund request.

**Consumable.** An in-app purchase that is used up, such as coins or extra lives.

## D

**Duplicate notification.** The same event delivered more than once, usually because the store retried. Use the unique notification ID to count it once.

## E

**Entitlement (access).** What a customer is allowed to use because of a purchase. A refund should remove it.

## N

**Notification UUID.** The unique ID of an Apple notification. Store it to ignore duplicates.

## P

**Pending refund review.** A Google Play notification that a chargeback needs your input, which you answer through the Review Refund API.

## R

**Real-time developer notifications (RTDN).** Google Play's messages to your server about purchase changes.

**REFUND.** An Apple notification that a refund was approved.

**REFUND_DECLINED.** An Apple notification that a refund request was declined.

**REFUND_REVERSED.** An Apple notification that an earlier refund was reversed, so the money and access come back.

**Refund rate.** Refunds divided by paid transactions in the same period, by count or by money, never a mix.

**Review Refund API.** Google Play's API (orders.reviewrefund) for responding to chargebacks under review.

**Revoke.** Remove access or items after a refund.

## S

**Sandbox.** The stores' test environment. Keep its events out of your real numbers.

**Signature verification.** Checking that a notification really came from the store and was not changed.

## V

**Voided purchase.** A Google Play purchase that was refunded, charged back or cancelled. The Voided Purchases API lists them.

[← Back to the guide](README.md)
