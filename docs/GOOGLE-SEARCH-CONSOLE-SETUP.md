# Google Search Console Setup Guide for GlowingNaturally.com

This guide will walk you through setting up Google Search Console for your website to enable indexing and monitor your search performance.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1: Access Google Search Console](#step-1-access-google-search-console)
3. [Step 2: Add Your Property](#step-2-add-your-property)
4. [Step 3: Verify Ownership](#step-3-verify-ownership)
5. [Step 4: Submit Your Sitemap](#step-4-submit-your-sitemap)
6. [Step 5: Request Indexing](#step-5-request-indexing)
7. [Step 6: Monitor Performance](#step-6-monitor-performance)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before starting, ensure you have:

- ✅ A Google account (Gmail)
- ✅ Your website deployed and live at `glowingnaturally.com`
- ✅ Access to your domain's DNS settings (via your domain registrar) OR
- ✅ Access to add files to your website (already done via Vercel)

---

## Step 1: Access Google Search Console

1. Go to [Google Search Console](https://search.google.com/search-console)
2. Sign in with your Google account
3. If this is your first time, click **"Start now"**

---

## Step 2: Add Your Property

1. Click **"Add property"** (or you'll see this option if it's your first property)

2. You'll see two options:
   - **Domain** (recommended) - Covers all URLs across all subdomains (http, https, www, non-www)
   - **URL prefix** - Covers only URLs under the specific prefix you enter

### Recommended: Domain Property

1. Select **"Domain"**
2. Enter: `glowingnaturally.com` (without https:// or www)
3. Click **"Continue"**

### Alternative: URL Prefix

1. Select **"URL prefix"**
2. Enter: `https://glowingnaturally.com`
3. Click **"Continue"**

---

## Step 3: Verify Ownership

### Option A: DNS Verification (For Domain Property)

This is required if you chose "Domain" property type.

1. Google will provide a TXT record that looks like:

   ```
   google-site-verification=XXXXXXXXXXXXXXXXXXXXX
   ```

2. Go to your domain registrar (where you bought glowingnaturally.com)

3. Find DNS settings or DNS management

4. Add a new TXT record:

   - **Type:** TXT
   - **Host/Name:** @ (or leave blank)
   - **Value:** The verification string Google provided
   - **TTL:** 3600 (or default)

5. Save the record

6. Wait 5-10 minutes for DNS propagation

7. Return to Google Search Console and click **"Verify"**

### Option B: HTML File Upload (For URL Prefix)

1. Download the HTML verification file Google provides (e.g., `google1234567890abcdef.html`)

2. Upload this file to your website's root folder (`e:\glowingnaturally\website\`)

3. Commit and push to GitHub:

   ```bash
   git add .
   git commit -m "Add Google Search Console verification"
   git push
   ```

4. Wait for Vercel to deploy (usually 1-2 minutes)

5. Verify the file is accessible: `https://glowingnaturally.com/google1234567890abcdef.html`

6. Return to Google Search Console and click **"Verify"**

### Option C: HTML Meta Tag (For URL Prefix)

1. Google will provide a meta tag like:

   ```html
   <meta name="google-site-verification" content="XXXXXXXXXXXXX" />
   ```

2. Add this tag to the `<head>` section of your `index.html` file (and ideally all pages)

3. Commit, push, and deploy

4. Return to Google Search Console and click **"Verify"**

---

## Step 4: Submit Your Sitemap

Your sitemap has already been created at `/sitemap.xml`. Now submit it to Google:

1. In Google Search Console, go to **"Sitemaps"** in the left sidebar

2. In the "Add a new sitemap" field, enter:

   ```
   sitemap.xml
   ```

3. Click **"Submit"**

4. You should see status change to **"Success"** (may take a few minutes)

5. Google will show how many URLs were discovered

### Expected URLs in Sitemap:

| Page                 | URL                                                          |
| -------------------- | ------------------------------------------------------------ |
| Homepage             | https://glowingnaturally.com/                                |
| Blog/Reviews         | https://glowingnaturally.com/blog                            |
| About                | https://glowingnaturally.com/about                           |
| Contact              | https://glowingnaturally.com/contact                         |
| Privacy              | https://glowingnaturally.com/privacy                         |
| Disclosure           | https://glowingnaturally.com/disclosure                      |
| PrimeBiome Review    | https://glowingnaturally.com/blog/primebiome-review          |
| Kerassentials Review | https://glowingnaturally.com/blog/kerassentials-review       |
| Divine Locks Review  | https://glowingnaturally.com/blog/divine-locks-review        |
| Neotonics Review     | https://glowingnaturally.com/blog/neotonics-review           |
| PureLumin Review     | https://glowingnaturally.com/blog/purelumin-review           |
| Pelvic Floor Strong  | https://glowingnaturally.com/blog/pelvic-floor-strong-review |
| Sumatra Slim Review  | https://glowingnaturally.com/blog/sumatra-slim-review        |
| Gut-Skin Connection  | https://glowingnaturally.com/blog/gut-skin-connection        |
| Hair Loss Guide      | https://glowingnaturally.com/blog/hair-loss-women-guide      |

**Total: 15 URLs**

---

## Step 5: Request Indexing

To speed up indexing of your pages:

1. Go to **"URL Inspection"** in the left sidebar

2. Enter a URL you want indexed (start with your homepage):

   ```
   https://glowingnaturally.com/
   ```

3. Click Enter/Search

4. If it says "URL is not on Google", click **"Request Indexing"**

5. Repeat for your most important pages:
   - `/blog`
   - `/blog/primebiome-review`
   - `/blog/kerassentials-review`
   - `/blog/divine-locks-review`

**Note:** You can only request indexing for ~10-20 URLs per day. Google will discover the rest via your sitemap.

---

## Step 6: Monitor Performance

After a few days to weeks, you'll start seeing data in Search Console:

### Performance Report

- **Queries:** What search terms bring visitors
- **Pages:** Which pages get the most clicks
- **Countries:** Where your visitors are from
- **Devices:** Mobile vs desktop

### Coverage Report

- **Valid:** Pages successfully indexed
- **Errors:** Pages with issues
- **Excluded:** Pages intentionally not indexed

### Core Web Vitals

- Page loading performance
- Mobile usability issues

---

## Troubleshooting

### "URL is not on Google" after several weeks

1. Check the URL Inspection tool for errors
2. Ensure the page is in your sitemap
3. Check robots.txt isn't blocking the page
4. Request indexing manually

### Sitemap shows errors

1. Verify sitemap is accessible: `https://glowingnaturally.com/sitemap.xml`
2. Validate XML syntax at [XML Sitemap Validator](https://www.xml-sitemaps.com/validate-xml-sitemap.html)
3. Ensure all URLs in sitemap are accessible (not 404)

### Verification fails

1. **DNS:** Wait longer (up to 48 hours for DNS propagation)
2. **HTML file:** Ensure file is in root directory and accessible
3. **Meta tag:** Ensure tag is in `<head>` section, not `<body>`

### Pages not being indexed

Google may not index pages that:

- Have thin content (less than 300 words)
- Are duplicates of other pages
- Have noindex meta tags
- Are blocked by robots.txt

---

## Additional SEO Tasks

After setting up Search Console, consider:

### 1. Set Up Google Analytics 4

- Go to [analytics.google.com](https://analytics.google.com)
- Create a property for glowingnaturally.com
- Add the tracking code to your website

### 2. Create a Google Business Profile (if applicable)

- Helps with local SEO
- Go to [business.google.com](https://business.google.com)

### 3. Submit to Bing Webmaster Tools

- Go to [bing.com/webmasters](https://www.bing.com/webmasters)
- Similar process to Google Search Console
- Submit your sitemap there too

### 4. Monitor and Optimize

- Check Search Console weekly
- Identify low-performing pages
- Improve content based on search queries
- Fix any crawl errors promptly

---

## Quick Reference Commands

### Check if site is indexed:

Search in Google: `site:glowingnaturally.com`

### Check specific page:

Search in Google: `site:glowingnaturally.com/blog/primebiome-review`

### Check robots.txt:

Visit: `https://glowingnaturally.com/robots.txt`

### Check sitemap:

Visit: `https://glowingnaturally.com/sitemap.xml`

---

## Timeline Expectations

| Milestone              | Timeframe             |
| ---------------------- | --------------------- |
| Verification           | Immediate to 48 hours |
| Sitemap processing     | 1-3 days              |
| First pages indexed    | 3-7 days              |
| Full site indexed      | 1-4 weeks             |
| Search rankings appear | 2-8 weeks             |
| Stable rankings        | 3-6 months            |

---

## Need Help?

- [Google Search Console Help](https://support.google.com/webmasters)
- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Schema.org Documentation](https://schema.org)

---

_Last Updated: December 2025_
