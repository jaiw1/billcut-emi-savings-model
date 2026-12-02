# EMI savings model (public rates)

Live page: https://jaiw1.github.io/billcut-emi-savings-model/

An interactive model that compares two ways to pay off an Indian credit card balance: leaving it to revolve at card interest, or converting it to a lower-rate EMI plan. For each case it shows total interest, 18% GST, processing fees and the savings, plus three break-even points: how long the fee takes to pay back, the highest EMI rate that still saves money, and the smallest balance where converting saves money. A month-by-month schedule can be downloaded as a CSV.

**Data:** these are public, illustrative rates, checked on 2 Dec 2026 against each bank's own documents.

| Rate | Source |
|---|---|
| Card APR 45% | HDFC Bank credit card MITC (v2.3, Oct 2024) |
| Card APR 45% | ICICI Bank website |
| Card APR 40.2% | SBI Card MITC |
| Card EMI 9.75–24% by bureau score; fee 1%, max ₹2,000 | SBI Card Flexipay T&C (June 2026) |
| Personal loan 10.85–16.15% | ICICI Bank |
| Personal loan 10.25–24%; fee up to ₹6,500 | HDFC Bank |

This is not BillCut's data, rates or product, and it is not financial advice. The assumptions are listed on the page.

The page is a single `index.html` with no build step.
