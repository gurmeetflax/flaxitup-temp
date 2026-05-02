# flaxitup-temp

Temporary static landing for **flaxitup.com**, deployed on Vercel while the real
React site (`flaxitup-company`) is under development. Its single job is to
unblock Razorpay merchant onboarding by exposing the policy pages they verify
during KYC: Privacy, Terms, Refund / Cancellation, Shipping / Delivery, and
Contact Us.

## Stack

Plain static HTML, Tailwind via CDN, Inter from rsms.me. No build step, no
framework, no database. Vercel serves the files directly.

## Files

```
index.html       Home — brand, ordering links, contact preview
about.html       About Flaxitup
menu.html        Brief menu overview + ordering CTAs
contact.html     Address, phone, email, hours
privacy.html     Privacy Policy
terms.html       Terms & Conditions
refunds.html     Refund & Cancellation Policy
shipping.html    Shipping & Delivery Policy
style.css        Custom styles on top of Tailwind
favicon.svg      Brand mark (matches flaxitup-company)
vercel.json      Static config (clean URLs)
robots.txt       Allow all
```

## Deploy

1. Push this repo to GitHub (`gh repo create gurmeetflax/flaxitup-temp --public --source=. --push` or manual).
2. Import on Vercel as a new project. Auto-detected as static.
3. In Vercel project settings → Domains, add `flaxitup.com` and `www.flaxitup.com`.
4. In your domain registrar, set:
   - `A @` → `76.76.21.21`
   - `CNAME www` → `cname.vercel-dns.com.`
5. Wait 5–60 min for DNS + SSL.

## Swapping back to the real site

When `flaxitup-company` is content-complete, in Vercel **move the
`flaxitup.com` and `www.flaxitup.com` domains** from this project to the
`flaxitup-company` project (Domains tab on each). Zero DNS changes; SSL
re-provisions automatically. This temp site stays accessible at
`flaxitup-temp.vercel.app` if needed.

## See also

- Real React site: https://github.com/gurmeetflax/flaxitup-company
- Subscription app: in the `flaxitup` repo
