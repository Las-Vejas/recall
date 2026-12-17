# Graph Report - recall  (2026-12-17)

## Corpus Check
- 80 files · ~66,755 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 5, .example 1, .webmanifest 1)

## Summary
- 896 nodes · 2216 edges · 39 communities (35 shown, 4 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 14 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `93efe731`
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
- apkg.js
- helpers.js
- test
- oauth.js
- now
- Deck.tsx
- scheduler.js
- Home.tsx
- CardContent.tsx
- Accounts and sign-in
- api.ts
- compilerOptions
- recall
- compilerOptions
- theme.ts
- Study.tsx
- react
- export.js
- recall.sh
- auth.js
- CustomStudy.tsx
- .oxlintrc.json
- recents.ts
- React + TypeScript + Vite
- userError
- mcpAuth.js
- tsconfig.json
- docker-entrypoint.sh
- ask.ts
- Occlusion.tsx
- CLAUDE.md
- .claude/CLAUDE.md

## God Nodes (most connected - your core abstractions)
1. `S()` - 36 edges
2. `react` - 23 edges
3. `userError()` - 20 edges
4. `DeckPage()` - 19 edges
5. `Home()` - 19 edges
6. `db` - 19 edges
7. `compilerOptions` - 18 edges
8. `SCard()` - 17 edges
9. `Modal()` - 17 edges
10. `now()` - 17 edges

## Surprising Connections (you probably didn't know these)
- `Shortcuts` --references--> `A`  [INFERRED]
  README.md → web/src/pages/Insights.tsx
- `tokenClient()` --calls--> `Client`  [EXTRACTED]
  test/mcp.test.js → test/helpers.js
- `Tokens()` --calls--> `agentPrompt()`  [EXTRACTED]
  web/src/pages/Account.tsx → web/src/agentPrompt.ts
- `Security()` --calls--> `deviceName()`  [EXTRACTED]
  web/src/pages/Account.tsx → web/src/api.ts
- `Sidebar()` --calls--> `Avatar()`  [EXTRACTED]
  web/src/App.tsx → web/src/components/Avatar.tsx

## Import Cycles
- 2-file cycle: `web/src/App.tsx -> web/src/pages/Auth.tsx -> web/src/App.tsx`
- 2-file cycle: `web/src/App.tsx -> web/src/pages/Admin.tsx -> web/src/App.tsx`
- 2-file cycle: `web/src/App.tsx -> web/src/pages/Account.tsx -> web/src/App.tsx`
- 3-file cycle: `web/src/App.tsx -> web/src/pages/Account.tsx -> web/src/pages/Auth.tsx -> web/src/App.tsx`
- 3-file cycle: `web/src/App.tsx -> web/src/pages/Admin.tsx -> web/src/pages/Auth.tsx -> web/src/App.tsx`
- 3-file cycle: `web/src/App.tsx -> web/src/pages/Account.tsx -> web/src/pages/Reminders.tsx -> web/src/App.tsx`

## Communities (39 total, 4 thin omitted)

### Community 0 - "Account.tsx"
Cohesion: 0.15
Nodes (39): react-router-dom, timeAgo(), useSession(), Avatar(), HUES, IconCheck(), IconCopy(), IconEye() (+31 more)

### Community 1 - "App.tsx"
Cohesion: 0.12
Nodes (47): displayName(), Me, App(), CommandPalette(), Logo(), LogoMark(), SessionCtx, Shell() (+39 more)

### Community 2 - "mcp.js"
Cohesion: 0.06
Nodes (45): clozeNumbers(), createClozeNote(), createNote(), fraction(), NOTE_KINDS, occlusionNumbers(), parseOcclusion(), prepare() (+37 more)

### Community 3 - "export.js"
Cohesion: 0.07
Nodes (35): dependencies, adm-zip@^0.6.1, cookie-parser@^1.4.7, express@^4.22.3, fzstd@^0.1.1, marked@^18.3.0, multer@^2.5.0, @open-spaced-repetition/binding@^0.6.2 (+27 more)

### Community 4 - "Insights.tsx"
Cohesion: 0.14
Nodes (25): ReviewLog, analyse(), Bars(), counted(), dayKey(), fmtDate(), fmtMin(), hourLabel() (+17 more)

### Community 5 - "index.js"
Cohesion: 0.07
Nodes (21): account, admin, AGENT_ROUTES, app, deckParam(), __dirname, dist, download() (+13 more)

### Community 6 - "web/package.json"
Cohesion: 0.06
Nodes (40): canvas-confetti, dompurify, motion, oxlint, @simplewebauthn/browser, @types/canvas-confetti, @types/node, @types/react (+32 more)

### Community 7 - "apkg.js"
Cohesion: 0.05
Nodes (50): better-sqlite3@^13.2.0, better-sqlite3, icon(), mark(), OUT, pngs, tmp, importApkg() (+42 more)

### Community 8 - "helpers.js"
Cohesion: 0.13
Nodes (10): claim(), Client, freePort(), invitePerson(), ROOT, startServer(), rpc(), tokenClient() (+2 more)

### Community 9 - "test"
Cohesion: 0.06
Nodes (38): run, POSTGRES_DB, POSTGRES_PASSWORD, TEST_DATABASE_URL, jobs, test, web, db (+30 more)

### Community 10 - "oauth.js"
Cohesion: 0.12
Nodes (27): cookieSecure(), freeUsername(), getSetting(), hasLegacyPassword(), openSignup(), secretKey(), sign(), unsign() (+19 more)

### Community 11 - "now"
Cohesion: 0.35
Nodes (12): createApiToken(), createInvite(), createSession(), inviteByToken(), liveLink(), mintLink(), now(), randomToken() (+4 more)

### Community 12 - "Deck.tsx"
Cohesion: 0.17
Nodes (23): clozeNumbers(), clozePlain(), nextClozeNumber(), wrapSelection(), Modal(), folderOptions(), folderPath(), occlusionNumbers() (+15 more)

### Community 13 - "scheduler.js"
Cohesion: 0.06
Nodes (67): scheduleFromAnki(), jobs, jobStatus(), MIN_ITEMS, rescheduleAll(), reviewCsv(), startOptimize(), usableReviewCount() (+59 more)

### Community 14 - "Home.tsx"
Cohesion: 0.17
Nodes (23): Counts, fmtDuration(), Folder, Stats, Forecast(), Heatmap(), IconFlame(), IconFolder() (+15 more)

### Community 15 - "CardContent.tsx"
Cohesion: 0.18
Nodes (15): CardKind, escapeHtml(), renderCloze(), CardContent(), Props, PURIFY, renderMarkdown(), ShadowHtml() (+7 more)

### Community 16 - "Accounts and sign-in"
Cohesion: 0.09
Nodes (20): For AI agents (API), Recall deck JSON, Connect, MCP server, Tools, What a token can and can't do, Accounts and sign-in, Backups (+12 more)

### Community 17 - "api.ts"
Cohesion: 0.10
Nodes (21): AdminUser, api, ApiToken, Card, Device, deviceName(), Identity, Invite (+13 more)

### Community 18 - "compilerOptions"
Cohesion: 0.10
Nodes (19): compilerOptions, allowArbitraryExtensions, allowImportingTsExtensions, erasableSyntaxOnly, jsx, lib, module, moduleDetection (+11 more)

### Community 19 - "recall"
Cohesion: 0.11
Nodes (18): DATABASE_URL, DESIRED_RETENTION, PUBLIC_URL, SLACK_BOT_TOKEN, TRUST_PROXY, TZ, build, container_name (+10 more)

### Community 20 - "compilerOptions"
Cohesion: 0.12
Nodes (16): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, noEmit, noFallthroughCasesInSwitch (+8 more)

### Community 21 - "theme.ts"
Cohesion: 0.17
Nodes (20): ThemeSwitch(), IconMonitor(), IconMoon(), IconSun(), Appearance(), Accent, accent, ACCENTS (+12 more)

### Community 22 - "Study.tsx"
Cohesion: 0.23
Nodes (15): fmtInterval(), IconFlag(), IconRedo(), IconUndo(), useToast(), describeCustomStudy(), CountChips(), EXIT (+7 more)

### Community 23 - "react"
Cohesion: 0.21
Nodes (11): react, react-dom, agentPrompt(), IconImport(), Props, useCopy(), AnkiResult, ApiAccess() (+3 more)

### Community 24 - "export.js"
Cohesion: 0.28
Nodes (14): ankiSchedule(), checksum(), exportAccount(), exportApkg(), writeCard(), exportJson(), folderPaths(), guid() (+6 more)

### Community 25 - "recall.sh"
Cohesion: 0.54
Nodes (7): build(), die(), find_data_volumes(), run(), say(), recall.sh script, volume_has_cards()

### Community 26 - "auth.js"
Cohesion: 0.10
Nodes (28): announceClaimLink(), checkHash(), claimLinkValid(), deleteApiToken(), endSession(), findUserByLogin(), listApiTokens(), listPasskeys() (+20 more)

### Community 27 - "CustomStudy.tsx"
Cohesion: 0.48
Nodes (5): CustomStudy(), MODES, CustomStudyQuery, customStudyQuery(), StudyMode

### Community 28 - ".oxlintrc.json"
Cohesion: 0.33
Nodes (5): plugins, rules, react/only-export-components, react/rules-of-hooks, $schema

### Community 29 - "recents.ts"
Cohesion: 0.60
Nodes (4): Deck, markDeckOpened(), opened(), recentDecks()

### Community 30 - "React + TypeScript + Vite"
Cohesion: 0.50
Nodes (3): Expanding the Oxlint configuration, React Compiler, React + TypeScript + Vite

### Community 31 - "userError"
Cohesion: 0.26
Nodes (14): claimInstance(), createUser(), deleteSettings(), getUser(), hashPassword(), register(), removePasskey(), removePassword() (+6 more)

### Community 32 - "mcpAuth.js"
Cohesion: 0.26
Nodes (12): RFC-7591, approve(), checkAuthorizeRequest(), codes, denyUrl(), getClient(), now(), oauthError() (+4 more)

### Community 35 - "ask.ts"
Cohesion: 0.36
Nodes (8): answer(), Ask, current(), emit(), listeners, Pending, subscribe(), ConfirmHost()

### Community 36 - "Occlusion.tsx"
Cohesion: 0.36
Nodes (7): IconTrash(), Draft, OcclusionEditor(), OcclusionView(), pct(), Mask, Occlusion

## Knowledge Gaps
- **1 isolated node(s):** `RFC-7591`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 247 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `react` to `Account.tsx`, `App.tsx`, `ask.ts`, `Occlusion.tsx`, `Insights.tsx`, `web/package.json`, `Deck.tsx`, `Home.tsx`, `CardContent.tsx`, `api.ts`, `theme.ts`, `Study.tsx`, `CustomStudy.tsx`?**
  _High betweenness centrality (0.132) - this node is a cross-community bridge._
- **What connects `RFC-7591` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `App.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.1223529411764706 - nodes in this community are weakly interconnected._
- **Why does `A` connect `Accounts and sign-in` to `Insights.tsx`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Should `mcp.js` be split into smaller, more focused modules?**
  _Cohesion score 0.062409288824383166 - nodes in this community are weakly interconnected._
- **Should `export.js` be split into smaller, more focused modules?**
  _Cohesion score 0.07142857142857142 - nodes in this community are weakly interconnected._
- **Should `Insights.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.13538461538461538 - nodes in this community are weakly interconnected._