# Vercel Domain Management Guide

## Current Setup
- **Project Domain**: `renjeff.vercel.app` (default Vercel domain)
- **Custom Domain**: `ai-theron.com` (to be removed)

## Steps to Remove ai-theron.com from This Project

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project (the one with `renjeff.vercel.app`)
3. Navigate to **Settings** → **Domains**
4. Find `ai-theron.com` in the list
5. Click the **Remove** or **Delete** button next to it
6. Confirm the removal

## After Removal

- This project will continue to work on `renjeff.vercel.app`
- `ai-theron.com` will be available to add to another Vercel project

## Adding ai-theron.com to Another Project

1. Go to your other project in Vercel Dashboard
2. Navigate to **Settings** → **Domains**
3. Click **Add Domain**
4. Enter `ai-theron.com`
5. Follow the DNS configuration instructions provided by Vercel

## DNS Configuration

If you have DNS records pointing to Vercel:
- **A Record**: Point to Vercel's IP addresses (provided in Vercel dashboard)
- **CNAME Record**: Point to `cname.vercel-dns.com`
- **TXT Record**: May be required for domain verification

Note: DNS changes can take up to 48 hours to propagate, though usually much faster.
