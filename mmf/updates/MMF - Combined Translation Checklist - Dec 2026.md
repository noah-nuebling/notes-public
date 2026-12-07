

Overview [Sep 2026]:
    Streamlined version of `MMF - Translation Checklist - Template.md` making it faster to process several submissions at once.
    Also skips the review steps, so we can upload new build at https://github.com/noah-nuebling/mac-mouse-fix/issues/1638 once a month as promised. [Sep 2026]

Also see: 
    - Translating Mac Mouse Fix (GitHub Issue) https://github.com/noah-nuebling/mac-mouse-fix/issues/1638
    - MMF - Combined Translation Checklist - Template.md (This template)
    - MMF - Combined Translation Checklist - Sep 2026.md (This template is based on that)
    - MMF - Translation Checklist - Template.md (Older version)
    - MMF - Update Checklist - Template.md

---

Preparation
    - [xxx] Update `testTakeScreenshots_Localization` if there's new UI to cover in the `./run uploadstrings` screenshots [Sep 2026]
    - [xxx] Upload new Xcloc Editor update if necessary before `./run uploadstrings`. (mf-xcloc-editor repo has a checklist for that (`PublishingUpdates.md`) [Sep 2026])

    LocaleAdditionRequests (for copy-pasting below)
        - [xxx] xxx

    TranslationSubmissionsList (for copy-pasting below)
        - [ ] hu by Tamás (Website) message:<E62DFE34-F149-4872-854B-916FE72E4A1B@icloud.com>
        - [ ] ar by @HamadAlenezi
        - [ ] ru by @rfeskov

    LocaleListCommaSeparated (for copy-pasting below)
        hu,ar,ru

Update:
    Add locale requests: [Oct 2026]
        For each new locales: (empty and non-empty)
            Add locales to lists:
                1. Add locale at mac-mouse-fix-scripts > mflocales.py > locales_to_plural_variants
                    (Make sure to update the submodule in all the other repos (mac-mouse-fix, mac-mouse-fix-website, update-feed branch) [Oct 2026])
                2. Add locale in mac-mouse-fix Xcode project
                3. Add locale in  mac-mouse-fix-website Xcode project
        For each new locales: (only empty) (For non-empty do the rest of the update steps normally instead, note the `newly-non-empty` steps)
            Regenerate things: (Selected steps from below, skip rest) [Oct 2026]
                4. `Rebuild markdown`           (see below [Oct 2026]) (Omit `--take-screenshots-for-locales` - it'll take (unused) screenshots for empty locales [Oct 2026])
                5. `Update website`             (see below [Oct 2026])
                6. `Update Translation Guide`   (see below [Oct 2026])
        - [xxx] xxx

    Mac Mouse Fix.xcloc

        - Import .xcloc files
            Steps:
                1. >>> z mac-mouse-fix; ./run importstrings --xcloc-path '/Users/Noah/Downloads/XXX/Mac Mouse Fix.xcloc'
                2. For newly-non-empty locales: 
                   1. Update func applyHardcodedTabWidth(), and maybe run the app. (Minimal review so we can do this regularly) [Sep 2026]
                   2. Update InformationDensity.md and LocalizationUtility.m > informationDensity
                - [ ] hu by Tamás (Website) message:<E62DFE34-F149-4872-854B-916FE72E4A1B@icloud.com>
                - [ ] ar by @HamadAlenezi
                - [ ] ru by @rfeskov

        - Add credits to the Acknowledgements
            Steps:
                1. Add credits to 
                Markdown/Templates/Acknowledgements.md
                   - [ ] hu by Tamás (Website) message:<E62DFE34-F149-4872-854B-916FE72E4A1B@icloud.com>
                   - [ ] ar by @HamadAlenezi
                   - [ ] ru by @rfeskov
                2. >>> ./run syncstrings (Updates .xcstrings)
                3. Update the translations via Claude Code:
                    Claude Code prompt:
                    The translator credits at Markdown/Templates/Acknowledgements.md have been updated. To stop `./run build-markdown` from failing, the []({urls}) need to match in all languages. Please go to Acknowledgements.xcstrings, update all the translations (following existing style if possible) and set their "state" to "translated".

    Markdown files:
        - [ ] Rebuild markdown & take screenshots
            >>> ./run build-markdown --document '.*(?<!Acknowledgements\.md)$' --recycle-screenshots --take-screenshots-for-locales [all|hu,ar,ru]
                (This runs `testTakeScreenshots_Documentation`)
                (Background: We skip Acknowledgements.md since we don't want to wait for Gumroad data downloads – The GitHub Actions runner will later regenerate Acknowledgements.md with the latest data)

    Mac Mouse Fix Website.xcloc

        - Import .xcloc files
            >>> z mac-mouse-fix-website; ./run importstrings                    --xcloc-path '/Users/Noah/Downloads/XXX/Mac Mouse Fix Website.xcloc'
                - [ ] hu by Tamás (Website) message:<E62DFE34-F149-4872-854B-916FE72E4A1B@icloud.com>
                - [ ] ar by @HamadAlenezi
                - [ ] ru by @rfeskov

        - Update website
            Steps:
            - [ ] >>> pnpm dev (review, I guess)
            - [ ] >>> pnpm upload
                
    update-feed branch
        Add newly-non-empty locales at generate_releases.py > locales

    Update Translation Guide
        >>> export GH_API_KEY=github_pat_11AJ...
        >>> ./run uploadstrings --recycle-screenshots [--only-update-locales hu,ar,ru]
        (This runs `testTakeScreenshots_Localization`)
        -> If new UI added (or anything in the app changed that affects all locales), omit `--only-update-locales`.
            - (Note: If this gets annoying, look into automating with GitHub Actions runner.)

Post reply at https://github.com/noah-nuebling/mac-mouse-fix/issues/1638
    - [ ] Export app
        - Add suffix to version like `[Oct 2026]`
        - Choose 'App - Release' scheme, and 'Any Mac', then Archive > Organizer > Distribute App > Export Notarized App
    - [ ] Reply
        - Keep it short, nice. Point people to the places where they can check their work (copy from messages above). Try to keep calm.

Other:
    - Send 10 MMF licenses to translator (?) (/answer in general)
        - [ ] hu by Tamás (Website) message:<E62DFE34-F149-4872-854B-916FE72E4A1B@icloud.com>
        - [ ] ar by @HamadAlenezi
        - [ ] ru by @rfeskov
    - Maybe ask them how they want to be credited exactly, if possible:
        - [ ] hu by Tamás (Website) message:<E62DFE34-F149-4872-854B-916FE72E4A1B@icloud.com>
        - [ ] ar by @HamadAlenezi
        - [ ] ru by @rfeskov
