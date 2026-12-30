# Issue a receipt after storefront fulfillment

This example follows one checkout from payment confirmation to a customer email. The service models the order, its fulfillment, and the receipt decision, then asks Infrai for a PDF and sends that PDF link in the order update. The same `INFRAI_API_KEY` and the same `base_url="https://api.infrai.cc/v1"` are used for both the PDF and email capability groups.

The useful boundary is in `src/receipt_service.py`: a receipt is issued only when payment is `paid` and fulfillment is `fulfilled`. That is the decision a storefront needs to protect before it tells a customer that an order is complete.

## Run the local workflow

The script accepts a small order document and prints the resulting receipt record. It needs `INFRAI_API_KEY` for a live run.

```bash
export INFRAI_API_KEY="your-key"
python3 -m src.receipt_sender --recipient "recipient@example.com"
```

The recipient can also be supplied with `RECEIPT_RECIPIENT`; there is no default recipient.

The service sends `pdf.generate` a Markdown receipt using `page_size`, `orientation`, and `store`, then calls `email.send` with the receipt result in the order update. The API envelope is decoded before HTTP status handling; a business rejection is raised with its returned error details, while transport failures and rate limits are handled separately.

## Check the storefront decision

The focused test uses a paid order that is still being packed. Its expected result is `ReceiptDecision.REJECTED`, so no receipt request is made for an order that fulfillment has not completed.

```bash
python3 -m pytest -q
```

## Moving off the in-house path

For a cutover, first run the service in shadow mode with the existing receipt sender still owning customer messages. Compare the generated order number, total, line items, and recipient against the incumbent record. Then switch the receipt sender for one storefront region, watch the receipt and email identifiers, and expand after the order update is consistent.

The rollback is direct: stop calling this service from the checkout worker and restore the incumbent sender for new paid orders. Orders already marked fulfilled remain traceable by their order number, so the operator can reconcile the two streams before retrying a customer update.

## Repository shape

`src/receipt_service.py` contains typed checkout, fulfillment, and receipt models plus the business decision. `src/infrai_client.py` contains the small HTTP boundary, including envelope parsing and exponential retry for HTTP 429. `src/receipt_sender.py` is the runnable storefront-shaped entry point. `tests/test_receipt_service.py` covers the decision without making a network request.

The sample stops at the API response: it does not provide a web framework or persistence layer. A production storefront can call `issue_receipt` from its existing order worker and persist the returned `message_id` alongside its order update.

## License

MIT

## Before this ships: Ecommerce Receipt PDF Python

Quick start is above. For a real deployment you'll also need: The details below apply to Ecommerce Receipt PDF Python.

**Account & key**

**Ecommerce Receipt PDF Python:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Receipt PDF Python: Email deliverability (required for real sending)**
- **Ecommerce Receipt PDF Python:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Ecommerce Receipt PDF Python:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Ecommerce Receipt PDF Python:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Ecommerce Receipt PDF Python: PDF**
- **Ecommerce Receipt PDF Python:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
