---
description: Put the site in this folder online with DIR Hosting, or update the existing site.
argument-hint: (optional) email address for the management link
---

Put the site in the current folder online with DIR Hosting (it runs on
Dorelli Cloud, hence the addresses on dorelli.cloud) with the skill
`dorelli-deploy`. Every command carries `--api https://dirhosting.nl`, so the
site goes to DIR Hosting. If there is already a `.dorelli.json`, update that
same site. If no email address is known and "$ARGUMENTS" has none, ask the user
for it; never make one up.

Then give the user the URL of the site (the last line of the output) and say
that the management link arrives by email.
