**Last Updated:** 2026-01-04

## 1. Introduction

This Privacy Policy explains how LinguaDeep ("the Bot", "I", "me") collects, uses, stores, and protects your information when you use our Discord bot.

## 2. Information I Collect

I collect only the minimum information necessary to provide translation services:

**API Keys:** When you use `/key set`, I store your DeepL API key in encrypted form. This key is required for the Bot to perform translations on your behalf using your DeepL account. AES-256 (256-bit) encryption is used to secure your API key. Additionally, the secret is unknown to me as the Bot maintainer as it is stored as a secret in the Worker.

**User Preferences:** I store your Discord user ID and any preferences you set, including your preferred target language (if configured via `/preferred-language set`).

**Temporary Message Cache:** When using the "Translate (Choose Language)" message context menu, the selected message content is temporarily cached for 1 hour to enable the language selection flow. This cache is automatically purged after expiration.

**Usage Metadata:** I may log basic operational data such as command usage, error rates, and performance metrics for debugging and improvement purposes. This data does not include message content or translation text.

## 3. Information I Do NOT Collect

I do not collect, store, or log:

- The content of messages you translate (except temporarily in the message cache as described above).
- Translation results or queries.
- Server/guild information beyond what Discord provides in command context.
- Personal information beyond your Discord user ID.

## 4. How I Use Your Information

Your information is used exclusively to:

- Authenticate requests to the DeepL API using your provided API key.
- Apply your preferred language settings to translation commands.
- Provide translation services as requested.
- Maintain and improve the Bot's functionality.

## 5. Data Storage and Security

**Encryption:** Your DeepL API key is encrypted before being stored in our database. I use industry-standard encryption practices to protect sensitive data.

**Access Controls:** Access to the database is restricted to authorized maintainers only and the bot.

**Third-Party Disclosure:** I never share, sell, or disclose your API key or personal information to third parties, except as required by law or to comply with Discord's, DeepL's or Cloudflare's policies.

## 6. Data Retention

**API Keys and Preferences:** Your encrypted API key and preferences are retained until you explicitly remove them using `/key remove` or `/preferred-language clear`.

**Message Cache:** Temporarily cached message content expires automatically within 1 hour and is not permanently stored.

**Logs:** Operational logs containing no personal content may be retained for up to 90 days for debugging purposes.

## 7. Your Rights

You have the right to:

- View your stored API key information using `/key view`.
- Remove your API key at any time using `/key remove`.
- Clear your preferred language settings using `/preferred-language clear`.

## 8. DeepL Data Processing

When you use the Bot, your text is sent directly to DeepL for translation using your API key. DeepL's processing of your data is governed by [DeepL's Privacy Policy](https://deepl.com/privacy/). I recommend reviewing their policy to understand how they handle translation data.

## 9. Discord Data Processing

The Bot operates within Discord's platform and is subject to [Discord's Privacy Policy](https://discord.com/privacy). Discord may collect and process data according to their policies.

## 10. Children's Privacy

The Bot is not intended for use by individuals under the age of 13 (or the minimum age required in their jurisdiction to use Discord). I do not knowingly collect data from children.

## 11. International Users

The Bot is running on Cloudflare Workers, which is a global network of data centers. By using the Bot, you consent to the transfer and processing of your data in accordance with this Privacy Policy, regardless of your location.

## 12. Changes to This Policy

I may update this Privacy Policy from time to time. Continued use of the Bot after changes constitutes acceptance of the updated policy. Major changes will be announced through appropriate channels (e.g., GitHub repository).

## 13. Contact

For privacy concerns or questions about this policy, please contact me through:

- [Contact Form](https://tally.so/r/81NOJO)
- GitHub repository (open an issue)

There is no need for data deletion requests as I do not store personal data beyond what is described above and you can remove your API key and preferences yourself at any time with the commands.
