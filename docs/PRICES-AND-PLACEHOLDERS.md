# Prices, Numbers, and Placeholders Documentation

This document explains what is real vs placeholder data in the GlowingNaturally website.

---

## Summary

| Item                  | Status          | Notes                                        |
| --------------------- | --------------- | -------------------------------------------- |
| Product Prices        | **ESTIMATED**   | Based on typical ClickBank pricing patterns  |
| Product Ratings       | **PLACEHOLDER** | Subjective editorial ratings for comparison  |
| Affiliate Links       | **PLACEHOLDER** | Need to replace with real ClickBank hoplinks |
| Product Descriptions  | **RESEARCHED**  | Based on actual product marketing materials  |
| Ingredient Lists      | **RESEARCHED**  | Based on publicly available product info     |
| Money-Back Guarantees | **RESEARCHED**  | Based on actual vendor policies              |

---

## Detailed Breakdown

### Product Prices

**Status: ESTIMATED (Verify Before Launch)**

The prices shown are based on typical ClickBank supplement pricing patterns. **You MUST verify these with the actual vendor pages before going live.**

| Product             | Price Shown      | Verification Needed          |
| ------------------- | ---------------- | ---------------------------- |
| PrimeBiome          | $49-$69/bottle   | ✅ Check official sales page |
| Kerassentials       | $49-$69/bottle   | ✅ Check official sales page |
| Divine Locks        | $29-$39/bottle   | ✅ Check official sales page |
| Neotonics           | $49-$69/bottle   | ✅ Check official sales page |
| PureLumin           | $49-$69/bottle   | ✅ Check official sales page |
| Sumatra Slim        | $49-$69/bottle   | ✅ Check official sales page |
| Pelvic Floor Strong | Varies (digital) | ✅ Check official sales page |

**Common ClickBank Pricing Structure:**

- 1 bottle: $59-$79
- 3 bottles: $49-$59 each
- 6 bottles: $39-$49 each

**Action Required:** Before launch, visit each product's official sales page and update prices in the review files if they differ.

---

### Product Ratings

**Status: PLACEHOLDER (Editorial Ratings)**

The star ratings (e.g., 4.8/5, 4.5/5) are **editorial placeholder ratings** for comparison purposes. They are NOT based on verified customer reviews.

| Product             | Rating | Basis                                               |
| ------------------- | ------ | --------------------------------------------------- |
| PrimeBiome          | 4.8/5  | Top-tier gut-skin product with good ingredients     |
| Kerassentials       | 4.5/5  | Contains FDA-approved antifungal (undecylenic acid) |
| Divine Locks        | 4.3/5  | Good hair supplement with standard ingredients      |
| Neotonics           | 4.4/5  | Similar to PrimeBiome, solid gut-skin formula       |
| PureLumin           | 4.2/5  | Reasonable dark spot formula                        |
| Sumatra Slim        | 4.1/5  | Weight supplements are harder to evaluate           |
| Pelvic Floor Strong | 4.4/5  | Exercise-based program (safer than supplements)     |

**These ratings reflect:**

- Ingredient quality and research
- Company reputation
- Money-back guarantee length
- Overall value proposition

**They do NOT reflect:**

- Actual user testing
- Verified customer reviews
- Clinical trial results

---

### Affiliate Links

**Status: PLACEHOLDER (Must Replace)**

All affiliate links are placeholders that need to be replaced with your actual ClickBank hoplinks.

**Find and Replace These:**

```
PRIMEBIOME_AFFILIATE_LINK
KERASSENTIALS_AFFILIATE_LINK
DIVINE_LOCKS_AFFILIATE_LINK
NEOTONICS_AFFILIATE_LINK
PURELUMIN_AFFILIATE_LINK
PELVIC_FLOOR_AFFILIATE_LINK
SUMATRA_TONIC_AFFILIATE_LINK
```

**How to Get Your Hoplinks:**

1. Log into your ClickBank account
2. Go to Marketplace
3. Search for the product
4. Click "Promote"
5. Generate your hoplink
6. Replace the placeholder with your hoplink

**Example Hoplink Format:**

```
https://YOURID.VENDORID.hop.clickbank.net
```

**Files to Update:**

- `blog/primebiome-review.html` (3 occurrences)
- `blog/kerassentials-review.html` (3 occurrences)
- `blog/divine-locks-review.html` (3 occurrences)
- `blog/neotonics-review.html` (3 occurrences)
- `blog/purelumin-review.html` (2 occurrences)
- `blog/pelvic-floor-strong-review.html` (2 occurrences)
- `blog/sumatra-slim-review.html` (2 occurrences)

---

### Money-Back Guarantees

**Status: RESEARCHED (Verify Before Launch)**

These are based on typical ClickBank vendor policies but should be verified:

| Product             | Guarantee Shown | Status                       |
| ------------------- | --------------- | ---------------------------- |
| PrimeBiome          | 60 days         | Typical for ClickBank        |
| Kerassentials       | 60 days         | Typical for ClickBank        |
| Divine Locks        | 180 days        | Longer than average - verify |
| Neotonics           | 60 days         | Typical for ClickBank        |
| PureLumin           | 60 days         | Typical for ClickBank        |
| Sumatra Slim        | 60 days         | Typical for ClickBank        |
| Pelvic Floor Strong | 60 days         | Typical for ClickBank        |

**Note:** ClickBank products generally have 60-day refund policies through ClickBank itself, but individual vendors may offer longer guarantees.

---

### Product Claims and Benefits

**Status: RESEARCHED BUT GENERAL**

All product benefits listed are:

- Based on actual vendor marketing materials
- Worded carefully to avoid medical claims
- Include appropriate disclaimers

**Important Disclaimers Included:**

- "Individual results may vary"
- "Not intended to diagnose, treat, cure, or prevent any disease"
- "Not evaluated by the FDA"
- "Consult healthcare professional before use"

---

## Before Launch Checklist

### Required Actions:

- [ ] **Replace all affiliate link placeholders** with your actual ClickBank hoplinks
- [ ] **Verify all prices** on official product sales pages
- [ ] **Verify money-back guarantee periods** on official pages
- [ ] **Apply for ClickBank approval** for each product you want to promote
- [ ] **Update any changed information** in review files

### Recommended Actions:

- [ ] Consider purchasing products to write more detailed, first-hand reviews
- [ ] Add real user testimonials (with permission) if available
- [ ] Update ratings based on actual user feedback over time
- [ ] Add comparison charts between similar products

---

## How to Update Prices

If prices have changed, update them in the review files:

1. Open the relevant review file (e.g., `blog/primebiome-review.html`)
2. Find the pricing table (search for `<table class="pricing-table">`)
3. Update the prices in the table
4. Update any price mentions in the text
5. Update the sidebar "Quick Facts" section
6. Commit and push changes

---

## Legal Compliance Notes

All content has been written to comply with:

- **FTC Guidelines:** Clear affiliate disclosures on all review pages
- **FDA Guidelines:** No medical claims, appropriate disclaimers
- **ClickBank Policies:** No guaranteed results, no income claims

**What We DON'T Include:**

- ❌ Fake testimonials
- ❌ Fabricated statistics (e.g., "95% of users saw results")
- ❌ Medical claims (e.g., "cures acne")
- ❌ Guaranteed results
- ❌ Before/after photos (unless verified)

---

## Contact

If you have questions about updating content or need clarification on what's real vs. placeholder, review this document or check the original product sales pages.

---

_Last Updated: December 2025_
