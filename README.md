# లోన్ జాతకం · Loan Jathakam

**Find out when your education loan will be cleared, with a little help from Loan Swamiji.**

👉 **Try it: [loan-swamiji-three.vercel.app](https://loan-swamiji-three.vercel.app)**
Free · No sign-up · Works on your phone

<p align="center"><img src="screenshot-mobile.png" alt="Loan Jathakam on a phone" width="300"></p>

---

## Why I made this

When I came to the UK for my master's, I didn't know anyone here.

I had an education loan, rent to pay and a part-time job to find, and so many questions:
- How much will my loan grow while I'm studying?
- Will part-time work even cover my rent?
- Once I get a job, how many years will it take to pay it all back?

There was nobody to ask. The bank gave me an EMI number and that was it. I figured everything out alone, the hard way.

So I built the thing I wish someone had shown me back then. If you're about to go abroad, or you're already there and feeling the same way, this is for you.

It's made to be **fun**: an animated Swamiji, Telugu jokes and memes. But the **maths is real**, so you can actually plan with it.

---

## How it works

1. **Swamiji says hello** and asks your name.
2. **Pick your country:** USA, UK, Canada, Australia, Germany or Ireland.
3. **Tell him about your loan:** how much, and the interest rate.
4. **While studying:** how much you earn part-time and how much you spend.
5. **After studies:** your take-home salary and your spending.

Then Swamiji reads your **loan jathakam** and tells you your **debt-free muhurtham**: the month and year your loan will be gone.

---

## What you get

- **Your debt-free date**, shown in a real South Indian jathakam chart. Your numbers become the nine planets: Rahu is your loan, Guru your salary, Shani your spending.
- **Honest predictions:** how much interest you pay every day, whether your part-time pay covers your rent, and how long you'll be paying EMIs.
- **Remedies that actually work:** spend a little less, work a few more hours, or prepay ₹1 lakh, and see exactly how many months sooner you'll be free.
- **Life after the loan:** a countdown to your freedom, and what your savings could do afterwards (flights home, money for Amma and Nanna).
- **Shani tracker:** tap your weekly coffee, Uber and food delivery, and watch how they delay your loan.
- **5 crazy Swamiji status cards** made from your own result, ready for WhatsApp or Instagram:
  - **Divya darshanam:** Swamiji blesses you with a glowing hand and a big "తథాస్తు!" for your debt-free date.
  - **Swamiji TV breaking news:** "Chaitanya EMI లెక్క చూసి Swamiji కి గుండె జారింది!"
  - **Shubhalekha:** a Telugu wedding card announcing your *divorce* from your education loan. Venue: your rented room. Feast: Maggi.
  - **Wanted poster:** Shani, alias your coffee and delivery apps, wanted for stealing your money.
  - **Amma's WhatsApp chat with Swamiji:** "అప్పటిదాకా పెళ్ళి సంబంధాలు??" "ముందు EMI, తర్వాత మేళం 😌"

### How it looks and feels
- **A loading screen** with a gold counter climbing to 100% and funny lines while Swamiji "gets ready" ("Calculator ki pooja chestunna… 🪔").
- **A gold title screen** where LOAN JATHAKAM drops in letter by letter over a slowly turning rasi chakra, with floating sparks.
- **A big animated Swamiji** sitting on his peeta with a diya, palm-leaf books and a calculator. He breathes, blinks, looks around and nods while he talks.
- **He talks like it's live:** a short "typing…" pause, then his words appear one by one in the speech bubble. Tap the bubble to skip.
- **He reacts to you straight away:** slide the loan up and he gets shocked and starts sweating ("అమ్మో! ఇంత అప్పా?!"). His calculator shows your loan as you slide. Good news gets a blessing with a glowing hand.
- **Questions slide up from the bottom** only after he finishes speaking, so it feels like a real conversation.
- **He meditates while the planets spin** as your jathakam is worked out, then a burst of gold sparkles shows your result.
- **Voice and bell:** he speaks out loud using your phone's voice (Telugu where your phone has it), and a temple bell rings as you go in.
- **Telugu or English:** switch at the start, or any time with the EN button.
- Everything adapts to your **country:** currency, student work rules, typical pay and local prices.
- Works if you're **still studying** or have **already finished**.
- **Swamiji remembers you** on your phone and greets you when you come back.

---

## Files

- `index.html`: the whole app
- `og.png`: the preview image shown when the link is shared on WhatsApp, LinkedIn and so on
- `favicon.svg`: the little icon in the browser tab
- `screenshot-mobile.png`: the picture at the top of this README
- `README.md`: this file

---

## Your privacy

- No sign-up and no account.
- Your numbers and your name **stay on your phone**. They're never sent anywhere.
- The site only counts visits anonymously (with [GoatCounter](https://www.goatcounter.com): no cookies, no personal data).

---

## How the maths works

- **While studying:** interest is simple interest, the way most Indian banks charge it during the study period. Anything you save from part-time work goes towards the loan.
- **After studies:** interest is charged monthly on what's left. The months to clear the loan come from the standard loan formula:
  `n = −ln(1 − r·P / A) ÷ ln(1 + r)`
  where `P` is the loan left, `r` the monthly interest rate and `A` what you pay each month, converted to rupees at your exchange rate.
- If what you can pay each month doesn't even cover the interest, Swamiji tells you straight instead of showing a fake date.

**Please note:** Swamiji is a joke and this is not financial advice. Use it to plan, then check the real numbers with your bank.

---

## Country settings

Student work limits and minimum wages were checked in December 2026. Pay, rent and prices are rough starting points, and you can change all of them with the sliders.

- **USA:** F-1 students can work up to 20 hours a week, on campus only. Default rate ₹93 per $1.
- **UK:** up to 20 hours a week in term time. Default rate ₹125 per £1.
- **Canada:** up to 24 hours a week off campus. Default rate ₹67 per C$1.
- **Australia:** up to 48 hours a fortnight. Default rate ₹65 per A$1.
- **Germany:** 140 full days or 280 half days a year, or 20 hours a week as a working student. Default rate ₹105 per €1.
- **Ireland:** up to 20 hours a week in term time, 40 in holidays. Default rate ₹105 per €1.

Rules change, so always check your own visa conditions.

---

## For developers

**Tech:** a single `index.html` with plain HTML, CSS and JavaScript. No framework, no build step, no dependencies. All the artwork (Swamiji, Shani, the chart, the memes) is original hand-drawn SVG and canvas, and the animations are plain CSS. Hosted free on Vercel.

**Run it locally:**
```bash
git clone https://github.com/s180608/Loan-Jathakam.git
cd Loan-Jathakam
open index.html
```

**Deploy your own on Vercel:** Add New → Project → import this repo → Framework Preset "Other" → leave build settings empty → Deploy.

**Visit counter:** sign up free at goatcounter.com with the code `loanjathakam` (or put your own code in `GC_CODE` in `index.html`), then turn on "Allow adding visitor counts on your website" in GoatCounter's settings.

---

## Coming next

- More countries: New Zealand, France, the Netherlands, UAE
- Compare two loan offers like a marriage match ("guna milan", out of 36)
- Hindi and Tamil versions

Ideas, feedback and pull requests are very welcome. If this helped you, share it with someone who's about to make the same journey. 🙏

---

## Made by

**Chaitanya** (Varachaitanya Chadalavada), who came to the UK with no one to ask, and built this for the next person.

- Website: [chaitanya-portfolio-ten-mu.vercel.app](https://chaitanya-portfolio-ten-mu.vercel.app)
- LinkedIn: [varachaitanya-chadalavada](https://www.linkedin.com/in/varachaitanya-chadalavada)
- GitHub: [s180608](https://github.com/s180608)
