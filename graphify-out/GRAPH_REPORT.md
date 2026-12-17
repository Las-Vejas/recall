# Graph Report - recall  (2026-12-17)

## Corpus Check
- 77 files · ~66,466 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 5, .example 1, .webmanifest 1)

## Summary
- 892 nodes · 2214 edges · 35 communities (32 shown, 3 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 14 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `2cab18f1`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Account.tsx
- App.tsx
- mcp.js
- export.js
- Insights.tsx
- index.js
- web/package.json
- db.js
- helpers.js
- test
- oauth.js
- auth.js
- Deck.tsx
- scheduler.js
- Home.tsx
- CardContent.tsx
- apkg.js
- reminders.js
- compilerOptions
- recall
- compilerOptions
- fsrsTuning.js
- Study.tsx
- prefs.js
- unsign
- recall.sh
- cli.js
- CustomStudy.tsx
- .oxlintrc.json
- recents.ts
- React + TypeScript + Vite
- signInMethodCount
- db
- tsconfig.json
- docker-entrypoint.sh

## God Nodes (most connected - your core abstractions)
1. `S()` - 36 edges
2. `react` - 23 edges
3. `userError()` - 20 edges
4. `db` - 19 edges
5. `DeckPage()` - 19 edges
6. `Home()` - 19 edges
7. `compilerOptions` - 18 edges
8. `now()` - 17 edges
9. `getPrefs()` - 17 edges
10. `SCard()` - 17 edges

## Surprising Connections (you probably didn't know these)
- `Shortcuts` --references--> `A`  [INFERRED]
  README.md → web/src/pages/Insights.tsx
- `scheduleFromAnki()` --calls--> `replayReviews()`  [EXTRACTED]
  server/apkg.js → server/scheduler.js
- `scheduleFromAnki()` --calls--> `serialize()`  [EXTRACTED]
  server/apkg.js → server/scheduler.js
- `importApkg()` --calls--> `ensureFolderPath()`  [EXTRACTED]
  server/apkg.js → server/folders.js
- `importApkg()` --calls--> `splitAnkiName()`  [EXTRACTED]
  server/apkg.js → server/folders.js

## Import Cycles
- 2-file cycle: `web/src/App.tsx -> web/src/pages/Auth.tsx -> web/src/App.tsx`
- 2-file cycle: `web/src/App.tsx -> web/src/pages/Admin.tsx -> web/src/App.tsx`
- 2-file cycle: `web/src/App.tsx -> web/src/pages/Account.tsx -> web/src/App.tsx`
- 3-file cycle: `web/src/App.tsx -> web/src/pages/Account.tsx -> web/src/pages/Auth.tsx -> web/src/App.tsx`
- 3-file cycle: `web/src/App.tsx -> web/src/pages/Admin.tsx -> web/src/pages/Auth.tsx -> web/src/App.tsx`
- 3-file cycle: `web/src/App.tsx -> web/src/pages/Account.tsx -> web/src/pages/Reminders.tsx -> web/src/App.tsx`

## Communities (35 total, 3 thin omitted)

### Community 0 - "Account.tsx"
Cohesion: 0.06
Nodes (90): react, react-router-dom, agentPrompt(), AdminUser, api, ApiToken, Device, deviceName() (+82 more)

### Community 1 - "App.tsx"
Cohesion: 0.09
Nodes (61): displayName(), App(), CommandPalette(), Logo(), LogoMark(), SessionCtx, Shell(), Sidebar() (+53 more)

### Community 2 - "mcp.js"
Cohesion: 0.05
Nodes (53): clozeNumbers(), createClozeNote(), createNote(), fraction(), NOTE_KINDS, occlusionNumbers(), parseOcclusion(), prepare() (+45 more)

### Community 3 - "export.js"
Cohesion: 0.06
Nodes (50): dependencies, adm-zip@^0.6.1, better-sqlite3@^13.2.0, cookie-parser@^1.4.7, express@^4.22.3, fzstd@^0.1.1, marked@^18.3.0, multer@^2.5.0 (+42 more)

### Community 4 - "Insights.tsx"
Cohesion: 0.06
Nodes (45): For AI agents (API), Recall deck JSON, Connect, MCP server, Tools, What a token can and can't do, Accounts and sign-in, Backups (+37 more)

### Community 5 - "index.js"
Cohesion: 0.06
Nodes (29): deleteApiToken(), listApiTokens(), listPasskeys(), publicUser(), renamePasskey(), revokeOtherSessions(), revokeSession(), account (+21 more)

### Community 6 - "web/package.json"
Cohesion: 0.07
Nodes (39): canvas-confetti, dompurify, oxlint, react-dom, @simplewebauthn/browser, @types/canvas-confetti, @types/node, @types/react (+31 more)

### Community 7 - "db.js"
Cohesion: 0.08
Nodes (28): RFC-7591, addColumn(), initDb(), MEDIA_DIR, warnIfNotPersistent(), approve(), checkAuthorizeRequest(), codes (+20 more)

### Community 8 - "helpers.js"
Cohesion: 0.09
Nodes (16): icon(), mark(), OUT, pngs, tmp, claim(), Client, freePort() (+8 more)

### Community 9 - "test"
Cohesion: 0.06
Nodes (38): run, POSTGRES_DB, POSTGRES_PASSWORD, TEST_DATABASE_URL, jobs, test, web, db (+30 more)

### Community 10 - "oauth.js"
Cohesion: 0.14
Nodes (29): claimInstance(), cookieSecure(), createUser(), deleteSettings(), freeUsername(), hashPassword(), register(), setPassword() (+21 more)

### Community 11 - "auth.js"
Cohesion: 0.19
Nodes (25): claimLinkValid(), createApiToken(), createInvite(), createSession(), endSession(), getUser(), inviteByToken(), listSessions() (+17 more)

### Community 12 - "Deck.tsx"
Cohesion: 0.15
Nodes (24): Card, clozeNumbers(), clozePlain(), escapeHtml(), nextClozeNumber(), renderCloze(), wrapSelection(), folderOptions() (+16 more)

### Community 13 - "scheduler.js"
Cohesion: 0.18
Nodes (24): withCounts(), effectiveRetention(), answer(), applyLeech(), counts(), deckFilter(), deserialize(), forgetCard() (+16 more)

### Community 14 - "Home.tsx"
Cohesion: 0.18
Nodes (22): Counts, Folder, Stats, Forecast(), Heatmap(), IconFlame(), folderSummary(), subtree() (+14 more)

### Community 15 - "CardContent.tsx"
Cohesion: 0.15
Nodes (20): CardKind, CardContent(), Props, PURIFY, renderMarkdown(), ShadowHtml(), TypedAnswer(), Draft (+12 more)

### Community 16 - "apkg.js"
Cohesion: 0.19
Nodes (20): importApkg(), isZstd(), loadDeckNames(), loadMediaMap(), loadNotetypes(), loadRevlog(), PALETTE, pbFields() (+12 more)

### Community 17 - "reminders.js"
Cohesion: 0.21
Nodes (19): reminderSettings(), getPrefs(), setInternal(), API, fail(), linkSlack(), localNow(), memberOf() (+11 more)

### Community 18 - "compilerOptions"
Cohesion: 0.10
Nodes (19): compilerOptions, allowArbitraryExtensions, allowImportingTsExtensions, erasableSyntaxOnly, jsx, lib, module, moduleDetection (+11 more)

### Community 19 - "recall"
Cohesion: 0.11
Nodes (18): DATABASE_URL, DESIRED_RETENTION, PUBLIC_URL, SLACK_BOT_TOKEN, TRUST_PROXY, TZ, build, container_name (+10 more)

### Community 20 - "compilerOptions"
Cohesion: 0.12
Nodes (16): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, noEmit, noFallthroughCasesInSwitch (+8 more)

### Community 21 - "fsrsTuning.js"
Cohesion: 0.21
Nodes (10): jobs, jobStatus(), MIN_ITEMS, rescheduleAll(), reviewCsv(), startOptimize(), usableReviewCount(), studySettings() (+2 more)

### Community 22 - "Study.tsx"
Cohesion: 0.21
Nodes (12): motion, motion@^14.14.0, fmtDuration(), fmtInterval(), StudyCard, EXIT, FaceHead(), Finished() (+4 more)

### Community 23 - "prefs.js"
Cohesion: 0.23
Nodes (10): cache, clampRetention(), DEFAULT_RETENTION, DEFAULTS, fail(), isTimezone(), LEECH_ACTIONS, RETENTION_RANGE (+2 more)

### Community 24 - "unsign"
Cohesion: 0.20
Nodes (10): checkHash(), findUserByLogin(), getSetting(), hasLegacyPassword(), openSignup(), safeEq(), secretKey(), unsign() (+2 more)

### Community 25 - "recall.sh"
Cohesion: 0.54
Nodes (7): build(), die(), find_data_volumes(), run(), say(), recall.sh script, volume_has_cards()

### Community 26 - "cli.js"
Cohesion: 0.29
Nodes (7): announceClaimLink(), loadSettings(), setSetting(), userCount(), base, [cmd, arg], server

### Community 27 - "CustomStudy.tsx"
Cohesion: 0.39
Nodes (6): CustomStudy(), MODES, CustomStudyQuery, customStudyQuery(), describeCustomStudy(), StudyMode

### Community 28 - ".oxlintrc.json"
Cohesion: 0.33
Nodes (5): plugins, rules, react/only-export-components, react/rules-of-hooks, $schema

### Community 29 - "recents.ts"
Cohesion: 0.60
Nodes (4): Deck, markDeckOpened(), opened(), recentDecks()

### Community 30 - "React + TypeScript + Vite"
Cohesion: 0.50
Nodes (3): Expanding the Oxlint configuration, React Compiler, React + TypeScript + Vite

### Community 31 - "signInMethodCount"
Cohesion: 0.67
Nodes (3): removePasskey(), removePassword(), signInMethodCount()

## Knowledge Gaps
- **1 isolated node(s):** `RFC-7591`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 243 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `Account.tsx` to `App.tsx`, `Insights.tsx`, `web/package.json`, `Deck.tsx`, `Home.tsx`, `CardContent.tsx`, `Study.tsx`, `CustomStudy.tsx`?**
  _High betweenness centrality (0.133) - this node is a cross-community bridge._
- **What connects `RFC-7591` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Account.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.05619865571321882 - nodes in this community are weakly interconnected._
- **Should `App.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.0913613749434645 - nodes in this community are weakly interconnected._
- **Should `mcp.js` be split into smaller, more focused modules?**
  _Cohesion score 0.05427547363031234 - nodes in this community are weakly interconnected._
- **Should `export.js` be split into smaller, more focused modules?**
  _Cohesion score 0.057329462989840346 - nodes in this community are weakly interconnected._
- **Should `Insights.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.05782312925170068 - nodes in this community are weakly interconnected._