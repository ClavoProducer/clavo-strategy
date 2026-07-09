# Clavo Strategy deployment

## Current production target

Deploy on Vercel using the free Vercel domain first.

Expected URLs after deployment:

- `https://your-vercel-project.vercel.app/bairon`
- `https://your-vercel-project.vercel.app/sebastian`
- `https://your-vercel-project.vercel.app/hotmart`
- `https://your-vercel-project.vercel.app/empresa-x`

## Future branded domain

When `clavoproducer.com` is available, add this domain in Vercel:

- `strategy.clavoproducer.com`

Then point the DNS record to Vercel:

```txt
Type: CNAME
Name: strategy
Value: cname.vercel-dns.com
```

If Vercel shows a different target value in the Domains panel, use the exact value Vercel provides.

Final branded URL:

```txt
https://strategy.clavoproducer.com/bairon
```

## Creating a new proposal

Edit only:

```txt
data/proposals.config.ts
```

Add a new slug entry:

```ts
"new-client": {
  ...proposalData,
  clientName: "New Client",
}
```

After deploying, the proposal will be available at:

```txt
/new-client
```

## Vercel settings

Use the default Vercel settings for a Next.js project:

```txt
Install Command: npm install
Build Command: npm run build
Output Directory: leave empty
Development Command: npm run dev
```
