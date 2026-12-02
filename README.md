# Money in Motion Free Tools

Free web tools for [Money in Motion](https://moneyinmotion.org/). **New to this repo? Read [HANDOVER.md](HANDOVER.md) first** for why the tools exist, the decisions made and what's still to do. Plain HTML, CSS and JavaScript, hosted on GitHub Pages. There's no build step and no framework: what's in this folder is exactly what goes live. The one piece that runs elsewhere is the email sign-up's "front door", a small Google Apps Script in `apps-script/`.

| Tool | Folder | Status |
|---|---|---|
| Which Baby Step am I on? (quiz) | `quiz/` | Live |
| Debt Snowball Planner | `debt-planner/` | Live |
| Saving for Mission Builder | `saving-for-mission/` | Live |
| Christmas Without Debt | `christmas/` | Live |
| Pay Yourself a Steady Wage | `steady-wage/` | Live |

## Folder structure

```
index.html              Home page with a card for each tool
assets/
  config.js             EVERY link and setting. Start here.
  styles.css            Shared design for every page and PDF, built on Brand Guide 2.0.
                        Brand colours and fonts are in the first block.
  site.js               Shared helpers: footer, safe storage, email form, share buttons
  pdf.js                Shared "download as PDF" helper (falls back to print)
  baby-steps.js         The Baby Steps framework wording, used by every tool
  favicon.svg           Site icon (the gear mark from the brand guide)
  brand/                Brand Guide 2.0 files: the logo (for light and for dark
                        backgrounds), the gear mark, the app icon, and the Poppins
                        web fonts (the guide's approved backup for Mava MotionEV,
                        whose web licence is still to be confirmed)
quiz/
  index.html            The quiz page
  logic.js              The placement rules (no words, no page code)
  content.js            Every word the quiz uses
  quiz.js               Puts it on screen
debt-planner/
  index.html            The planner page
  snowball.js           The sums (no words, no page code)
  content.js            Every word the planner uses
  planner.js            Puts it on screen
  planner.css           Styles for this tool only
  snowball.test.js      Tests the sums and the copy
saving-for-mission/
  index.html            The builder page
  logic.js              The sums, A to G (no words, no page code)
  content.js            Every word the builder uses, and the worked example
  builder.js            Puts it on screen
  pdfs.js               The two PDFs: My Mission Cost Plan, Partner with me
  builder.css           Styles for this tool only
  tests/mission.test.js Tests the sums, the worked example and the copy
christmas/
  index.html            The planner page
  logic.js              Dates, paydays and the sums (no words, no page code)
  content.js            Every word the planner uses, and the family messages
  app.js                Puts it on screen
  pdfs.js               The two PDFs: My Debt-Free Christmas Plan, Christmas shopping list
  christmas.css         Styles for this tool only, set to Brand Guide 2.0
  tests/christmas.test.js Tests the dates, paydays, sums and the copy
steady-wage/
  index.html            The planner page
  logic.js              The wage, the pot lines and the pay review (no words, no page code)
  content.js            Every word the planner uses, and the example
  app.js                Puts it on screen, and makes the PDF: My Steady Wage Plan
  wage.css              Styles for this tool only
  tests/wage.test.js    Tests the sums, the pay review and the copy
  tests/simulate.js     Not a test suite: the made-up years of income the rules
                        were chosen on. Run it to see the evidence
apps-script/
  Code.gs               The sign-up front door: checks each sign-up, adds it to
                        MailerLite and logs it in a private Google Sheet
  appsscript.json       Its Apps Script project settings
  README.md             How to deploy it, and redeploy without changing the URL
tests/quiz-logic.test.js        Tests every path through the quiz
tests/signup-front-door.test.js Tests the sign-up front door
```

All links between pages are relative (`quiz/`, `../assets/...`), so the site works both at `https://<user>.github.io/mim-tools/` and on a custom domain.

## Editing `assets/config.js`

Open the file, change the text between the quote marks, save. Keep the quote marks and commas. Anything that starts with `PLACEHOLDER` still needs filling in; until then the tool still works and that bit is hidden or shows "coming soon".

| Setting | What to put there |
|---|---|
| `links.privacyPolicy` | Your website's privacy page. Shown next to the email form. |
| `signup.endpoint` | The web app URL of the sign-up front door (ends in `/exec`). See `apps-script/README.md` for how to deploy it. Leave it empty and the form says it "isn't connected yet" and sends nothing. |
| MailerLite fields | Two text fields in MailerLite, filled in by the front door. `baby_step` (`signup.stepField`): the quiz fills it with `Step 0`, `Step 1`, `Step 2`, `Step 3`, `Step 3b`, `Step 4`, `Step 5`, `Step 6` or `Step 7`. `tool` (`signup.toolField`): every tool fills it with where the sign-up came from, `quiz`, `debt-planner`, `saving-for-mission`, `christmas` or `steady-wage`. |
| `signup.askForName` | `true` to ask for a first name (optional for the person) as well as the email address. |
| `signup.consentText` / `successMessage` | The quiz's consent line and thank-you message. Only promise what is actually sent: today that's a welcome email and the Thursday email. The exact consent wording is saved with each sign-up as the record that the person agreed. |
| `signup.debtPlanner` / `savingForMission` / `christmas` / `steadyWage` | The same two messages for the other four tools, which send the tool's name instead of a Baby Step. |
| `videos` | A full link to Jonathan's video for each step (`0` to `7`, plus `3b` and `6b`). Videos open in a new tab; they aren't embedded, so no video site sets cookies here. |
| `debtHelp` | The three free debt charities shown when someone's answers suggest real pressure. |
| `links` | Website, Money & Faith course, and the app: `appPage` is moneyinmotion.org/app, which has the App Store, Google Play and web links. Every app link in the tools goes there. `hmrcTaxEstimate` is HMRC's Self Assessment calculator, which Pay Yourself a Steady Wage points to for anyone unsure how much tax to set aside. |

To change the **wording** of a tool, edit its `content.js` (in `quiz/`, `debt-planner/`, `saving-for-mission/`, `christmas/` or `steady-wage/`). To change the wording of the **steps themselves**, edit `assets/baby-steps.js`. To change **colours or fonts**, edit the first `:root` block in `assets/styles.css` (each colour has a light and a dark value).

## Previewing

Any static file server works. From this folder:

```
python3 -m http.server 8000
```

then open <http://localhost:8000/>. (Opening `index.html` straight from disk mostly works too, but the copy-link button and PDF download behave best over `http://`.)

## Testing

```
node tests/quiz-logic.test.js
node debt-planner/snowball.test.js
node saving-for-mission/tests/mission.test.js
node christmas/tests/christmas.test.js
node steady-wage/tests/wage.test.js
node tests/signup-front-door.test.js
```

No installs needed, just Node. Run the one for a tool after changing its sums or its `content.js`.

- **Quiz:** walks all 57,600 possible ways through the quiz and checks each result against a separate copy of the rules, then checks the copy (three actions per step, approved verses only, no banned words, UK spelling).
- **Debt Snowball Planner:** checks the snowball sums, including thousands of random plans against a separate copy of the maths, and the copy.
- **Saving for Mission Builder:** checks the worked example comes out at A £2,400 to G £560 from any start date, the sums and edge cases, and the copy.
- **Christmas Without Debt:** checks the dates, paydays and sums against a day-by-day count, and the copy.
- **Pay Yourself a Steady Wage:** checks the wage (last year ÷ 15), the leanest stretch and the pot lines against a plain month-by-month count on thousands of random years, the pay review (cut, rise, hold), what happens with blank or wrong figures, and the copy. It covers the starting-out plan and the leaner pot for someone with an emergency fund, and runs a short version of `steady-wage/tests/simulate.js` to check the method still holds on made-up steady and seasonal income.
- **Sign-up front door:** runs `apps-script/Code.gs` against pretend Google services and checks the spam rules, field rules, rate limits, what goes to MailerLite (never `status` or `resubscribe`) and what's logged.

## Notes for adding a tool

- **Page shell:** copy the header, `<main>`, `<footer data-mim-footer>` and the scripts from any tool's `index.html`. The footer (disclaimer, app and website links) fills itself in from `config.js`.
- **Saved answers:** use `MIM.storage.get/set/remove` (never throws). Give the tool its own key, e.g. `mim.debt.v1`, and list it on the body: `<body data-mim-storage="mim.debt.v1">`. The footer then shows "Clear my answers" and fires a `mim:cleared` event on `document` so the tool can reset.
- **PDF:** load `assets/pdf.js` and call `MIMPdf.download({ filename, eyebrow, title, subtitle, content, onePage })`. The Money in Motion logo goes in the header band for you; pass `logo: false` to type the name out instead. Build `content` with `MIM.h()` and the `pdf-*` classes in `styles.css`. Header and footer are added for you. Set `onePage: false` if the content can run to several pages. If the PDF library can't load, it opens the print window instead.
- **Email:** `MIM.emailForm({ heading, intro, buttonLabel, hiddenFields: { tool: 'my-tool' }, consentText, successMessage })` returns a ready-made sign-up section that posts to the front door. Add the new tool's name to `TOOLS` in `apps-script/Code.gs` (and redeploy it), or its sign-ups are rejected as invalid.
- **Sharing:** `MIM.shareRow({ heading, message, url })` gives Copy link and WhatsApp buttons.
- **Links:** add new ones to `config.js` and read them from `MIM.links`. In static HTML, `<a data-mim-link="appPage" href="...">` takes its address from config.
- **Libraries:** only from cdnjs or jsDelivr, pinned to an exact version with an `integrity` hash, and loaded only when needed.
- **Design:** use the CSS variables, never raw colours, so dark mode and rebranding keep working. The building blocks are in `styles.css`: `band` (a Forest block in light mode, Lime in dark) and `band-alt` (the reverse) for intros and headline results, `display` for a big title, `eyebrow` for the small label above it, `card`, and the pill buttons. Keep to the brand guide: Motion Orange at most once per screen and never as text on a light background, and the logo files used as they are, never retyped, at 110px wide or more.

## House rules

Every page, every line of copy and every future session follows these.

### VOICE (all copy)

Jonathan writes like a trusted friend who knows money and the Bible: warm, direct, practical, occasional dry humour, one person talking to one person. UK English (organise, favour). Short sentences, no jargon, never preachy. Banned words: journey, game-changer, life-changing, transformational, dive in, unpack, here's the thing, hustle, side hustle, abundance/scarcity mindset, in today's world, "honestly". Avoid AI tics: repeated "not X but Y", lists of three everywhere, too many em-dashes, filler like "it's worth noting", piles of exclamation marks.

Faith: at most one short line per result, earned by the practical point first, never opening with a verse. Verses available (NIV, no credit needed): Luke 14:28, Proverbs 21:20, Proverbs 22:7, Matthew 25:14–30, 2 Corinthians 9:6–8.

### ACCURACY

Use only the figures in the framework below. If you need any other UK figure or rule, write [CHECK: ...] rather than guessing. Never give personalised advice; this is education.

The framework (the Money in Motion Baby Steps, inspired by the principles of Dave Ramsey's Baby Steps and built for UK life; use exactly this):

- Step 0: Get a budget. Tell every pound where to go before the month starts.
- Step 1: Starter emergency fund: £500 in an easy-access account.
- Step 2: Pay off all consumer debt using the snowball (smallest balance first): credit cards, personal loans, overdrafts, Buy Now Pay Later, car finance, money owed to family. Not the mortgage, not student loans.
- Step 3: Full emergency fund: 3–6 months of essential expenses, easy access (e.g. a Cash ISA).
- Step 3b (optional UK extra): Save a house deposit, aim for 10%. Lifetime ISA if you qualify.
- Step 4: Invest around 15% of income for retirement. Workplace pension first and take the full employer match, then a SIPP, LISA or Stocks & Shares ISA.
- Step 5: Kids' launch fund (not a college fund): uni, house deposit, first car, whatever launches them into adult life. A Junior ISA does the job.
- Step 6: Pay off the mortgage early. Overpay within your lender's yearly allowance (it isn't always 10%: the amount, what it's measured on and when the year resets vary by lender); add lump sums when the fix ends.
- Step 6b (UK extra): Student loans behave like a graduate tax; most people won't clear them before they're written off. Don't overpay unless you're sure you'll clear it in full.
- Step 7: Build wealth and give generously. Generosity isn't a Step 7 reward; it's a habit from Step 1 that grows with you. Use Gift Aid.

The steps work in order, one at a time.

Pay Yourself a Steady Wage follows Jonathan's own method from the self-employed video series and the "Pay yourself a wage" carousel (November 2026). Use exactly this:

- It is part of Step 0. The wage is someone's regular income, the number their budget is built on. It's set so they can meet their needs and obligations even in their leanest month. What they do with it is up to them.
- Everything earned lands in a holding account. Tax and costs come out first. The same wage goes to the current account on the same day every month.
- The wage is a quiet month: the last 12 months, after tax and costs, divided by 15.
- A full pot is the person's leanest stretch plus two months of wages, or plus one if they have a full emergency fund (Step 3), because the fund is the cushion then. Pay reviews are in January, April, July and October. Under one month of wages in the pot means a cut.
- Someone just starting out, with under three months of income, starts from what they need each month to cover their needs and obligations. The usual sums take over once three months have landed.
- The pot is wages waiting for payday. It doesn't count as savings, so someone on Step 1 or 2 keeps their £500 starter fund separate, runs the snowball from their wage and puts any extra on the smallest debt.
- Scripture is set in italics: the verse itself, not the reference.
- More money than the wage: if it keeps coming it's regular income, so take a rise and budget for it in the app. If it's a good year they're not ready to count on, the wage stays put and the extra goes on things that can flex (a nicer holiday, an extra present for the kids at Christmas, a boost to a Junior ISA or pension).
- The share to set aside for tax and costs is always the person's own figure. The tools never suggest a tax rate.

### PRIVACY

Nothing a person types is sent anywhere except the optional email form. The one exception to "no analytics, no cookies" is the Google Analytics tag: google Analytics 4 (tag `G-F6D6XNLPLN`, the same property as moneyinmotion.org) is in the `<head>` of every page, approved by Jonathan on 2 December 2026, so Google can count visits. It sets Google's own analytics cookies and sees the page address, not anything typed into a tool. Any saved answers use localStorage wrapped in try/catch, with a "Clear my answers" link.

Footer on every page: "Educational tools, not financial advice. Your numbers stay on your device. We don't store or see them." plus links to the app and website.

How this site keeps to it:

- The only data that ever leaves the device is the optional email sign-up: the email address, first name (if given), the tool's name, the quiz result (quiz only), the consent wording shown and the page's path. It goes, with no cookies, to Money in Motion's sign-up script, which does two things with it and nothing else: keeps a row in a private Money in Motion Google Sheet as the record that the person agreed, and adds them to MailerLite.
- Nothing else is stored or sent: no answers, figures, debts, plans or gift lists. Apart from the Google Analytics visit count above, there are no cookies.
- The PDF library is fetched from jsDelivr only when someone taps "Download", with no referrer. Nothing about the person is sent with that request, and the PDF is made on their device.
- Videos and other sites are linked, never embedded.
