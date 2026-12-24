# Changelog

All entries are in English. Historical entries below are reconstructed from Git and existing documentation; they are not a claim that this documentation task reran application tests.

## Unreleased

- Branding verification: all 11 profile image references resolve locally, SVG assets parse, and the refreshed Vera Cruz banner matches the approved game export byte for byte. Diff formatting passes. No live GitHub publication or browser check was performed.

- Refresh the Vera Cruz banner with the approved stronger gold ring and cross outline. Preserve its native 920x430 composition, profile layout and existing destinations.

- Updated the first game banner and accessible label to Nations Unfold: Vera Cruz, using its approved cross identity and original 920x430 Steam header. Kept Nordic Rise, the profile layout and website destinations unchanged.
- Verification: all 11 profile image references resolve locally, SVG assets parse, and the Vera Cruz banner matches the approved game export byte for byte at 920x430. Two game banners and their website destinations remain intact; diff formatting passes. The live GitHub profile was not changed or browser-checked.

- Verification: all 11 profile image references resolve locally, SVG assets parse, exactly two game banners remain and diff formatting passes. The live GitHub profile was not changed or browser-checked.

- Remove the cancelled project banner, asset and documentation references from the organization profile. Keep the two remaining game banners and partner card.

- Redesigned the Zephyrus Prosperity partner card with a charcoal surface, restrained red lighting, geometric details and a subtle official-symbol watermark. Enlarged and left-aligned the official outlined wordmark with generous margins and restored a compact website arrow. Retained the original logo paths, website destination and responsive width.
- Verification: rendered the SVG successfully at 720 and 267 pixels wide and inspected both previews for wordmark clipping and small-size readability. SVG parsing and diff formatting checks pass.

- Applied the supplied Zephyrus brand kit’s official vector symbol, outlined wordmark and surface color to the simplified partner card. Arranged the wordmark on two readable lines without font dependencies or extra copy.

- Simplified the Zephyrus Prosperity partner card to its enlarged official bear logo and full brand name. Removed the small partner label, number, domain, decorative circles, divider and arrow to improve readability at profile size. Preserved the existing website link, colors and card proportions. Renamed the asset to refresh the cached profile image.

- Enlarged game banners and the partner card to 32% of the available profile width. Removed the game title/status footer panels and restored the original artwork with official logos, preserving native aspect ratios and spacing between games.
- Verification: inspected the published GitHub profile at the default desktop viewport and at 1024 pixels wide. All game images load, remain on one row with equal spacing, and have no footer panels. Banners measure approximately 267 pixels wide at the default viewport, compared with the previous fixed 240 pixels. Image decoding, local asset references and diff formatting checks pass.

- Removed the game layout table to eliminate GitHub’s visible grid borders. Kept the 240 by 160 cards in a centered row with explicit spacing between links.
- Verification: inspected the published GitHub organization profile in a desktop browser. All three game cards render on the same row without table borders, with equal gaps of approximately 11 pixels. All game and partner images load and measure 240 by 160 CSS pixels.

- Matched game and partner cards to a shared 3:2 format and 240 by 160 display size. Added rounded game card frames with the original artwork, logos, titles and development status. Placed the games in one three-column table with consistent cell spacing.
- Verification: all SVGs parse and all three embedded artworks decode successfully. Confirmed one table row with three game cards, matching display dimensions for all four game/partner cards, and valid local profile image paths. Diff formatting passes; the rendered GitHub profile was not browser-checked.

- Replaced the combined project banner with three separate game cards using the existing official artwork and logos for the then-active game projects. Preserved the original banner files and added accessible labels for each game.
- Verification: all three card images decode at 920 by 430 pixels and match their official source files byte for byte. Remaining SVGs parse, all 12 profile image references resolve locally, and diff formatting passes. The rendered GitHub profile was not browser-checked.

- Replaced the retired Anora’s Legacy profile card with a full-width banner featuring the then-active game projects as projects in development. Linked the banner to the studio games section and removed the retired card asset.
- Verification: all 10 SVG assets parse successfully and all 10 profile image references resolve to local assets with raw URLs targeting `main`. Confirmed the retired game is absent from the public profile and diff formatting passes. The rendered GitHub profile was not browser-checked.

- Removed the former game partner card, SVG asset and all associated profile and documentation references. Zephyrus Prosperity remains the sole partner.

- Verification: the tracked working tree contains no former-partner references; all 10 remaining SVGs parse successfully, profile image paths target existing assets on `main`, and the partner section links only to Zephyrus. Diff formatting passed. No application build was required; the rendered GitHub profile was not browser-checked.

- Removed the redundant Repositories navigation button from the organization profile.

- Unified game and partner cards at a compact 360-pixel display width while preserving their aspect ratio.

- Shortened the game section heading to Games and removed its introductory sentence.

- Reduced navigation button height and widths and combined all six links into one compact row on desktop.

- Added branded SVG navigation buttons for games, the studio, news, and the press kit, alongside the existing website and repository links.

- Replaced the public profile table with a branded SVG card for Anora’s Legacy linking to its official website.
- Corrected the game section to feature DynatriSoft’s own game and removed the mistakenly included external game cards.
- Added SVG partner cards for the then-current partner list using official logos.

- Replaced plain website and repository navigation links with accessible blue SVG buttons featuring arrows, clipped corners, and offset shadows; preserved existing destinations and light/dark banners.

- Added or refreshed README.md, CHANGELOG.md, and AGENTS.md to preserve project context outside chat history.
- Standardized documentation in English and documented the primary branch and language policy.
- Standardized the primary branch on `main` and aligned raw banner and navigation image links with it.
- Standardized the public studio name to DynatriSoft Studios.

## Existing profile baseline

- Added the organization profile and light/dark branded Play banners (commit `5690273`).
