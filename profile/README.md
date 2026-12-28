<a href="https://receipts.pub">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/receipts-pub/.github/main/profile/banner-phone.jpg">
    <img src="https://raw.githubusercontent.com/receipts-pub/.github/main/profile/banner.jpg" width="100%" alt="receipts.pub. Give your numbers a receipt. Signed links for your revenue. Anyone can check them. Next to it a paper receipt for €124,000 in monthly recurring revenue, marked as a demo and not a real figure.">
  </picture>
</a>

<p align="center">
  <br>
  <a href="https://receipts.pub/r/7KM4X9P2A8"><img src="https://raw.githubusercontent.com/receipts-pub/.github/main/profile/button-example.png" height="58" alt="Open an example"></a>
  &nbsp;&nbsp;
  <a href="https://receipts.pub/verify"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/receipts-pub/.github/main/profile/button-check-dark.png"><img src="https://raw.githubusercontent.com/receipts-pub/.github/main/profile/button-check.png" height="58" alt="Check a receipt"></picture></a>
  <br><br>
</p>

You share your revenue in a post, a pitch deck or an investor update. A screenshot can show any number. A receipt also shows where the number comes from.

[receipts.pub](https://receipts.pub) reads the records from Stripe, calculates the figure by rules that anyone can read, and signs the result. You get a link with the value, its source, the date, the signer and the current status. Issuing, sharing and checking are free.

1. **Connect** Stripe for monthly recurring revenue or cash collected. Or enter a figure yourself, then the receipt says *self-attested*.
2. **Decide** what others see: the exact amount, a rounded one, a range, or just “at least €10,000”.
3. **Share** the link, or add the badge to your website or README. It shows the current status.

A live badge, here from a demo receipt with an invented company:

[![A demo receipt for €124,000](https://receipts.pub/r/7KM4X9P2A8/badge.svg)](https://receipts.pub/r/7KM4X9P2A8)

## Check it on your own computer

```sh
npx github:receipts-pub/verify https://receipts.pub/r/7KM4X9P2A8 --allow-demo
```

[**receipts-pub/verify**](https://github.com/receipts-pub/verify) checks the Ed25519 signature against our public key, without asking our website whether it is right. No dependencies, about 460 lines to read. It also runs as a GitHub Action and tells you when the receipt behind your badge no longer holds.

## What a receipt says, and what it doesn't

- **Verified at source** means that we read the records from Stripe and computed the figure ourselves. It covers that one Stripe account.
- **Self-attested** means that a named person entered the figure. We didn't compare it with source records.
- **It is not an audit.** A signature shows that nobody changed the figure since it was signed. It doesn't show that the books behind it are complete.

More on this: [what a receipt proves](https://receipts.pub/trust-model), [security and data handling](https://receipts.pub/security), [guides on MRR](https://receipts.pub/guides).

<details>
<summary><b>Auf Deutsch</b></summary>

<br>

Du teilst deinen Umsatz in einem Post, im Pitchdeck oder im Investoren-Update. Ein Screenshot kann jede Zahl zeigen. Ein Beleg zeigt auch, woher sie kommt.

[receipts.pub](https://receipts.pub/de) liest die Daten aus Stripe, berechnet die Zahl nach Regeln, die alle nachlesen können, und signiert sie. Du bekommst einen Link mit Wert, Quelle, Datum, Unterschrift und aktuellem Status. Du kannst eine Zahl auch selbst eintragen, dann steht auf dem Beleg „Selbstauskunft“. Du entscheidest, ob du den genauen Betrag, einen gerundeten Wert, eine Spanne oder nur „mindestens 10.000 €“ zeigst. Ausstellen, teilen und prüfen kostet nichts.

Alle können einen Beleg selbst prüfen: [im Browser](https://receipts.pub/de/verify) oder [auf dem eigenen Rechner](https://github.com/receipts-pub/verify). Ein Beleg ist keine Wirtschaftsprüfung.

[So funktioniert es](https://receipts.pub/de/how-it-works) · [Was ein Beleg nachweist](https://receipts.pub/de/trust-model) · [Sicherheit](https://receipts.pub/de/security) · [Fragen und Antworten](https://receipts.pub/de/faq)

</details>

---

Based in Germany, data stored in Germany. Questions: [hello@receipts.pub](mailto:hello@receipts.pub) · Security: [security@receipts.pub](mailto:security@receipts.pub) · [About us and our official profiles](https://receipts.pub/about)
