# Orthodontic Records Retention Calculator

A simple, client-side web calculator that estimates the **minimum recommended retention end date** for orthodontic / dental clinical records in the UK, based on published guidance from the British Orthodontic Society (BOS) and the relevant NHS / devolved administration records management codes.

**Live demo:** Open [`index.html`](index.html) in any modern browser (or use GitHub Pages if enabled).

## What it does

Select:

- **Jurisdiction** – England & Wales / Scotland / Northern Ireland
- **Patient type** – Adult or Child/Young person
- **Date of last attendance / end of treatment**
- (For children) **Date of birth**

The tool returns an approximate date until which the records should be retained as a minimum, together with a short explanation of the underlying rule.

## Source guidance (summary)

| Jurisdiction | Adult records | Child / young person records |
|--------------|---------------|------------------------------|
| **England & Wales** | 15 years (NHS Records Management Code of Practice 2021) | Up to 25th/26th birthday; may also need to satisfy the 15-year rule |
| **Scotland** | 10 years | 10 years **or** up to 25th/26th birthday (whichever is longer) |
| **Northern Ireland** | Community care: 11 years (hospital settings often 8 years) | To age 25 (or other local rules); some documents reference a 30-year maximum |

Original BOS document used as the starting point:

- [Orthodontic Records: Collection and Management (2022 Update)](https://www.bos.org.uk/wp-content/uploads/2022/09/Records-Advice-Sheet-13_4_22-.pdf)

Later versions / related guidance should always be checked.

## Important disclaimer

This calculator is **unofficial**, provided for educational and practical convenience only, and is **not** affiliated with the British Orthodontic Society, the NHS, or any indemnity organisation.

- Always apply clinical judgement.
- Complex cases, difficult patients, ongoing complaints or potential litigation may require longer (sometimes indefinite) retention.
- Local organisational policies, contracts of sale of practices, and indemnity advice take precedence.
- Never destroy records solely on the basis of this tool.

## How to use / host

1. Clone or download the repository.
2. Open `index.html` in a browser – no build step or server required.
3. Optional: enable GitHub Pages on the `main` branch to host it at  
   `https://elysialeecerrino.github.io/orthodontic-records-retention-calculator/`

## Licence

MIT – free to use, modify and share. Attribution appreciated but not required.
