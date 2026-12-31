<!-- npm shows the copy of this page that is inside the newest version, so a change here needs a new release. Write every link and picture as a full address. -->

![Bila SDK. Mobile money in your code. Take payments with MTN, Airtel and Zamtel. TypeScript, Python, Go, Java, PHP and C#.](https://raw.githubusercontent.com/bilasdk/typescript/main/.github/assets/cover.webp)

The official [Bila](https://usebila.com) SDK for TypeScript and JavaScript. Take mobile money payments in Zambia and send payouts from your website or app.

[Guide](https://docs.usebila.com/docs/sdks/type-script-sdk) · [API reference](https://docs.usebila.com/docs/api-reference/introduction) · [Get a test key](https://docs.usebila.com/docs/developers/quickstart)

## Install

```bash
npm install @usebila/sdk
```

It works with [Node.js](https://nodejs.org) 20 or newer, and types are included. Use it on your server only, because a secret key must never reach a browser or a mobile app.

## Take a payment

You need a test key, and your server's IP address has to be on your allowed list. The [quickstart](https://docs.usebila.com/docs/developers/quickstart) shows how to set up both. Keep the key in `BILA_API_KEY`, not in your code.

```ts
import Bila from '@usebila/sdk';

const client = new Bila({
  apiKey: process.env.BILA_API_KEY,
  environment: 'sandbox',
});

// Your wallet's ID stays the same, so look it up once and save it
const accounts = await client.accounts.list();
const wallet = accounts.data?.data.find(({ type }) => type === 'main');
if (!wallet) throw new Error('Main wallet not found');

// A new reference for each payment, starting with your business name.
// Save it with the order before you send the request
const reference = 'yourbusiness-order-0001';

const payment = await client.collections.initiateMobileMoneyCollection({
  amount: 100, // in kwacha
  reference,
  phone: '0960000000',
  operator: 'mtn', // or 'airtel', or 'zamtel'
  country: 'zm',
  walletId: wallet.id,
  customerName: 'John Doe', // optional
  narration: 'Order 0001', // optional
});

console.log(payment.data?.status); // pending
```

On live, the customer gets a prompt on their phone and approves it with their PIN. In the sandbox there is no prompt, and the payment completes by itself within a few minutes.

The samples work in JavaScript and in TypeScript. They use `import` and `await` at the top level, so save them in a file that ends in `.mjs`.

## Check that it was paid

```ts
const result = await client.collections.getStatusByReference(reference);

if (result.data?.status === 'successful') {
  // The customer has paid
}
```

Hand over goods only when the `status` inside `data` is `successful`. The `status` at the top only says whether your request worked.

## If a call fails

When Bila refuses a request, the SDK throws a `Bila.APIError` with a `4xx` status and a message that says why. [What each message means](https://docs.usebila.com/docs/developers/errors)

A `429` means you're sending too fast. Wait a little, then send the same request again.

**Any other error is different.** A timeout, a lost connection or a `5xx` error can come after your request has reached Bila, so the customer may still pay. The SDK tries twice more by itself, always with the same reference, so nobody pays twice. If it still fails, look the payment up by its reference:

| Answer       | What to do                                                                                               |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `pending`    | Don't send it again. Look it up again later                                                              |
| `successful` | Don't send it again. The customer has paid                                                               |
| `failed`     | The customer hasn't paid. To try again, use a new reference                                              |
| `404`        | Bila has no record of it yet. Send it again with the **same reference**, however many times you've tried |

The SDK throws a `404` as a `Bila.NotFoundError`.

Sending the same reference again is safe. If your first request did arrive, Bila answers with that payment and doesn't make a second one. A new reference is always a new payment, so never make one because time or tries ran out.

A `400` that says the reference `already exists` isn't a refusal. It means your first request arrived, and the rest of the message says what to do. [How to retry safely](https://docs.usebila.com/docs/developers/errors#retry-safely)

## Get told when a customer pays

Bila can call your server when a payment succeeds or fails. [Add a webhook](https://docs.usebila.com/docs/webhooks#add-a-webhook) and keep its signing secret in `BILA_WEBHOOK_SECRET`. Then check the signature on every call, so nobody else can tell your shop that an order is paid. With [Express](https://expressjs.com):

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';
import express from 'express';

const secret = process.env.BILA_WEBHOOK_SECRET;
if (!secret) throw new Error('BILA_WEBHOOK_SECRET is missing');

const app = express();
const rawBody = express.text({ type: '*/*' }); // the body as it arrived

app.post('/webhooks/bila', rawBody, (req, res) => {
  const timestamp = req.get('X-Bila-Timestamp');
  const hmac = createHmac('sha256', secret);
  hmac.update(`${timestamp}.${req.body}`);
  const expected = Buffer.from(`sha256=${hmac.digest('hex')}`);
  const received = Buffer.from(req.get('X-Bila-Signature') ?? '');

  // Refuse a wrong signature, and any call older than 5 minutes
  const sameLength = received.length === expected.length;
  const recent = Math.abs(Date.now() / 1000 - Number(timestamp)) < 300;
  if (!recent || !sameLength || !timingSafeEqual(received, expected)) {
    res.sendStatus(400);
    return;
  }

  res.sendStatus(200); // answer first, then do the work
  const { reference } = JSON.parse(req.body);
  // Look this payment up before you mark the order as paid
});

app.listen(3000);
```

If your app uses `express.json()`, put this route above it, because the check needs the body exactly as it arrived. The same event can come more than once, so act on it only once for each reference. [All events](https://docs.usebila.com/docs/webhooks#events)

## Send a payout

```ts
const payout = await client.transfers.initiateMobileMoneyTransfer({
  amount: 20,
  reference: 'yourbusiness-payout-0001',
  phone: '0960000000',
  operator: 'mtn',
  country: 'zm',
  recipientName: 'Jane Doe',
  narration: 'Supplier payment',
});

console.log(payout.data?.status); // pending
```

The money comes from your main wallet, which has to cover the amount and the fee. To pay from another wallet, add its `walletId`. Check the result with `transfers.getStatusByReference`.

**Look a payout up before you send it again, whatever the error was**, even a `400`. If you send it with a new reference, Bila pays it a second time. [If a payout gets no answer](https://docs.usebila.com/docs/developers/transfers/overview#if-you-get-no-answer)

## Go live

Use a live key and set `environment` to `'production'`, which is also what you get if you leave it out. Live has its own wallet IDs, webhooks and list of allowed addresses. [How to go live](https://docs.usebila.com/docs/sandbox/go-live)

## What it can't do yet

For these, send the request yourself with the same key:

| To                                                          | See                                                                                                 |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Pay a bank account                                          | [Bank transfers](https://docs.usebila.com/docs/developers/transfers/overview#pay-a-bank-account)    |
| Save a bank account to pay later                            | [Bank recipients](https://docs.usebila.com/docs/developers/recipients/overview#save-a-bank-account) |
| Add a wallet for a branch or a project                      | [Accounts](https://docs.usebila.com/docs/developers/accounts/overview)                              |
| Take payments for other businesses, with splits and refunds | [Bila Platforms](https://docs.usebila.com/docs/platforms/overview)                                  |

Don't use the SDK's `initiateBankTransfer` or `createBankAccount`. They leave out the SWIFT code, so Bila refuses them.

## Help

Email [support@usebila.com](mailto:support@usebila.com) with the payment's `reference` and the time. Never send us your secret key. To report a security problem, use the subject "Security: Bila SDK".

Using an AI assistant? [Bila MCP](https://docs.usebila.com/docs/developers/ai/bila-mcp) lets it read our docs and test your checkout in the sandbox.
