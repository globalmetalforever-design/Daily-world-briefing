DAILY WORLD BRIEFING (DWB) — PERSONALISATION FRONTEND V2
=======================================================

This package is a revised version of the existing DWB GitHub Pages project.
It preserves the existing RSS collector and GitHub Actions workflow and updates
its reader setup to support country and language preferences.

WHAT IS INCLUDED
----------------
- index.html: responsive DWB reader and first-visit preference setup.
- data/news.json: generated news-feed data file (currently empty placeholder).
- scripts/fetch_news.py: existing RSS collector from the supplied project.
- .github/workflows/update-news.yml: existing scheduled collector workflow.

READER PERSONALISATION
----------------------
1. World News is always included.
2. Local & National is initially detected using approximate IP-based country
   lookup through ipwho.is. This is not GPS or precise location tracking.
3. The reader can manually change the local country if detection is wrong.
4. Readers can select additional countries from a limited list. The selected
   countries and topics are saved in browser localStorage.
5. Readers can select a display language: English, Hindi, Tamil, Bengali,
   Telugu, Kannada, Malayalam, Marathi, French, Spanish, German, Japanese,
   or Chinese.
6. When a translation exists in the news JSON, the interface displays it with
   a clear machine-translation label and provides a per-story original/translation
   toggle. The original publisher link is retained.
   If a translation is absent, the original text is shown and the interface
   says that a translation is unavailable.

IMPORTANT IMPLEMENTATION LIMITATIONS
------------------------------------
This is a frontend and preference-selection update, not a completed global
news or translation service.

- The supplied collector currently has a small fixed set of RSS categories.
  It does NOT yet collect news for every country in the country selector.
- Country desks require country-specific source configuration and collector
  changes. A selected country without configured sources will show an honest
  empty-state message.
- The language selector does NOT itself translate articles. The backend must
  generate translations and add them to each news item under a `translations`
  object keyed by language code (for example `hi`, `ta`, `bn`). The frontend
  recognises that structure and labels translations as machine-translated.
- The current news collector does not yet create translation objects.
- IP-based country lookup sends the visitor's IP address to the third-party
  ipwho.is service. If the service is unavailable, the reader can choose a
  country manually. Review the provider's current terms, privacy policy,
  availability and usage limits before public deployment.
- Browser preferences are local to that browser/device. There is no account
  or cross-device synchronisation.
- The current workflow still runs every four hours; it has not been changed
  to a single morning edition. Publication scheduling remains a later task.


READER NAVIGATION AND INDIA LOCAL NEWS ORDER
-------------------------------------------
- A fixed Go to top arrow stays at the bottom-right of the browser window while
  the newspaper is open. It is outside the story feed, so it does not become
  the final item in the news list. It is hidden during first-time setup.
- For the India Local & National desk, Karnataka state and Bengaluru stories
  are displayed first, followed by the wider India national feed.
- The collector has separate Karnataka feeds from The Hindu (Karnataka and
  Bengaluru) and The Indian Express (Bengaluru). Stories are tagged as
  Karnataka so the reader can prioritise them. The feeds still need live
  collection testing in the deployment environment.

NEWS ITEM FORMAT EXPECTED BY THE FRONTEND
-----------------------------------------
Existing fields remain supported: category, title, description, source,
published, link.

For country-specific stories, the collector can additionally provide:
  country: "Japan"
  country_code: "JP"

For a translated story, it can additionally provide:
  translations: {
    "hi": {"title": "...", "description": "..."},
    "ta": {"title": "...", "description": "..."}
  }

Only translations actually generated and checked by the backend should be
included. Keep the original title, description and publisher URL unchanged.

INSTALLATION
------------
1. Extract this ZIP file.
2. Open the extracted `dwb_site` folder.
3. Upload/replace the contents of your existing GitHub repository with the
   contents of this folder. Keep the `.github` folder; it contains the action.
4. Ensure GitHub Pages is enabled for the repository.
5. Run the GitHub Actions workflow manually once and check `data/news.json`.
6. Open the published Pages URL and test the setup on desktop and mobile.

Do not publish API keys or private credentials in this repository.

NEXT DEVELOPMENT STEPS
----------------------
1. Build country-specific source configuration and expand the collector.
2. Add translation generation in the backend, with clear provenance labels.
3. Connect the original/translated language switch to verified translation data.
4. Add the full story reader, archive, editorial ranking and morning edition
   publication process.

This package is a working frontend prototype. It does not claim that all
country feeds, live translations or all planned DWB sections are operational.


INDIA NEWS SOURCE POLICY — UPDATE
---------------------------------
BBC is excluded from DWB. No BBC RSS feed or BBC source is configured in the
collector. The exclusion applies across all desks, not only India.

The India collector now includes feeds from:
- The Hindu (Karnataka state and Bengaluru feeds, shown first in the India
  Local & National desk)
- The Indian Express (Bengaluru feed, shown first in the India Local & National
  desk)
- The Hindu (national India feed)
- The Indian Express (India feed)
- Hindustan Times (India News feed)
- Press Information Bureau (official government releases; shown as a
  government source, not as independent journalism)

World coverage currently uses The Hindu and The Indian Express feeds.
Technology, Science and Business use The Indian Express section feeds.

Publisher access and licensing notes:
- The Times of India publishes RSS feeds, but its published RSS terms restrict
  aggregation, modification, translation, redistribution and commercial use
  without express consent. DWB must obtain written permission or a suitable
  licence before integrating TOI feed content into its public newspaper.
- Deccan Herald is a desired India desk source, but an official, usable RSS/API
  feed and its reuse terms were not verified during this update. Add it only
  after confirming an authorised feed or obtaining permission.
- The Indian Express RSS terms state that feed consumption is for personal
  and non-commercial use and its content is protected intellectual property.
  Confirm that DWB's intended publication model is permitted before public
  deployment; otherwise seek permission/licensing.

The collector stores RSS headline/description metadata and original links; it
does not grant DWB permission to republish publisher content. Review each
publisher's current terms before deployment, especially if DWB becomes public,
commercial, translated, or monetised.
