# panmateuszbaran.github.io

The website of **Last Outpost**, a horde-survival action game for Android.

| Address | File | What it is for |
|---------|------|----------------|
| `/` | `index.html` | The game's page: the "developer website" of its Google Play listing |
| `/last-outpost/privacy-policy.html` | `last-outpost/privacy-policy.html` | The privacy policy that Google Play and AdMob link to |
| `/app-ads.txt` | `app-ads.txt` | Tells ad buyers that Google (AdMob) is allowed to sell the game's ad space |

The files are made in the game's own project (`LastOutpost/site`); the policy page is generated there from the
text the game shows (`tools/make_policy_page.py`). Change them there and publish the folder again, not here:
copy the contents of `LastOutpost/site` over this repository's root, commit, push to `main`. GitHub Pages
publishes `main` within a minute or two.

`.nojekyll` makes GitHub Pages serve the files as they are.
