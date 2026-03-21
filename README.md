# Karate BSB Website

Simple static site for `karate.bsb.br` with:

- **Kata** — Shotokan **JKA (Japan)** syllabus: examination kata by kyu/dan (JKA HQ guideline, Apr 2022) plus full standard kata list
- Kihon
- Kumite
- Technique glossary (EN / Japanese)

## Files

- `index.html` - Site content
- `styles.css` - Site styles
- `CNAME` - Custom domain for GitHub Pages

## Fast local preview

If Python is installed:

```bash
python3 -m http.server 8080
```

Then open: `http://localhost:8080`

## Publish with GitHub Pages (free)

### 1) Create a GitHub repository

Recommended name:

- `karate.bsb.br`

### 2) Push this project

```bash
git init
git add .
git commit -m "Initial karate reference website"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/karate.bsb.br.git
git push -u origin main
```

If you prefer HTTPS:

```bash
git remote add origin https://github.com/YOUR_USERNAME/karate.bsb.br.git
```

### 3) Enable GitHub Pages

In GitHub repository:

- Settings -> Pages
- Source: **Deploy from a branch**
- Branch: `main` and folder `/ (root)`
- Save

### 4) Configure custom domain

In the same Pages screen:

- Custom domain: `karate.bsb.br`
- Save
- Keep **Enforce HTTPS** enabled after certificate is issued.

The `CNAME` file in this repo already sets the domain.

## DNS records for `karate.bsb.br`

Create these records where your domain DNS is managed:

### Apex/root domain (`karate.bsb.br`)

Add **A** records:

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

Add **AAAA** records (optional but recommended):

- `2606:50c0:8000::153`
- `2606:50c0:8001::153`
- `2606:50c0:8002::153`
- `2606:50c0:8003::153`

### WWW subdomain (`www.karate.bsb.br`)

Add **CNAME**:

- `www` -> `YOUR_USERNAME.github.io`

## AWS Route 53 setup (your hosted zone)

Hosted zone id: `Z01606852KLNJXZM78PTC`

### IAM policy (least privilege for this zone)

Attach this policy to the IAM user that will manage DNS for this project:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ChangeOnlyThisHostedZone",
      "Effect": "Allow",
      "Action": [
        "route53:ChangeResourceRecordSets",
        "route53:ListResourceRecordSets",
        "route53:GetHostedZone"
      ],
      "Resource": "arn:aws:route53:::hostedzone/Z01606852KLNJXZM78PTC"
    },
    {
      "Sid": "ListZonesForConsoleAndCli",
      "Effect": "Allow",
      "Action": [
        "route53:ListHostedZones",
        "route53:ListHostedZonesByName"
      ],
      "Resource": "*"
    }
  ]
}
```

### Apply DNS records via AWS CLI

1) Create `route53-github-pages.json`:

```json
{
  "Comment": "Point karate.bsb.br to GitHub Pages",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "karate.bsb.br.",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          { "Value": "185.199.108.153" },
          { "Value": "185.199.109.153" },
          { "Value": "185.199.110.153" },
          { "Value": "185.199.111.153" }
        ]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "karate.bsb.br.",
        "Type": "AAAA",
        "TTL": 300,
        "ResourceRecords": [
          { "Value": "2606:50c0:8000::153" },
          { "Value": "2606:50c0:8001::153" },
          { "Value": "2606:50c0:8002::153" },
          { "Value": "2606:50c0:8003::153" }
        ]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.karate.bsb.br.",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [
          { "Value": "YOUR_USERNAME.github.io." }
        ]
      }
    }
  ]
}
```

2) Apply it:

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z01606852KLNJXZM78PTC \
  --change-batch file://route53-github-pages.json
```

3) Verify:

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id Z01606852KLNJXZM78PTC
```

## Optional: Cloudflare in front of GitHub Pages

This can improve DNS control and CDN behavior. Keep it simple:

- Manage DNS in Cloudflare
- Point domain records to GitHub Pages
- Start with Proxy disabled for the GitHub target records

## Update content

Edit `index.html`, then:

```bash
git add .
git commit -m "Update karate content"
git push
```

GitHub Pages redeploys automatically.
