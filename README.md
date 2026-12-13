# VoiceHue Cost: What the Free Tier Covers, What Each of the Five Plans Costs, and Which Tier Is Cheapest per 1,000 Characters

VoiceHue costs between $0 and $49.99. The free tier gives you 6,000 characters a day of standard voices once you sign in, or 2,000 a day with no account at all. Paid access is four prepaid plans from $5.99 to $49.99, each valid for 30 days, with no subscription and nothing charged again when the period ends.

That last part is where most pricing pages get vague, so this one is worth reading slowly. Below you get the full plan table, the top-up packs and how their per-character math compares, four rules buried in the FAQ that change what you actually pay, and an honest look at how VoiceHue stacks up against pay-as-you-go APIs from Google, Amazon, Azure, ElevenLabs and OpenAI if your volume is measured in millions of characters rather than thousands.

## Which plan most people should buy

> Most readers want **Standard at $9.99** for 20,000 characters a month, the tier VoiceHue itself labels Recommended. If you clear roughly 20,000 characters monthly, **Pro at $19.99** carries the lowest price per character of any plan at about $0.42 per 1,000. If you need audio twice a year, skip plans entirely and buy a top-up, which stays valid for 12 months instead of 30 days.
> 👉 [See the current VoiceHue plan prices](https://voicehue.com/pricing?via=cash20)

## All five plans, with the numbers that actually differ

Every paid plan is a 30-day prepaid block. The character allowance is the headline, but the speech-to-text minutes, cloud storage and concurrent streams scale alongside it, and those are what separate Starter from Studio in daily use.

| Plan | Price and term | Characters included | Speech-to-text, storage, concurrency | Get it |
| --- | --- | --- | --- | --- |
| **Free** | $0, no card | 6,000/day signed in; 2,000/day signed out | STT 10 min/day, 3 min live, 20 MB files; API 10,000 chars/month; 2 standard streams | [Start free](https://voicehue.com/pricing?via=cash20) |
| **Starter** | $5.99 per 30 days | 12,000/month (about 10 minutes of speech) | Up to 40 min Pro STT/Live, 45-min files; 500 MB kept 30 days; 3 streams | [Check the $5.99 Starter plan](https://voicehue.com/pricing?via=cash20) |
| **Standard** (Recommended) | $9.99 per 30 days | 20,000/month (about 20 minutes) | Up to 66 min Pro STT/Live, 60-min files; 1 GB kept 30 days; 4 streams | [Check the $9.99 Standard plan](https://voicehue.com/pricing?via=cash20) |
| **Pro** (For creators) | $19.99 per 30 days | 48,000/month (about 45 minutes) | Up to 160 min Pro STT/Live, 90-min files; 2 GB kept 30 days; 5 streams | [See what the $19.99 Pro plan includes](https://voicehue.com/pricing?via=cash20) |
| **Studio** (High volume) | $49.99 per 30 days | 110,000/month (about 110 minutes) | Up to 366 min Pro STT/Live, 120-min files; 5 GB kept 30 days; 8 streams | [Compare the $49.99 Studio plan](https://voicehue.com/pricing?via=cash20) |

Every tier, free included, carries the same core library: 790+ voices across 40+ languages, all premium voices unlocked on paid plans while standard voices stay free forever, speech-to-text and live captions in 55+ languages (99 on Pro), SRT and VTT subtitle export, multi-voice dialogue, PDF and document reading, an OpenAI-compatible TTS and STT API drawing on the same balance, MCP and Agent Skill support for Claude, ChatGPT and Codex, unlimited MP3 downloads, share links kept 90 days, and no ads. There is also no identity verification step before you buy.

Minutes are VoiceHue's own estimate, calculated at roughly 1,000 characters a minute in English and 250 in Chinese. The Chinese figure deserves its own paragraph later, because it moves the value calculation in a direction most people don't expect.

## Top-up packs, and why the per-character gap matters

Top-ups are the same four price points sold as standalone character blocks. They last 12 months instead of 30 days, and they raise standard-voice output to 200,000 characters a day, which is far above what any plan gives you.

| Pack | Price | Pro STT/Live minutes | Per 1,000 characters | Note |
| --- | --- | --- | --- | --- |
| Starter | $5.99 | up to 33 min | about $0.599 | one purchase per account |
| Standard | $9.99 | up to 55 min | about $0.5994 | — |
| Creator | $19.99 | up to 133 min | about $0.4997 | Save 17% |
| Studio | $49.99 | up to 333 min | about $0.4999 | Save 17% |

Run the same division on the monthly plans and the story gets clearer:

- Starter plan: $5.99 ÷ 12,000 = **$0.499 per 1,000 characters**
- Standard plan: $9.99 ÷ 20,000 = **$0.4995 per 1,000**
- Pro plan: $19.99 ÷ 48,000 = **$0.4165 per 1,000**
- Studio plan: $49.99 ÷ 110,000 = **$0.4545 per 1,000**
- Cheapest top-up: **$0.4997 per 1,000**

Two things fall out of that. Pro is the cheapest characters VoiceHue sells, and Studio is not. Anyone assuming the biggest plan carries the best rate should look again before paying $49.99. VoiceHue's own claim that Pro runs "30% cheaper than top-ups" checks out against the $0.599 entry pack, and Studio's "24% cheaper" claim is honest too, though it still lands above Pro.

The second thing: a top-up at $19.99 matches what a Pro plan charges for the same money, but gives you 133 minutes of Pro transcription instead of 160, longer single-text limits, a 12-month shelf life, and 200,000 free standard characters a day. If you're unsure whether you'll use the balance within a month, the top-up is the safer $19.99.

👉 [Compare plan and top-up pricing side by side](https://voicehue.com/pricing?via=cash20)

## Four rules that change the real cost

The plan table is the easy part. These four items sit in the FAQ and terms, and each one can turn a cheap-looking purchase into a wasted one.

**A single day can only consume a third of the monthly allowance.** Pro's 48,000 characters work out to roughly 16,000 in any 24-hour window. The stated reason is that a runaway job can't drain the account, and it's a sensible safeguard. It also means the plan can't be used as a one-day batch budget. If you have a 40,000-character project due tomorrow, Pro will not cover it no matter how much of the month is left.

**Unused allowance expires.** A monthly plan is gone after 30 days; a top-up is gone after 12 months. Nothing rolls over, and nothing renews. The upside is that there is no subscription to cancel and no surprise charge; the downside is that a plan bought for a project that slips a month is money spent on nothing.

**Refunds cover unused balances only, for 14 days.** You can get a plan or pack refunded within two weeks of purchase as long as you haven't spent the characters. Used characters are not refundable, so the free tier is the right place to test whether the voices fit your project before any money moves.

**No tax invoices or VAT-ID invoices.** VoiceHue issues a receipt through Stripe, the payment processor, and states plainly that it does not issue tax invoices. Freelancers billing a client, or anyone buying through a company that needs a VAT-ID document for reimbursement, should sort that out before paying rather than after.

**Yearly billing exists but isn't priced publicly.** The FAQ says a yearly purchase costs "25% off twelve monthly payments," with a fresh monthly allowance released each month for twelve months. No dollar figure appears on the pricing page, so the only way to know the annual total is to reach checkout. On Standard that works out to roughly $89.91 by the stated formula, but treat that as arithmetic from the discount rule and not as a published price.

The payment options are broader than most US-first tools: cards, Apple Pay, Google Pay, Alipay and Link, with CNY and HKD switching on WeChat Pay where available.

## VoiceHue versus pay-as-you-go speech APIs

This is the comparison that decides whether VoiceHue is expensive. Set against per-million-character API pricing, it isn't cheap. Set against what a non-developer actually needs, the comparison changes shape.

Prices below were checked on 2026-11-15 and are list prices before tax.

| Provider and tier | Price per 1M characters | Free allowance | Notes |
| --- | --- | --- | --- |
| Google Cloud TTS, Standard/WaveNet | $4 | 4M chars/month | Free tier renews monthly |
| Google Cloud TTS, Neural2 | $16 | 1M chars/month | — |
| Google Cloud TTS, Chirp 3 HD | $30 | 1M chars/month | — |
| Amazon Polly, Standard | $4 | 5M chars/month | Free tier keeps renewing |
| Amazon Polly, Neural | $16 | 1M/month for 12 months | $0 in year one, $16 after |
| Amazon Polly, Generative | $30 | 100k/month for 12 months | $27 in year one |
| Azure AI Speech, Neural | $15 | 0.5M/month on F0 | F0 caps at 20 requests per 60 seconds |
| ElevenLabs API, Flash/Turbo | $40 | 20k on free plan | $0.04 per 1K |
| ElevenLabs API, v2/v3/v4 | $80 | 10k on free plan | $0.08 per 1K |
| OpenAI tts-1 / tts-1-hd | $15 / $30 | none | Both marked deprecated |

One million characters is roughly 16 to 17 hours of English audio at normal speaking pace. At that volume, Google and Polly cover you inside their free tiers, and Azure's paid rate lands at $15. VoiceHue's allowances are counted in tens of thousands of characters, so its plans cost dramatically more per character at scale. If you're building a production pipeline that renders a million characters a month, VoiceHue is the wrong tool and a mainstream cloud API is the right one.

Two details from that table that are easy to miss. Azure bills each Chinese, Japanese or Korean character as two billable characters, so a million Chinese characters shows up as two million on the invoice and costs about $30 on the Neural tier rather than $15; Google bills one character as one. And cloud free tiers are per account, not per project, with Polly's Neural and Generative allowances expiring after twelve months.

There's a third limit worth stating outright: VoiceHue's API does not offer WebSocket or chunked streaming. Single requests top out at 5,000 characters and background jobs at 20,000. For a real-time voice agent that needs audio to start playing mid-sentence, this rules it out.

Where VoiceHue's accounting does hold up is the shape of the purchase. Nothing auto-renews. One prepaid balance covers text-to-speech, transcription, live captions and the voice studio, so you aren't reconciling four separate line items. The free API key gives 10,000 characters a month and 2,000 a day across two keys at 10 requests a minute, standard voices only; any purchase lifts the shared API ceiling to 300,000–3,000,000 characters a month across 10 keys, with a third available per day. And the free web tier needs no sign-up, which is rare among paid speech tools.

## Who should buy, and who shouldn't

**Buy Standard at $9.99** if you narrate short videos, record product walkthroughs, or produce a handful of voiceovers a month. 20,000 characters is about 20 minutes of English audio, and the 66 minutes of Pro transcription covers a decent pile of meeting recordings on top.

**Buy Pro at $19.99** if you're publishing weekly or dubbing into more than one language. It has the lowest per-character rate, and the jump from 66 to 160 minutes of Pro speech-to-text is the part that matters for podcast or interview work.

**Buy Studio at $49.99 only for the concurrency and the storage.** Eight streams and 5 GB with 2,000 files serve a small team working in parallel. If you're one person producing more audio, two Pro months bought back to back cost the same and give you more characters, though you'd have to manage the daily cap on each.

**Buy a top-up instead of a plan** if your use is seasonal, or if you want to try premium voices at the $5.99 entry without committing to a 30-day clock. Remember the Starter top-up is limited to one per account.

**Don't buy anything** if you need a million characters a month, need streamed audio for a live agent, need word-level timestamps you control yourself, or need a VAT invoice.

One more cost that isn't on the pricing page: commercial use depends on the individual voice. Read the commercial licence before you publish anything client-facing, because the terms vary by voice rather than applying uniformly to the library.

## Questions people ask before paying

**How much is free, exactly?** 6,000 standard-voice characters a day when signed in, 2,000 a day signed out. Speech-to-text adds 10 free minutes a day on the web, 3 minutes of live captioning, and 3 minutes through the API. The free API key carries 10,000 characters a month and 2,000 a day.

**Will it charge me again next month?** No. Plans last 30 days and top-ups 12 months. Nothing renews on its own, and no card is charged without a new purchase. This cuts both ways, since the allowance also dies at the end of the term.

**Can I get my money back?** Within 14 days, on the unused portion. Characters already spent are excluded.

**Does Chinese cost more?** Not in characters. VoiceHue counts one character as one character regardless of language. The rate is different, though: Chinese is estimated at about 250 characters per minute against 1,000 for English, so the same 20,000-character allowance produces roughly four times as many minutes of Chinese audio, near 80 minutes rather than 20. If your scripts are mostly Chinese, the entry plans go considerably further than the English estimates suggest. The doubling effect to watch for is on Azure, not here.

**Do the website and the API share one balance?** Yes for paid purchases. Premium voices, speech-to-text, live captions and the voice studio all draw from the same pool, and standard voices stay free on top of it.

## What to do next

Match the plan to the month, not to the ambition. Occasional use → a top-up, because 12 months of validity beats 30 days. Around 20,000 characters a month → Standard. Above that, or heavy transcription needs → Pro, which is where the per-character math finally works in your favour. Teams needing parallel streams and cloud storage → Studio.

Before you pay, confirm two things: whether the specific voice you want is cleared for commercial use, and whether a Stripe receipt satisfies whoever handles your expenses. Both answers live outside the pricing table, and both are cheaper to check now than to fix later.

👉 [Start with 6,000 free characters a day, or pick a plan](https://voicehue.com/?via=cash20)
