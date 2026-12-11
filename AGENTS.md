# CityApp development rules
- Shared language controller: city-language.js; every new page loads it and uses the language preference. All visible UI text must have Arabic and idiomatic English translations; support RTL/LTR.
- Shared theme controller: city-theme.js and city-theme.css. Every new page loads both and includes a data-theme-toggle button next to the language button. Use shared --city-* semantic colors for new UI, not fixed dark-only colors. Default dark; remember user preference across pages. Test all four language/theme combinations and mobile layouts.
- Work on preview first. After owner approval deploy the exact approved source to production. Verify all source file identities and routes. Never modify production, data or permissions without approval.

- For static preview deployments, embed identical generated copies of shared controls in each page to avoid asset-loading failures behind preview authentication. Keep the shared source files authoritative; regenerate all pages together and compare copies.

- When embedding shared scripts, insert literal content using replacement callbacks; assert exact source equality and parse every embedded script before deploying. Check actual page rendering and interactions before promotion.

- Mandatory architecture: CityApp must use one unified backend API deployed as exactly one Vercel Function, shared by CityDeals, CityGuide and the admin panel. Route operations internally with per-operation authentication, authorization and validation. Do not create additional Vercel API Functions or enable AI Gateway without explicit owner approval. Verify the deployed function count before promotion. Apply this rule to every future development session.
