# Free WhatsApp API: the official free plans compared

**Yes, there is a free WhatsApp API, and it can be the official one.** Meta's WhatsApp Business API costs €0 a month in five offers: from Meta directly, or through AiSensy, Kapso, Messaging Me or SendZen. Each one has a limit, and Meta charges for some of the messages in every case.

Checked on 24 December 2026. This page is maintained by [Messaging Me](https://app.messagingme.fr/en/), one of the providers below.

## Official WhatsApp APIs with a free plan

| Plan | What you get for €0 | The limit | First paid price |
|---|---|---|---|
| [Meta, direct](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) | Access to the API and a test number | You build and host everything yourself | No subscription |
| [AiSensy, Free Forever](https://aisensy.com/pricing/usd) | A dashboard to reply from, with no cap on contacts | One person only, with no campaigns and no templates sent through the API | $45 a month |
| [Kapso, Free](https://kapso.com/pricing) | The API, a shared inbox and AI agents | 2,000 messages a month, sent and received, on one number | $25 a month |
| [Messaging Me, Free](https://app.messagingme.fr/en/free-whatsapp-api/) | The API, a TypeScript SDK and an MCP server, with no time limit | 100 contacts and 1,000 templates a month, with no console | €15 a month |
| [SendZen, Free](https://www.sendzen.io/pricing) | The API, for two users | 375 templates, on one number | €35 a month |

Twilio and Gupshup have no subscription, but charge for each message on top of Meta: $0.005 at [Twilio](https://www.twilio.com/en-us/whatsapp/pricing), $0.001 at [Gupshup](https://www.gupshup.ai/isv-partners/whatsapp-api/pricing). [360dialog](https://360dialog.com/pricing) starts at €49 per number per month. The list is not exhaustive.

## Which one should you choose?

- **You build and host everything yourself**: Meta's API direct, with no intermediary.
- **Many contacts, few messages**: Kapso, which counts messages and shows no cap on contacts.
- **Few contacts, many exchanges**: Messaging Me, which counts contacts and has no monthly quota on replies.
- **Replying by hand, without building anything**: AiSensy, with its dashboard.

## What Meta still charges for

| Message | Price |
|---|---|
| A message from your customer | Free |
| Your first 1,000 replies each month, for each number | Free |
| Your messages for up to 7 days after a click on a Click-to-WhatsApp ad, if you reply within 24 hours | Free |
| A message you type in the WhatsApp Business app | Free |
| A template, the approved message that lets you write first | Charged for each message delivered |
| Your replies beyond 1,000 a month | Charged for each message delivered |

Prices by country, in dollars, euros and reais: [meta-whatsapp-prices.md](meta-whatsapp-prices.md).

## Send a first message for free

1. Create a workspace: [console.messagingme.app/signup](https://console.messagingme.app/signup?src=github), then connect a WhatsApp number.
2. Create an API key in the console, under Developers > API keys.
3. From your own phone, write to that number on WhatsApp. For 24 hours, the API can reply:

```bash
curl -X POST https://api.messagingme.app/v1/messages/whatsapp \
  -H "Authorization: Bearer $MESSAGINGME_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "phone": "+33612345678", "text": "Hello from the API" }'
```

The full path, up to the first template: [quickstart](https://console.messagingme.app/developers/api/quickstart.en.md). In TypeScript: [messagingme-sdk](https://github.com/messagingme/messagingme-sdk). From Claude Code: [messagingme-plugin](https://github.com/messagingme/messagingme-plugin).

## What about unofficial free WhatsApp APIs?

Evolution API, OpenWA and WAHA are free software that you install on your own server. GREEN-API is a hosted service, free for 3 chats. They link your number with a QR code, like WhatsApp Web, so Meta sends no bill, but WhatsApp's terms do not allow it and the number can be suspended. Evolution API can also run on the official API.

Both routes side by side: [Evolution API, Z-API or the official API](https://app.messagingme.fr/en/evolution-api-z-api/).

## Can I keep the WhatsApp Business app on my phone?

Yes. The same number can work in the app and with the official API. What changes, and what does not: [keep-whatsapp-business-app.md](keep-whatsapp-business-app.md).

## In this repository

- [README.md](README.md): the official free plans compared.
- [meta-whatsapp-prices.md](meta-whatsapp-prices.md): what Meta charges, country by country, from 1 January 2027.
- [keep-whatsapp-business-app.md](keep-whatsapp-business-app.md): using the app and the API on the same number.
- [data/meta-whatsapp-rates-2027-01-01.csv](data/meta-whatsapp-rates-2027-01-01.csv): Meta's prices as a file.

A price has changed, or a free plan is missing? Open an issue with a link to the provider's page.

## License

Text and data are free to reuse, with a link to this page: [CC BY 4.0](LICENSE).
