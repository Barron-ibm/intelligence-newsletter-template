# assets/logos/

Drop all account logo files into this folder.

## Naming Convention

- Lowercase, no spaces
- Use the account short name: `acme.png`, `globalbank.svg`, `techcorp.jpg`
- Supported formats: SVG, PNG, JPG, WebP, JPEG

## Finding Logos

- Company press kit / Newsroom page: search "[Company Name] press kit" or "[Company Name] brand assets"
- Google Images: search "[Company Name] logo PNG transparent"
- Company LinkedIn page: right-click the company logo and save
- Wikipedia: company infobox often has a clean SVG

## What Bob Does With Them

Bob reads the `logo` field in ACCOUNTS.md for each account.
The path format is: `../../assets/logos/[filename]`
Bob applies `max-width:90px; max-height:56px; object-fit:contain; mix-blend-mode:multiply;`
so any reasonable logo size will work.

If no logo file is provided, Bob uses a text placeholder with the account initials.
