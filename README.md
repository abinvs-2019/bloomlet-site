# Bloomlet

Website for Bloomlet, the social app for meeting new people through who they are (character cards, no photos first). Static HTML and one
stylesheet (`assets/site.css`), no build step. GitHub Pages serves it at
bloomlet.superbits.in and serves each `.html` file without its extension.

## Pages

| URL | File |
|---|---|
| `/` | `index.html`: the landing page |
| `/bloomlet-vs-other-apps` | comparison with Instagram, Snapchat and swipe apps (old `/bloomlet-vs-hinge-bumble-tinder` redirects here) |
| `/first-message-ideas` | guide: first messages that start conversations |
| `/character-card-tips` | guide: making a character card (old `/dating-profile-tips` redirects here) |
| `/terms` | `terms.html`: Terms of Service |
| `/privacy-policy` | `privacy-policy.html`: Privacy Policy |
| `/refund-policy` | `refund-policy.html`: Refunds & Cancellations |
| `/community-guidelines` | `community-guidelines.html`: Community Guidelines |
| `/safety-tips` | `safety-tips.html`: safety tips |
| `/safety-standards` | `safety-standards.html`: Child Safety (CSAE) Standards |
| `/contact` | `contact.html`: help, safety reports and Grievance Officer |
| `/photo-credits` | `photo-credits.html`: credits for the card background photos (Wikimedia Commons; required by their licences) |
| `/blooming-creators` | (also `/blooming-creators-contest`, which redirects here; it is in the Instagram post and its QR code) the creator contest (entries until 14 Feb 2027), with `-apply` (form, posts to the server's `/contestApply`) and `-terms` (both noindex) |
| (any missing page) | `404.html` |

Keep these URLs: the app stores and the app itself link to them. The Terms keep their old
`#t-…` anchors, and a script on the home page sends old `/#terms`, `/#t-…` and `/#privacy`
links to the right page.

Every page shares the same header, footer and styles, so change them on every page
together. The legal pages must describe what the app actually does; update them when the
app changes, and change the "last updated" date.

SEO: position Bloomlet as a social / meeting-new-people app. Keep "dating" out of titles, descriptions and headings.
