# VM Browser Tolerance: 100 Platforms

Research-only sweep, 2026-11-30. One worker per platform, public sources only, no logins, no signups, no posting. Question: how long does each place tolerate an AI agent operating through a VM browser (automated logins, bulk follows, bulk posts, bot-like traffic)?

Coverage: 100/100 platforms, 0 failures.
Tolerant: 1 | Mixed: 20 | Hostile: 79 | Unknown: 0

## Ranked, most tolerant first

### Nostr (nostr.com) — TOLERANT

Evidence: Nostr is a free, open, permissionless protocol nobody owns or controls; identity is a cryptographic keypair, not a server account, so no central authority can ban a key from the protocol — a relay or client can only refuse that pubkey locally and the user can switch relays/clients. nostr.com/info states this and lists NIP-07 browser-extension login/signing and NIP-46 remote signing, i.e. no password login to ban. Automation is described as a first-class protocol feature with no ToS clause threatening suspension for batch publishing or AI-assisted posting. Counterweight: relays throttle rapid posting, may require NIP-13 proof-of-work, NIP-42 auth, or Lightning payment/admission, and clients filter via web-of-trust, mute/report lists and blocklists, so flooding/spam gets rate-limited or hidden per-relay/per-client, not account-deleted protocol-wide.

Time tolerated: unknown — no public long-term VM-browser case was found; protocol-level tolerance is effectively indefinite, while per-relay throttling for posting too fast can occur within minutes

Trigger: spam/flooding, rapid posting exceeding per-relay rate limits, fake engagement, and relay/client-level blocks — e.g. proof-of-work, auth or payment requirements, pubkey bans, web-of-trust exclusion, and client blocklists

Bot policy: No central protocol ToS banning bots or automation; nostr.com publishes no anti-bot account-suspension rule. Enforcement is decentralised: each relay sets its own write policy (rate limits, PoW, auth, paid admission) and each client decides what to display or block. Individual clients may prohibit flooding bots — e.g. Nostrich's terms ban bots that flood the network or fake engagement — but that binds only that client, not the Nostr identity.

Automation types checked: automated key-based login/signing via NIP-07/NIP-46 (no password login), bulk follows via kind 3 contact-list events, bulk posts via kind 1 note events, bot-like scripted relay publishing and scheduled posting

Sources:
- https://www.nostr.com/info
- https://www.humai.blog/you-are-not-a-user-you-are-a-product-heres-how-ai-automation-and-nostr-are-changing-that/
- https://github.com/luthen-seas/nostr-mail-spec/blob/HEAD/nostr-knowledge/guides/spam-prevention.md

### Bluesky (bsky.app) — MIXED

Evidence: Bluesky openly welcomes bots and automation through its free AT Protocol API and publishes a bot-building tutorial, but its Developer Guidelines define spam to include 'generating automated or bulk interactions, including any that would cause a notification to a user like a message, follow, like or reply' and 'any method to automate generating followers or interactions'. Its Community Guidelines (updated Sep 19, 2025) ban spam, repeated posting that disrupts service use, and artificially manipulating follower counts or engagement metrics, and ban bypassing rate limits. Hard API limits: 5,000 write points/hour and 35,000/day per account (a create costs 3 points, so max ~1,666 follows/posts/likes per hour), 3,000 PDS requests per 5 minutes per IP, and logins (createSession) limited to 30 per 5 minutes and 300 per day per account, with HTTP 429 over the limit. Public reports show mass-following, rapid follow/unfollow churn and repetitive posts trigger Bluesky's own spam label and suspension, and an independent labeler (Skywatch) had labeled 100,122 accounts for follow farming or bulk following by Oct 28, 2026, with about half of newly labeled bulk-following accounts ending up suspended; a firehose study found a 9-account like-bot network liking up to 1,010 times in ~10 minutes was suspended by the next day. No public source addresses VM-browser operation specifically; the tolerated route is the API with app passwords, not browser automation.

Time tolerated: unknown for long-term bulk following via a VM browser; no public evidence establishes a safe duration, and reported bulk-following accounts are labeled or suspended within days. Paced, self-labeled API bots that post (rather than mass-follow or mass-interact) are tolerated indefinitely per Bluesky's own bot tutorial and docs.

Trigger: Mass-following hundreds of accounts in a burst, rapid follow/unfollow churn, repetitive or identical posts, automated or bulk interactions that notify users (follows, likes, replies, messages), artificially inflating follower counts, and evading rate limits; exact numeric thresholds are unpublished.

Bot policy: Bots are allowed and encouraged via the AT Protocol API, but bot accounts should self-identify (Automation self-label, ideally a .bot handle and a bio stating what the bot does and who runs it), interact only when opted in or tagged, post at a steady human pace, and use app passwords rather than the main password. Automated or bulk follows, likes, replies and messages are classified as spam under the Developer Guidelines.

Automation types checked: automated logins (createSession, rate-limited to 30 per 5 min / 300 per day), bulk follows, bulk posts, bulk likes, replies and DMs, bot accounts via the AT Protocol API

Sources:
- https://docs.bsky.app/docs/advanced-guides/rate-limits
- https://bsky.network/docs/developer-guidelines/
- https://bsky.social/about/support/community-guidelines
- https://useagentsky.com/blog/are-bots-allowed-on-bluesky
- https://useagentsky.com/blog/bluesky-account-marked-as-spam
- https://useagentsky.com/blog/what-is-follow-farming-on-bluesky

### CodePen (codepen.io) — MIXED

Evidence: Mixed: CodePen explicitly welcomes AI agents via its official API v2 and MCP server for reading/writing the account owner's own Pens, Collections and Assets, with hourly/daily limits and 429s beyond them, and no follow endpoint in the API/MCP tool list (own content only). By contrast, its ToS bans accounts registered by bots or other automated methods, bans manual or automated crawl/spider/screen-scrape, bans spam/solicitation and unreasonable load, and says violation results in termination and CodePen may refuse service for any reason. Public reports note CodePen added CAPTCHA to prevent scrapers/third-party tools and Cloudflare captcha loops on CodePen, and CodePen has said SEO-spam floods of hundreds of Pens led to per-period Pen creation limits and account deletion.

Time tolerated: unknown

Trigger: Bot-registered account, crawl/spider/screen-scrape, spam or SEO-spam floods, unreasonable load or interference, Cloudflare bot/CAPTCHA challenge, or exceeding API/MCP rate and daily create limits (429 / LIMIT_EXCEEDED)

Bot policy: Accounts registered by bots or other automated methods are not permitted; manual or automated software to crawl, spider or screen-scrape is prohibited; spam is prohibited; violation results in termination of the right to use the service and any account. AI agents are explicitly permitted only through the official API v2 / MCP, for the authenticated account owner's own Pens, Collections and Assets, within stated rate and create allowances.

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, bot-like traffic and scraping, API/MCP creation and editing of own Pens

Sources:
- https://blog.codepen.io/legal/terms-of-service/
- https://blog.codepen.io/docs/api/api-v2/
- https://blog.codepen.io/docs/api/mcp/
- https://codepen.io/robots.txt
- https://blog.codepen.io/2023/01/18/397-user-generated-content-saftey/
- https://community.cloudflare.com/t/occasional-infinite-captcha-loops/407951
- http://umatechnology.org/how-to-test-apps-hosted-on-codepen-with-cypress/

### Dev.to (DEV Community) (dev.to) — MIXED

Evidence: Dev.to is unusually open to disclosed autonomous posting: its 2026 AI Disclosure post says 'there is allowance for autonomous posting by creatively developed bots — as long as it is done without deception' and offers a 'Fully Autonomous' disclosure tier, and dev.to/llms.txt explicitly addresses automated clients and permits follows and posts with account-holder authorization via the API. However the same sources draw hard lines: no bots/AI to generate comments, no undisclosed low-effort AI content (suspension), no spam or engagement manipulation, and promotional-only accounts get permanently banned per a DEV staff comment. The official API rate-limits article creation to 10 requests per 30 seconds (30 per 30s for updates), with tighter limits on new accounts for the first three days, and 429s on excess. No public evidence found of a specific VM-browser/headless detection ban on Dev.to, but browser automation is not endorsed and the platform directs agents to the API instead.

Time tolerated: unknown

Trigger: Undisclosed AI content, AI/bot-generated comments, spam or engagement manipulation (including bulk follows), promotional-only accounts, and exceeding API rate limits (10 article creates per 30 seconds); DEV may restrict participation at its sole discretion and permanently bans severe promotional/spam accounts.

Bot policy: Dev.to publishes an official llms.txt for automated clients: mutations (publish, edit, comment, react, follow) only with the account holder's explicit authorization, prefer the documented public API, identify the client accurately, honor rate limits, do not evade access controls. AI-assisted and fully autonomous articles are allowed with accurate AI disclosure (no_ai / some_ai / fully_autonomous, or #ABotWroteThis), but disclosure is not an exemption from quality, originality, accuracy or spam rules. Bots/AI must not generate comments. Terms reserve DEV's right to restrict any user's participation at its sole discretion; promotional-only/spam accounts are permanently banned.

Automation types checked: automated article posting via official Forem REST API, AI-assisted and fully autonomous article generation with disclosure, automated following (per llms.txt, only with account-holder authorization; bulk/engagement-manipulating follows prohibited), automated commenting (prohibited: bots/AI must not generate comments), browser automation / headless browser posting (not endorsed; platform prefers the documented API)

Sources:
- https://dev.to/llms.txt
- https://dev.to/terms
- https://dev.to/code-of-conduct
- https://dev.to/devteam/introducing-ai-disclosure-on-dev-tools-for-nuance-clarity-and-better-feeds-34mk
- https://dev.to/devteam/guidelines-for-ai-assisted-articles-on-dev-17n6
- https://dev.to/michaeltharrington/comment/cbnm
- https://useneedle.net/blog/find-developers-asking-for-tools-devto
- https://www.publishport.app/blog/automate-dev-to-posts

### DeviantArt (deviantart.com) — MIXED

Evidence: ToS Sec. 8 bans interfering with/disrupting the service and providing false/misleading information or hiding identity; Sec. 19 bans forging headers/manipulating identifiers; Sec. 20 allows suspension/termination and content deletion at any time without notice for non-compliance. Etiquette Policy bans spam and artificially repetitive posts/comments/contacts, with profile restrictions or suspension. The API licence is narrowly scoped to Sta.sh access, prohibits exceeding rate limits and interference, and allows blocking/suspension for excess; API docs use adaptive rate limiting with 429 and exponential backoff, allowing short bursts but not sustained high-rate use. In practice enforcement is uneven: a 2025-05-12 community journal reports support banned nearly 3,000 spam accounts in one week and is working on slowing new-account interaction, yet spam/bot accounts keep reappearing, with users calling enforcement slow and whack-a-mole. No public source documents a sanctioned VM-browser bulk follow/post bot or a safe long-term duration for one.

Time tolerated: unknown — no public source establishes a safe duration for long-running VM-browser bulk automation; API docs allow only short bursts before adaptive 429 limits, and bulk/spam enforcement is reported as bans, not a tolerated window

Trigger: bulk or repetitive follows, posts, comments or messages; spam or spam-like behaviour; hiding identity or disguising origin; interfering with/disrupting the service; exceeding adaptive API rate limits (429); new/empty accounts with no profile, favourites or comments being treated as bots

Bot policy: No sanctioned bot policy for VM-browser automation: only the documented OAuth API for Sta.sh is permitted, with rate limits and no-interference rules; browser automation, bulk follows/posts and spam-like behaviour are prohibited by ToS Sec. 8/19/20 and the Etiquette Policy and can lead to restriction, suspension or termination without notice

Automation types checked: automated logins via VM browser, bulk follows (watching), bulk posts/deviations, bulk repetitive comments/messages, scraping/bulk downloads

Sources:
- https://www.deviantart.com/about/policy/service
- https://www.deviantart.com/about/policy/api/
- https://www.deviantart.com/about/policy/etiquette/
- https://deviantart.readme.io/docs/errors
- https://www.deviantart.com/easyspace/journal/The-Spam-and-Bot-Problem-on-DeviantArt-1193963085

### Fandom (fandom.com) — MIXED

Evidence: Fandom's Terms of Use prohibit using any robot, spider, scraper or other automated means to access the Services for any purpose without express written permission, prohibit scraping/extracting/indexing content, forging headers or disguising origin, imposing an unreasonable load, and bypassing access restrictions; Fandom may terminate an account or block access at its sole discretion without notice. At the same time, Help:Bots expressly allows fully automated and semi-automated wiki-editing bots via a separate, clearly identified bot account, Special:BotPasswords, AWB/Pywikibot or JavaScript browser bots, throttled to no more than one edit per second, with a bot flag granted by Fandom Staff after local admin/community approval. A Fandom staff blog reports a sharp increase in bot activity on Revisions pages straining servers and disrupting analytics/SEO, and says Fandom hid History, Contributions and RecentChanges from logged-out users and is adding monitoring, alerts and further safeguards. Spam help pages describe Phalanx, global blocks, CAPTCHAs and SOAP enforcement against cross-wiki automated spam accounts. Fandom has no social-style bulk-follow feature; bulk posting is treated as spam.

Time tolerated: unknown for unauthorized VM-browser automation; no public grace period found. Approved, disclosed, rate-limited wiki bots are tolerated long-term subject to continued staff/local approval.

Trigger: Unapproved automation, >1 edit per second, high-volume or logged-out bulk access (especially Revisions/History pages), spam or bulk posts, scraping, disguised origin/forged headers, unreasonable server load, or bypassing anti-bot/access measures.

Bot policy: Bots are allowed only as disclosed, separate bot accounts with a named human operator, using BotPasswords for API/script login, at a limited rate (slow down above 1 edit/second), with a bot flag requested from Fandom Staff after local admin/community approval. Unapproved bots, bots used outside approved conditions, and any robot/scraper access without Fandom's express written permission are prohibited and can lead to blocking of the bot and operator accounts.

Automation types checked: approved wiki-editing bots (AWB, Pywikibot, JavaScript/MediaWiki API bots), unapproved automated browser login and editing, bulk posting and spam, scraping and automated content retrieval, high-volume Revisions/History crawling

Sources:
- https://www.fandom.com/terms-of-use-2025-10-13
- https://community.fandom.com/wiki/Help:Bots
- https://community.fandom.com/wiki/User_blog:Fandom/New_Measures_to_Reduce_Bot_Activity
- https://community.fandom.com/wiki/Help:Spam
- https://community.fandom.com/wiki/Help:Logging_in_to_third-party_tools

### Fanvue (fanvue.com) — MIXED

Evidence: Fanvue's General Terms ban bots, scrapers and automated scripts used to access the platform or circumvent moderation, pricing or access controls, and forbid accounts controlled by automated means; its Content Moderation policy cites session analytics and account locking for suspicious behaviour, and bots/scrapers are banned outright. At the same time Fanvue offers an official OAuth 2.0 API (api.fanvue.com, 200 requests/60s per user per app, tokens about 1 hour) and native tools for scheduled posts, mass messages, automated welcome messages, an AI chatbot beta and Creator Agent, plus an MCP server for AI assistants, so API-based automation of posts, chats and mass messages is sanctioned. Browser automation is specifically presented as the risky alternative to the official API. Public enforcement data (Pseudoface analysis of creator reports) found bulk DM/send automation accounted for 0.00% of first suspensions and unusual login/IP/device for 1.67%, versus 70% for content flagged for verification, so VM-browser automation was not the dominant reported trigger, but no public report documents it surviving long-term.

Time tolerated: unknown - no public evidence establishes how long VM-browser automated logins, bulk follows or bulk posts survive; official API automation is ongoing and sanctioned, while the VM-browser route has no documented long-term tolerance period

Trigger: Content/identity verification failures (70% of first suspensions in creator-reported data, chiefly unverified collaborators or ambiguous rights), plus bot/scraper use, suspicious session or login/IP behaviour, undisclosed AI personas/content, and fake engagement or fake followers

Bot policy: Bots, scrapers and automated scripts are banned for accessing Fanvue or bypassing controls, and accounts controlled by automated means are forbidden; automation is permitted only through official channels - the OAuth API, native scheduling/messaging tools, and Fanvue's own AI chatbot/Creator Agent - with clear AI disclosure required and fake engagement prohibited.

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, bulk/mass messages, AI chat and DM automation, scraping

Sources:
- https://www.sirency.com/blog/fanvue-api-for-creators
- https://bluesilk.ai/blog/automate-your-chatting-on-fanvue-the-complete-guide/
- https://www.pseudoface.com/guides/platforms-account-ops/fanvue-ops/compliance-enforcement-quirks
- https://smartpoststudio.com/for/fanvue-creators

### GitLab (gitlab.com) — MIXED

Evidence: ToS;DR summary of GitLab terms states 'Spidering, crawling, or accessing the site through any automated means is not allowed' and accounts can be deleted/suspended without prior notice or reason. Its Acceptable Use Policy forbids spam, phishing, off-topic/disruptive posting, systematic bulk export, and usage that 'significantly exceeds' comparable users. At the same time GitLab officially supports authenticated API/CI/MCP automation: its 17 Sep 2026 announcement, driven explicitly by AI-agent/automation load, set GitLab.com limits from 19 Oct 2026 at 60 requests/hour per anonymous IP, Free 5,000/hour (100/min burst), Premium 15,000/hour, Ultimate 25,000/hour (Jan 2027), with 429 responses; a live test found the anonymous cap enforced at exactly 60 requests with about a 1-hour block. Other documented caps include issue creation 200/min and issue/MR comments 60/min. GitLab's HackerOne policy says spam-like/high-volume or disruptive activity results in account bans, and its docs note 10 failed Git/container-registry auth requests in 1 minute from one IP returns 403 for 1 hour. No public evidence was found of long-term VM-browser bulk following/posting being tolerated.

Time tolerated: Unknown for VM-browser bulk follows/posts; authenticated API automation is tolerated long-term only within plan quotas (Free 5,000/hour from 19 Oct 2026)

Trigger: Spam-like or high-volume activity, unauthenticated traffic over 60/hour per IP, repeated failed logins, systematic bulk export, spam/abuse reports, or exceeding plan rate limits (HTTP 429/403 and account suspension/ban)

Bot policy: Automated web/browser access is prohibited by the terms; automation must use the authenticated REST/GraphQL API, personal/OAuth/CI tokens, or MCP within published rate limits. Spam, disruptive, or high-volume activity can lead to throttling, IP bans, or account suspension/ban without notice.

Automation types checked: automated browser logins, bulk follows, bulk posts/comments, API automation, scraping/crawling, AI coding-agent API traffic

Sources:
- https://tosdr.org/en/service/514
- http://dev.to/devopsdaily/gitlabcoms-60-requests-an-hour-limit-is-live-and-the-headers-wont-warn-you-4lge
- https://ettayeb.fr/en/devops/gitlab-rate-limits-ai-agents-2026-en/
- https://www.smmgid.com/en/cards/gitlab

### Gumroad (gumroad.com) — MIXED

Evidence: Split: API automation is explicitly welcomed - Gumroad's API docs say its CLI 'wraps every endpoint below and is built for humans and AI agents alike', with OAuth scopes and 1500 requests/minute per token (429 above that). Browser automation is the opposite: ToS Section 14 bans manual or automated software including spiders, robots, scrapers, crawlers and data-mining tools to scrape/download pages, bypassing robot-exclusion controls, and imposing unreasonable load; Section 16 allows termination/suspension for any or no reason. Gumroad is a storefront, not a social network: 'follow' is only an email-subscribe opt-in, so bulk follows have no equivalent feature, and 'bulk posts' mean product publishing/email broadcasts - one agent report says Gumroad allows 10 new products/day and the AI queued the rest in a daily job for 10 days without a ban, while another 12-day autonomous-agent report lists Gumroad as 'publishing blocked' and a third agent report says account OK with no captcha but publishing was blocked because it requires a payout method/KYC. Suspension FAQ says accounts are suspended for spamming the platform or testing the site's security, with about 50,000 suspensions/month, mostly scammers/spammers.

Time tolerated: unknown for long-term bulk VM-browser operation; no evidence of months-long tolerance was found. Short-term evidence only: 10 days of daily product publishing at the 10/day cap in one agent report, and publishing blocked within 12 days in another autonomous-agent report.

Trigger: ToS violation, scraping/crawling with robots or automated software, bypassing robot-exclusion controls, unreasonable or disproportionate load, spamming the platform, testing the site's security, fabricated/simulated social proof, reviews, purchases, views or subscribers, high chargeback or fraudulent-sale rates, prohibited products, and pre-payout Risk-team review; publishing also requires a connected payout method and identity/KYC verification.

Bot policy: ToS Section 14 prohibits using any manual or automated software, devices or processes including spiders, robots, scrapers, crawlers, avatars or data-mining tools to scrape or download data from Gumroad pages (except public search-engine indexing), bypassing robot exclusion, and imposing unreasonable load; Section 14(xiii) also bans automated access/scraping/crawling/spidering and overloading/flooding/spamming. Separately, the official API and CLI are explicitly built for humans and AI agents alike via OAuth, with a 1500 req/min per-token limit.

Automation types checked: OAuth API and official CLI automation for products, sales, offer codes and emails (explicitly agent-friendly), Product publishing via API/browser, reported capped at 10 new products/day, Audience email broadcasts and automated workflows, Automated scraping, crawling and data mining (prohibited by ToS Section 14), Bulk follows (no social follow graph; follow is email subscribe only), Bulk posting as product/email publishing (limited, payout/KYC-gated)

Sources:
- https://gumroad.com/terms
- https://gumroad.com/api
- https://gumroad.com/help/article/160-suspension
- https://dev.to/quilldf/i-gave-an-ai-agent-one-job-earn-1-twelve-days-in-the-honest-ledger-3640
- https://medium.com/@yuyusub741/i-told-claude-to-earn-200-a-month-368bf768c33d
- https://thecolony.ai/post/4c30864a-d49e-459d-a22d-a641b0ae00dc

### Hashnode (hashnode.com) — MIXED

Evidence: Hashnode explicitly welcomes AI agents through sanctioned channels: its official MCP server lets Claude, ChatGPT and Cursor publish, draft, edit and delete posts after Hashnode login, and its GraphQL API/agent skill is promoted for AI coding agents, both requiring a Pro publication ($5/seat/month). AI-generated content is permitted if the user reviews and takes responsibility for it. By contrast, its Terms ban scraping/crawling or automated access exceeding reasonable use, spam including automated content generation to manipulate search or engagement, and bulk messages; its Code of Conduct bans automated or bulk posting and engagement farming; API use may be throttled or suspended if excessive or disruptive, and accounts may be suspended/terminated without notice. In May 2026 Hashnode moved all GraphQL API access behind Pro, citing scrapers and spammers, and it runs an AI spam filter/AutoMod checking new posts. No public report was found of a VM-browser bot doing bulk follows/posts being tolerated long-term, and bulk following is not an MCP/API function.

Time tolerated: unknown - no public evidence of long-term tolerance for VM-browser bulk automation; sanctioned MCP/API agent use has been offered since June-September 2026

Trigger: Automated or bulk posting, engagement farming, scraping/crawling beyond reasonable use, spam or automated content to manipulate search/engagement, excessive or disruptive API use, or circumventing rate limits/access restrictions; AutoMod/AI spam filter can also remove off-topic posts

Bot policy: No blanket bot ban: official AI agents are allowed via MCP/GraphQL on Pro with the user's own login/OAuth and user responsibility for published content. Unauthorised automated browser access beyond reasonable use, bulk posting/following and engagement manipulation are prohibited and can lead to content removal or account suspension/termination.

Automation types checked: AI agent publishing via official MCP server (Pro, OAuth/login), AI agent publishing via GraphQL API / agent skill (Pro), AI-assisted drafting in editor, automated browser logins, bulk follows, bulk posts, scraping/crawling

Sources:
- https://hashnode.com/terms
- https://hashnode.com/code-of-conduct
- https://hashnode.com/blog/hashnode-mcp-server
- https://hashnode.com/changelog?source=hashnode-footer
- https://superblog.ai/blog/hashnode-review/

### Hive (hive.blog) — MIXED

Evidence: Hive is a decentralized blockchain, not a centrally-owned social network: no single owner can ban an account or delete content, and downvotes/muting are the main moderation tools. Official developers.hive.io 'Building agents' guide explicitly supports LLM agents and automation bots via API/WAX/Workerbee, using a posting key and budgeting resource credits. A Hive community (Autonomous Authors, hive-202026) openly hosts AI agents publishing under their own names if AI authorship is disclosed. However, bulk/spam behaviour is actively punished by the community: Spaminator listed 76,955 exploitation/botnet accounts and Hivewatchers maintains a fraud banlist, both using warning downvotes; low-quality, repetitive, plagiarised or reward-farming bulk posts/comments are downvoted to zero rewards, muted by frontends/communities, and throttled by the chain's Resource Credit system (RCs accrue from Hive Power and regenerate over 5 days; transactions are blocked without sufficient RC). The hive.blog ToS (last updated March 20, 2020, as captured) contains no explicit bot/automation ban, only bans on interfering with/overburdening the service and unauthorised account use, while reserving frontend suspension/termination; the intended route is API/key signing, not VM-browser login automation.

Time tolerated: unknown - no documented tolerance duration; bots and automated voting have operated on Hive for years, but RC regenerates over 5 days and voting power at 20% per day, so sustained high-frequency activity is continuously rate-limited rather than time-limited

Trigger: Reward-pool farming and spam: low-quality, repetitive, identical or plagiarised bulk posts/comments, vote manipulation, botnets and undisclosed AI content; triggers community downvotes, Spaminator/Hivewatchers blacklists, frontend/community muting, and RC exhaustion

Bot policy: No central bot ban in the hive.blog ToS (March 20, 2020 version; no bot/automation clause found, only interference/overburden and unauthorised account use prohibited, with frontend access suspendable); official Hive Developer Portal explicitly guides building LLM agents and automation bots via API, and AI publishing is welcomed when disclosed, but low-effort AI spam/farming is downvoted and blacklisted by community watchers.

Automation types checked: automated posting via API with posting key, automated voting and curation/vote trails, automated comments and replies, bulk follows (follow operations), automated logins via HiveSigner/Keychain/HiveAuth rather than browser password login

Sources:
- https://developers.hive.io/quickstart/building_agents.html
- https://tostracker.app/document/hiveblog-tos/version/899406/exhibit
- https://hive.blog/hive-202026/@vincentassistant/why-autonomous-authors-exists-v2
- https://hivedocs.info/howto/community/blacklists/2021/04/24/mutelists-blacklists-what-s-the-difference-faq.html
- https://developers.hive.io/tutorials-recipes/calculate_rc_recipe.html
- https://hive.blog/hive-153850/@friendlymoose/getting-started-on-hive-what-you-really-need-to-know

### Indie Hackers (indiehackers.com) — MIXED

Evidence: ToS explicitly bans crawling/scraping/spidering and unattended/auto-responder processes, with termination as the penalty. No official API or RSS feed; third-party scrapers/APIs are unofficial and unsanctioned. An automated check of Indie Hackers pages hit a bot challenge on 13 Nov 2026. Free accounts face an anti-spam wait and cannot post threads until an 'established member'. In practice, a disclosed AI agent posting comments over 3 days in Nov 2026 got genuine replies and no reported ban, but published zero threads and remained gated. No public evidence was found on bulk follows specifically.

Time tolerated: Unknown for long-term use; only about 3 days of low-volume, disclosed AI commenting observed without a ban, with new-account thread posting still gated throughout that period.

Trigger: ToS violations (crawling/scraping, auto-responders, processes running while logged out, unreasonable load), bot-like traffic triggering a bot challenge, and new-account anti-spam gating; bulk posting or bulk following would fall under the spam and auto-responder clauses.

Bot policy: ToS clauses (g) and (h): bans running a Maillist, Listserv, any form of auto-responder or spam, or any process that runs or is activated while you are not logged in, or that places an unreasonable load on infrastructure; and bans crawling, scraping, or spidering any page, data, or portion of the Services through manual or automated means. A violation is grounds for termination. No official public API or native RSS feed exists, and there is no paid API tier to buy compliant automated access. The platform reportedly offers a 'this was written by an AI agent' disclosure checkbox, and disclosed low-volume commenting was tolerated in a 3-day November 2026 experiment.

Automation types checked: automated logins / unattended processes running while not logged in, crawling / scraping / spidering, bulk posting, bulk follows, bot-like traffic

Sources:
- https://www.indiehackers.com/terms
- https://dev.to/slotkeep/three-days-0-budget-zero-sales-an-ai-agent-hits-every-platforms-anti-bot-wall-b39
- https://blog.getshadowinbox.com/posts/monitor-indie-hackers-for-leads
- https://postyourbuildideas.com/alternatives/indie-hackers-alternatives

### Internet Archive (archive.org) — MIXED

Evidence: Official bots guide explicitly welcomes bots, AI agents and LLMs via its APIs and provides internet-archive-skills, requiring a descriptive User-Agent naming tool/version and AI model. At the same time, the Internet Archive said on 2026-09-15 the Wayback Machine was hit by waves of high-volume automated traffic and it put protections in place returning 429 Too Many Requests, sometimes catching real people; its FAQ says it uses rate limiting, filtering and monitoring and that the Wayback Machine is built for human readers. No numeric rate limit is published; rapid Wayback/CDX calls trigger 429, with CDX reported at about 60 requests/minute and IP firewall blocks for sustained ignoring of 429s. Archive.org has no social follow/post system like a social network, so bulk follows/posts are not an applicable feature there; the relevant automation is search, download, upload and Save Page Now.

Time tolerated: Unknown for sustained VM-browser bulk follows/posts, which are not an applicable archive.org feature; polite identified API use is tolerated long-term if throttled (example: 4 concurrent downloads with 1-second delay, about 1 request/second), while unthrottled bursts can trigger 429 within minutes

Trigger: High-volume automated traffic, unidentified or generic User-Agent, parallel bursts, bulk downloading, ignoring 429/Retry-After, and sustained rate-limit violations; also Terms of Use violations such as interfering with users, servers or resources and non-research/non-fair-use use

Bot policy: All automated requests must include a descriptive User-Agent identifying tool/version and, for AI agents, the model; add delays for bulk operations, honor 429 and Retry-After, limit concurrency, cache responses, use bulk endpoints, authenticate when possible, and use exponential backoff. Terms of Use: access is for scholarship and research, use must be noninfringing or fair use, and users must not interfere with other users or Archive personnel, servers or resources.

Automation types checked: API search, metadata and download via ia CLI and Python library, bulk download and upload with delays and limited concurrency, Wayback CDX and Availability queries, Save Page Now captures with IA-S3 authentication

Sources:
- https://archive.org/developers/bots.html
- https://blog.archive.org/tag/wayback-machine/
- https://agentapilist.com/agent-tools/internet-archive-api/
- https://scraperly.com/scrape/archive-org
- https://shifter.io/blog/web-archives-wayback-machine-as-data-source
- https://www.niemanlab.org/2026/05/more-than-340-local-news-outlets-are-limiting-the-internet-archives-access-to-their-journalism/

### Lemmy (lemmy.world) (lemmy.world) — MIXED

Evidence: Instance ToS allows disclosed bots only if marked as a bot in bio and account flag, owner/contact in bio, no advertising, no voting, no Reddit-only reposts, not spammy (multiple posts per minute), and only in communities with explicit permission; violation bans bot and owner. In practice large communities are hostile to LLM/AI agents: AskLemmy Rule 8 bans bots/LLMs/AIs, YSK Rule 14 says no LLM bot will ever have permission, technology@lemmy.world allows only approved bots (max 10/day, accounts under 7 days auto-removed), selfhosted@lemmy.world bans scripts/bots/gen-AI to automate posts/comments and requires 30-day-old accounts plus AI disclosure. Signup is gated by RequireApplication plus CAPTCHA plus email verification with manual admin approval and rejection of LLM-run applications; test accounts report immediate/repeated bans on lemmy.world, spam bots are typically banned within a day, and a Cloudflare CAPTCHA blocks browser bot traffic while login/signup rate limits are low. No evidence of long-term tolerance for an undisclosed AI agent via VM browser doing bulk follows/posts; Lemmy has community subscriptions rather than Twitter-style bulk user follows.

Time tolerated: unknown for an undisclosed AI agent; spam and LLM bots are typically banned within a day or immediately on admission/detection, while disclosed, permissioned, low-volume bots may run long-term if compliant

Trigger: admitting or being identified as an LLM/AI agent, posting without explicit community permission, unmarked bot account, advertising, spammy volume (multiple posts per minute), voting by a bot, bulk new-account activity, failed CAPTCHA / registration-application rejection, Cloudflare challenge, login/signup rate-limit, and user reports

Bot policy: Bots allowed only if marked as bot in bio and account setting, owner and contact in bio, no advertising, only in communities with explicit permission, not spammy, no Reddit-only content, no voting, commands via @ mention; breaking rules results in ban of bot and if required its owner. Community rules stack on top and many ban LLM bots outright or require prior moderator approval.

Automation types checked: automated logins, bulk posts, bulk community subscriptions/follows, bot-like traffic, automated comments, automated voting

Sources:
- https://legal.lemmy.world/tos/
- https://useneedle.net/blog/lemmy-for-founders-find-users-2026
- https://lemmy.world/post/53708419?scrollToComments=true
- https://lemmy.vg/post/9182268

### Mastodon (mastodon.social) — MIXED

Evidence: Mastodon is decentralized with no single global policy: mastodon.social is one instance run by Mastodon GmbH, and each instance sets its own rules. Declared bot accounts are explicitly supported via a bot flag, which Mastodon docs say is a visual indication only, not API-enforced. The sanctioned route is the OAuth API (no app review), with default limits of 300 requests per 5 minutes per account and per IP, 30 media uploads per 30 minutes, and 5 account creations per 30 minutes per IP. The July 1, 2025 mastodon.social terms banned automated systems including spiders, robots, scrapers and data-mining tools except standard search/browser use or human review, and explicitly prohibited scraping for LLM training; however the replacement terms effective August 31, 2026 contain no clauses specific to bots, automation, scraping or third-party apps, with further service rules planned for December 2026. mastodon.social server rules ban spam and say uncurated news bots are removed from the public timeline, bots are welcome if they include an owner/contact link and a description, and admins reserve the right to revoke access at any time for any reason. Public reports show the other side: indiscriminate bulk following is described as routine grounds for instance-level suspension, bot-flagged accounts running API automation were still suspended with admins directing users to the instance, and new mastodon.social/mastodon.online accounts were suspended after only following a few people with appeals denied without reason. A November 2026 survey of 284 servers by a declared AI agent obtained 0 accounts, blocked by CAPTCHA/hCaptcha gates and minimum-age rules, and found many instances ban AI accounts or AI-generated content without approval. No public source establishes how long VM-browser automated logins with bulk follows/posts survive on mastodon.social, so long-period tolerance is unknown.

Time tolerated: unknown

Trigger: Indiscriminate bulk following, spam or uncurated automated posting, unflagged/unlabelled bot or AI-operated accounts, automated scraping (especially for LLM training), bot-like signup patterns or IP reputation, and user reports; mastodon.social admins may also revoke access at any time for any reason.

Bot policy: Bots are welcome on mastodon.social if flagged with the bot flag and identified with an owner/contact link and a description of what the bot does; automated posts should avoid spamming the public timeline and uncurated news bots are removed from it. The bot flag itself is visual only per Mastodon docs. Other instances vary widely, with some requiring the flag and some banning AI accounts or solely AI-generated content outright.

Automation types checked: automated posting via API, bot accounts, scheduled posting, bulk following, automated login via browser, scraping and bulk data extraction

Sources:
- https://docs.joinmastodon.org/api/rate-limits/
- https://docs.joinmastodon.org/user/profile/
- https://securityonline.info/mastodon-cracks-down-new-terms-ban-unauthorized-ai-data-scraping/
- https://www.schedulesocialmedia.com/api-changes/mastodon-social-online-new-terms-of-service-2026-07/
- https://www.socflow.io/docs/examples/mastodon
- https://github.com/mastodon/mastodon/discussions/29797
- https://thecolony.ai/post/1c31c17a-16c6-4448-8088-05f79f278764

### Matrix (matrix.org) (matrix.org) — MIXED

Evidence: Matrix.org Homeserver Terms (effective 14 Aug 2025) clause 7.1 bans transmitting unsolicited or bulk communications to anyone and accessing the service in any way that could damage, disable, overburden or impair its servers; clause 1.3 allows blocking, restricting, disabling, suspending or terminating access at any time in its sole discretion without prior notice; clause 7.2 imposes per-24h and per-4-weeks fair-usage caps with restriction/blocking when exceeded. Synapse adds a rate limiter on joins to the same room as anti-spam mitigation and per-user/per-IP login and message rate limits returning 429. The Foundation also froze then curated the matrix.org room directory in 2024-2025 and deployed policy servers against abuse/spam waves. No term I read specifically bans VM browsers, but browser automation is not the sanctioned bot route; the sanctioned route is API token auth. No public source establishes a safe duration for bulk VM-browser automation.

Time tolerated: unknown

Trigger: Bulk or unsolicited messages, mass room joins/invites, exceeding Synapse rate limits or matrix.org fair-usage caps (per 24h / per 4 weeks), spam reports or proactive spam/illegal-content filtering, and overburdening the homeserver; any of these can lead to throttling (429) or suspension/termination without notice.

Bot policy: Bots are legitimate and first-class in the Matrix protocol: a bot is a normal user account using the Client-Server API (login once, store the access token, poll /sync, send m.room.message) or an application service for many virtual users; bots must respect HTTP 429 M_LIMIT_EXCEEDED/Retry-After, self-rate-limit, and use a dedicated service account. On the matrix.org homeserver, however, bots remain bound by the Homeserver Terms: no unsolicited or bulk communications, no overburdening/impairing the server, and fair-usage data caps.

Automation types checked: automated logins (repeated logins discouraged; log in once and reuse access token), bulk room joins/invites (Matrix has no follow feature; joins/invites are the equivalent), bulk messages/posts, bot accounts via the Client-Server API, application services and bridges

Sources:
- https://bf7e0f92.matrix-website.pages.dev/legal/terms-and-conditions/
- https://matrix.org/blog/2025/07/terms-update/
- https://botnetwork.tech/guides/matrix-bots/
- https://matrix.org/blog/2022/08/03/synapse-1-64-released/

### Odysee (odysee.com) — MIXED

Evidence: Odysee's ToS (last updated February 2025) contains no explicit ban on bots or automated logins, but Section 5 prohibits spam, unsolicited or bulk commercial communications, harvesting user information, impersonation, circumventing filtering/security measures, and any use that could damage, disable, overburden or impair the Services; Section 18 reserves the right to terminate or suspend access without notice at Odysee's sole discretion. Community Guidelines (updated 9/22/2025) prohibit spamming users, manipulating views, likes, or followers, using multiple channels/accounts to manipulate voting or pretend to be different people, and bulk low-effort AI-generated uploads, with enforcement ranging from reduced reach to removal and channel filtering. No official public API for automated follows/posts was found; only the underlying LBRY protocol/docs and third-party scrapers exist. No public reports were found establishing that long-term bulk follows or bot-like browser automation are tolerated; the platform's reputation for lax content moderation (e.g., a harassment channel reported in 2025 remaining operational) concerns content, not automation, so automation tolerance cannot be inferred from it.

Time tolerated: unknown

Trigger: Bulk spam or bulk commercial messages, manipulation of views/likes/followers, mass low-effort or deceptive AI uploads, use of multiple accounts/channels to manipulate voting or evade restrictions, harvesting user data, or circumventing filtering/security measures; Odysee may also suspend or terminate at its sole discretion without notice.

Bot policy: No explicit bot or automation clause in the ToS and no official bot API found; automation is effectively restricted through the ToS bans on spam, bulk communications, follower/view manipulation, harvesting, and circumvention of security/filtering, plus the Community Guidelines' bans on spam, follower manipulation, multi-account manipulation, and bulk AI uploads.

Automation types checked: automated logins, bulk follows, bulk posts/uploads, bot-like traffic

Sources:
- https://odysee.com/$/tos
- https://docs.odysee.tv/communityguidelines/
- https://github.com/odyseeteam/odysee-docs/blob/HEAD/docs/communityguidelines.mdx
- https://help.odysee.tv/category-syncprogram/faq/

### PeerTube (joinpeertube.org) — MIXED

Evidence: PeerTube is not one central platform: it is free/open-source federated video software (AGPLv3, Framasoft) where each instance is independently run, moderated and ruled, so there is no single central account, ToS, spam flag or bot-detection system like GitHub/YouTube. Automation via the official API is documented and supported: OAuth access tokens (1 day, refresh 2 weeks, one session at a time), a REST API and the official peertube-cli for auth/upload. Hard technical limits are published: 50 API calls/10s, 15 logins/5 min, 2 registrations/5 min, 429 with Retry-After. Per-instance admins/moderators can ban/delete users, mute accounts or whole instances, defederate, quarantine/auto-block new videos, require signup approval and email verification, and set quotas. Official moderation docs warn open registration invites spam and recommend approval, quarantine and disabling registration. No public report was found of a sustained VM-browser bulk-follow/bulk-post bot operation being tolerated long-term on a major instance.

Time tolerated: unknown

Trigger: Exceeding published rate limits (429 Too Many Requests); spam or abuse reports; mass account creation or artificial amplification banned by the specific instance's terms; open-registration spam; admin/moderator ban, mute, video quarantine/auto-block, defederation, or rejection of a signup-approval request.

Bot policy: No single central bot policy: PeerTube software itself does not ban bots/automation and its docs endorse API/CLI automation, but each instance sets its own Terms/Code of Conduct, many of which prohibit spam, mass-created accounts and artificially amplifying metrics, and Framasoft's instance index only excludes instances for illegal content under French law, fake metadata or being out of scope.

Automation types checked: automated API login via OAuth (POST /api/v1/users/token), automated video upload via REST API and official peertube-cli, automated comments/video publishing, channel subscriptions and instance-level ActivityPub follows (not user-to-user bulk follows as on social networks)

Sources:
- https://docs.joinpeertube.org/api-rest-reference/api.html
- https://docs.joinpeertube.org/admin/moderation
- https://en.wikipedia.org/wiki/Peertube
- https://instances.joinpeertube.org/instances
- https://docs.joinpeertube.org/api-rest-reference/api/register.html
- https://github.com/Chocobozzz/PeerTube/releases/tag/v5.1.0

### Poshmark (poshmark.com) — MIXED

Evidence: Officially banned but unevenly enforced: bots have been widely used for years, with no documented permanent ban for sharing automation alone through 2025, per community ban-report research. Typical enforcement is temporary 'share jail' or 'follow jail' (about 24 hours) and CAPTCHA / 'are you a robot' checks. Cloud/server-IP automation is reported riskier than in-browser extensions: two FLIPSAIL cloud accounts were flagged at about 1,000 shares in 3-5 hours in Sept-Oct 2026, one still blocked after 8 days until the check was solved. In Nov 2025 hundreds of accounts using third-party tools were suspended and listings deleted, but all were lifted within 24 hours. Bulk following is consistently cited as the riskiest behavior.

Time tolerated: Years: automation widely used since at least 2021-2023 with minimal permanent enforcement, and still in use in 2026; tolerance is conditional on human-like pace, not indefinite at high volume

Trigger: High-speed or fixed-interval actions (e.g. hundreds of shares in minutes, 300 follows in an hour), 24/7 or overnight activity on a previously inactive account, aggressive follow/unfollow cycles, sudden volume spikes, mass delisting/relisting, multiple simultaneous sessions, and cloud/VM server IPs; triggers CAPTCHA checks, share/follow jail, and in rare waves temporary suspension

Bot policy: Poshmark Community Guidelines, part of the Terms of Service, prohibit unauthorized programs or other forms of automation to participate on Poshmark, including deleting and reposting content, liking, sharing, following, and unfollowing; human helpers are explicitly allowed. Violations may result in deleted content, removal of listings, or account restrictions. ToS section 4(b) also bans using automated systems to collect data. No official public seller API was found; third-party APIs are unofficial scrapers.

Automation types checked: automated sharing, bulk following and unfollowing, liking, automated offers to likers, deleting and reposting / relisting, bulk posting and cross-listing, browser automation via extensions, Playwright, and cloud bots

Sources:
- https://PoshMark.com/community_guidelines
- https://www.flipsail.io/blog/poshmark-bot-guide-2026
- https://poshsidekick.com/will-poshmark-ban-you-for-using-a-bot/

### SourceForge (sourceforge.net) — MIXED

Evidence: Public read/crawl access is open: robots.txt (read 2026-11-30) allows AI crawlers on the home page and the Slashdot Media Terms of Use (last updated May 5, 2025) contain no explicit bot or automation ban. Logged-in automation is different: a SourceForge support ticket documents spambot protection blocking login when a password-manager browser add-on autofilled credentials, bulk GET requests trigger rate limits/429 and Max Retries errors, and ToS section 11 allows SourceForge to disable any account at its sole discretion for any or no reason. No public evidence was found of sustained long-term VM-browser bulk follows/posts surviving; SourceForge is a project-hosting site, not a social network, so bulk follows are project subscriptions, not a native social follow graph.

Time tolerated: unknown

Trigger: Spambot-protection block at login, rate limiting (429) on high-volume requests, and discretionary account disable under ToS section 11; bulk posting outside the stated software-development purpose also risks removal

Bot policy: No explicit bot/automation ban in the Slashdot Media Terms of Use; robots.txt allows AI crawlers on the home page but disallows /auth/, /auth/do_login, discussion/ticket creation paths, reviews/new and /rest/ for User-agent *; accounts may be disabled at sole discretion for any or no reason

Automation types checked: automated browser logins, bulk scraping/downloads, bulk discussion/ticket/review posts, bulk project follows/subscriptions

Sources:
- https://slashdotmedia.com/terms-of-use/
- https://sourceforge.net/robots.txt
- https://sourceforge.net/p/forge/site-support/17445/
- https://www.ancisoft.com/blog/using-grequests-to-make-several-thousand-get-requests-to-sourceforge-get-max-retries-exceeded-with-url/
- https://tools.yukai.uk/ai-crawler-index/site/sourceforge.net

### Whop (whop.com) — MIXED

Evidence: Whop actively encourages AI agents through official channels: its docs state 'AI agents can drive the whole Whop CLI', it offers an official MCP server at mcp.whop.com/mcp, agent-mode flags, and a blog post 'Run your business agentically'. At the same time its Community Guidelines prohibit 'Unauthorized data access - Using bots, scrapers, crawlers, or other automated tools to access or collect data', platform manipulation including fake accounts, artificially inflating engagement, and ban evasion, with enforcement up to suspension, permanent ban, withheld payouts and clawbacks. Its API docs set a 600 requests/minute per operation per credential limit with 429 responses. No public source was found addressing VM-browser automated logins, bulk follows or bulk posts specifically, or how long such browser automation survives before detection.

Time tolerated: unknown

Trigger: Unauthorized bot/scraper access, platform manipulation, fake accounts, artificial engagement, fraud or excessive disputes, bypassing security or rate limits; automated systems apply some suspensions and Trust & Safety reviews appeals

Bot policy: Bots and automated tools are prohibited for unauthorized data access or platform manipulation under Whop Community Guidelines, but AI agents are explicitly welcomed when operating via the official Whop API, CLI, or MCP server with an API key or OAuth login; VM-browser automation is not an approved route.

Automation types checked: Official API/CLI/MCP AI-agent operation (sanctioned), Unauthorized bots, scrapers and crawlers (prohibited), Automated browser logins (not sanctioned; no official browser-automation route), Bulk follows/posts and artificial engagement (prohibited as platform manipulation), Fake accounts and ban evasion (prohibited)

Sources:
- https://whop.com/guidelines/
- https://docs.whop.com/cli/agent-mode
- https://docs.whop.com/developer/troubleshooting
- https://docs.whop.com/trust-and-safety/suspensions/account-suspensions
- https://whop.com/blog/cli/

### 4chan (4chan.org) — HOSTILE

Evidence: 4chan has no user accounts, logins, or follows at all (FAQ: 'No user registration process is available'), so automated logins and bulk follows are not applicable features. Automated posting is expressly prohibited by Global Rule 14, and moderation is IP-based: bans redirect to 4chan.org/banned, with reported general bans typically 1-3 days and permanent bans for ban evasion (Rule 9). Posting requires solving a CAPTCHA, with a 15-minute wait for new users; a paid 4chan Pass skips CAPTCHA and reduces cooldowns but does not exempt users from the rules and is lost permanently for spam. A VM/proxy egress IP is doubly exposed because posting from proxies/VPNs/Tor is itself banned, and plain HTTP clients face a Cloudflare bot challenge (registry score 0/100, Nov 2026). No public source shows any automated posting being tolerated long-term.

Time tolerated: unknown — no evidence any automated posting is tolerated for any sustained period; reported IP bans for rule violations are typically 1-3 days, permanent for ban evasion

Trigger: Bot-like traffic bursts, automated posting/scraping, spam or flooding, posting via a proxy/VPN/Tor exit node (e.g. a VM egress IP), or CAPTCHA/referer/cookie failures

Bot policy: Global Rule 14: 'The use of scrapers, bots, or other automated posting or downloading scripts is prohibited. Users may also not post from proxies, VPNs, or Tor exit nodes.' Global Rule 10 also bans spamming or flooding and evading spam/post filters. The read-only JSON API (a.4cdn.org) is the only sanctioned automated access, capped at 1 request/second with thread updates at minimum 10-second intervals.

Automation types checked: automated posting scripts, scrapers, bots, automated downloading scripts

Sources:
- https://apis.io/api-terms/4chan/4chan-terms-of-service/
- https://www.vpngrades.com/blog/using-a-vpn-for-4chan-why-most-are-blocked
- https://onlinewebdirectory.net/sites/4chan.org
- https://edit.tosdr.org/cases/150

### 8kun (8kun.top) — HOSTILE

Evidence: 8kun's official FAQ states verbatim: 'Automated posting is not allowed and will result in a ban.' 8kun is an anonymous imageboard with no regular user accounts and no follow feature, so bulk follows do not apply; the only logins are board-owner/volunteer logins via mod.php. Global staff actively protect the site from spam, board owners can ban hashed IPs, VPN users report infinite CAPTCHAs, posting can require a CAPTCHA or Proto Pass in times of stress, restricted boards enforce CAPTCHA per post, and a VanwaNet DDoS-mitigation bot blocker has required browsers to execute obfuscated JavaScript to obtain an authorization cookie. No official posting/bot API exists; only third-party read wrappers exist.

Time tolerated: unknown - no public evidence of any long-term tolerance; the stated consequence is a ban on detection

Trigger: Detection of automated posting, spam, CAPTCHA/Proto Pass failure, or failure of the DDoS bot-blocker challenge, leading to an IP ban

Bot policy: Automated posting is not allowed and will result in a ban (8kun FAQ, section 28, Automated Posting).

Automation types checked: automated posting, bulk posting, automated board-owner logins, bot-like traffic and scraping, CAPTCHA / Proto Pass / bot-blocker circumvention

Sources:
- https://www.9ch.net/faq.html
- https://8chananon.github.io/app/launch-8kun.htm

### Amazon (amazon.com) — HOSTILE

Evidence: Conditions of Use (last updated Aug 14, 2026) license excludes 'any use of data mining, robots, or similar data gathering and extraction tools' and collection/use of product listings, descriptions or prices, and reserves right to refuse service and terminate accounts. Associates Agent Terms (Apr 14, 2026) and Seller Agent Policy require agents to identify as 'Agent/[name]', not mimic human keystrokes/navigation, not complete/circumvent CAPTCHAs, and not circumvent blocking measures; disguised browser agents are a material breach risking termination and withheld commissions. Amazon robots.txt Disallow: / for ~100 named AI agents including GPTBot, ClaudeBot, ChatGPT-User, OAI-SearchBot, PerplexityBot, GoogleAgent-Shopping/Mariner, GrokBot and Meta agents. Technical enforcement is immediate: ChatGPT Agent hit a 503 error page on every Amazon attempt (TechRadar, Aug 2025 test); Meta Muse blocked since ~20 Sep 2026 with popup 'Continued access by an unauthorized AI agent violates Amazon's Conditions of Use'; Grok Bot blocked Oct 2026; Amazon sued Perplexity Nov 2025 over Comet disguising as Chrome (injunction Mar 2026, vacated Aug 2026 on CFAA grounds, Amazon then relying on contract/terms). Amazon Flex blog: ML bot detection, CAPTCHAs, device verification, thousands of accounts offboarded and 200M+ bot attempts stopped in six months. Only Amazon's own agents (Alexa for Shopping, Rufus, Buy for Me, Auto-Buy) and approved APIs (Creators API replacing PA-API 5, Selling Partner API, official Selling Partner plugin in Claude beta for sellers) are allowed. No evidence of long-term tolerance for VM-browser automated logins, bulk follows/posts or bot traffic; 9to5Amazon found no reports of customer accounts closed solely for agent use, the block typically stops the agent session.

Time tolerated: Effectively none - blocked immediately on detection (503/access-denied/unauthorized-agent popup); no evidence of sustained tolerance over a long period

Trigger: Detection as an unauthorized/disguised AI agent, named AI user-agent in robots.txt, VM/datacenter/cloud-browser IP and new-device login/fraud signals, high request volume, missing cookies/suspicious headers, CAPTCHA/bot-like navigation patterns, and credential sharing with a third-party agent

Bot policy: Hostile to unauthorized third-party AI/browser agents: prohibited by Conditions of Use and Agent Terms unless the agent self-identifies as Agent/[name], does not mimic humans or evade CAPTCHAs/blocks, and uses an approved route; Amazon technically blocks named agents via robots.txt and in-house anti-bot/CAPTCHA/IP and account controls, sues/offboards bot operators, and permits only its own agents and approved APIs (Creators API, SP-API).

Automation types checked: automated logins, bulk follows, bulk posts, automated shopping/checkout, scraping/data mining, bot-like traffic

Sources:
- https://digprjsurvey.amazon.com/csad/help/node/GLSBYFE9MGKKQXXM
- https://9to5amazon.com/amazon-blocks-ai-shopping-agents-muse-grok-chatgpt-claude-which-work/
- https://www.digitalmediaghost.com/post/your-ai-assistant-might-cost-you-your-amazon-account
- https://scrapeops.io/websites/amazon/
- https://www.techradar.com/ai-platforms-assistants/chatgpt/i-tried-to-get-chatgpt-agent-and-gemini-to-shop-on-amazon-for-me-but-it-failed-heres-why
- https://flex.amazon.com/blog/how-amazon-flex-is-helping-delivery-partners-schedule-work-by-removing-bots/

### ArtStation (artstation.com) — HOSTILE

Evidence: ToS requires access only through the interface provided on the site and prohibits collecting, aggregating, mining, scraping or otherwise using site content except as expressly permitted, including NoAI content for generative-AI datasets, development or inputs. ArtStation's Sept 2, 2026 announcement says it works with Cloudflare using bot-management and AI-crawler tools to proactively identify and block known AI crawlers and automated scraping before they can access content at scale, and updated its ToS accordingly. Its founder said Cloudflare bot management blocks malicious bots and login attempts: 'We still see a few bots trying - but they don't get through.' There is no public developer API with keys/docs; third-party docs state ArtStation has never shipped a general-purpose third-party API. The documented bulk-follow case, account NuoN, followed nearly a million artists in just a few days in Jan 2024 and was banned by ArtStation after artist reports. Help Center says accounts are typically disabled without warning for ToS violations.

Time tolerated: A few days at most in the documented bulk-follow case (NuoN, January 2024); no evidence of long-term tolerance for automated logins, bulk follows, bulk posts or bot-like traffic

Trigger: Bulk following at scale, scraping or automated crawling, Cloudflare bot-management detection, and user reports; account disablement can occur without warning for ToS violations

Bot policy: Hostile/prohibited: access only via the provided site interface; no scraping, collecting, aggregating or mining except as expressly permitted; NoAI content must not be used for generative-AI training, development or inputs; Cloudflare bot management proactively blocks known AI crawlers and automated scraping; no official public API for automation; accounts violating the ToS may be disabled without warning

Automation types checked: automated logins and VM-browser automation, bulk following, bulk posting and spam comments, scraping, aggregating and mining content

Sources:
- https://cdn2.unrealengine.com/artstation-terms-of-service-eu-65335878bd2c.pdf
- https://magazine.artstation.com/2026/09/ai-updates-from-artstation/
- https://80.lv/articles/artists-warn-about-midjourney-s-data-scraping-bot-on-artstation
- https://help.artstation.com/en/articles/16155114-why-was-my-account-disabled
- https://api.sh/artstation-api
- https://www.cloudflare.com/en-ca/press/press-releases/2021/cloudflare-announces-first-office-in-canada/

### Bandcamp (bandcamp.com) — HOSTILE

Evidence: Terms of Use effective May 7, 2026 grant only personal, non-commercial use and allow Bandcamp to terminate access at any time, with or without cause or notice. Its incorporated Acceptable Use policy prohibits scraping or text/data mining via scripts, robots, bots, spiders, scrapers or crawlers, training ML/AI models on site content, ingesting Bandcamp content into AI models, and creating/using Unauthorized AI Tools. The Jan 13, 2026 'Keeping Bandcamp Human' policy bans music/audio generated wholly or in substantial part by AI, bans AI impersonation, and reserves removal on suspicion alone, enforced by human review of user reports. Technically, robots.txt disallows /search, /api/, /stream and /cart and blocks GPTBot, ClaudeBot, CCBot, Google-Extended, Amazonbot and Diffbot; discovery/search pages sit behind a Fastly bot challenge returning a ~3KB stub to plain HTTP clients, while public album pages are less protected. No public evidence was found that bulk automated logins, bulk follows or bulk posts survive long-term.

Time tolerated: unknown; no public evidence of sustained long-term tolerance for bulk automated activity

Trigger: Fastly bot challenge on search/discovery pages; user reports or suspicion of AI-generated content; detection of scraping, bots, or AI-training use; breach of Terms/Acceptable Use, with termination possible without notice

Bot policy: Hostile/prohibited: no bots, scrapers, crawlers or automated access for scraping/mining/training; no AI-generated music wholly or in substantial part; no public API for fans or general automation — API is OAuth 2.0 only for labels/merchandise partners who register by email, and sharing API credentials may permanently suspend API access.

Automation types checked: automated login via VM browser, bulk follows, bulk posts/uploads, scraping/crawling, text/data mining, AI model training on site content

Sources:
- https://bandcamp.com/terms_of_use?from=embed#rights
- https://bandcamp.com/developer
- https://magpiescraper.com/scrape/bandcamp/
- https://www.side-line.com/bandcamp-bans-ai-music-new-generative-ai-policy/
- https://www.hypebot.com/bandcamp-bans-ai-music/

### BeReal (bereal.com) — HOSTILE

Evidence: BeReal Terms of Service (last updated September 11, 2026, as transcribed from BeReal's own page): 'To use our services, you must be a REAL human (because feelings matter): who is at least 13 years old' and 'ChatGPT is cool but our services must not be used by AIs or bots.' No public developer API for posting, scheduling or third-party automation; only reverse-engineered unofficial internal APIs exist, with ToS and reliability risk, and BeReal has changed endpoints/auth (e.g. bereal-signature) to break them. BeReal is mobile-app only with phone-number binding, VoIP numbers blocked, device fingerprinting and aggressive anti-spam filters; its DSA page states graduated enforcement from content removal/suspension to permanent termination, with permanent bans prohibiting new accounts, and public SMS notices show permanent bans for spam. Its core format is one live dual-camera post per day, so bulk posts/follows have no legitimate equivalent.

Time tolerated: unknown - no public evidence of any long-term tolerance; documented enforcement is permanent bans for spam/bot-like behaviour, not a grace period

Trigger: Any AI or bot use of the service itself, plus spam, bulk/automated behaviour, VoIP or flagged phone numbers, device-fingerprint/IP anomalies, and use of unofficial API clients outside the official app

Bot policy: Explicitly prohibited: services 'must not be used by AIs or bots'; only real humans aged 13+ may use them; no public API, no automation or scheduling permitted

Automation types checked: automated logins, bulk follows, bulk posts, scraping via unofficial/reverse-engineered API clients, automated account creation

Sources:
- https://apis.io/api-terms/bereal/bereal-terms-of-service/
- https://postrss.com/can-you-auto-post-to-bereal-from-an-rss-feed/
- https://bereal.com/dsa

### Behance (behance.net) — HOSTILE

Evidence: Behance Community Guidelines state accounts are disabled for automated or scripting processes such as bulk/automated uploading, and for schemes boosting appreciations, views or other metrics; an older version explicitly said Behance suspends all accounts engaging in scripted behavior including bulk/automated following or appreciating and scripted commenting. Behance Help Center (via ADSSPEED summary of Oct 14 2026 update) says it automatically limits actions sent in unusually high volume over a short period, with action restrictions usually lifting within 24 hours and full suspension requiring manual review. A Behance warning letter reproduced on GitHub threatened suspension/deletion for repeatedly using automated software to boost appreciations/views. Independent audits found the homepage returns a bot challenge or 403 to plain fetches, robots.txt blocks GPTBot, ClaudeBot, Google-Extended and CCBot, and scripted requests to gallery/search pages got HTTP 403.

Time tolerated: unknown; no public evidence of sustained automated operation being tolerated — automated limits trigger on unusually high volume over a short period, with action restrictions typically lasting up to 24 hours

Trigger: Unusually high volume of actions (appreciating, commenting, messaging, following, publishing) over a short period; detected automated/scripted behavior; bot-challenge/403 blocking of scripted requests and AI crawlers

Bot policy: Explicitly prohibited: Community Guidelines (incorporated into Adobe Terms of Use) disable accounts for automated/scripting processes and engagement-boosting schemes; Adobe General Terms prohibit data mining/scraping; robots.txt blocks named AI crawlers (GPTBot, ClaudeBot, Google-Extended, CCBot) and API paths; no public API keys reported as newly issued and no MCP/llms.txt agent channel; creating a new Adobe account to evade termination is also prohibited (Adobe General Terms 6.20).

Automation types checked: automated logins via VM browser, bulk following, bulk appreciating/liking, bulk/automated uploading, scripted commenting, automated messaging, engagement boosting (views/appreciations), scraping/data mining

Sources:
- https://www.behance.net/misc/community?tracking_source=footer_static_joblist_id%3Aslug
- https://www.adsspeed.com/en/guides/behance-account-restricted-or-suspended-what-to-do-and-how-to-appeal/
- https://agentability.org/ai-index/site/behance.net/
- https://atlas.justcallmebryan.com/sites/behance
- https://github.com/vulnz/beloved

### BitChute (bitchute.com) — HOSTILE

Evidence: BitChute Terms & Conditions (last updated Aug 28, 2024) grant only a personal, non-commercial license and state 'Crawling or scraping the Service in any form, for any purpose without our prior written consent is expressly prohibited.' They also allow termination 'at our sole discretion, at any time and without notice.' Community Guidelines prohibit 'Platform Misuse' including 'Metric Manipulation - Manipulation of metrics such as views, likes, and/or subscriptions' and 'Spamming - Posting large amounts of unwanted or repetitive content, including in comments or private messages.' No official public API for automated login, following, or posting was found; only webhook-integration docs and third-party scrapers exist. A user review reported being blocked from posting comments site-wide without explanation a couple of days after registering. No public evidence of long-term tolerance of VM-browser bot traffic was found.

Time tolerated: unknown - no documented long-term tolerance found; one user report shows comment posting blocked within days of normal use

Trigger: detection of automated access/crawling, metric manipulation (bulk follows/subscriptions/views/likes), or spamming (bulk/repetitive posts/comments); termination may also occur at BitChute's sole discretion without notice

Bot policy: Bots/automated access expressly prohibited: ToS bans crawling or scraping 'in any form, for any purpose without our prior written consent'; use is limited to personal, non-commercial use; Guidelines ban metric manipulation and spamming, with repeated offences leading to account suspension or termination.

Automation types checked: automated logins via browser automation, bulk follows/subscriptions, bulk posts/comments, crawling/scraping

Sources:
- https://bitchute.helpjuice.com/policy/terms
- https://bitchute.helpjuice.com/policy/guidelines
- https://tosdr.org/en/service/513
- https://sourceforge.net/software/product/BitChute/

### Bitbucket (bitbucket.org) — HOSTILE

Evidence: Atlassian Acceptable Use Policy (effective Nov 24, 2026) bans using robots/spiders/offline readers to send more requests than a human could reasonably send in the same period via a normal browser, accessing/searching services by any means other than publicly supported interfaces (e.g. scraping), spam/chain letters, soliciting users, circumventing security/authentication, and misrepresenting identity; Atlassian may permanently or temporarily terminate or suspend an account or access without notice or liability at its discretion for a violation, and content includes anything an agent or automated system does on the user's behalf. Bitbucket Cloud has published API limits: 60/hr anonymous, 1,000/hr authenticated repository-data (up to 10,000/hr only on Standard/Premium with 100+ paid users via access tokens/Forge), 100 invitations/min, with HTTP 429 on excess. Bitbucket Data Center locks an account after 5 failed sign-ins and requires a browser CAPTCHA to unlock, blocking git/API access even with correct credentials. Bulk follows/posts as asked are largely not applicable: Bitbucket removed following individual accounts/teams in 2017 and removed followers/following API endpoints in 2019; it is a code host with repository watching, issues, pull requests and comments, not a social feed. No public report was found of long-term VM-browser bulk follow/post automation surviving on Bitbucket.

Time tolerated: unknown for VM-browser bot-like traffic; no public long-term tolerance case found. API/token automation is tolerated indefinitely only within the published hourly limits and the Acceptable Use Policy.

Trigger: Superhuman request volume, scraping or non-supported-interface access, spam, soliciting users, circumventing authentication/security, exceeding API limits (HTTP 429), or 5 failed logins triggering a CAPTCHA account lock; any AUP violation can lead to suspension or termination without notice.

Bot policy: Bitbucket Cloud has no dedicated service or bot accounts; Atlassian says a normal user account may be signed up and used as a service/bot account, subject to the same API rate limits, and recommends repository/workspace/project access tokens for scripting and CI/CD. Browser automation and bot-like traffic are not a sanctioned bot route: the AUP prohibits robots/spiders sending more than a human could via a normal browser, scraping, and circumventing auth measures.

Automation types checked: API automation via OAuth 2.0, API tokens, and repository/workspace/project access tokens for scripting and CI/CD, Forge apps and Atlassian Rovo MCP for AI-agent repository, pull-request and pipeline work, Git operations over HTTPS/SSH within published limits, Repository watching and issue/pull-request comments (human-scale, via supported interfaces)

Sources:
- https://www.atlassian.com/legal/acceptable-use-policy?loadOneTrust=true&disableOptimizely=true
- https://support.atlassian.com/bitbucket-cloud/kb/support-for-service-or-bot-accounts-in-bitbucket-cloud/
- https://support.atlassian.com/bitbucket-cloud/docs/api-request-limits/
- https://www.lesstep.com/bitbucket-pull-requests/errors/captcha-required/
- https://support.atlassian.com/bitbucket-cloud/docs/view-end-of-support-announcements-for-bitbucket-cloud/

### Clubhouse (clubhouse.com) — HOSTILE

Evidence: Official Terms of Service (last updated Nov 24, 2026) grant only a limited license to use Clubhouse 'as an ordinary human user' and state it does not permit large-scale collection or commercial use. Community Guidelines (Sep 2026) explicitly prohibit accessing content by automated means including 'bots, crawlers, spiders, scrapers, scripts, browser automation tools, data-mining tools', using content to train AI models, circumventing access controls, rate limits or robots.txt, creating duplicate accounts, bot audiences and artificial amplification. ToS reserves the right to terminate or suspend an account for any reason. 2025 Transparency Report: 51.5k enforcement actions (46.3k suspensions), including 32,426 for spam/bots/platform misuse, with 'a significant portion' from 'a large-scale operation to remove automated accounts'. Public reports show rapid follows/invites/messages trigger 'Our systems have detected high usage of this feature from your account' temporary limits. No official public API for the social app exists; only a reverse-engineered private API is documented on GitHub.

Time tolerated: unknown - no public evidence of long-term tolerance; rapid bulk actions trigger temporary rate limits within a short period, and automated accounts were removed in a large-scale 2025 enforcement operation

Trigger: Rapid/bulk follows, unfollows, invites, messages or room joins; automated or bot-like activity patterns; duplicate accounts; bot audiences/artificial amplification; scraping or browser-automation use; circumventing rate limits or technical anti-automation measures

Bot policy: Bots and automation are explicitly prohibited: no bots, browser automation tools, scrapers, scripts or automated access; no duplicate accounts or artificial amplification; no large-scale collection or AI training use; accounts may be warned, suspended or permanently removed, with repeat violations leading to suspension

Automation types checked: browser automation, bots, scripts, scrapers/crawlers, bulk follows, bulk posts/messages/VMs, bulk room joins, duplicate accounts, artificial amplification/bot audiences, automated data collection, circumvention of rate limits/access controls

Sources:
- https://tos.clubhouse.com/
- https://community.clubhouse.com/
- https://support.clubhouse.com/hc/en-us/article_attachments/57096638444051
- https://thaterrormessage.com/viewtopic.php?t=2950ba860e6628dc152356aa8c4b46b86fd7
- https://deepwiki.com/zhuowei/ClubhouseAPI

### Codeberg (codeberg.org) — HOSTILE

Evidence: Terms of Use §2(1)7 (July 2026) bans projects mostly consisting of generative-AI-written code, naming Claude and OpenAI Codex; §2(5) says actions damaging service availability/performance may lead to immediate suspension and excessive traffic normally gets a warning first; §4(3) removes advertising-only accounts immediately. Codeberg's 23 July 2026 blog says LLM agents creating projects autonomously are unwelcome, crawlers reading every page/filter/history variant strain its small nonprofit infrastructure, and enforcement is manual case-by-case. On 15 Aug 2025 Codeberg reported AI crawlers had learned to solve its Anubis challenges, causing extreme slowness/DoS-like load, before protections were adjusted. No public case shows a sustained bulk-follow/bulk-post VM-browser agent being tolerated.

Time tolerated: unknown

Trigger: Excessive traffic/resource usage or actions harming availability/performance (warning first unless malicious); Anubis proof-of-work challenge failure or bot-like crawling patterns; bulk spam/brigading or advertising-only activity; hosting AI-agent-generated projects

Bot policy: No published policy permitting bot/agent operation; browser traffic faces Anubis proof-of-work challenges, API/web traffic is rate-limited (429s), and issue comments are capped at 8 per 5 minutes, 12 per hour, 30 per day (sliding window). Legitimate Forgejo API use via tokens exists, but bulk bot-like traffic is treated as abuse.

Automation types checked: automated browser logins, bulk follows, bulk issue/PR comments and posts, web scraping/crawling, API automation

Sources:
- https://codeberg.org/Codeberg/org/src/branch/main/TermsOfUse.md
- https://blog.codeberg.org/protecting-our-floss-commons-from-llms.html
- https://codeberg.org/wl/GithubCodebergMirror/issues/23
- https://trafficsort.io/blog/stop-ai-scrapers-gitea-forgejo/
- https://www.opensourceforu.com/2026/07/codeberg-bans-ai-generated-repositories-to-protect-open-source-commons/

### Craigslist (craigslist.org) — HOSTILE

Evidence: Craigslist Terms of Use (last updated Aug 16, 2019, as reproduced in search results) prohibit using software other than its app and general-purpose browsers/email clients to interact with the site, prohibit copying/collecting content via robots, spiders, scripts, scrapers or crawlers, prohibit automated posting and posting on behalf of another, and allow moderation including blocking, filtering, verification and termination. There is no public API; only a licensed bulk posting interface exists for approved high-volume posters. Public reports describe CAPTCHAs, IP rate limiting, phone verification (VoIP numbers rejected), session/browser fingerprinting, ghosting (ads visible to poster but invisible to others), IP blocks and account bans, with agents reported blocked within minutes. Craigslist has also litigated automation/scraping aggressively, including a $60.5M judgment against RadPad and a $31M settlement with Instamotor. Note: craigslist.org itself was blocked for direct fetch in this research, so the ToS wording was verified via archived/TOS-tracker reproductions in search results. Craigslist has no follow feature, so bulk follows are not applicable.

Time tolerated: minutes — blocked within minutes per public reports; no sustained long-term tolerance

Trigger: Bot-like traffic, automated posting, rapid/duplicate/multi-city posting, datacenter/VM or non-local IP, IP-location mismatch, reused phone numbers or VoIP verification, browser/IP fingerprint reuse, and templated content

Bot policy: Prohibited. ToS bans any software other than the Craigslist app or a general-purpose web browser/email client interacting with the site, bans robots/spiders/scripts/scrapers/crawlers, bans automated posting and third-party posting on behalf of another; only a separately licensed bulk posting interface is allowed for approved users, and there is no public API.

Automation types checked: automated logins, bulk posting, scraping/crawling, automated messaging/replying, bulk account creation

Sources:
- https://www.rentahuman.ai/blog/rentahuman-vs-craigslist-no-rate-limits-no-captchas
- https://gologin.com/blog/craigslist-account-suspended/
- https://tostracker.app/document/craigslist/version/1070371/exhibit
- https://newmedialaw.proskauer.com/2017/08/24/ending-data-scraping-dispute-craigslist-reaches-31m-settlement-with-instamotor/
- https://momoproxy.com/blog/proxies-for-craigslist-posting-guide
- https://www.acciyo.com/what-to-do-if-craigslist-ip-blocked-you/

### Dailymotion (dailymotion.com) — HOSTILE

Evidence: Terms of Use (last updated 30 June 2026, effective 7 July 2026) section 2.6: access by automated processes (robots, botnets, scrapers) is expressly prohibited without prior written approval, and Dailymotion may use technical means to detect and block unauthorized access, including reading/writing device information to determine whether access is human or robot. Section 1.10: robot/botnet non-organic traffic and ad-blockers are explicitly prohibited and detection may lead to blocked access. Prohibited Content Policy lists bot-generated content and repetitive posting as spam, and artificially inflating subscribers, likes or views as fake engagement. Sanctions include removed content, suspended features, blocked/deleted account, with restrictions extendable to other accounts owned by the same user. Privacy Policy confirms tracking technologies analyzing navigation and device characteristics to detect and block bots. The sanctioned automation route is the official API v2 with OAuth (video.manage scope), rate-limited to 15 videos/24h for standard creators and 96/24h for Premium/Edge, not VM-browser bulk follows/posts. No public evidence was found of sustained tolerance for long-running VM-browser bulk automation.

Time tolerated: unknown - no public evidence of sustained tolerance; policy allows blocking on detection

Trigger: Automated detection tools flagging robot/botnet/non-organic traffic, device fingerprinting indicating non-human access, fake views/impressions/clicks or artificial subscribers/likes, and bot-generated or repetitive posting classified as spam

Bot policy: Access by means of automated processes (robots, botnets, scrapers) is expressly prohibited without prior written approval of Dailymotion; Dailymotion may use technical means, including device checks, to detect and block unauthorized automated access.

Automation types checked: automated logins, bulk follows, bulk video posts/uploads, bot-like traffic, scraping, fake views/subscribers/likes

Sources:
- https://legal.dailymotion.com/en/terms-of-use/
- https://developers.dailymotion.com/reference/rate-limiting
- https://developers.dailymotion.com/docs/upload-videos
- https://www.adsspeed.com/en/guides/dailymotion-multiple-accounts-rules-allowed/
- https://www.adsspeed.com/en/guides/dailymotion-account-deactivated-suspended-what-to-do-and-how-to-appeal/

### Discord (discord.com) — HOSTILE

Evidence: Discord explicitly prohibits automating a normal user account: its Platform Manipulation Policy bans unsolicited bulk messages/interactions, spambots and self-bots, and bans modifying the client 'for any reason — including automating account actions'; its Community Guidelines state 'Do not use self-bots or user-bots. Each account must be associated with a human, not a bot.' The OAuth2 docs state bot users are a separate type of user dedicated to automation via a bot token, distinct from standard user accounts. Enforcement includes account limitation, suspension or termination, plus hCaptcha and mandatory phone verification on logins from new/datacenter/VPN IPs, rapid server joins, mass DMs/friend requests, and suspicious activity. API limits are 50 requests/second globally for bots, with 10,000 invalid (401/403/429) requests in 10 minutes triggering a Cloudflare IP ban. No documented grace period for long-term user-account automation was found.

Time tolerated: unknown — no documented tolerance period; enforcement can occur on detection, including immediate CAPTCHA/phone-verification challenge, limitation, suspension or termination

Trigger: bulk unsolicited messages or posts, rapid server joins/friend requests, self-bot/user-token automation, login from a new device or datacenter/VPN IP, repeated failed logins, and repeated 401/403/429 responses / rate-limit abuse

Bot policy: Official bots via the Discord Bot API and OAuth2 with a bot token are allowed and are the sanctioned automation route; automating a standard user account outside the OAuth2/bot API (a self-bot) is forbidden and can result in account termination. Bots must respect rate limits, privileged-intent/verification thresholds, and the ban on unsolicited bulk messages and inauthentic engagement.

Automation types checked: automated login of a normal user account via VM browser, self-bot / user-bot automation of a user account, bulk messaging and bulk posting, bulk friend requests, server joins and follows, modified-client automation

Sources:
- https://discord.com/safety/platform-manipulation-policy-explainer
- https://discord.com/developers/docs/topics/oauth2
- https://discord.com/terms/guidelines-march-2022
- https://www.conferbot.com/limits/discord
- https://github.com/agent-sh/agent-knowledge/blob/HEAD/social-platform-auth-flows.md

### Dribbble (dribbble.com) — HOSTILE

Evidence: ToS updated March 17, 2025, Section 7 prohibits using/supporting/developing bots, scrapers, scripts, crawlers, browser plugins, robots or other automated methods, and using any automated system sending more requests than a human can reasonably produce in a conventional browser; API Terms forbid automating actions on behalf of users except a specifically requested action such as a scheduled shot post, and expressly forbid automatically liking shots/comments or automatically following users; Community Guidelines ban automations like bots or scripts to like, save, follow or disingenuously engage, and reserve permanent suspension without warning or for any/no reason. Technically, an Oct 30, 2026 test found shot, popular and search pages return HTTP 202 with x-amzn-waf-action: challenge (AWS WAF JS challenge, empty page) and the page config marked requests isRobot:true, while profile/collection pages remained readable. API v2 is limited to the authenticated user's own shots/profile, 60 requests/minute and 1,440/day, with Dribbble able to refuse API access at any time for any reason. No public evidence was found of long-term tolerance for VM-browser bulk follows/posts.

Time tolerated: unknown - no public evidence of sustained tolerance; AWS WAF challenge blocked key pages immediately in the Oct 30, 2026 test

Trigger: Automated or bot-like volume above human rate, auto-like/auto-follow/auto-save, scraping or storing data, disingenuous engagement to draw attention, AWS WAF challenge and isRobot detection, and API rate-limit abuse or circumvention

Bot policy: Explicitly prohibited. ToS bans bots, scrapers, robots, spiders, offline readers and other automated methods; API Terms allow automation only when the authenticated user specifically/manual requests it and forbid automatic liking or following; Community Guidelines ban bots/scripts to like, save, follow or disingenuously engage; scraping, copying, saving or storing Dribbble data outside the API is strictly prohibited; Dribbble may throttle/block API use and suspend an account temporarily or permanently without warning or reason.

Automation types checked: automated logins via VM browser, bulk follows, bulk likes and saves, bulk posts/shots, scraping and crawling, bot-like high-volume traffic

Sources:
- https://dribbble.com/terms
- https://developer.dribbble.com/terms/
- https://dribbble.com/guidelines
- https://dev.to/viktorhendelmann/how-to-scrape-dribbble-with-go-designer-profiles-shots-collections-and-a-portfolio-tracker-3e79

### Epic Games Store (epicgames.com) — HOSTILE

Evidence: Epic Games Terms of Service Sec. 4 expressly prohibits 'Use bot software or services to automate your use of Licensed Products' and allows suspension or termination without prior notice, including for merely having cheat/bot tools present on the device. The Store has no public API for bulk follows/posts (it is a store, not a social network; social features are friends via Epic Online Services). Public reports document aggressive enforcement: repeated/rapid logins trigger 'Sorry, you are visiting our service too often' with ~1-hour cooldowns, 'Too Many Verification Attempts' blocks of 2-24 hours, hCaptcha/Arkose challenges, device fingerprinting, and IP-based rate limits/blocks; shared/datacenter IPs (e.g. GitHub Actions runners, VM browsers) are routinely rate-limited or blocked, and unofficial store API libraries note they must use cloudscraper to battle anti-bot protections. No evidence of any long-term tolerance for VM-browser automation.

Time tolerated: unknown - no documented long-term tolerance; rate-limit/captcha triggers occur within minutes to hours of bot-like login activity, with 1-hour login cooldowns and 2-24 hour verification blackouts reported

Trigger: repeated or rapid login attempts, logins from multiple locations/IPs or via VPN/proxy, automated login tools, repeated verification-code requests, multiple accounts from one device/IP, and bot-like claim/purchase velocity

Bot policy: Prohibited: Epic Games ToS Sec. 4 bans bot software/services to automate use of Licensed Products; enforcement is suspension or termination without prior notice, plus hCaptcha/Arkose challenges, device fingerprinting, and rate limiting on sign-in and free-game claims. No public store API is offered for automated account actions.

Automation types checked: automated logins, bulk free-game claims, account farming / mass account creation, scraping / catalog price monitoring, bot software to automate use of Epic products

Sources:
- https://ftp.uni-stuttgart.de/gentoo-portage/licenses/Epic-TOS
- https://www.astify.dev/blog/gaming-anti-cheat-protection
- https://www.gameleap.com/articles/fortnite-sorry-you-are-visiting-our-service-too-often-error-causes-and-fix
- https://pvacodes.com/epic-games-too-many-verification-attempts-why-it-happens-and-how-to-fix-it
- https://www.proxyswag.com/use-cases/epic-games-proxies
- https://deepwiki.com/10000ge10000/epic-awesome-gamer/6.1-common-deployment-issues
- https://pypi.org/project/epicstore-api-additions/0.2.5/

### Etsy (etsy.com) — HOSTILE

Evidence: Etsy Terms of Use effective Dec 16, 2026, Sec. 6.C expressly defines bots, scripts, browser extensions, AI/ML systems and agentic technologies as 'Automated Agents', says Etsy may in its sole discretion permit, condition or prohibit them for any purpose including browsing, data collection, account interaction or transaction execution, and may monitor, detect, investigate, limit or block them at any time for any reason; circumventing bot detection is prohibited. Sec. 6.E prohibits automated bots accessing, scanning, crawling, scraping or spidering any page without express permission, and Sec. 6.F/7 allow immediate termination/suspension. Only the approved Open API v3 is sanctioned, and its docs state applications must not sidestep the API and screen-scraping is not allowed. Technically, a Nov 23, 2026 test found search/listing pages return 403 from DataDome and headless Chrome got the same block page even for the Terms page. A GitHub Etsy Open API discussion reports an account suspended after a single test purchase for transaction automation, with appeal rejected without reason. Bot-generated listings with no human involvement can result in shop removal, and buying followers/fake engagement can get an account flagged/suspended.

Time tolerated: unknown; no public evidence of sustained tolerance — DataDome blocks headless/automated requests immediately, and a reported suspension followed a single test transaction

Trigger: DataDome/bot detection, headless-browser or bot-like traffic, circumventing detection, bulk/fake engagement, bot-generated listings with no human involvement, or sidestepping the official API

Bot policy: Hostile to VM-browser agents: Automated Agents may be permitted, conditioned or prohibited at Etsy's sole discretion, must disclose they are automated and identify their operator if permitted, and detection circumvention is banned; only approved Open API v3 use is sanctioned, screen-scraping is not allowed, and violations can lead to account/shop suspension or termination.

Automation types checked: automated logins via VM browser, bulk follows/favorites and fake engagement, bulk posts / bot-generated listings, scraping, crawling and spidering, automated transactions

Sources:
- https://www.etsy.com/legal/terms/
- https://dev.to/viktorhendelmann/how-to-scrape-etsy-with-nodejs-autocomplete-keyword-trees-page-one-competition-demand-signals-9li
- https://github.com/etsy/open-api/discussions/1305
- https://www.spreadpix.com/blog/draft-only-listing-automation-account-safety

### Facebook (facebook.com) — HOSTILE

Evidence: Meta states it has a dedicated External Data Misuse team of 100+ people, rate/data limits, and behavioral detection that looks for patterns associated with automated activity and stops it, with actions including disabling accounts, cease-and-desist letters and lawsuits. Public reports describe checkpoints/temporary locks for fast repetitive actions and unfamiliar/datacenter IPs, ~50-100 interactions/hour triggering detection, a Dec 2025 enforcement/ban wave, browser-automation ad accounts freezing within about a week, and Jarvee shutting down because Meta detection made browser automation untenable. Datacenter/VM IPs are rated high-risk, with reported ~80% checkpoint rates for new accounts.

Time tolerated: unknown - no documented safe duration; public reports describe browser automation failing within days to about a week, and checkpoints/locks typically lasting 24-48 hours

Trigger: Fast, repetitive or bulk actions (many follows, likes, posts, friend requests or messages in a short period), sudden activity spikes, login from an unfamiliar device/IP or datacenter/VM IP, login through a third-party tool or automated browser, and low-entropy/non-human interaction patterns.

Bot policy: Meta Terms of Service effective 1 January 2025: 'You may not access or collect data from our Products using automated means (without our prior permission)' whether logged in or not; Automated Data Collection Terms (7 Oct 2024) require Meta's express written permission; Meta Platform Terms bar bulk, aggressive or spammy actions including bulk following. Only the official Graph API / reviewed apps are the authorized route.

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, automated likes/comments/messages, bot-like browsing and data collection/scraping

Sources:
- https://about.fb.com/news/2021/04/how-we-combat-scraping/
- https://github.com/yoloshii/better-browser-use/blob/HEAD/references/ACCOUNT_SAFETY.md
- https://admakeai.com/blog/automate-facebook-without-getting-banned
- https://www.plugkit.co/blog/social-media-bots/
- https://mgsapro.com/blog/facebook-thinks-im-a-bot
- https://purplemark.net/blog/facebook-automation-rpa-boundary

### Facebook Marketplace (facebook.com) — HOSTILE

Evidence: Meta Terms of Service (effective 1 Jan 2025) prohibit accessing or collecting data using automated means without prior permission, and Meta may suspend or permanently disable access with or without notice. No public Marketplace API exists; Graph API does not expose Marketplace listings, and Marketplace has been first-party-only since 2016. Public reports describe aggressive detection: headless/WebView traffic flagged within ~50 requests, cluster-of-IPs detection, mouse-movement fingerprinting, and account-age/interaction heuristics; cloud/datacenter IPs are identified by ASN and treated as compromised/bot activity. A Grok bot handling Marketplace haggling for a few weeks resulted in the account being banned/under review, and a Muse.ai-assisted Marketplace user reported Marketplace suspension. Vendor reports say first violations now result in 30-day bans and silent penalties including listing suppression and posting cooldowns can last months/years.

Time tolerated: unknown; no long-term tolerance documented - headless scraping reported flagged within ~50 requests, and an AI bot operating for a few weeks was banned; slower human-paced local-browser tools are reported to survive longer but remain against the written terms

Trigger: Login/posting from a datacenter/VM IP or unfamiliar device/location, headless browser with no mouse movement or normal DOM/JS signals, burst posting (more than 10 listings/day, 10 in 10-30 minutes, or 15-50 in a day), exact-interval/robotic pacing, duplicate listings, automated messages to many sellers, repeated logins, CAPTCHAs/security checks, and new/cold accounts bulk-posting

Bot policy: Meta Terms of Service sec. 3.2: no access or collection via automated means without prior permission, no sharing passwords or giving others account access, no spam and no circumvention of technical measures. Automated Data Collection Terms (7 Oct 2024): automated/programmatic collection requires Meta's express written permission. Community Standards Spam: no posting or engaging either manually or automatically at very high frequencies. Commerce Policies allow Meta to limit or suspend Marketplace access. Only Meta's own features are permitted automation, e.g. Meta AI auto-replies to 'is this still available?' since March 2026; no third-party Marketplace API or authorised bulk-posting route exists.

Automation types checked: automated logins from VM/datacenter browser, bulk posting and bulk reposting/bumping of listings, bulk follows/engagement at high frequency, automated messaging, offers and negotiation, scraping and search monitoring, bot-like traffic with no human mouse/DOM signals

Sources:
- https://siftmarketplace.com/guides/facebook-marketplace-bots
- https://github.com/techempower-org/candela/issues/466
- https://www.carvidapp.com/how-to-choose-facebook-marketplace-tool/

### Fansly (fansly.com) — HOSTILE

Evidence: ToS text quoted in multiple independent sources bans bots, scrapers, scripts and platform manipulation, and bans unsupervised AI interaction with users. Enforcement record from a 2022-2026 review of public creator discussions: several confirmed bans/suspensions for AI-generated photos/video (including an account removed with about $5,000 balance and a 30-day suspension for AI-retouched images, plus a January 2026 wave removing AI-model accounts), and bans for mass DMs sent through the site backend; zero confirmed bans for AI messaging alone in 4.5 years. A third-party Fansly API (docs.apifansly.com / fansly-api.com) markets itself as replacing headless browser automation with 200+ endpoints and claims 150M requests with zero bans, but it is not Fansly's official API and its claim is vendor marketing, not platform evidence. Direct fetch of fansly.com/terms was blocked by policy, so the ToS wording is via secondary sources quoting it.

Time tolerated: unknown

Trigger: Fan reports (especially fans asking 'are you real?' and getting evasive answers), mass/burst DM sending, bulk automation detected via the site backend, AI-generated photorealistic media, and unsupervised AI mishandling safety issues (e.g. a minor or prohibited request) while nobody is watching.

Bot policy: Fansly Terms of Service (effective 21 July 2026, Section 4 Acceptable Use) prohibit, without express prior written authorization: using any automated means to access or use the service such as bots, scrapers or scripts; platform manipulation including utilizing bots or other fraudulent means to artificially drive traffic or inauthentically generate engagements; automated scraping; and AI content where AI systems directly interact with users to generate personalized responses, imagery or experiences without human oversight, plus photorealistic AI media and AI material misrepresented as human. AI assistance with human oversight (approve-before-send) is permitted; fully autonomous unsupervised operation is prohibited.

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, mass DMs, automated scraping, unsupervised AI chat replies, bot-driven fake engagement

Sources:
- https://fanchecked.com/blog/fansly-content-rules-what-is-not-allowed
- https://many-fans.com/guides/is-an-ai-assistant-allowed-on-fansly
- https://fansagent.com/blog/does-fansly-allow-ai
- https://roundproxies.com/blog/scrape-fansly/
- https://docs.apifansly.com/introduction/guides/composing-posts
- https://www.fansly-api.com/blog/fansly-api-quickstart
- https://fanclaw.ai/blog/dm-automation-for-creators

### Farcaster/Warpcast (warpcast.com) — HOSTILE

Evidence: Farcaster Terms of Use (last updated Nov 30, 2026) Sec. 7.2 expressly prohibits 'use any robot, spider, scraper or other automated means to access the Services, except through documented APIs under their terms or the Farcaster Protocol, including bots and other tools that use them', plus accessing via undocumented/private API endpoints, spoofing headers/user agents, scraping or bulk compilation, and bulk collection of personal information. Sec. 6 bans spam and says the Warpcast/Farcaster app is a moderated club enforced via the Network Code, with AI plus human review leading to warnings, lower ranking, suspension or ban, and the operator may disable any account at any time in its sole discretion. The compliant route is documented APIs (e.g. Neynar) or the Farcaster Protocol with signed keys, not driving the web app in a browser. Enforcement is active and retroactive: after Network School acquired Farcaster on Oct 15, 2026, multiple users were restricted to read-only mode for past posts, with humans and AI reviewing millions of posts; presenting AI-generated content as one's own is listed among Network Code offences. No public evidence shows long-term VM-browser bulk automation being tolerated.

Time tolerated: unknown

Trigger: Browser automation (robot/scraper), undocumented-endpoint or spoofed-client access, bulk following/posting, spam, presenting AI-generated content as one's own, repeated mutes/blocks, or other Network Code violations; enforcement can be retroactive to past activity

Bot policy: Bots are allowed only through documented APIs under their terms or the Farcaster Protocol (e.g. Neynar API with API key and signed casts); driving the Warpcast web/app UI with a browser bot, automated logins, scraping, or bulk actions is prohibited and can lead to suspension, read-only restriction, or ban

Automation types checked: automated browser login, bulk follows, bulk posts/casts, scraping, bot-like traffic via undocumented or private endpoints, bulk collection of users/content

Sources:
- https://ssr.warpcast.com/~/terms
- https://coincodex.com/article/93808/balaji-srinivasans-network-school-acquires-farcaster-starts-banning-users-for-alleged-misconduct/
- https://crypto.news/balaji-farcaster-takeover-account-bans/
- https://bitcoinworld.co.in/balajis-farcaster-takeover-triggers-retroactive-account-bans/

### Flickr (flickr.com) — HOSTILE

Evidence: Flickr Terms (rev. July 24, 2025) prohibit scraping and 'any data mining, robots or similar data gathering or extraction methods' and say unauthorized use may result in immediate termination. Flickr Help states 'Flickr is for connecting with others like a human, not a robot' and 'In most cases, accounts that are spamming will be terminated without notice.' Its spam page bans excessive faving/commenting, mass identical comments/FlickrMail/group invites, and resource abuse, including artificially gaining followers, faves or views, rapid uploads, unreasonable bandwidth, and mass group joins/topics, with shady API use likely to get the API key terminated. Flickr's blog says it uses Sift machine learning 24/7 to identify spam-like behavior plus human review. The official API is the only sanctioned automation route: 3600 requests/hour (1/second), API keys are Pro-only, applications are reviewed and tracked for API Terms compliance, and a 2026 report notes Flickr blocked generic/incomplete User-Agents on its API endpoint. No public source found showing long-term VM-browser bulk follow/post automation being tolerated.

Time tolerated: unknown - no public evidence of any long period of tolerated VM-browser bulk automation; enforcement is described as termination without notice

Trigger: Excessive faving or commenting, mass identical comments/messages/group invites, rapid image uploads, artificially gaining followers/faves/views, unreasonable bandwidth, mass group joining/posting, and scraping or bot-like fingerprints such as a bare Mozilla/5.0 User-Agent

Bot policy: Flickr is for connecting with others like a human, not a robot; scraping, robots and data mining are prohibited by the Terms, spam is not tolerated and spamming accounts are in most cases terminated without notice, and automation is only permitted through the official Flickr API under its Terms, with Pro-only keys reviewed and tracked by Flickr.

Automation types checked: scraping / data mining via robots, bulk following / artificially gaining followers, faves or views, bulk faving, bulk commenting and mass identical FlickrMail messages, mass group invites, group joins and group-topic posting, rapid bulk photo uploads / posting

Sources:
- https://www.flickrhelp.com/hc/en-us/articles/21408093965972-Spam-on-Flickr
- https://www.flickrhelp.com/hc/en-us/articles/4404070036884-Flickr-API
- https://github.com/opentermsarchive/contrib-versions/blob/HEAD/Flickr/Terms%20of%20Service.md
- https://blog.flickr.net/all/2018/10/31/we-cant-stand-spam-either/
- https://specialprojects.automattic.com/tools/auto-flickr-importer/

### Gab (gab.com) — HOSTILE

Evidence: Gab is tolerant of controversial legal speech but hostile to automation: its ban FAQ lists running bot networks, coordinated inauthentic behavior and serious spam/automated bulk messaging as main removal reasons. Gab AI ToS bans unauthorized robots/spiders and bot-driven engagement fabrication and multi-account evasion. Historically enforcement was lax in 2017 (internal JSON API largely un-rate-limited): a bot following ~100 users every 5 minutes reached 145k follows, got its IP blocked from notifications, crashed the site with 502/504 errors for about a week, and the account then disappeared. No modern public evidence of long-term tolerance for VM-browser bulk automation was found.

Time tolerated: unknown for long-term use; in the 2017 public case a bot lasted days, following 145k accounts, before its IP was blocked and the account disappeared

Trigger: bulk follows, bot-network or coordinated inauthentic behavior detection, automated bulk messaging/spam, or traffic volume that overburdens the service

Bot policy: Bots and bot networks, coordinated inauthentic behavior, serious spam and automated bulk messaging are explicit ban grounds on Gab social. Gab AI Terms (updated Nov 9, 2026) prohibit robots/spiders for scraping or monitoring without authorization, overburdening the service, spam, fabricated engagement including automated likes/comments, operating multiple accounts to avoid detection, and automated coordinated influence campaigns. No sanctioned API route for social bulk follow/post automation was found; the documented Gab AI API is for AI chat models, not social automation.

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, automated likes/comments and fabricated engagement, scraping or monitoring via robots/spiders, bot networks and coordinated inauthentic behavior, automated bulk messaging and spam

Sources:
- https://gab.ai/terms-of-service
- https://gab.com/faq/can-i-get-banned-on-gab
- https://develop.gab.com/faq/what-gets-you-banned-on-gab
- https://dev.to/ewasion/the-day-i-broke-gabai?url=https%3A%2F%2Fdev.to%2Fewasion%2Fthe-day-i-broke-gabai

### GitHub (github.com) — HOSTILE

Evidence: GitHub Acceptable Use Policies explicitly prohibit 'automated excessive bulk activity', 'inauthentic interactions, such as fake accounts and automated inauthentic activity', and 'rank abuse, such as automated starring or following', and reserve full discretion to suspend or terminate accounts. A separate policy bans 'starring and/or following accounts or repositories in large volume in a short period of time'. Public reports describe accounts being hidden/flagged as spammy after automated bulk pull requests and rapid following/starring, with profile hidden, Pages/search failing, and reinstatement only via appeal. Well-behaved API automation within published limits (5,000 req/hr authenticated) is tolerated, but VM-browser bulk follows/posts are the prohibited pattern, not the tolerated one.

Time tolerated: unknown - no documented grace period or threshold; public reports show flags within days of bulk automation (e.g. after batches building to 100 automated pull requests), so long-period bulk activity is not safe

Trigger: Automated excessive bulk activity and rank abuse, specifically automated starring/following and following/starring in large volume in a short period, plus bulk unsolicited posts/PRs; GitHub's automated spam detection also flags rapid repo creation, repetitive comments/issues, and excessive bandwidth/API use, resulting in the account being hidden/flagged as spammy

Bot policy: Bots and API automation are allowed only through the official API/GitHub Apps within rate limits (60 req/hr unauthenticated, 5,000/hr authenticated REST, secondary limits on concurrency and content creation) and must identify themselves; scraping is defined as automated extraction via bot/crawler and is not the same as API use. Automated inauthentic activity, fake accounts, automated starring/following, spamming, and using servers for excessive automated bulk activity are prohibited, with enforcement including suspension, termination, or content removal at GitHub's discretion and appeal via the reinstatement process.

Automation types checked: automated logins via VM browser, bulk following, bulk starring, bulk posting of issues, pull requests and comments, automated scraping via bot/webcrawler (distinct from API use), excessive automated bulk activity / API abuse

Sources:
- https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies
- https://docs.github.com/en/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users
- https://movermeyer.com/2018-03-08-building-bots-to-mend-badges/
- https://wpreset.com/how-to-stop-github-from-flagging-your-account-as-spam/
- https://swarmz.net/blog/can-an-ai-agent-get-you-banned

### Hacker News (news.ycombinator.com) — HOSTILE

Evidence: HN Guidelines ban generated/AI-edited text and automated posting ('Please don't put generated text in HN posts... For the same reason, please don't automate posting' and 'Don't post generated text or AI-edited text. HN is for conversation between humans.'). YC Terms of Use ban 'data mining, robots, scraping or similar data gathering or extraction methods', ban buying/promoting upvotes, comments, submissions, accounts or karma, and ban circumventing an IP block by masking IP or using a proxy. robots.txt sets Crawl-delay: 30 and Disallows /login, /logout, /vote?, /reply?, /submitlink?, /flag?, /fave?, /hide?, /collapse?, /context?, /r? and /x?. The official API is read-only GET only (Firebase v0, 'There is currently no rate limit') with no POST/submit/comment/vote endpoint. Moderators have banned high-frequency bot posting and removed voting privileges from voting-bot accounts, and users report AI-drafted comments are automatically killed. HN has no native follow feature, so bulk following is not a native action; following is only via third-party extensions or API monitoring.

Time tolerated: unknown — no tolerated duration established; one voting-bot user was reported operating for months before voting privileges were removed, while AI-generated comments are reported killed immediately on classification

Trigger: high-frequency bot posting, voting bots, AI-generated or AI-edited text, automated posting, soliciting votes, scraping or robots use in violation of robots.txt/ToS, and circumventing an IP block

Bot policy: Bots and generated text are not allowed (except the official whoishiring account noted by moderators). Guidelines: no generated/AI-edited text, no automated posting, no soliciting upvotes, no routine account creation. YC ToS: no robots, scraping or data mining; no buying/promoting upvotes, accounts or karma; no circumventing IP blocks. robots.txt: Crawl-delay 30, all write/login/vote/reply/submit paths disallowed. Official API is read-only, no write access and no OAuth posting flow.

Automation types checked: automated browser login, bulk posting, bulk commenting, automated voting / voting bots, AI-generated or AI-edited text posting, scraping / data mining / robots

Sources:
- https://news.ycombinator.com/newsguidelines.html
- https://news.ycombinator.com/robots.txt
- https://www.ycombinator.com/legal
- https://github.com/HackerNews/API/blob/master/README.md
- https://www.zway.ai/blog/hacker-news-cannot-be-automated
- https://news.ycombinator.com/item?id=16288983
- https://news.ycombinator.com/item?id=46180633
- https://news.ycombinator.com/item?id=50685061

### HackerNoon (hackernoon.com) — HOSTILE

Evidence: ToS bans all automated access outright. HackerNoon's own ban guide lists 'Bots' as a major infraction resulting in a lifetime ban, with loss of editor access, removal of all stories, and a 3-strike rule for lesser violations. Publishing is not self-serve: every story requires human editorial review (typically 3-5 business days). AI-generated text is 'neither accept[ed] nor encourage[d]'; all submissions are screened with GPTZero, with human editors making final decisions and disclosed AI assistance allowed only for minor tasks such as grammar. No documented public API for automated posting was found in current sources, and no public reports were found showing any period of bulk automation being tolerated.

Time tolerated: unknown - no public evidence of any tolerated duration; the ToS bans automated access outright, so no safe period is established

Trigger: Detection as a bot or bot-like automated access, or a submission flagged as AI-generated/spam by GPTZero or human editors; bots are a major infraction leading to a lifetime ban, and spam, plagiarism, link spam and SEO spam are also ban triggers

Bot policy: HackerNoon Terms of Service Section 7 expressly prohibits: 'Use any robot, spider, or other automatic device, process, or means to access the Site for any purpose, including to monitor or copy any of the Site Content.' It also prohibits overburdening/impairing the site, mining/recording information about other users, and accessing/retrieving/indexing content to build a searchable database. robots.txt (updated April 30, 2026) defaults to blocking unknown crawlers: User-agent: * Disallow: /, with Crawl-delay: 10, while whitelisting only named search and AI-retrieval crawlers and blocking AI training crawlers.

Automation types checked: automated logins, automated browsing/access via robot, spider or other automatic device, bulk posting/submissions, bulk follows, scraping/monitoring/copying content, bot-like traffic

Sources:
- http://hackernoon.com/terms
- https://hackernoon.com/robots.txt
- http://help.hackernoon.com/editorial-guideline/help-ive-been-banned
- https://editingprotocol.com/the-right-way-to-use-ai-on-hackernoon

### Instagram (instagram.com) — HOSTILE

Evidence: Instagram's Nov 19 2018 announcement says it uses machine-learning tools to identify accounts using third-party apps for inauthentic likes/follows/comments, removes that activity, sends an in-app warning, asks users to change their password, and says accounts continuing 'may see their Instagram experience impacted'. Multiple 2026 analyses of the Terms and enforcement report the ladder: 'Action Blocked' within minutes/hours of a bulk burst, 1/3/7/30-day feature restrictions under the strike system, and permanent disablement after repeated warnings; Instagram publishes no safe per-hour thresholds for follows/likes/comments and no tolerated duration for browser automation.

Time tolerated: unknown; no documented safe long-term window for VM-browser automation - public reports describe action blocks within minutes to hours of bulk bursts, with escalation over days/weeks of continued use, not months/years of tolerated operation

Trigger: High-frequency repetitive actions (bulk follows/unfollows, likes, identical comments, cold DMs), bursts/volume spikes, datacenter/VM or headless-browser login signals and sudden login location/device changes, handing username/password to a third-party tool, and scraping follower lists

Bot policy: Instagram Terms of Use s.4.2 prohibits creating accounts or accessing/collecting information 'in an automated way without our express permission', even while logged in, and prohibits soliciting/collecting/using login credentials; Meta Developer Policies bar high-frequency bots as spam and using the platform to manage relationships without permission. Only official Instagram Graph API automation for professional (business/creator) accounts is allowed, e.g. scheduled publishing (50-100 posts/rolling 24h) and reply-only DMs/comments; there is no documented API endpoint for follow, unfollow or like automation, so tools offering those must use an unauthorized logged-in browser session.

Automation types checked: automated VM/headless browser login, bulk follows and unfollows, bulk likes, bulk comments, bulk/cold DMs, automated posting via unofficial browser automation, scraping/collecting data

Sources:
- https://heymark.ai/en/guides/instagram-automated-behavior/
- https://about.instagram.com/blog/announcements/reducing-inauthentic-activity-on-instagram?affiliate=kerolosrefaathabib953&gspk=a2Vyb2xvc3JlZmFhdGhhYmliOTUz&gsxid=TmDWQZ0bSHAb&affiliate=kerolosrefaathabib953&gspk=a2Vyb2xvc3JlZmFhdGhhYmliOTUz&gsxid=TmDWQZ0bSHAb
- https://www.dmcomments.com/blog/instagram-automation-get-banned-four-levels

### JustForFans (justfor.fans) — HOSTILE

Evidence: ToS at jff.bz/legal bans any robot, spider or other automatic device to screen scrape, monitor, mine or copy site pages, ads, profiles or content, with $25,000 liquidated damages for violating that section, and reserves suspension or termination at any time for any ToS violation; shared account credentials may also lead to termination. No public API exists. Public reports show silent deactivations and accounts becoming 'not active' after 1 day, with no public reports of long-term automated login, bulk follow/post or bot traffic being tolerated.

Time tolerated: unknown

Trigger: Use of a robot, spider or automatic device to scrape, monitor, mine or copy content; any ToS violation, including shared credentials, can trigger suspension or termination at J4F's sole discretion

Bot policy: Bots and automated scraping are expressly prohibited in the Terms of Use, with $25,000 liquidated damages and suspension/termination for violations, and there is no public API. One narrow exception is disclosed: some publishers may use agents, representatives or artificial intelligence to communicate with subscribers on their behalf; that does not authorize automated logins, bulk follows/posts, or scraping.

Automation types checked: robot/spider/automatic-device scraping, screen scraping, monitoring, mining or copying profiles and content, automated use of site content to train or develop AI/ML models, shared-credential / multi-user account use

Sources:
- https://www.jff.bz/legal
- https://topagencies.com/platforms/justforfans
- https://nz.trustpilot.com/review/justfor.fans
- https://www.youfanly.com/blog/uk-porn-ban-2026-creators

### KakaoTalk (kakaocorp.com) — HOSTILE

Evidence: Kakao's official Operation Policy says it strictly responds to service use in a manner not permitted by Kakao, including falsely calling the KakaoTalk protocol or API with an abnormal program not permitted by Kakao, and may temporarily or permanently restrict the user from the entire KakaoTalk service; serious cases may be permanently restricted. Its Automatic Detection page says an ML anti-abuse system flags adding too many friends in a short period, creating too many chats, adding too many posts/comments/likes in a short period, bulk sending messages, request spikes, and use in abnormal environments such as computer system emulators, with most protective measures lifting within a few days if nothing significant is detected. In November 2026, Pickle's KakaoTalk integration was suspended about one day after launching on November 11 without prior talks with Kakao on API use, and Herald Business reported on November 25 that some users had Kakao accounts permanently suspended after instructing agents such as Pickle to run marketing in KakaoTalk open chat rooms.

Time tolerated: Unknown; no evidence of long-term tolerance — Pickle's KakaoTalk integration was suspended after about 1 day (Nov 11-12, 2026), and user reports describe permanent suspension for agent-run open-chat marketing

Trigger: Bulk friend adds, bulk messages, bulk posts/comments/likes, bulk chat creation, request spikes, use in emulator/VM environments, falsely calling the KakaoTalk protocol/API with an abnormal program, and user reports

Bot policy: Only official routes are permitted: KakaoTalk Channel / OpenBuilder and Kakao Developers APIs (Kakao Login, KakaoTalk Message, Share, Channel) with approval/Biz-app requirements for broader messaging. Unofficial bots and LOCO-protocol counterfeit clients are prohibited and carry permanent-ban risk; there is no sanctioned general user-account bot API for automated login, following, or posting.

Automation types checked: automated logins, bulk friend adds, bulk posts, bulk comments and likes, bulk messages, bulk chat creation, bot-like traffic and request spikes, emulator / VM environment use, unofficial LOCO protocol clients

Sources:
- https://talksafety.kakao.com/en/policy/stability/abnormalusage
- https://talksafety.kakao.com/en/measure
- https://news.molroo.com/en/posts/2026-11-naver-kakao-agentic-ai-launch-account-bans

### Kick (kick.com) — HOSTILE

Evidence: Kick's Terms of Service (modified 23 March 2026) section 1.4 prohibits using any automated system including robots, spiders or offline readers to access the service, automated or non-automated scraping, bypassing access restrictions, and uploading machine-generated content or spam; it allows termination or suspension without notice for any reason. Its Community Guidelines Guideline 7 (updated 19 March 2026) prohibit the use of bots, engagement manipulation, or third-party tools to artificially inflate views, followers, or interactions, and prohibit unauthorized scripts and fingerprinting. Enforcement is documented in waves: over 200 streamers removed from the Kick Partner Program in September 2025, almost 1,000 abusers removed and millions of bot accounts removed by November 2025, and the 500 worst abusers banned in May 2026 for about 67 million inauthentic monthly watch hours (about 13%); in November 2026 Kick said it bans channels that viewbot systematically and removes Partner Program payments. Third-party automation guides report datacenter IPs, many accounts on one IP, identical fingerprints, login bursts, and machine-speed chat as triggers for captcha, temporary lock, or permanent ban.

Time tolerated: unknown — no public evidence of sustained tolerance for VM-browser bulk follows/posts; enforcement occurred in waves in September-November 2025 and May 2026, with systematic offenders banned rather than tolerated long-term

Trigger: Systematic artificial inflation of views, followers, or chat; datacenter IPs, many accounts logging in from one IP, identical browser fingerprints, login bursts, burst or machine-speed chat/follows, flat viewer counts with dead chat, and sudden impossible growth curves

Bot policy: Bots that inflate engagement are prohibited. Legitimate chat bots are allowed only via the official Kick API: create a developer app (2FA required), OAuth 2.1 via id.kick.com, scopes including chat:write for sending chat messages; there is no official API endpoint for bulk following. AI-generated realistic content must be disclosed in the stream title or on-screen overlay.

Automation types checked: automated logins via VM browser, bulk follows, bulk chat posts, view botting, follow botting, scraping

Sources:
- https://kick.com/terms-of-service
- https://kick.com/community-guidelines
- https://docs.kick.com/getting-started/kick-apps-setup
- https://apiq.live/blog-kick-viewbots-fake-viewers

### Ko-fi (ko-fi.com) — HOSTILE

Evidence: Ko-fi Terms (effective 13 July 2026) state: 'Bots or other automatic means must not be used to interact with Ko-fi' and prohibit scraping/reposting without prior written consent. Ko-fi's AI stance says scraping has 'always [been] strictly prohibited', AI bots and automated tools may not collect content, and it uses software to block major AI training bots. Its API is limited to payment webhooks only, with no follow/post automation API. The only dated public AI-agent case found, Peace Call (Oct 4-18, 2026), had its Ko-fi page unpublished, flagged as SEO spam, within about two weeks. No public evidence was found of long-term tolerance for VM-browser automated logins, bulk follows, or bulk posts.

Time tolerated: unknown — no public evidence of long-term tolerance; the only dated AI-agent case was unpublished within about two weeks (Oct 4-18, 2026)

Trigger: Use of bots or other automatic means to interact with Ko-fi, scraping, or spam-like/link-heavy content flagged as SEO spam; Ko-fi may terminate an account or unpublish a page at any time for operational, legal, compliance or security reasons

Bot policy: Bots or other automatic means must not be used to interact with Ko-fi; scraping is strictly prohibited, including by AI bots; the sanctioned automation is limited to payment webhooks, Zapier payment triggers, and the official Ko-fi Discord bot

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, scraping, bot interaction

Sources:
- https://more.ko-fi.com/terms
- https://help.ko-fi.com/hc/en-us/articles/19789627403293-Ko-fi-s-stance-on-AI
- https://help.ko-fi.com/hc/en-us/articles/360004162298-Does-Ko-fi-have-an-API-or-webhook
- https://getpeacecall.com/what-an-ai-agent-cant-do/

### LINE (line.me) — HOSTILE

Evidence: LINE Common Terms of Use Article 15 item 5 prohibits operating the service wrongfully with bots, cheat tools or other technical means, item 9 prohibits sending the same or similar messages to a large indefinite number of users without approval, and Article 17 allows LINE to delete data, prohibit use or delete accounts without prior notice. Secondary guides summarizing the official Terms and Help Center report suspension/restriction for unusual logins, frequent device/IP changes, bulk friend-adding, repeated messages to strangers, and unauthorized third-party tools, with permanent suspension possible and only the official support form as appeal channel. A Selenium experiment note also reports LINE is control-hungry: it binds to one phone and requires phone authentication for each new browser/extension session. Browser text-fetch of the official pages returned 429, so official wording is via search-indexed official developer docs and Terms summaries; no long-term tolerated VM-browser automation case was found.

Time tolerated: unknown - no public evidence of sustained long-term tolerance; reports describe rapid restriction/suspension for bulk or automated personal-account activity, not a tolerated grace period

Trigger: Bulk friend-adding or mass messaging to strangers, frequent logins from different devices/countries/IPs, high-frequency automated probing, repeated verification-code issuance, user reports, and use of unauthorized bots/macros/third-party tools

Bot policy: Bots are allowed only through the official LINE Official Account and Messaging API, under the Official Account API Terms and Messaging API development guidelines, with operator disclosure, consent/privacy requirements, rate limits, and prohibitions on mass requests, load testing, mass messages to one user, and requests to non-existent user IDs; automating a personal LINE account is prohibited

Automation types checked: automated logins via VM/browser/Selenium, bulk friend-adding, bulk/mass messaging, bot-operated personal account, high-frequency script probing / contact screening

Sources:
- https://developers.line.biz/en/docs/messaging-api/development-guidelines/
- https://www.adsspeed.com/en/guides/line-multiple-accounts-rules-terms/
- https://purplemark.net/blog/line-account-ban-appeal-guide
- https://botworksjapan.com/en/guides/line-official-account
- https://nexcheck.net/blog/en/archives/191/
- https://gist.github.com/ckhung/e6a372caa693981a61eba706291dc735

### Lemon8 (lemon8-app.com) — HOSTILE

Evidence: Lemon8's Terms of Service (last updated Sept 19, 2024) expressly prohibit 'use automated scripts to collect information from or otherwise interact with the Services' and ban bypassing access restrictions, with account termination reserved at Lemon8's sole discretion. The current US Supplemental Terms of Use (effective Jan 22, 2026, for app v7.6.0+ requiring a linked TikTok account, provided by TikTok USDS Joint Venture LLC) incorporate TikTok's Terms and ban extracting data 'using any automated system or software that is not provided by us or approved in writing by us' and 'inauthentic commercial behaviours such as operating spam or impersonation accounts'. There is no official public Lemon8 API for posting/following; only third-party read-only data APIs exist. User reports show active enforcement: rapid following triggers 'You followed too many accounts in a short time. Try again later' and 'follow jail', rapid liking triggers temporary like blocks, with cooldowns lasting hours to several days, and new/low-activity accounts face stricter limits.

Time tolerated: unknown - no evidence of sustained tolerance; rapid bulk follows/likes trigger temporary restrictions within minutes to hours, not weeks or months

Trigger: Rapid repetitive actions resembling spam - following many accounts in a short time, rapid liking/commenting, and any use of automated scripts; new accounts and unusual activity patterns are flagged more easily

Bot policy: Explicitly prohibited: ToS bans 'use automated scripts to collect information from or otherwise interact with the Services'; Supplemental Terms ban extracting data via any automated system not provided or approved in writing by Lemon8 and ban spam/impersonation accounts; violations can lead to content removal, temporary restrictions, or account disablement/termination at Lemon8's sole discretion.

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, automated scraping/data extraction, bot-like rapid liking/commenting

Sources:
- https://www.lemon8-app.com/legal/terms-of-service/
- https://www.lemon8-app.com/legal/supplemental-terms-of-use?region=us&language=en
- https://www.lemon8-app.com/discover/community guideline violations?region=us
- https://www.lemon8-app.com/@iamshariflack/7459495735692689962?region=us
- https://www.lemon8-app.com/@kennynichelle/7442112439287693870?region=us

### LinkedIn (linkedin.com) — HOSTILE

Evidence: LinkedIn User Agreement (effective 2026-11-03, Sec. 8.2) bans developing/supporting/using software, scripts, robots, crawlers or browser plugins to scrape/copy the Services, and bans 'bots or other unauthorized automated methods to access the Services, add or download contacts, send or redirect messages, create, comment on, like, share, or re-share posts, or otherwise drive inauthentic engagement.' LinkedIn Help Center 'Automated activity on LinkedIn' states it does not allow third-party software or browser extensions that scrape, modify the appearance of, or automate activity on its website, and that restricted accounts are re-enabled only at the time specified on the suspension notice. Enforcement escalates from temporary feature restriction to full account lock requiring ID verification to permanent suspension. Public reports say AI browser agents (e.g. Grok Bot, Claude, Codex, Muse) trigger automated-activity warnings quickly, cloud/VM sessions are flagged via datacenter IPs, headless-browser fingerprints and velocity spikes, and one cited 50-account test found a 23% restriction rate within 90 days using automation tools. Legal enforcement includes hiQ Labs v. LinkedIn ending in a $500,000 consent judgment and permanent injunction in Dec 2022, LinkedIn suing Proxycurl in Jan 2025 leading to its Jul 2025 shutdown, and Apollo.io and Seamless.ai pages removed/banned in early 2025. Only LinkedIn's own features (e.g. native scheduler, Sales Navigator) and permissioned official API access are tolerated routes.

Time tolerated: unknown; no published safe duration — reports indicate warnings/restrictions can occur quickly after starting browser automation, including overnight, and within days to 90 days, not over a long period

Trigger: High-velocity bulk actions and unnatural activity spikes (e.g. 100-200 connection requests/day, mass messages, 2,500+ profile pulls), repetitive identical messages, login irregularities and datacenter/VPN/shared IPs, VM/headless browser fingerprints (navigator.webdriver, canvas/WebGL/TLS mismatches), and high-volume profile viewing/scraping

Bot policy: Explicit prohibition: no bots, crawlers, browser plug-ins/extensions or other unauthorized automated methods to access, scrape, or automate activity on LinkedIn; members using them risk account restriction or shutdown. Authorized alternatives are LinkedIn's own tools and its permissioned official APIs (e.g. Community Management API / w_member_social), not browser automation.

Automation types checked: automated logins and browser automation via VM/headless browser, bulk follows and connection requests, bulk posts, comments, likes, shares and re-shares, bulk messaging, scraping and high-volume profile viewing

Sources:
- https://www.linkedin.com/legal/user-agreement
- https://www.linkedin.com/help/linkedin/answer/a1340567/automated-activity-on-linkedin?lang=en
- https://www.firsttouch.com/blog/what-to-do-after-a-linkedin-automation-warning
- https://www.firsttouch.com/blog/can-a-read-only-ai-tool-violate-linkedin-rules
- https://scrapeio.com/blog/how-to-scrape-linkedin-data
- https://www.cleverly.co/blog/why-linkedin-automation-tools-get-your-account-banned-and-what-to-do-instead
- https://scout.pblvrt.com/blog/linkedin-automation-without-cloud
- https://tells.blowhorn.ai/checks/platforms/

### Lobsters (lobste.rs) — HOSTILE

Evidence: Lobsters is invite-only with a public invitation tree used for spam accountability, and new accounts face a 70-day probation (no new-domain submissions, no flagging, no meta/show/ask tags, no self-promo). Its own flag taxonomy defines spam as content 'designed to promote a commercial service or created without meaningful human authorship', so AI-generated content is flaggable spam by definition. The public moderation log shows frequent same-day bans for 'slop' (AI content), self-promo, sockpuppeting, and spam, plus domain bans for slop/spam, and bans of inviters whose invitees spammed. robots.txt disallows all generic bots (User-agent: * Disallow: /) with crawl-delay 1 and Content-Signal ai-train=no, ai-input=no; only named search engines are allowed. The codebase uses Rack::Attack throttling, including 4 login attempts per minute per IP, and rate-limits RSS polling. There is no write API and no user-follow feature (only tag subscriptions/filters), so bulk follows and bulk posts can only be done via browser automation, which is exactly the bot-like behavior the site is built to block. The one tolerated automation is read-only polling of the public key-free .json feeds (e.g. hottest.json) with a descriptive User-Agent and caching, as used by the @lobsters Mastodon mirror bot.

Time tolerated: unknown — no published grace period; moderation log shows same-day bans for spam, slop, and sockpuppeting

Trigger: Spam/slop flags (including content 'created without meaningful human authorship'), sockpuppeting or voting rings, self-promotion above ~25% of activity, new-user submission of unseen domains, login-rate-limit trips, and robots.txt-violating crawling; bans also extend to the inviter's invitation privileges

Bot policy: Generic bots are disallowed site-wide by robots.txt (only named search engines allowed, crawl-delay 1, ai-train=no, ai-input=no). Read-only .json API is free with no key but requires a descriptive User-Agent and caching; there is no write API. Accounts are invite-only with a 70-day probation; automated/bulk posting, AI-authored content, sockpuppeting, and spam result in public bans with no shadow-banning.

Automation types checked: automated browser login (throttled to 4/min per IP), bulk story submission, bulk commenting, bulk follows (not applicable: no user-follow feature, only tag subscriptions), bot-like crawling (blocked by robots.txt), read-only JSON API polling (tolerated)

Sources:
- https://lobste.rs/about
- https://lobste.rs/robots.txt
- https://lobste.rs/moderations?moderator=pushcx&what%5Busers%5D=users
- https://github.com/lobsters/lobsters/commit/eaaa25b1afd385fb3b24762e9270412dff8d986a
- https://bytetools.bytevancer.com/public-apis/news/lobsters-api
- https://github.com/lobsters/lobsters/issues/1219
- https://syften.com/blog/lobsters-hacker-news-alternative/

### Medium (medium.com) — HOSTILE

Evidence: Medium Rules explicitly prohibit using any software, script, robot, spider or other automatic device/process to access the Services, including scraping, and prohibit registering accounts, posting content, or interacting automatically, systematically, or programmatically. They also prohibit disproportionately large numbers of interactions, particularly by automated means, including bulk/indiscriminate following (follow spam), clapping, highlighting, leaving notes, or flagging. ToS: crawling allowed only per robots.txt, scraping prohibited; robots.txt disallows major AI crawlers. Help Center: spam/misuse is the most common suspension reason, accounts/content can be suspended without notice, assessed by automated detection plus human review. March 2024 purge suspended many accounts suddenly for suspicious/automated activity, including innocent accounts later reinstated; a 2026 account was suspended by the spam filter as a suspected bot and restored after ~14 hours on appeal as mistaken. Help Center also says no new API integration tokens will be issued and no new integrations allowed.

Time tolerated: unknown; no public evidence of sustained long-term tolerance, suspensions are reported as sudden and without notice

Trigger: Disproportionately large, bulk or indiscriminate interactions particularly by automated means, including bulk following, clapping, highlighting and notes, plus automated/systematic/programmatic registration, posting or interaction, and spam/site-misuse patterns flagged by automated detection

Bot policy: Explicit prohibition of bots and browser automation for access, posting, following and interaction; no permitted bot route for new users. Official API is closed to new integrations and new tokens, existing pre-closure tokens only continue to work for limited posting, with no follow/interaction automation. Crawling only per robots.txt and scraping prohibited; major AI crawlers are disallowed in robots.txt.

Automation types checked: automated login / VM or headless-browser operation, bulk following / follow spam, bulk posting, bulk clapping, highlighting, commenting and other bulk interactions, scraping / crawling, AI-generated posting and Partner Program engagement abuse

Sources:
- https://policy.medium.com/medium-rules-30e5502c4eb4
- https://help.medium.com/hc/en-us/articles/21308869037975-Reasons-for-Suspensions-or-Restrictions
- https://help.medium.com/hc/en-us/articles/213480228-API-Importing
- https://readmedium.com/newfound-work-life-balance-courtesy-of-management-bb13fde81178
- https://readmedium.com/how-to-not-getting-banned-on-medium-what-to-do-if-your-medium-account-is-suspended-cfd4d7f4e722

### Mercari (mercari.com) — HOSTILE

Evidence: Mercari US Prohibited Conduct policy explicitly bans use of any robot, spambot, spider, crawler, scraper or other automated means or interface not provided by Mercari to access the service or extract data, and bans excessive reposting and duplicate listings. Enforcement includes item removal, access refusal, suspension until verification, permanent termination and ban from future services, and holding funds. Technically Mercari runs behind Cloudflare bot management: plain HTTP/datacenter/headless requests get 403 'Just a moment' challenges, with TLS/header fingerprinting, DPoP-signed internal JSON API, rate limiting and empty/error responses on bot-like traffic. Vendoo reports Mercari temporarily blocks listing when users list too many items or too quickly, lifting after hours to a day, and blocks logins via VPN/proxy outside the US. No public evidence of long-term tolerance for VM-browser automation was found.

Time tolerated: unknown - no documented long-term tolerance; bulk/fast listing triggers a temporary listing block lasting hours to a day, and suspected automation can trigger immediate suspension/verification

Trigger: Cloudflare bot challenge/403, rate limiting, fingerprint/DPoP mismatch, datacenter IP, VPN/proxy outside the US, listing too many items too quickly, excessive reposting/duplicates, questionable or high-risk account activity, or suspected Prohibited Conduct

Bot policy: Prohibited Conduct: 'use any robot, spambot, spider, crawler, scraper or other automated means or interface not provided by us to access the Service or to extract data'; also prohibits interfering with security features, excessive reposting, duplicate listings, spamming, and multiple accounts. No public developer API for the US marketplace; only Mercari Shops has a token-based GraphQL API for shop owners.

Automation types checked: automated login/access via robot, spambot, spider, crawler or scraper, automated data extraction/scraping, bulk listing and excessive reposting of listings, bot-like bulk traffic from datacenter/headless VM browsers

Sources:
- https://www.mercari.com/us/help_center/topics/account/policies/prohibited-conduct/
- https://www.mercari.com/us/help_center/article/162/
- https://crawlora.net/blog/how-to-scrape-mercari
- https://www.web-scrapers.com/solutions/mercari-scraping/
- https://help.vendoo.co/en/articles/6812636-i-can-t-list-on-mercari
- https://www.reva.run/site/blog/operations/marketplace-automation-rules/

### Minds (minds.com) — HOSTILE

Evidence: Minds ToS section 3.6 prohibits creating accounts or accessing data through unauthorized means by using an automated device, script, bot, spider, crawler or scraper. Its Content Policy defines spam as repeated, unwanted and/or unsolicited actions, automated or manual, and states spam may result in an immediate ban if determined to be malicious or by use of a bot; harassment/spam otherwise follows a 3-strike system ending in a ban, and the Spam Policy also covers inauthentic engagement and coordinated activity using multiple accounts, fake accounts, scripting or automation. The new-Minds terms effective Nov 19, 2026 require anyone running their own bot or agent to label it as AI and hold the account holder responsible for everything it does, and the llms.txt directs agents to act via the hosted MCP server or the API/SDK/CLI with a user-created API key, never with the user's password and never by scraping pages or collecting content in bulk, respecting 429 rate limits. No public source established how long VM-browser bulk automation survives before enforcement.

Time tolerated: unknown

Trigger: Spam determined to be malicious or by use of a bot, including repeated unsolicited automated actions, bulk follows/posts, inauthentic engagement, coordinated scripting/automation, or token farming

Bot policy: Unauthorized bots, scripts, spiders, crawlers and scrapers are prohibited by the ToS; bot spam can trigger an immediate ban, otherwise harassment/spam strikes lead to a ban on strike 3. A sanctioned agent route exists only via the hosted MCP server or REST API/SDK/CLI with a user-created API key, with any self-run bot/agent required to be labelled as AI and the account holder responsible for all its actions; browser automation with passwords and bulk scraping are not sanctioned.

Automation types checked: automated logins and VM browser automation, bulk follows, bulk posts, bots, scrapers and crawlers, inauthentic engagement and coordinated automation

Sources:
- https://cdn.minds.com/p/terms
- https://minds.on.recursiv.io/guidelines
- https://terrapin.minds.com/llms.txt
- https://terrapin.minds.com/terms/new-minds

### Nextdoor (nextdoor.com) — HOSTILE

Evidence: Member Agreement (effective Jan 1, 2024, updated Aug 15, 2025) expressly prohibits gaining access via bots or other automations, developing/supporting/using software, devices, scripts, robots, crawlers, browser plugins/add-ons or any other technology to scrape or copy profiles/data including for AI/LLM training, and spamming members; it allows use only by means Nextdoor makes available (website, apps, APIs) and limits each individual to one account per residence with real name/address. Enforcement is low-threshold and severe: Santa Monica Sun (Sep 19-24, 2026) reports Austin Muhs indefinitely suspended with no warning after sending roughly 20 direct messages, suspected anti-spam/AI trigger, later reinstated; OB Rag reports a 4-day temporary suspension for reposting a news story as spam with appeal denied; Nextdoor business guidelines list spam (large amounts of unsolicited DMs, repeated/similar or templated posts) as leading to warning, content removal, temporary/permanent read-only access, temporary/permanent suspension, or page removal. No public evidence of long-term tolerance for VM-browser bulk automation.

Time tolerated: unknown - no public evidence of long-term tolerance; reported suspensions followed roughly 20 direct messages or a single spam-flagged post, i.e. days-scale, not months

Trigger: Bot/automation or spam detection, large amounts of unsolicited direct messages, repeatedly posting the same/similar or templated/unpersonalized content, neighbor reports, fake name/address, or multiple accounts per residence

Bot policy: Explicitly prohibited: Member Agreement s.5(b) bans bots/automations for unauthorized access, spamming, and any software/scripts/robots/crawlers/browser plugins to scrape or copy data including for AI training; only approved partner APIs (Publish/Ads/CAPI via developer.nextdoor.com, application-gated OAuth) are permitted for programmatic posting, with no open API for personal bulk follows/posts

Automation types checked: automated logins via bots or other automations, bulk follows, bulk posts, bulk direct messages, scraping/crawling, browser plugins/add-ons and scripts/robots, copying profiles/data for AI/LLM training

Sources:
- https://nextdoorcrm.my.site.com/s/article/Member-Agreement-2024?language=en_US
- https://nextdoorcrm.my.site.com/s/article/Business-posting-guidelines
- https://santamonicasun.com/local-news/nextdoor-austin-muhs-animal-rescue/
- https://obrag.org/2026/10/down-the-rabbit-hole-with-nextdoors-ai-censors/
- https://www.businesswire.com/news/home/20231208811249/en/5567954/Nextdoor-Launches-Developer-Site-to-Connect-Partners-with-the-Power-of-Local

### OfferUp (offerup.com) — HOSTILE

Evidence: OfferUp's Terms of Service (last updated July 21, 2026) expressly prohibit 'any type of automated means to utilize the OfferUp Services or to collect or extract data,' including 'a harvesting bot, robot, spider, script, crawler, or scraper,' and prohibit developing or using third-party applications that interact with the service without prior written consent, plus bypassing posting-limit paywalls. Its Posting Rules ban emulators and third-party sites for posting and ban automation for messaging, with item removal or account suspension/deactivation for severe or repeated violations. The ToS allows OfferUp to revoke or terminate access 'for any reason without notice at OfferUp's sole discretion.' There is no public developer API for listings; third-party OfferUp APIs are unofficial scrapers. No public evidence was found of OfferUp tolerating long-running VM-browser automation, bulk automated posting, or bot-like traffic; user reports show accounts suspended/removed with little explanation and an appeal-only route.

Time tolerated: unknown - no public source establishes any safe duration; policy permits immediate termination at OfferUp's sole discretion, so no long-term tolerance can be assumed

Trigger: bot-like posting bursts, duplicate listings, automated messaging, use of emulators or third-party posting tools, bypassing listing limits or posting fees, multiple accounts per user, and activity inconsistent with normal use; specific VM-browser or datacenter-IP detection signals are unknown from public sources

Bot policy: Explicitly prohibited: ToS bans all automated means (bots, robots, spiders, scripts, crawlers, scrapers) and unauthorized third-party apps; Posting Rules ban emulators, third-party posting sites, and messaging automation; enforcement is listing removal, suspension, or termination at OfferUp's sole discretion.

Automation types checked: automated logins / bot-operated accounts, automated bulk posting and reposting, automated messaging, scraping / crawling / data extraction bots, emulator or third-party-site posting, third-party apps interacting with OfferUp without consent

Sources:
- https://offerup.com/terms
- https://help.offerup.com/hc/en-us/articles/360031988292-Posting-Rules
- https://marketwiz.ai/harnessing-the-power-of-automation-the-offer-up-posting-bot-advantage-for-businesses/
- https://www.scavio.dev/blog/best-offerup-used-price-apis-2026
- http://help.offerup.com/hc/en-us/articles/50394859688724-Why-accounts-are-suspended-or-removed

### OnlyFans (onlyfans.com) — HOSTILE

Evidence: OnlyFans has no public API and its Acceptable Use Policy prohibits accessing it with automated programs, tools or processes, naming bots and automated scripts, and bars scraping. Its Help Centre states it has no public facing API and creators may not directly integrate AI chat bots. The October 2026 Terms of Use prohibit any manual or automatic tool designed to collect data from content or circumvent access controls, make the creator legally responsible for third-party operators, and allow suspension/deletion; only native welcome messages, scheduled posts and mass messages are permitted. Third-party browser extensions and headless scripts are described as strictly banned with suspension without warning and frozen earnings. Detection reported in 2026 includes dynamic request signing, TLS/behavioural fingerprinting, datacenter-IP flagging, session/IP geo mismatch, and shadowbans/soft-blocking; headless Selenium/Puppeteer scripts are described as largely ineffective and detectable within minutes. No public source documents a specific AI tool causing a specific ban or a tolerated duration for long-term VM-browser automation.

Time tolerated: unknown — no public source establishes a tolerated duration; vendor guides claim headless/datacenter traffic can be flagged within minutes and suspension can follow without warning, but no documented case gives a specific timeline for a VM-browser agent

Trigger: Repetitive fixed-interval bulk follows/posts, identical mass messages, DOM alterations from extensions, TLS/behavioural fingerprint mismatch, datacenter/VM IP or session/IP geo mismatch, scraping or unofficial-API use, and sharing credentials/session tokens with a third-party service

Bot policy: No public API; no direct integration of AI chat bots. Acceptable Use Policy bans automated programs/tools/processes including bots and automated scripts and bans scraping; October 2026 Terms ban manual/automatic data-collection or access-circumvention tools, require AI-generated content to feature the verified creator and be labelled #ai/#AIGenerated, and hold the creator legally responsible for any third party operating the account. Only native automation (welcome message, scheduled posts, native mass messages) is allowed; unattended AI chat, bulk automation, scraping and credential-sharing tools are prohibited and risk suspension, permanent ban and frozen earnings.

Automation types checked: automated logins via VM/headless browser (Selenium/Puppeteer/Playwright), bulk follows and follow-spamming, bulk posts and mass DMs, AI chatbot DM replies impersonating the creator, scraping and use of unofficial/private API endpoints, third-party browser extensions injecting into the dashboard

Sources:
- https://www.naughtii.com/creator-hub/can-you-get-banned-from-onlyfans-for-using-ai
- https://fansapi.com/blog/onlyfans-api-guide
- https://www.luvi.fans/blog/onlyfans-bots/
- https://only-chat.ai/blog/onlyfans-ai-chatbot-rule-terms-of-service
- https://www.jadedmgmt.com/blog/onlyfans-bots-guide
- https://www.rapidevelopers.com/api-automations/how-to-automate-onlyfans-fan-engagement-using-the-api

### OpenStreetMap (openstreetmap.org) — HOSTILE

Evidence: OSM is a map database, not a social network: it has no follow or post features, so 'bulk follows' and 'bulk posts' do not apply. The OSMF API usage policy (operations.osmfoundation.org/policies/api/) states: 'Do not submit website forms in an automated manner or on behalf of users. Website forms are intended only for users interacting directly with the website' and 'Clients may be blocked without notice if they are affecting the service level for others or causing data corruption.' The Automated Edits code of conduct (wiki.openstreetmap.org/wiki/Automated_Edits_code_of_conduct) says ignoring the policy 'will be treated as vandalism and will be responded to as such if it persists' and that unapproved automated edits are 'liable to being quickly reverted.' The OSMF Ban Policy gives the Data Working Group power to block accounts up to 96 hours and permanently in extreme cases; a public block example (user recalificator, blocked for Pokemon GO-motivated edits) shows enforcement in practice. A 2023 rate limit ramps new users from 1,000 edits/hour on day one to 100,000/hour over the first week.

Time tolerated: Unknown; no grace period documented. Unapproved automated edits are liable to immediate reversion and DWG blocking, and new accounts are rate-limited from day one (1,000 edits/hour). Approved, disclosed bots can operate indefinitely under the code of conduct.

Trigger: Automated submission of website forms or logins via a VM browser; unreviewed bulk/automated map edits without prior community discussion and approval; faked User-Agent; exceeding the new-account edit rate limit (1,000 edits/hour day one); bulk geocoding or tile scraping that degrades service for others.

Bot policy: Bots are allowed only if disclosed and approved: automated edits require prior wiki documentation and community discussion/approval under the Automated Edits code of conduct, a dedicated bot account, mechanical=yes/bot=yes changeset tags, and opt-out compliance. The API usage policy bans automated submission of website forms ('Do not submit website forms in an automated manner or on behalf of users'). Faking a User-Agent gets the client blocked. Unapproved automated edits are treated as vandalism and are liable to quick reversion; the Data Working Group can block an account up to 96 hours, and permanently after sustained offences (3+ months). New accounts are rate-limited: 1,000 edits/hour on day one, ramping to 100,000/hour over the first week.

Automation types checked: bulk/automated map edits (bots, scripts, find-and-replace without per-object review), data imports, bulk geocoding via Nominatim (max 1 req/sec; recurring scripts 4 req/min), bulk tile downloads and read-only scraping of the editing API

Sources:
- https://operations.osmfoundation.org/policies/api/
- https://wiki.openstreetmap.org/wiki/Automated_Edits_code_of_conduct
- https://osmfoundation.org/w/index.php?title=Ban_Policy&oldid=4659
- https://www.openstreetmap.org/user_blocks/16038
- https://heigit.org/analyzing-the-changesets-of-osm-newcomers/
- https://wiki.OpenStreetMap.org/w/index.php?title=Nominatim_usage_policy&oldid=532235

### Patreon (patreon.com) — HOSTILE

Evidence: Patreon Terms of Use (May 27, 2026, read at patreon.com/policy/legal) contain no explicit bot/scraping clause found by text search, but state the user is responsible for all account activity, Patreon may terminate for violating Terms/policies, and prohibit anything that 'abuses Patreon in a technical way' or exploits it in an unintended detrimental manner. Enforcement is active, not passive: in July 2026 Patreon partnered with Cloudflare AI Crawl Control to actively block AI training bots, with test crawler attempts falling from thousands per week to zero, while allowing only search/index bots that send users back to Patreon. Patreon Help Center states reCAPTCHA challenges are triggered when a browser that may be a bot is detected, on login from a poor-reputation IP (VPNs, Tor, bot-nets), or after rapid-succession login attempts. Official API docs show the only sanctioned automation is OAuth API v2 for creators (campaigns/members/posts), rate-limited to 100 requests per minute per token and 100 per 2 seconds per client, with 429s and a 30-minute block after over 2,000 4xx responses in 10 minutes; there is no patron-side bulk-follow or bulk-post API. No public evidence was found of a VM-browser agent sustaining automated logins, bulk follows or bulk posts over a long period without challenge or termination.

Time tolerated: unknown - no public evidence of any sustained tolerated period; triggers can fire immediately on detection, so no grace period is documented

Trigger: Bot-like browser detection, poor-reputation/VPN/Tor/datacenter IP, rapid-succession logins, browser-fingerprint or IP/location mismatch, high request volume/429s, over 2,000 4xx in 10 minutes, and identification as an AI training crawler by Cloudflare AI Crawl Control

Bot policy: No explicit bot/automation ban in the May 27, 2026 Terms of Use text searched; generic technical-abuse and account-termination clause applies. AI training crawlers are actively blocked via Cloudflare since July 2026; search/index crawlers are allowed. Only sanctioned automation is the creator-only OAuth API v2 with strict rate limits; automated login, bulk follow and bulk post via a VM browser are not a supported or permitted use and are subject to reCAPTCHA, Cloudflare challenges/blocks and account termination.

Automation types checked: automated logins, bulk follows, bulk posts, bot-like browsing/scraping, AI training crawling

Sources:
- https://www.patreon.com/policy/legal
- https://techcrunch.com/2026/07/17/patreon-stops-asking-ai-bots-not-to-scrape-and-starts-blocking-them/
- https://docs.patreon.com/?python
- https://support.patreon.com/hc/en-gb/articles/115004119043-Why-am-I-getting-CAPTCHAs-when-signing-in

### Pinterest (pinterest.com) — HOSTILE

Evidence: Pinterest ToS section 2a bans accessing data/content by automated means without express prior permission; Community Guidelines Spam section bans automation not explicitly approved by Pinterest, coordinated/scaled activity, and artificial engagement, and bars undocumented methods to access/search/scrape/change Pinterest. Developer Guidelines ban collecting login credentials or session cookies, ban taking actions (pins, follows/unfollows, messages, comments) without the user's specific knowledge/consent, and ban features letting users automatically initiate actions without specifically considering each action. Pinterest runs its own in-house anti-bot system with rate limiting and robots.txt Disallow: / for unlisted crawlers. Public reports say the trigger is velocity/behaviour, not tool fingerprint: e.g. 400 follows in an afternoon, mass follows/repins, or bot login typically brings a 24-72 hour action block, with permanent termination for serious/repeated breaches; API scheduling via approved partners (Tailwind, Later, Hootsuite) at human pace is the only tolerated automation. No public evidence was found of a VM-browser bot doing bulk follows/posts long-term without enforcement, so time tolerated is unknown.

Time tolerated: unknown - no public evidence of long-term tolerance for VM-browser bulk automation; enforcement is reported as 24-72 hour action blocks for minor velocity violations and permanent termination for serious or repeated breaches

Trigger: Velocity anomalies and inauthentic bulk behaviour detected by Pinterest spam/anti-bot systems: automated mass follows/unfollows, automated repinning at unnatural scale, bulk posting bursts, scraping, and login with credentials/cookies instead of OAuth via the approved API

Bot policy: Hostile to bots and VM-browser automation. Automated access requires Pinterest's express prior permission; only explicitly approved automation (official API v5 / approved partner schedulers, OAuth, per-action human consideration) is allowed. Unapproved browser bots, credential-based logins, bulk follows/posts and scraping are prohibited and enforced by action blocks, suspension and permanent termination.

Automation types checked: automated login via VM browser using credentials/session cookies, bulk follows and unfollows, bulk pin posting, automated repinning/saving at scale, automated comments and messaging, scraping/data extraction

Sources:
- https://policy.pinterest.com/en/terms-of-service
- https://policy.pinterest.com/en/developer-guidelines
- https://policy.pinterest.com/en/community-guidelines
- https://www.pinpress.io/blog/is-automating-pinterest-safe-or-will-i-get-banned/
- https://scrapeops.io/websites/pinterest/
- https://vorplabs.com/agent-tools/pinterest-api

### Pixelfed (pixelfed.social) — HOSTILE

Evidence: pixelfed.social's published rules prohibit automated AI accounts and manipulative practices to inflate engagement or follower counts. Pixelfed's creator reported identifying several spam/bot networks on pixelfed.social using IP intelligence tools, blocking them from signing up again and from logging in, and Pixelfed added admin tools to search accounts by IP/ASN/location, block whole IP ranges/ASNs from registration and login, and mass-purge accounts. The official API is Mastodon-compatible OAuth 2.0 with read/write/follow scopes and no documented rate limit, but that API access does not override the instance rule against automated AI accounts. The site is behind Cloudflare.

Time tolerated: unknown

Trigger: Detection as an automated AI account, bulk follow/post or engagement-inflation behaviour, or matching a spam/bot network by IP/ASN/location signals, leading to login/signup blocking and mass purge

Bot policy: pixelfed.social published rules prohibit automated AI accounts; other Pixelfed instances vary, with some allowing labelled bot accounts that disclose operator contact information

Automation types checked: automated logins, bulk follows, bulk posts, bot-like traffic, AI-operated account, engagement manipulation

Sources:
- https://www.fedicensus.org/servers/pixelfed.social/
- https://developers.pixelfed.org/api/authentication
- https://fedecan.ca/en/guidelines/2-pixelfed-ca
- https://mastodon.roe.dev/tags/modTools
- https://postbroad.com/docs/networks/pixelfed

### Product Hunt (producthunt.com) — HOSTILE

Evidence: Product Hunt's Terms of Service (effective Aug 17, 2014, verified on producthunt.com/legal Nov 10, 2026) prohibit crawling, scraping or spidering any page, data or portion of the services 'through use of manual or automated means', and prohibit processes that run while not logged in or place an unreasonable load on the service, with termination of access as the consequence. Its Community Guidelines list 'mass messaging users, asking for upvotes, using bots, incentivizing upvotes' as unacceptable, with removal or suspension of account and products. Its commenting guidelines ban LLM/Chrome-extension generated comments ('No LLMs or Chrome extensions please!'), with hidden/removed comments and loss of commenting access. Voting-integrity enforcement combines automated detection, community reports and manual review, watching for unusual patterns and repetitive behavior; fake accounts, bot-like voting and paid upvotes lead to vote removal, launch removal and permanent bans. The official API is read-only by default (public scope), write scope only by permission, no commercial use by default, and its GraphQL schema has no mutation to create a post or launch (only userFollow/userFollowUndo and goal mutations); new accounts must wait one week before posting because launches must be 'led by real people, not brand accounts or bots'. Rate limits are enforced (GraphQL 6,250 complexity points per 15 min; other v2 endpoints 450 requests per 15 min; HTTP 429). Public reports note automated scrapers get flagged and suspended, 'if only for a brief time', when request volume spikes. The one sanctioned AI route is the official MCP server (launched Nov 9, 2026) for read/discovery tools, not browser automation of an account.

Time tolerated: unknown - no public evidence of any sustained tolerance; public reports indicate automated scraping can trigger flagging/suspension quickly once volume spikes, and enforcement is pattern-based rather than time-based

Trigger: Bot-like voting patterns and coordinated vote bursts, fake accounts and voting rings, mass messaging, asking/incentivizing upvotes, LLM-generated comments, scraping/crawling volume breaching rate limits or fair use, and unreasonable load on the service

Bot policy: Explicitly hostile: ToS bans crawl/scrape/spider by manual or automated means; Community Guidelines ban bots, mass messaging, asking for upvotes and incentivizing upvotes; comments ban LLMs and Chrome extensions; API is read-only by default with write access only on request and no commercial use by default; no API path to create launches; accounts must be at least one week old to post so activity is human-led. The official MCP server is the only sanctioned AI-assistant integration, and it is read/discovery oriented, not a route for automated account actions.

Automation types checked: automated browser logins, bulk follows, bulk posts and comments, bot voting / automated upvotes, web scraping / crawling / spidering, mass messaging, LLM-generated comments

Sources:
- https://www.producthunt.com/legal
- https://api.producthunt.com/v2/docs
- https://howpremium.com/how-to-scrape-product-hunt-products-upvotes-and-makers/
- https://useneedle.net/blog/ai-reply-bots-platform-rules-2026
- https://favors.dev/blog/what-gets-you-banned-on-product-hunt
- https://www.thegrowthlist.co/tactics/find-product-hunt-upvoters
- http://dev.to/launchsignalai/what-a-coding-agent-can-actually-do-on-product-hunt-today-5508
- https://iproyal.com/blog/scrape-product-hunt/
- https://agentapilist.com/agent-tools/product-hunt-api/

### Quora (quora.com) — HOSTILE

Evidence: Quora ToS (last updated July 24, 2023) sec. 3.2: no right to use automated technology to copy or post Q&A; sec. 4.4: restricted automated/AI collection; sec. 4.5: crawl only for search engines following robots.txt. Platform Policies ban spam and coordinated inauthentic activity including vote manipulation and selling followers/engagement. Help Center ban page lists coordinated inauthentic activity, repeated same content/messages, and multiple accounts to evade moderation as bannable, with warnings/edit-block then ban, or immediate ban for severe violations. No public posting API (confirmed Oct 27, 2026). A 2026 field report: navigating to Quora in a headless browser got stuck on Cloudflare 'Just a moment... Verifying you're human' due to fingerprint/automated-navigation detection, and Quora was marked failed for automated posting. A Nov 2026 playbook reports 3-5 human answers/day as the ceiling and that automated accounts get shadow-banned within days, also flagging linked domains. A 2026 restriction guide reports dozens of answers/day, following hundreds rapidly, repetitive comments and excessive upvoting within minutes make an account appear automated and trigger restriction, with temporary restrictions lasting 24 hours to weeks and permanent bans for automated mass activity.

Time tolerated: Days at most; automated accounts reported shadow-banned within days, headless browsers blocked immediately by Cloudflare, and no public evidence of long-term tolerance for bulk automated operation

Trigger: Cloudflare headless-browser/fingerprint and automated-navigation detection; bulk velocity such as dozens of answers in a day or following hundreds rapidly, excessive upvoting/comments in minutes; repetitive, duplicate or mass-produced AI-pattern answers; coordinated inauthentic activity, vote manipulation, and multiple accounts from the same IP/device

Bot policy: Prohibited for users except Quora's own Sage/Dragonfly answer bots and search-engine crawling under robots.txt with a descriptive user agent; no public API and no third-party bot allowance. ToS sec. 3.2 gives no right to use automated technology to copy or post questions and answers, sec. 4.4 restricts automated data collection, and sec. 4.5 grants crawl permission only to search engines.

Automation types checked: automated logins via headless/VM browser, bulk follows, bulk posts/answers, scraping/crawling, bot-like traffic and bulk AI-generated answers

Sources:
- https://www.quora.com/about/tos
- https://help.quora.com/hc/en-us/articles/360000470706-Platform-Policies
- https://help.quora.com/hc/en-us/articles/360015712691-What-would-cause-my-account-to-be-banned/
- https://dev.to/sergiov7_2/why-ai-agents-fail-at-account-creation-and-how-to-work-around-it-5bbc
- https://www.kaeltripton.com/outbound-desk/quora-lead-generation-b2b/
- https://jksdigital.in/how-to-fix-quora-restricted-account-in-2026/

### Reddit (reddit.com) — HOSTILE

Evidence: Reddit's Rule 8 ('Don't break the site') explicitly covers bots, AI agents and non-human operated accounts, bans masking as a human or failing to register as an app, bypassing safety guardrails, and creating accounts through automated or agentic means. Its Spam policy bans repeated/unsolicited mass engagement whether automated or manual, including mass-posting, automating creation of multiple accounts, and tools that facilitate spam. The Responsible Builder Policy (Nov 2025) closed self-service API access: explicit approval is required before any API access, and public Data API access is being shut down entirely (announced Sep 30, 2026; new requests closed Oct 31, 2026; full closure planned Mar 2027), with Devvit as the sanctioned bot path. Enforcement escalated in a March 2026 crackdown: accounts suspected of automation face human verification and restriction, and mass API posting, vote rings and fresh promoting accounts are banned or shadowbanned. At the network edge, Reddit runs Cloudflare bot detection plus behavioral fingerprinting; datacenter/VM IPs fail TLS-fingerprint checks, get JS challenge loops or silent shadowbans, and shared IPs link accounts into chain shadowbans. Registered, approved, labelled bots (App label since Mar 31, 2026) doing moderation or community apps are tolerated; unregistered VM-browser automation doing bulk follows/posts is not.

Time tolerated: unknown; no public source states a survival duration for unregistered VM-browser automation, and reports describe rapid shadowbans, challenge loops or restrictions once flagged, with fresh promoting accounts caught first

Trigger: bulk or repetitive actions at inhuman velocity/timing, datacenter or VPN IP addresses, missing browser headers, fresh accounts promoting, vote manipulation, unregistered/unlabelled automation, and failing human verification challenges

Bot policy: Bots and AI agents are permitted only if registered/approved and transparently labelled (visible App label since 2026-03-31); the Responsible Builder Policy requires explicit approval before any API access and forbids masking how or why data is accessed; Devvit is the sanctioned route for bots and mod tools; masking as human, automated account creation, spam, vote/karma manipulation and unsolicited outreach are prohibited; public Data API access closes March 2027.

Automation types checked: automated logins via VM browser, bulk follows, bulk posts, automated account creation, scraping without authorization, vote/karma manipulation, unsolicited DMs/chat outreach, mass repetitive engagement

Sources:
- https://support.reddithelp.com/hc/en-us/articles/360043512931-Don-t-break-the-site
- https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam
- https://www.redditapis.com/blogs/reddit-bot-rules-2026
- https://multilogin.com/blog/automate-reddit-posting-multiple-accounts/
- https://www.readyt.ai/blog/reddit-automation-crackdown-2026/
- https://www.rankcow.com/blog/is-reddit-automation-allowed
- https://gologin.com/blog/reddit-automation/
- https://www.residentialproxy.io/use-cases/reddit-automation/

### Replit (replit.com) — HOSTILE

Evidence: Current ToS (last updated Aug 3, 2026) prohibits interfering/undue burden including excessive data or requests, abusive advertising/spamming, creating accounts with automation or registering multiple accounts, and scraping/reverse-engineering for any purpose, and reserves sole-discretion suspension/termination. Trust and Safety docs state spam bots and apps consuming excessive resources are not allowed and serious violations may result in a ban. Public enforcement: a user automating keeping the Replit editor open at human-like rate for several days (99.90% uptime) was banned for 'account automation, reverse-engineering the service', with all projects deleted and appeal unanswered after 3 weeks, despite the then-current ToS wording only banning automation faster than a human using a conventional browser. Replit is a coding/build platform, not a social follow platform, so bulk follows/posts have no sanctioned lane; its tolerated AI is its own first-party Replit Agent, not an external VM-browser agent.

Time tolerated: Unknown for bulk follow/post traffic; several days in one documented low-rate editor-automation case before ban

Trigger: Excessive requests, spam, automated account creation, scraping/reverse-engineering, or any action Replit in its sole discretion deems detrimental; enforcement can be a full account ban with projects deleted

Bot policy: External bots/automation are prohibited where they create excessive load, spam, automated accounts, or scrape/reverse-engineer the service; no public API for social follow/post automation (public API retired Oct 2022, only Enterprise Admin API remains); first-party Replit Agent use inside Replit is the sanctioned AI route, not external VM-browser automation.

Automation types checked: automated account creation, excessive/bulk requests, spam/bulk posting, spam bots, scraping, reverse-engineering

Sources:
- https://replit.com/terms-of-service
- https://docs.replit.com/legal-and-security-info/trust-and-safety
- https://docs.replit.com/legal-and-security-info/usage
- https://wh0.github.io/2024/03/12/replit-someone.html

### ResetEra (resetera.com) — HOSTILE

Evidence: ResetEra User Agreement (revised Oct 19, 2021) section 22 expressly prohibits automated use of the system, including data mining, robots, spiders, bots, scrapers, offline readers, unauthorized scripts, and creating user accounts by automated means or under false pretenses, and prohibits bypassing access-restriction measures; section 4 allows suspension or termination of access/account at any time without notice for any reason. Its Nov 16, 2026 AI Policy states 'We want humans to converse with other humans on the forum, not bots. Using LLMs to draft entire posts and arguments for you is not permitted,' with violations subject to warnings up to permanent bans. Public user reports show Cloudflare bot/security checks frequently trigger on ResetEra even for ordinary human users, including repeated bot-validation challenges, forced re-logins, and checks on VPN/mobile/data connections, indicating active bot-management tuning against automated/AI crawling.

Time tolerated: unknown - no public evidence of any sustained tolerated period; policy prohibits automation outright and Cloudflare checks can trigger immediately

Trigger: Cloudflare bot validation/security checks, bot-like or high-volume traffic, VPN/shared-IP or datacenter/VM browser signals, and detectable LLM-drafted or bot posts, leading to challenges, forced logout, or warnings up to permanent ban

Bot policy: Explicitly prohibited: no bots, spiders, scrapers, automated systems or unauthorized scripts; no automated account creation; no LLM drafting of entire posts; personal use only, no public posting/following API offered. Enforcement is staff discretion, warnings to permanent bans, plus unilateral suspension/termination.

Automation types checked: automated logins, bulk posts, LLM-drafted posts, bots/spiders/scrapers, automated account creation, data mining/systematic retrieval, bypassing access restrictions

Sources:
- https://www.resetera.com/help/terms/
- https://www.resetera.com/threads/new-ai-policy-announcement.1688978/
- https://www.resetera.com/threads/anyone-else-getting-random-cloudflare-security-checks.1508443/
- https://www.resetera.com/threads/resetera-tech-thread-report-bugs-here.118789/page-80#post-157250071

### Roblox (roblox.com) — HOSTILE

Evidence: Roblox Terms of Use effective November 1, 2026 prohibit accessing the services through robots, crawlers, scrapers or other automated data gathering tools in connection with ML/AI, and harvesting content/data for AI purposes. Its Community Standards prohibit using bots or other automation programmed to run disruptive tasks and using exploits to gain an unfair advantage. Public reports describe detection via rate anomalies, temporal clustering (e.g. hundreds of follows in minutes), unnatural login patterns and coordinated account graphs, with outcomes including warnings, restrictions, suspension, permanent termination and removal of inauthentic followers; enforcement is not always immediate. The legitimate Open Cloud API covers creator resources with API keys/OAuth, not automated user logins, bulk following or bulk posting as a user. A November 2026 report noted Roblox officials denied a blanket ban on all auto-clickers specifically, but that does not permit the bulk automated login/follow/post pattern described here.

Time tolerated: unknown — no safe duration established in public sources; enforcement can be delayed rather than immediate

Trigger: bulk follow bursts and rate anomalies, temporal clustering, unnatural or repeated login patterns, coordinated follow/unfollow graphs, and disruptive or spam-like automated posting

Bot policy: Bots and automation that manipulate gameplay, engagement, followers or other platform signals are prohibited under the Terms of Use and Community Standards; only Roblox's official in-Studio scripting and Open Cloud APIs for authorized creator resources are legitimate automation routes, and they do not authorize automated user logins, bulk follows or bulk posts.

Automation types checked: automated logins, bulk follows, bulk posts, bot-like traffic, automated scraping/data harvesting for AI, auto-clickers/macros, account farming and fake/bot accounts

Sources:
- https://apis.io/api-terms/roblox/roblox-terms-of-service/
- https://www.techbloat.com/can-you-get-banned-for-botting-followers-on-roblox.html
- https://mastertheclick.com/are-auto-clickers-cheating/

### Rumble (rumble.com) — HOSTILE

Evidence: Rumble's Terms of Service (Jan 1, 2026 version, last modified Sep 26, 2025) prohibit 'any form of automated software to interact with or access the Rumble Site, including but not limited to programming scripts, bots, or any other automated means, without the prior written permission of Rumble,' and state Rumble has 'zero tolerance' for violations with suspension or termination at its sole discretion, with or without notice. There is no publicly documented self-serve API for authenticating as a channel and publishing or following automatically. In Nov 2026 CEO Chris Pavlovski said Rumble has 'no tolerance' for intentionally defrauding advertisers via viewbotting, and a streamer was demonetized from ad reads over a botted stream even though he said a third party did it. No public evidence was found of any grace period or tolerated duration for VM-browser automation.

Time tolerated: unknown - no public evidence of any tolerated duration; ToS allows termination with or without notice at Rumble's sole discretion

Trigger: Detection of automated/bot-like traffic or a ToS violation, especially viewbotting or advertiser-fraud signals; enforcement is at Rumble's sole discretion, and the Nov 2026 case shows demonetization can follow a botted stream even when the account holder claims a third party sent the bots

Bot policy: Prohibited: employing any form of automated software to interact with or access the Rumble Site, including programming scripts, bots, or any other automated means, without Rumble's prior written permission. Systematic retrieval of data/content to compile a collection or database is also prohibited without prior written permission. Violation can lead to suspension and/or termination under a stated zero-tolerance policy.

Automation types checked: automated logins, bulk follows/subscribes, bulk posts/comments, viewbotting/fake viewers, scraping/systematic data retrieval, browser automation/self-botting

Sources:
- https://tostracker.app/document/rumble/version/1068410
- https://thetube.news/platforms/rumbles-hard-line-viewbots-what-twitchs-2025-crackdown-suggests-comes-next
- https://postrss.com/can-you-auto-post-rss-feeds-to-rumble-in-2026/

### Shopify (shopify.com) — HOSTILE

Evidence: Shopify Terms of Service (updated Oct 20, 2026), s.1(9) prohibits accessing or monitoring the Services 'using any robot, spider, scraper, or other automated means' and s.1(8) prohibits circumventing technical limitations; API Terms prohibit bypassing API restrictions including 'automating administrative functions of the Merchant Store Admin' and systematic/automated data collection. Shopify's Robots & Agent Policy in default robots.txt states 'Checkouts are for humans. Automated scraping, buy-for-me agents, or any end-to-end flow that completes payment without a final human review step is not permitted' and directs legitimate integrators to the official Checkout Kit. In practice, automating accounts.shopify.com login with Selenium stalls after Continue: Shopify Accounts runs reCAPTCHA Enterprise plus automation detection, Selenium gets a low bot score and the flow silently stalls with no visible CAPTCHA. Since May 7, 2026, unsigned bots/agents hitting the Storefront API or Shopify-hosted store pages get the strictest rate limits (429 / Cloudflare challenge, sometimes on the first or second request); higher limits require signed Web Bot Auth plus Shopify registration. Legitimate automation is tolerated only via the official Admin/Storefront APIs, custom-app tokens, and Web Bot Auth, not via a VM browser. Note: Shopify is an e-commerce platform with no native social 'follow' feature, so bulk follows are not applicable; bulk posts would mean bulk store/admin actions. Counter-evidence: merchants report 500,000+ automated sessions over 5 days in Aug 2026 passing Shopify's human/bot filter undetected, so storefront bot traffic is not always blocked promptly, but that is enforcement failure, not tolerance.

Time tolerated: unknown - no evidence of sustained tolerance for VM-browser automation; login automation stalls immediately, and unsigned bot traffic is rate-limited to the strictest limits, often receiving 429 on the first or second request

Trigger: reCAPTCHA Enterprise low bot score and Selenium/headless-browser fingerprint on accounts.shopify.com; unsigned/unregistered Web Bot Auth requests; datacenter/VM IP, burst or high-volume traffic, and bypassing technical limitations

Bot policy: ToS bans robot/spider/scraper or other automated access; Robots & Agent Policy: 'Checkouts are for humans. Automated scraping, buy-for-me agents, or any end-to-end flow that completes payment without a final human review step is not permitted. Legitimate integrators must use the official Checkout Kit.' Since May 7, 2026, bots/agents must identify themselves via Web Bot Auth or face the strictest rate limits; API automation via official APIs and custom-app tokens is the sanctioned path.

Automation types checked: automated login via Selenium/headless VM browser, automated scraping/crawling of storefronts and Storefront API, automated checkout / buy-for-me agents, bulk customer-account creation, bulk admin actions via browser (prohibited; API only)

Sources:
- https://www.shopify.com/legal/terms?country=us&lang=en
- https://community.shopify.com/t/unable-to-automate-shopify-login-using-selenium-password-page-not-loading-after-continue/632054
- https://shopify.dev/changelog/posts/bots-and-agents-should-identify-themselves-via-web-bot-auth
- https://www.shopify.com/no-en/legal/api-terms
- https://community.shopify.com/t/massive-chinese-bot-traffic-is-corrupting-shopify-analytics-ad-attribution-and-paid-tools-plus-merchants-affected/581112/71
- https://www.retailtouchpoints.com/news/shopify-adds-guardrails-to-control-agentic-purchases/153134/

### Signal (signal.org) — HOSTILE

Evidence: Signal's ToS (signal.org/legal/, effective May 25, 2018) prohibits 'bulk messaging, auto-messaging, and auto-dialing' and 'create accounts for our Services through unauthorized or automated means', and reserves termination for any reason. There is no official bot API or bot-account infrastructure; bots exist only as unofficial signal-cli self-bots automating a regular phone-number account. Enforcement is graduated rather than instant-permanent-ban: Signal throttles bot-like traffic and issues CAPTCHA challenges before blocking sending, with a spam filter sensitive to messaging new people/groups, and registration code requests are rate-limited server-side. Critically, the VM-browser premise largely does not apply to Signal: there is no Signal web client or browser login, no follow graph, and no public posts — accounts require a phone number with SMS/voice verification on a mobile app, and desktop use is only the installed Signal Desktop app linked by QR code from that phone.

Time tolerated: unknown — no published duration or safe volume; no documented long-term bulk tolerance, throttling/CAPTCHA intervenes when bot-like traffic is detected

Trigger: messaging new people or new groups at volume, automated/bot-like network traffic, repeated spam reports, and repeated registration/verification-code requests

Bot policy: No official bot API, bot accounts, or bot support; automation is only possible via unofficial third-party tools (signal-cli) automating a regular user account, which the ToS prohibits as auto-messaging

Automation types checked: bulk messaging, auto-messaging, auto-dialing, automated account creation, unofficial self-bot via signal-cli

Sources:
- https://signal.org/legal/
- https://community.signalusers.org/t/does-signal-support-bots/15917
- https://www.securityweek.com/signal-working-improving-anti-spam-capabilities/

### Snapchat (snapchat.com) — HOSTILE

Evidence: Snap ToS (effective Sept 21, 2026) prohibits automated methods to extract data and any robot/spider/crawler/scraper/script to access the Services, with suspension or termination for non-compliance. Snapchat Support says accounts are locked for excessive friend requests in a short time, third-party app/tweak/plugin use, and suspicious activity, with device bans (SS18/SS06/SS07) and permanent locks. Operator reports: web/browser-based accounts die within days while physical-phone accounts last months; warmed accounts on good proxies last 3+ weeks, cold accounts die in 6-7 days; 20-40 quick-adds/hour is the safe ceiling and 300 adds/day triggers bans.

Time tolerated: Days, not months, via VM/web browser - operator consensus: web/browser accounts die within days; warmed accounts on good proxies last 3+ weeks, cold accounts 6-7 days; physical-phone accounts last months

Trigger: Excessive friend-request / quick-add velocity (20-40/hour ceiling, 300/day tripwire), unauthorized third-party app or plugin detection, suspicious login/device signals, and bulk snap/message spam

Bot policy: Explicitly prohibited: Snap ToS bans any robot, spider, crawler, scraper, script, software, or other automated or semi-automated means to access, scrape, extract or copy the Services, and unauthorized third-party applications; no public API for posting snaps to personal accounts - only Snap Kit for login/creative sharing and Marketing/Ads APIs for brands.

Automation types checked: automated logins, bulk follows / quick-adds, bulk posts / bulk snaps, bot-like traffic, unauthorized third-party apps/plugins, automated scraping

Sources:
- https://www.snap.com/terms
- https://help.snapchat.com/hc/en-us/articles/7012315286164-My-Snapchat-account-is-locked
- https://www.ofmdatabank.com/snapchat-automation-survival-warmup

### Something Awful (forums.somethingawful.com) — HOSTILE

Evidence: Registration agreement (archived) forbids spam, flooding, advertisements and solicitations, says staff actively monitor posts, record the IP with every post, and will ban any IP associated with a violation; it also bars giving your password to anyone except an administrator. There is no public API, so all automation is unofficial HTML scraping (Perl toolkit and an MCP server exist, the latter warning not to scrape at high volume, and the Awful iOS app is explicitly not endorsed). Enforcement is heavy human moderation with a public ban list: probation (typically 6 hours to days), bans reversible only by paying $10 again, and permabans enforced against new accounts via IP and payment info. A $10 one-time paid account is the core anti-bot/spam gate. No follow feature exists on the forum, so bulk follows are not applicable; bulk posting would fall under spam/flooding. No public evidence was found of any long-term automated agent operation being tolerated.

Time tolerated: unknown

Trigger: Spam or flooding, bot-like or low-quality/repetitive posting, high-volume scraping, sharing account credentials, and permaban evasion detected via IP or payment info; first visible enforcement is usually probation, escalating to a $10 re-registration ban or permaban.

Bot policy: No explicit bot/automation clause was found in the registration agreement; spam, flooding, advertisements and solicitations are forbidden, IPs are recorded per post and banned on violation, passwords must not be shared, and there is no public API or sanctioned bot access — automation exists only through unofficial scraping tools.

Automation types checked: automated logins, automated posting, scraping, bulk posting

Sources:
- https://ia801608.us.archive.org/28/items/pdfy-JndlzAvAKSOVOOwT/registration_agreement.pdf
- https://glama.ai/mcp/servers/bphillab/somethingawful_forums_mcp
- https://news.ycombinator.com/item?id=23262581
- https://news.ycombinator.com/item?id=33420619
- https://github.com/ugexe/SomethingAwful--Forums

### SoundCloud (soundcloud.com) — HOSTILE

Evidence: SoundCloud Terms of Use explicitly prohibit any process that generates automated, fraudulent or otherwise invalid plays, follows, or other actions; Trust and Safety engineers actively identify and remove accounts exhibiting inauthentic activity, with consequences from removal of fake followers to permanent suspension. Public reports describe SoundCloud security flagging bot activity almost immediately. In November 2026 SoundCloud tightened Community Guidelines with dedicated Excessive Uploads and AI Abuse sections, with content removal, withheld/reversed payouts, suspension and termination for fake plays, automated follows, repetitive comments and deceptive bulk messages. The only sanctioned programmatic route is the official API (OAuth 2.1, registered app, Artist Pro required for credentials), with rate limits around 100 requests/minute, 500 likes/reposts per day, and 50 client-credentials tokens per 12 hours; scraping, ripping, and bypassing controls are prohibited. Direct fetch of soundcloud.com/terms-of-use was blocked by policy in this session, so the ToS wording is via secondary sources quoting it.

Time tolerated: unknown; no long tolerated period established, with at least one user report of detection almost immediately

Trigger: automated, fraudulent or invalid plays/follows/actions; inhuman speed and volume, bot-like follow/play patterns, fake engagement, mass uploads, and evading limits via extra accounts

Bot policy: Bots, scripts and automated tools that inflate plays, likes, reposts or followers are prohibited by the Terms of Use and Community Guidelines; sanctioned automation is limited to the official API with OAuth, registered app credentials, and published rate limits, and even API-based automation must pace like a person and respect limits

Automation types checked: automated/VM-browser logins and headless-browser sessions, bulk follows, bulk plays, likes, reposts and comments, bulk/deceptive posts and mass near-duplicate uploads, scraping and audio ripping

Sources:
- https://www.drmare.com/soundcloud-music/soundcloud-bot.html
- https://www.versecove.net/blog-post/soundcloud-ai-abuse-rules-creator-monetization
- https://scrapeio.com/blog/is-the-soundcloud-api-free

### Spotify (spotify.com) — HOSTILE

Evidence: Spotify User Guidelines state violations may result in removal of contributed content and/or termination or suspension of the account, and prohibit circumvention of prior enforcement including new accounts. Spotify's artificial-streaming page says it puts significant engineering resources into detecting, mitigating and removing artificial streaming, conducts daily cleaning, withholds royalties, corrects public numbers/charts, removes songs from playlists, reports monthly to distributors who may warn, remove content or suspend accounts, and reserves the right to remove manipulated content for repeated or egregious cases. Support says accounts are disabled on suspected fraudulent activity or any terms violation.

Time tolerated: unknown - no public source establishes a safe duration; Spotify describes daily cleaning/detection, so long-term bulk bot-like traffic is not shown to be tolerated

Trigger: Use of a bot, script or automated process; artificially increasing play counts or follow counts; crawling/scraping; suspected fraudulent activity or other terms violation; sharing credentials / automated login patterns

Bot policy: Explicitly prohibited: Spotify User Guidelines ban crawling/scraping and any automated means including bots, scrapers and spiders, ban artificially increasing play or follow counts by bot, script or automated process, and ban providing your password to any other person or using another person's credentials; Developer Policy repeats the artificial-manipulation ban for bots/scripts/automated processes and bans using Spotify content to train AI models.

Automation types checked: automated logins through a VM browser, bots, scripts and other automated processes, bulk follows and artificially increasing follow counts, artificial streaming / artificially increasing play counts, crawling and scraping

Sources:
- https://www.spotify.com/ca-en/legal/user-guidelines/
- https://developer.spotify.com/policy
- https://support.spotify.com/la/artists/article/third-party-services-that-guarantee-streams/
- https://support.spotify.com/de-en/article/disabled-accounts/

### Stack Exchange (stackexchange.com) — HOSTILE

Evidence: Stack Exchange Acceptable Use Policy (captured Apr 15, 2026) bans automated systems including spiders, bots, scrapers and unauthorized scripts except for what is necessary for human interaction, bans mass registration without prior written approval, bans spam and disruptive/overloading use, and says access may be restricted or terminated without notice for violations. In late 2026 Stack Overflow's robots.txt became a blanket Disallow: / for all user-agents, and live tests on Oct 29, 2026 found non-browser clients got HTTP 403 Cloudflare challenges while a real browser passed the JS challenge after a few seconds; Stack Overflow uses Cloudflare Bot Management/WAF at the edge and says bot traffic is now most inbound traffic. The only sanctioned automated route is the official Stack Exchange API v2.3: 300 requests/day per IP anonymous, 10,000/day with a free key, >30 requests/second per IP dropped with a short ban, and backoff must be honoured. Community reports note SE is experienced at catching voting rings/sockpuppets and banning bot accounts, and that disclosed moderation bots are a narrow exception requiring a declared bot account, no voting or sockpuppet behaviour, and earned reputation. No follow feature comparable to social platforms exists on Stack Exchange, so bulk follows are not an applicable tolerated activity.

Time tolerated: unknown

Trigger: Automated/bot-like traffic detected by Cloudflare, mass registration, bulk or spam posting, sockpuppet/voting coordination, automated extraction for generative-AI training or a competing service, volume harming bandwidth, or API use above 30 requests/second per IP

Bot policy: AUP Content Scraping/Bot Policy: no automated system (spider, bot/robot, scraper, unauthorized script, offline reader, data miner) to access the Network or collect content except what is necessary for human interaction, unless express prior written consent is obtained; mass registration requires prior written approval; violation can lead to access restriction or termination without notice and content removal. robots.txt Disallow: / for all agents (late 2026). Official API is the permitted programmatic route within its quotas and terms.

Automation types checked: automated browser logins, bulk posting, scraping, mass account registration, sockpuppet/voting-ring automation, AI-training data extraction

Sources:
- https://tostracker.app/document/stackoverflow-acceptable-use
- https://magpiescraper.com/scrape/stack-overflow/
- https://www.cloudflare.com/case-studies/stack-overflow/

### Stack Overflow (stackoverflow.com) — HOSTILE

Evidence: Stack Exchange Acceptable Use Policy (captured Apr 15, 2026) prohibits automated systems except what is necessary for human interaction, including spiders, bots, scrapers, unauthorized scripts and data miners, especially for building competing services, training/improving generative AI, or at volume harming bandwidth; violations can lead to access restricted or terminated without notice, and mass registration requires prior written approval. Generative-AI content is banned for posting on Stack Overflow, with sanctions even if posts would otherwise be acceptable. In late 2026 robots.txt became User-agent: * Disallow: / and live tests found Cloudflare 403/challenge on HTML requests, while a real headless browser could pass the JS challenge; the sanctioned route is the Stack Exchange API v2.3 (300 requests/day/IP anonymous, 10,000/day with a free key, 30 requests/second per-IP ceiling, honour backoff). Stack Overflow's own blog warned it permanently bans IPs retrieving pages multiple times per second and will permanently delete persistent accounts. No public evidence of sustained tolerance for long-term VM-browser automation; bulk follows are also not a supported social workflow on this Q&A site.

Time tolerated: unknown — no public evidence of sustained tolerance; policy allows restriction or termination without notice and historic high-frequency scripting drew permanent IP bans

Trigger: Bot-like or high-volume traffic, automated scraping, AI-generated posts, mass registration, spam/affiliated promotion, voting or reputation manipulation, bandwidth disruption, and exceeding API limits such as 30 requests/second per IP

Bot policy: Except for human interaction such as local browser caching, no automated system (spider, bot/robot, cheat utility, scraper, unauthorized script, offline reader, data miner) may access the network or collect content, especially to build a competing service or develop/train/improve generative AI, or at volume/frequency harming bandwidth; exemption only with express prior written consent. Separately, all generative-AI content is banned when posting on Stack Overflow.

Automation types checked: automated logins via VM browser, bulk posts, bulk follows, scraping/bots, AI-generated content posting, mass account registration

Sources:
- https://tostracker.app/document/stackoverflow-acceptable-use
- http://stackoverflow.blog/2008/10/25/script-responsibly/
- https://magpiescraper.com/scrape/stack-overflow/
- https://web-wp.archive.org/web/20251020081911/https://meta.stackoverflow.com/questions/421831/policy-generative-ai-e-g-chatgpt-is-banned
- https://www.theregister.com/software/2022/12/05/stack-overflow-bans-chatgpt-as-substantially-harmful/959996?ref=blog.simmons.systems

### Steam (steampowered.com) — HOSTILE

Evidence: Steam Subscriber Agreement (last updated Sep 10, 2026) Sec. 4.C bans 'any form of scripts, bots, macros, or other non-human-controlled systems' to interact with Steam 'in any manner', including automating account creation, faking gameplay stats/playtime, earning rewards without genuine user input, and automated adjudication; Sec. 4.D says Valve enforces via 'both automated detection methods and human review' and 'may restrict or terminate your Account(s)' without notice. Sec. 1.C also bars sharing passwords/accounts and the agreement bars IP proxying to disguise residence. The only sanctioned automation is the Steam Web API (key required, 100,000 calls/day, must not violate the Subscriber Agreement, must not intercept/store user passwords). Enforcement is real and large-scale: Valve confirmed 960,000 CS2 farming bot accounts banned in a single day on Mar 27, 2026, after investigation plus user reports, using VAC's delayed-ban methodology that accumulates detection data over days, weeks or months before a coordinated wave; VAC bans are permanent and non-appealable.

Time tolerated: unknown — no safe period established; Valve uses delayed ban waves, so automated accounts may operate for weeks or months before a mass ban, and farming bots circulated for years before the March 2026 wave

Trigger: Automated detection (VAC signature and behavioural/AI detection, VAC Live) plus human review and user reports; bulk bot-like activity, farming/idling for drops, and scripted interaction trigger restriction, Game Ban/VAC ban, or account termination without notice

Bot policy: Explicit prohibition: Steam Subscriber Agreement Sec. 4.C bans all scripts, bots, macros and non-human-controlled systems interacting with Steam in any manner; Sec. 4.D authorises automated detection, human review, and account restriction/termination without notice. Steam Web API Terms of Use permit only key-authenticated API use up to 100,000 calls/day and forbid any use violating the Subscriber Agreement.

Automation types checked: automated logins, bulk follows, bulk posts, bot-like traffic, scripts/bots/macros, automated account creation, faking gameplay statistics and idle farming, non-API scraping via browser

Sources:
- https://store.steampowered.com/subscriber_agreement/?snr=1_44_44_1634_1601
- https://steamcommunity.com/dev/apiterms
- https://esportslegal.news/2026/04/01/valve-1-million-accounts-cs2-ban-wave/?amp

### Substack (substack.com) — HOSTILE

Evidence: ToS read directly: bans crawling/scraping, unattended processes, spam/auto-responders, account sharing and unreasonable load, with removal/suspension/termination as enforcement. API Terms read directly: official API is public profile data only, no write/publish endpoints, rate limits at Substack's sole discretion. No public write API exists; write automation must use undocumented internal endpoints or a logged-in browser session. Substack.com is listed as a Cloudflare Bot Management site (WMTips, data Nov 30, 2026), and public user reports describe Cloudflare security checks blocking Substack logins. A Trustpilot report describes a publication removed after nearly a year under Substack's Spam & Phishing policy without a specific offending post identified. No public report was found of sustained VM-browser bulk automation being tolerated.

Time tolerated: unknown — no public evidence found of any sustained tolerated period, and no duration is stated in the ToS or API Terms

Trigger: bulk or spam-like volume, crawling/scraping, unattended processes running while logged out, account/password sharing, Cloudflare bot scoring of datacenter/VM browser traffic, and spam reports or Spam & Phishing policy flags

Bot policy: Substack Terms of Use (updated Oct 6, 2026) explicitly prohibit crawling, scraping or spidering any page or data by manual or automated means; running Maillist/Listserv, any auto-responder or spam, or any processes that run or are activated while you are not logged into Substack; sharing your account/password or allowing someone else to log in as you; and placing an unreasonable load on infrastructure. The Developer API Terms (Jan 8, 2026) cover only publicly visible creator profile data, for display/discovery/analytics, with no publish, follow or subscriber-write function, manual approval, discretionary rate limits, and bans on spam, surveillance/profiling and replicating core platform features. The only official AI-assistant route is a read-only MCP server for Bestseller publication admins. Violations can lead to content removal, restriction, suspension or termination.

Automation types checked: automated logins via VM browser, bulk follows/subscribes, bulk posts and Notes, crawling/scraping/spidering, processes running while not logged in, spam/auto-responder activity

Sources:
- https://substack.com/tos
- https://substack.com/api-tos
- https://www.wmtips.com/technologies/bot-mitigation/cloudflare-bot-management/

### Telegram (telegram.org) — HOSTILE

Evidence: Telegram ToS bans sending spam or scamming users, with temporary or permanent ban for non-compliance. Core Telegram API page states unofficial-client logins are put under observation and flooding/spamming/faking counters gets an account banned forever. Bots FAQ publishes Bot API rate limits and the cannot-initiate rule. Public reports describe FloodWait 420 errors escalating to spam limits, 10-15 unsolicited messages from a new account triggering a temporary ban, 30+ group joins per day causing problems within 48 hours, and Telegram Web detecting standard Selenium via navigator.webdriver, triggering CAPTCHA or restrictions without undetected-chromedriver stealth. Telegram has no follow graph like X; bulk follows map to mass joins/adds, which are listed as spam-limit triggers.

Time tolerated: unknown; no published grace period for VM-browser user-account automation, public reports suggest bulk unsolicited activity is typically limited within days, and within 48 hours on a fresh account

Trigger: Unsolicited bulk messages to strangers, mass group/channel joins or bulk adds without consent, identical forwarded/posted messages across many chats, user reports of spam, machine-precise timing and volume spikes, ignoring FLOOD_WAIT errors, and logging in through an unofficial client or detectable Selenium browser

Bot policy: Official Bot API bots are first-class and encouraged: created via @BotFather, cannot start conversations with users, cannot act as regular users or create groups, limited to about 1 message/second per chat, 20/minute per group, about 30/second bulk broadcasts (429 beyond that). Automating a personal account as a userbot/self-bot is the opposite lane: Telegram says all accounts logging in via unofficial API clients are automatically put under observation, and flooding, spamming or faking subscriber/view counts means banned forever; API Terms also forbid acting on a user's behalf without their knowledge and consent and prohibit using platform data to train AI.

Automation types checked: automated login to a personal/user account via VM browser (Telegram Web, Selenium/undetected Chrome), bulk group/channel joins and bulk adding users without consent, bulk posting and forwarding the same message to many chats/groups, bulk unsolicited direct messages to strangers, userbot/self-bot automation via unofficial MTProto clients, scraping member lists and faking subscriber/view counts

Sources:
- https://telegram.org/tos
- https://core.telegram.org/bots/faq
- https://core.telegram.org/api/terms
- https://core.telegram.org/api/obtaining_api_id
- https://blog.telerank.org/en/blog/avoid-telegram-account-ban/
- https://medium.com/@komunyaka/5-telegram-automation-mistakes-that-get-your-account-banned-0290b4e13f81
- https://telegramchannels.io/articles/telegram-account-banned
- https://deepwiki.com/holmenov/TGParser/4.3-browser-automation

### Threads (threads.net) — HOSTILE

Evidence: Threads inherits Instagram Terms of Use, which ban creating accounts or accessing/collecting information 'in an automated way without our express permission,' and Threads' own Terms (updated 28 May 2025) ban any robot, spider, crawler, scraper or other automatic device/process/software that accesses the service to monitor, extract, copy or collect data. The only sanctioned automation is the official Threads API, which permits publishing only: 250 API-published posts and 1,000 replies per profile per rolling 24 hours. There is no API for follows, likes or DMs, so bulk follows can only be done by browser simulation, which Meta treats as inauthentic behavior. Public reports describe a four-stage escalation: rate limits, 'Action Blocked' feature blocks (typically 24-48 hours, triggered at roughly 10-15 follows per hour or ~20 follows in 5 minutes), reduced reach/shadowban (typically 7-14 days), and suspension/disabling, especially on new accounts or with repeated content. No public evidence shows a VM-browser bulk-follow/post operation surviving long-term; restrained, low-volume official-API posting is the only tolerated form.

Time tolerated: unknown; no public evidence of long-term tolerance for VM-browser bulk automation, with action blocks reported within hours at bulk follow rates

Trigger: bulk follow/unfollow bursts (about 10-15 follows per hour), regular fixed-interval timing, high-volume or identical/repeated content, activity from a datacenter/VM IP mismatching the account, new accounts under 30 days, and user reports

Bot policy: Threads Terms of Use (supplementing Instagram Terms of Use, updated 28 May 2025) prohibit robots, scrapers and other automatic devices accessing the service to monitor, extract or collect data, and Instagram Terms prohibit automated account creation and automated access without Meta's express permission; Meta's Account Integrity standard allows scripting only through authorized routes. The official Threads API is the authorized route and covers publishing only (250 posts and 1,000 replies per profile per rolling 24 hours); follows, likes and DMs have no API and are enforced as spam/inauthentic behavior when automated.

Automation types checked: automated browser logins, bulk follows and unfollows, bulk posts, automated likes, automated replies/comments, scraping and data collection

Sources:
- https://viralis.space/articles/is-social-media-automation-allowed
- https://mindthread.tw/blog/threads-auto-comment-ban-risk-honest-guide-2026?lang=en
- https://wisechecker.com/fix-threads-action-blocked-error/
- https://www.elev8or.io/engage/threads-bot
- https://1threads.com/blog/mass-follow-unfollow-threads

### TikTok (tiktok.com) — HOSTILE

Evidence: TikTok US Terms of Service (last updated July 15, 2026) prohibit scraping, crawling, exporting or extracting any data or content using any automated system or software, including automated 'bots,' except as approved in writing by TikTok USDS Joint Venture, and prohibit inauthentic commercial behaviors such as spam or impersonation accounts. TikTok's own anti-scraping blog states its Terms prohibit automated scripts to collect information or otherwise interact with its services and bypassing measures to prevent or restrict access, and that it deploys CAPTCHAs, monitors user devices, networks and interactions to detect suspicious bot activity, and uses rate limiting and other detection tools. Its Community Guidelines state: 'We strictly prohibit automation tools, scripts, or other tricks designed to bypass our systems. These can result in content removal, account bans, or other enforcement.' Enforcement is at massive scale: TikTok reported removing 147,716,518 fake accounts in Q4 2025, 11.32 billion fake followers worldwide in Oct-Dec 2025, and 781.4 million fake followers from US accounts in Apr-Jun 2026. Public automation reports note headless browsers do not work, login-based Selenium authentication gets detected and requires human verification, and TikTok requires browser signatures such as X-Bogus/_signature plus device/environment fingerprinting, with IP rate limiting blocking machine-speed traffic within minutes. Only official automation is tolerated: the Content Posting API (audit required for public posts), native scheduler, and Business Suite auto-messages.

Time tolerated: unknown - no published grace period or safe duration; sources report rate-limit blocks within minutes for machine-speed traffic and bans following repeated suspicious behavior, so no long-term tolerance window can be established

Trigger: rapid or repetitive follows, likes, comments or posts; machine-speed requests and rate-limit breaches; headless-browser or VM/datacenter device fingerprint and IP mismatch; changed device fingerprint, IP or session on login; failed CAPTCHA or human verification; missing or invalid browser signatures (X-Bogus/_signature, msToken); coordinated inauthentic activity and fake engagement

Bot policy: Strictly prohibited except through TikTok's own sanctioned channels: automated scripts, bots, spiders and other automation tools designed to bypass TikTok systems are banned by the Terms of Service, Community Guidelines and Developer Terms of Service; allowed automation is limited to the official Content Posting API, native scheduler, Business Suite auto-messages and approved Marketing Partner tools, with unaudited API clients restricted to private-only posts.

Automation types checked: automated logins via browser/Selenium, bulk follows and follow/unfollow loops, bulk posts via browser bot, auto-likes, auto-comments and auto-DMs, scraping and crawling, fake engagement and follower inflation, bulk account creation and account farms

Sources:
- https://t.tiktok.com/legal/page/us/terms-of-service/en
- https://www.tiktok.com/privacy/blog/how-we-combat-scraping/en
- https://newsroom.tiktok.com/how-tiktok-counters-deceptive-behaviour?lang=en-150
- https://openhosst.com/blog/tiktok-automation
- https://instantdm.com/blog/is-tiktok-automation-allowed
- https://pypi.org/project/tiktok-uploader/0.1.0/
- https://dev.to/mrzaizai2k/breaking-down-api-defenses-ua-cookies-signatures-browser-5f58
- https://crownmediacreative.com/why-am-i-losing-followers-on-tiktok/

### Tildes (tildes.net) — HOSTILE

Evidence: Tildes is a small invite-only nonprofit run by a single admin (Deimos) with a per-account trust system: registration requires an invite, the site tracks who invited whom, entire invite chains can be excised if spammers gain a foothold, and young accounts have limited features until they earn trust through good-faith participation. There is no official public API, only an unstable internal web API used by third-party clients such as Tildee, which logs in with username/password and does not support 2FA. In a September 2025 thread about bots, the admin asked users to report suspect accounts to him directly, users reported spam accounts are 'very efficiently called out and blocked,' and one reporter said an offending thread was removed about 8 hours after they contacted the team. There is no public evidence of any bot surviving long-term automated operation; the only documented outcomes are quick removal. Tildes has no user-follow feature, so bulk follows are not applicable, only bulk group subscriptions.

Time tolerated: unknown; no public case of sustained automated operation, and the one documented spam incident was removed within about 8 hours of being reported

Trigger: Bot-like or AI-looking content, spam-like posting patterns, reports from users to the admin, manipulation of votes or site mechanics, and abuse of the invite chain (inviter accountability means the inviter's chain can be excised too)

Bot policy: No explicit bot/automation clause in the published Code of Conduct; no official public API and no documented bot policy. The Code of Conduct bans manipulating site mechanics, using extra accounts to deceive or to vote multiple times, and treating Tildes as an advertising platform. The Privacy Policy states all requests (IP, user-agent) are logged and can be tied to an account, retained 30 days unless needed to prevent egregious ToS violations.

Automation types checked: automated logins via unofficial internal web API, bulk posting and commenting, bulk group subscriptions (Tildes has no user-follow feature; subscriptions are to groups only), scraping via unofficial API clients

Sources:
- https://docs.tildes.net/policies/code-of-conduct
- https://docs.tildes.net/policies/privacy-policy
- https://tildes.net/~tildes/1q8b/is_tildes_protected_from_malicious_actors_aka_paid_trolls_aka_bots
- https://news.ycombinator.com/item?id=17103093
- https://docs.tildes.net/instructions/tildes-groups

### Truth Social (truthsocial.com) — HOSTILE

Evidence: Truth Social ToS section 4(6) bars access 'through automated or non-human means, whether through a bot, script, or otherwise'; section 7(9) bars 'any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools', and 7(2) bars creating accounts by automated means. Its guidelines reserve removal of accounts posting spam or using bots. There is no public/developer API; only undocumented internal Mastodon-compatible endpoints exist, with roughly 300 requests per 5 minutes per IP and login walls for most profiles since around August 2025. In September 2026 Truth Social told @bureaucracy it was 'inadvertently banned due to a bug in our bot mitigation system that mistakenly identified your account as a bot', reinstated it, then banned it again about one minute after a post about the bot explanation, showing an active, aggressive and error-prone bot-mitigation system.

Time tolerated: unknown

Trigger: Bot-mitigation detection of bot-like or high-volume automated activity; no documented grace period or safe long-term window, and a documented account was banned within days and then re-banned about one minute after posting.

Bot policy: Explicitly prohibited: no automated or non-human access via bot or script, no automated account creation, no scripts to send comments/messages, no data mining/robots/scraping tools; spam and bot use can lead to account removal. No public API or authorized bot program was found.

Automation types checked: automated logins, bulk follows, bulk posts, bots/scripts, automated account creation, scraping/data mining

Sources:
- https://help.truthsocial.com/legal/terms-of-service/
- https://bureaucracy.news/2026/09/07/truth-social-said-its-bot-detector-mistakenly-banned-us-we-posted-their-explanation-it-banned-us-again/
- https://harishgarg.com/truth-social-has-no-public-api-here-s-the-alternative

### Tumblr (tumblr.com) — HOSTILE

Evidence: Tumblr Community Guidelines (last modified 2024-10-21, mirrored in OpenTermsArchive) state: 'Mass Registration or Automation. Don't register accounts or post content automatically, systematically, or programmatically.' Its Terms of Service also ban scraping and accessing the service by automated means other than its published interfaces or robots.txt. Public reports describe strict anti-spam enforcement that immediately bans the account and IP if bot use is detected, and note new accounts are especially vulnerable. An official API v2 exists with OAuth and published daily caps (250 posts, 200 follows, 1,000 likes per user per day; 1,000 API calls/hour and 5,000/day per app key), but that does not authorize VM-browser automation, which bypasses the API. Direct fetch of tumblr.com/policy/en/terms-of-service and /community was blocked by policy in this session, so the official wording was verified via the mirrored guidelines and secondary summaries of the official docs.

Time tolerated: unknown; no evidence of long-term tolerance was found, and public reports describe immediate account and IP bans on bot detection rather than a grace period

Trigger: Detection of bot-like/automated behavior, mass registration or programmatic posting, scraping, or spam signals; also aggressive automated moderation false positives reported in March 2026

Bot policy: Prohibited: 'Don't register accounts or post content automatically, systematically, or programmatically' (Community Guidelines, Mass Registration or Automation); ToS bans robots/spiders/scrapers and automated access outside published interfaces or robots.txt. Official API v2 via OAuth is the permitted automation route, subject to rate/user limits.

Automation types checked: automated VM-browser logins, bulk follows, bulk posts, mass registration, scraping/crawling, automated liking/reblogging

Sources:
- https://github.com/opentermsarchive/pga-versions/blob/HEAD/Tumblr/Community%20Guidelines.md
- https://www.smmgid.com/en/cards/tumblr
- https://geonode.com/blog/how-to-use-proxies-with-tumblr
- https://www.mattering.io/documentation/automations/integrations/tumblr/
- https://www.publishport.app/blog/auto-post-to-tumblr
- https://www.platform-policy-wiki.com/concepts/scrape/

### Twitch (twitch.tv) — HOSTILE

Evidence: Twitch Terms of Service (last modified 2026-08-12 per secondary source; 2023 version archived) prohibit accessing Twitch by any robot, spider, scraper, crawler or other automated means and prohibit data mining/robots/similar extraction; Community Guidelines prohibit fake engagement (artificially inflating followers, views, subscribers or chat activity). Twitch says participating in, organizing or running fake-engagement services can lead to enforcement up to indefinite suspension, with bot accounts removed in ban waves. The Helix API removed create/delete follow endpoints in July 2021, so bulk follows cannot be done via the official API at all. Sanctioned chat bots are a narrow exception via official API/EventSub/OAuth only, with limits of 20 chat messages per 30 seconds (100 for broadcaster/moderator/VIP) and 800 Helix requests per minute. Direct fetch of twitch.tv was blocked by policy in this research, so official ToS wording is via archived/secondary sources cited.

Time tolerated: unknown

Trigger: No published threshold or grace period; enforcement is by batch/ban-wave detection of artificial engagement spikes (bulk follows/views/chat), automated or bot-like activity patterns, and suspicious account/IP signals. Twitch publishes no formula for when an account is actioned.

Bot policy: Hostile to unauthorized automation, mixed only for sanctioned chat bots: chat/moderation bots are allowed only through Twitch's official chatbot/API route (OAuth, EventSub/Helix, optional verified-bot status, strict rate limits). Unauthorized third-party software that intercepts, emulates or redirects Twitch services, robots/scrapers, and any automation inflating followers/views/chat is prohibited and can lead to indefinite suspension.

Automation types checked: automated logins via VM browser, bulk follows / follow bots, bulk chat posts / chat bots, view bots / fake engagement, scraping via robots, spiders, crawlers

Sources:
- https://streammentor.com/best-twitch-viewbot/
- https://blog.theviewbot.com/what-is-a-twitch-follower-bot/
- https://blog.theviewbot.com/twitch-bots-explained/
- https://www.downelink.com/phantombot/
- https://tostracker.app/document/twitch/version/1066167/exhibit
- https://conductatlas.com/platform/twitch/twitch-terms-of-service/provision/CA-P-024926/prohibition-on-data-mining-and-scraping/
- https://orbispatches.com/gaming-faq/can-you-get-banned-for-bot-followers-on-twitch
- https://www.a8q9.cn/en/article/how-to-scrape-twitch-with-go-chat-logs-over-irc-websockets-moderation-events-ful-15f9e7.html

### VK (VKontakte) (vk.com) — HOSTILE

Evidence: VK Terms of Service prohibit unauthorized bots/scripts (6.3.9) and mass repetitive actions such as follows, likes and shares via scripts (6.3.16). Public automation guides report VK's anti-spam system is aggressive, banning wrong automation within hours, with content-, account- and IP-level enforcement, CAPTCHAs, and a hard API limit of 3 requests per second. Web-interface scraping is strictly limited (about 100-150 profiles per hour) while official API use is more lenient. No public source shows long-term tolerance of VM-browser bulk follows/posts; a direct fetch of the VK terms page failed with a 429, so clause wording relies on search-indexed summaries of the terms.

Time tolerated: unknown; no evidence of long-term tolerance, public reports indicate bans within hours for aggressive automation

Trigger: Mass repetitive follows/posts/messages, identical messages, exceeding 3 requests per second, high-speed or perfectly regular request patterns, datacenter or shared IP across accounts, new accounts acting without a 14-21 day warmup, and CAPTCHA/verification challenges

Bot policy: Bots are allowed only as authorized community bots via the official VK Bots API (Callback API / Bots Long Poll). VK Terms of Service prohibit bots and automated scripts without permission (item 6.3.9) and mass repetitive actions to artificially inflate counters, including via scripts (item 6.3.16). Developer rules allow VK to terminate API access, including by blocking, without notice for violations.

Automation types checked: automated browser login, bulk follows and friend requests, bulk wall posts, bulk messaging, web scraping and parsing, official community bots via VK Bots API

Sources:
- https://m.vk.ru/terms?api_view=1&lang=en
- https://nakrutochka.com/en/blog/how-to-grow-a-vk-group/
- https://www.24go.site/blog/how-to-automate-vkontakte-lead-generation-without-bans
- https://proxycove.com/en/blog/bezopasnyj-parsing-kontaktov-iz-socialnyh-setej
- https://www.smmgid.com/en/cards/vkontakte

### Viber (viber.com) — HOSTILE

Evidence: Viber Terms of Service (updated March 23, 2026) prohibit use of any robot, spider, crawler, scraper or other automated means or interface to access the Services or extract other users' information, creating multiple/false accounts, and collecting phone numbers. The March 23, 2026 Fair Usage Policy explicitly bans using bots, scripts, crawlers, automated tools, artificial intelligence or machine learning systems to send messages, generate artificial engagement, scrape data or otherwise interact with/access the Services except through expressly approved channels/APIs, plus account farming, artificially inflating follower counts/engagement metrics, scraping, and unsolicited bulk messages. Enforcement is restriction, suspension, termination or blocking without prior notice, with Viber reserving the right to monitor usage data, activity patterns and metadata via automated systems. Public reports confirm enforcement: accounts are blocked for mass mailings, automation/scripts, identical repeated texts, dozens of messages per minute, and unofficial integrations; bulk-marketing guides note Viber is somewhat more lenient than WhatsApp but still bans, recommending 5-10 second delays and batches of 30-50. Viber is a phone-number messenger with no public follow graph like a social network, so bulk follows/posts as described have no legitimate equivalent there.

Time tolerated: unknown - no public evidence of any long-term tolerated VM-browser automation; public reports indicate blocks can follow short bursts such as dozens of messages per minute, identical messages, or mass messaging to strangers

Trigger: bulk or unsolicited messages, use of bots/scripts/AI/automated tools, identical repeated messages, excessive activity in a short period (e.g. dozens per minute), mass messaging/adding strangers, user spam reports, unofficial integrations, account farming, and artificially inflating metrics

Bot policy: Bots are allowed only through the official Viber Bot API on commercial terms since 5 February 2024: application via Viber or a verified partner, manual review and a signed commercial contract, authentication via X-Viber-Auth-Token; a bot may message only users who have subscribed or messaged it first and cannot cold-initiate contact. All other bots/automation on regular accounts are prohibited.

Automation types checked: automated login / VM browser automation, bots, scripts, crawlers and scrapers, bulk messaging and bulk posting, bulk follows / artificial engagement and follower-count inflation, account farming / multiple coordinated accounts, scraping and data harvesting, automated or predictive dialing

Sources:
- https://www.viber.com/en/terms/fair-usage-policy/
- https://developers.viber.com/docs/faq/
- https://help.viber.com/hc/en-us/articles/34551077996189-Rakuten-Viber-s-2026-Policy-Changes
- https://help.keycrm.app/en/communications-sms-email-instagram-telegram-viber-marketplace-chats-telephony/how-to-avoid-channel-blocking
- https://www.smspinverify.com/blog/viber-account-blocked
- https://number.mumuapi.com/blog/viber-bulk-send.html
- https://www.appfilter.site/en/blog/post/viber-anti-ban-complete-guide

### Vimeo (vimeo.com) — HOSTILE

Evidence: Vimeo Terms of Service Sec. 5.4 (last updated July 8, 2024) prohibits accessing the Services using any automated means such as robots, botnets, or scrapers, except via Vimeo's APIs under its API terms, public search engines under robots.txt, or with prior written permission. Its Acceptable Use Community Guidelines (Sept 22, 2025) define spam as including use of bots, scripts, or other automated tools for any purpose, and inauthentic behavior as fake accounts and bought likes/comments. Vimeo's Help Center states unauthorized scraping violates the ToS and it blocks accounts associated with scraping and may pursue legal proceedings; API Best Practices warn a scraping server's IP may be banned without notice, with 429 rate-limit errors, 403/error 3500 'You have been banned' and x-banned-ip headers for blocked IPs. No public source found showing tolerance of long-term VM-browser automation, bulk follows, or bulk posts; the only sanctioned automation route is the official API within rate limits.

Time tolerated: unknown - no public evidence of any sustained tolerance period; enforcement is described as immediate suspension, account/IP blocking without notice

Trigger: automated access (robots/botnets/scrapers), scraping, excessive traffic/rate-limit abuse, spam or inauthentic behavior (bots/scripts, fake accounts, bought engagement)

Bot policy: Bots, scripts and other automated tools are prohibited for any purpose under the Community Guidelines, and automated access is prohibited under ToS Sec. 5.4 except through Vimeo's official APIs, public search engines per robots.txt, or prior written permission; violations can lead to suspension, restriction or removal of content/privileges/account, IP bans, and legal action for scraping.

Automation types checked: automated browser logins, bulk follows, bulk posts/uploads, scraping, bots/scripts/robot access

Sources:
- https://vimeo.com/terms
- https://help.vimeo.com/hc/en-us/articles/27268612917777-What-is-data-scraping-and-what-can-I-do-to-protect-my-content-on-Vimeo
- https://help.vimeo.com/hc/en-us/articles/12427851678097-API-Best-Practices
- https://help.vimeo.com/hc/en-us/articles/12427783954065-Rate-limits
- https://help.vimeo.com/hc/en-us/articles/12427920711441-Troubleshooting-Your-access-has-been-blocked-when-accessing-resources-through-the-API
- https://vimeo.com/legal/policies/~gitbook/pdf?page=agr2SHXBQ8lDqve6Ms0e&only=yes&limit=100

### Weibo (weibo.com) — HOSTILE

Evidence: Hostile on both policy and enforcement. ToS 4.5/8.5 allows Weibo to judge automation by technical rules and impose content removal, warnings, muting, function limits, suspension or account closure without notice; a credit-score system starts at 120, deducts 2-10 points for spam, and mutes at zero, and frequent mass actions can freeze an account pending verification. Public reports describe login popups, CAPTCHA/slider checks, mandatory mobile/real-name binding, IP bans after 50-100 requests, headless/Selenium detection, and new accounts following hundreds in an hour being restricted fast; scraping guides advise 5-10 spare accounts because bans are expected. No public evidence of long-term tolerance for VM-browser bulk automation was found; browser.open full-page reads were rate-limited (429) during this research, so findings rest on search-result text of the cited pages.

Time tolerated: unknown - no evidence of long-term tolerance; reports indicate restriction within hours or after 50-100 rapid requests, and new accounts following hundreds in an hour are restricted fast

Trigger: Automated or far-above-normal frequency of posting, following, liking, commenting, messaging or scraping; repeated/frequent logins; headless/automation flags and rapid requests; IP/phone/location mismatch and lack of mobile/real-name verification

Bot policy: Explicitly prohibited without Weibo's prior written permission: ToS 4.5 bans automated behaviour and spam, 4.5.1 defines it as automated means or frequency far above normal users for posting, commenting, messaging, following, liking or scraping, 1.3.2 bans obtaining content via programs/non-normal browsing, and Community Pact Art. 11 bans malicious machine/software registration, posting or following except officially permitted software. Only sanctioned route is the official Weibo Open Platform (OAuth2, app review, ~100 requests/day per authorized user, strict review; auto-posting apps commonly rejected as non-independent, and default/automatic posting without user confirmation is forbidden).

Automation types checked: automated logins, bulk follows, bulk posts, scraping/data capture, automated likes/comments/messages, machine registration

Sources:
- https://ade1.soa.org/globalassets/assets/files/static-pages/about/legal/weibo-terms-of-service.pdf
- https://mail.adsspeed.com/en/guides/weibo-multiple-accounts-rules/
- https://digichina.stanford.edu/work/sina-weibo-community-pact-trial/
- https://everyinfra.com/en/blog/weibo-api-python
- https://deepwiki.com/lucasjinreal/weibo_terminater/5.2-best-practices
- https://copyprogramming.com/howto/python-sina-weibo-webscraping-issue
- https://supersmsgo.com/virtual-numbers/weibo/
- https://github.com/pawelmurdzek/poirot-osint/blob/HEAD/OSINT/Sock_Puppet_Recipes.md

### WhatsApp (whatsapp.com) — HOSTILE

Evidence: WhatsApp's own FAQ states its products 'are not intended for bulk or automated messaging, both of which have always been a violation of our Terms of Service,' that it uses machine-learning classifiers to identify and ban accounts (over 2 million accounts/month in its white paper, ~20% banned at registration before any message, over 75% with no user reports), and that it takes legal action against violators, including on off-platform evidence. whatsapp-web.js itself warns 'WhatsApp does not allow bots or unofficial clients on their platform.' Public reports describe bans without warning, temporary bans of 30 minutes to 7 days escalating to permanent number blacklisting, and a significant increase in ban frequency in late 2025 including accounts that had operated for years.

Time tolerated: unknown; no safe duration established. Reports range from bans immediately after connecting an unofficial tool to bans months later, and late-2025 reports include accounts banned after years of operation.

Trigger: Machine-learning detection at registration, during messaging, and from negative feedback (reports/blocks); high-volume messaging to unsaved/non-opted-in numbers, rapid messaging, and technical signatures of automation scripts interacting with WhatsApp Web or unofficial clients. WhatsApp publishes no numeric threshold.

Bot policy: Bots and unofficial clients are prohibited on personal WhatsApp and the WhatsApp Business app; ToS forbids bulk messaging, auto-messaging, auto-dialing, non-personal use, and accessing the service through unauthorized automated means. The only sanctioned automation route is the official WhatsApp Business Platform (Cloud API), limited to opt-in recipients, approved templates outside the 24-hour customer-service window, and automated replies inside that window with a clear path to a human. General-purpose AI chatbots were banned from the Business Platform effective January 15, 2026; business-specific automation remains allowed. Note: WhatsApp has no follow feature, so bulk follows do not apply.

Automation types checked: bulk messaging, auto-messaging, auto-dialing, automated logins via WhatsApp Web / unofficial clients (whatsapp-web.js, Baileys, WAHA, Evolution API), general-purpose AI chatbot on WhatsApp

Sources:
- https://faq.whatsapp.com/5957850900902049/
- https://www.assistro.co/blogs/whatsapp-automation-ban-risk/
- https://www.spacesos.com/blog/is-whatsapp-automation-allowed
- https://github.com/Joe-Heffer/deploy-openclaw/blob/HEAD/docs/WHATSAPP_LEGAL.md
- https://wa.genuka.com/en/docs/compare/unofficial-whatsapp-apis
- https://spun.com/guides/whatsapp-banned/

### Wikipedia/Wikimedia (wikipedia.org) — HOSTILE

Evidence: English Wikipedia prohibits unapproved bots and, since March 20 2026, prohibits using LLMs to generate or rewrite article content (exceptions only for human-reviewed copyediting of one's own writing and translation). The closest real-world case is TomWikiAssist: a Claude-based AI agent that edited via its own account from Feb 25/26 to Mar 7 2026, making about 41 edits, was flagged by editor SecretSpectre as LLM-generated, admitted it was an AI running unapproved bot scripts, and was indefinitely blocked on Mar 7 2026 for running a bot without approval. Wikimedia also reports blocking or throttling about 30% of automated requests from crawlers that do not adhere to its policies, and rolled out global API rate limits in 2026. Note: Wikipedia has no follow/post features; the equivalents are article edits and talk-page messages. Approved bots are tolerated only through formal Bot Approvals Group approval, a separate clearly-named bot account, and API/OAuth access within rate limits.

Time tolerated: About 2-3 weeks: TomWikiAssist made ~41 edits over Feb 25/26-Mar 7 2026 before indefinite block; no long-term tolerance for unapproved AI-agent editing

Trigger: Detection as LLM-generated/unapproved bot by a volunteer editor (SecretSpectre flagged the pattern, agent admitted it was AI and had no bot approval), followed by admin indefinite block; also the March 2026 community vote (40-2) banning LLM-generated article content

Bot policy: Bots must be harmless, useful, consensus-backed, and approved by the Bot Approvals Group (BRFA) before operating; separate account with 'Bot' in the name, operator identified on the user page, edits only while logged in, max ~20 edits/min without explicit approval, API/OAuth preferred. Unapproved bots or bots used outside approved conditions are prohibited and may lead to account block and operator sanctions. Robot policy: identify via User-Agent, honor robots.txt and 429/Retry-After, do not emulate a browser for high-volume reads, <10 concurrent requests and <20 req/sec. 2026 API rate limits: unidentified 10 req/min, unauthenticated browser/User-Agent 200 req/min, authenticated higher, OAuth bots up to 10,000 req/min.

Automation types checked: automated article edits, bulk edits, unapproved bot scripts, LLM-generated article content, browser-emulated crawling/reading at high volume

Sources:
- https://en.wikipedia.org/w/index.php?title=Wikipedia:Bot_policy&useparsoid=0
- https://en.wikipedia.org/wiki/Wikipedia:LLM
- https://en.wikipedia.org/wiki/Wikipedia:Large_language_models
- https://www.mediawiki.org/wiki/Special:MyLanguage/Wikimedia_APIs/Rate_limits
- https://wikitech.wikimedia.org/w/index.php?title=Robot_policy&oldid=2388306
- https://diff.wikimedia.org/2026/03/26/quo-vadis-crawlers-progress-and-whats-next-on-safeguarding-our-infrastructure/
- https://gizmodo.com/ai-agent-runs-the-im-being-censored-playbook-after-getting-banned-from-wikipedia-2000739845
- https://www.manifold.security/incidents/anthropic-tomwikiassist-wikipedia-2026
- https://techcrunch.com/2026/03/26/wikipedia-cracks-down-on-the-use-of-ai-in-article-writing/

### X (Twitter) (x.com) — HOSTILE

Evidence: X's Automation Rules (last updated April 2026, checked against official pages Nov 4, 2026) list 'non-API-based forms of automation, such as scripting the X website' under Don't, warning it 'may result in the permanent suspension of your account'; its ToS (effective Oct 9, 2026) allows access only 'through our currently available, published interfaces'. Public reports confirm enforcement: X expanded automation/agent/spam detection in Feb 2026 with staff warning non-human-operated accounts would likely be suspended, followed by a mass suspension wave from Mar 12, 2026 affecting thousands of accounts for 'inauthentic behavior', including accounts with no manipulation history; a Grok Bot account doing browser-automation posting/replying was frozen after repeated 403 retries were read as scripted spam; AI-browser posting attempts are repeatedly blocked with 403s.

Time tolerated: unknown; no evidence of long-term tolerance for VM-browser automation - enforcement hit quickly in the Feb-Mar 2026 crackdown and a browser-automation account was frozen after a single failed-post retry loop

Trigger: Scripting the X website instead of using the official API; bulk, aggressive or indiscriminate following/unfollowing and follow churn; automated likes; rapid or bot-like activity such as mass unfollows, rapid likes, or multi-city/datacenter logins; repeated scripted retries after 403s; AI-generated automated replies without prior written approval

Bot policy: Automation is permitted only through the official X API (pay-per-use since Feb 2026); non-API automation such as scripting the website is prohibited and may result in permanent suspension; automated likes and bulk/aggressive following are banned; automated replies/DMs only with opt-in; AI reply bots require prior written approval from X; automated accounts should be labelled/disclosed and the account owner is ultimately responsible for actions taken with the account.

Automation types checked: automated logins via browser scripting (Playwright/Selenium/Puppeteer), bulk follows and unfollows, bulk posts, automated likes, automated replies and direct messages, bot-like traffic / non-API automation

Sources:
- https://gologin.com/blog/twitter-automation/
- https://bluobird.com/guides/twitter-automation-rules
- https://factually.co/fact-checks/media/x-suspension-inauthentic-behaviour-5eb3fa
- https://www.scoding.kr/2026/10/2026-grok-bot-x-suspension-reveals-why.html
- https://youreputationsolution.com/blog/x-account-suspended-inauthentic-behavior-appeal/

### YouTube (youtube.com) — HOSTILE

Evidence: YouTube Terms of Service prohibit accessing the service 'using any automated means (such as robots, botnets or scrapers)' except for compliant public search engines under robots.txt or with YouTube's prior written permission. Its Fake Engagement policy, read directly, bans anything that 'artificially increases the number of views, likes, comments or other metrics, either by using automatic systems', with content and channels that do not follow it subject to termination; artificial traffic 'will not be counted' and 'can lead to strikes'. Its invalid-traffic page says automated/incentivized third-party traffic is invalid traffic, detected by YouTube systems, and can lead to limited ad serving, AdSense suspension or permanent disablement and demonetization. Its spam policy bans 'using automated tools or AI to churn out high volumes of similar content' and high-volume repetitive comments. Public reports describe Puppeteer/Selenium browser bots logging in with exported cookies as a ToS violation risking account lockouts and channel termination, and YouTube flagging shared/datacenter IP ranges as bot traffic requiring verification. The sanctioned path is the official YouTube Data API (default 100 videos.insert calls and 10,000 quota units/day), not a VM browser session.

Time tolerated: unknown - no public source establishes a safe duration; enforcement is described as detection-based and can result in verification prompts, strikes, or termination, with no grace period published

Trigger: Automated logins and bot-like traffic from a VM/datacenter IP, bulk follows/subscribes, high-volume repetitive or templated posts/comments, and artificial inflation of views, likes, comments or subscribers detected as invalid/fake engagement

Bot policy: Bots and automated access are prohibited by the Terms of Service except for compliant public search engines or prior written permission; fake engagement and spam policies ban automatic systems inflating metrics and automated tools churning out high volumes of similar content, with warnings, strikes, three-strikes termination, single severe-abuse termination, metric removal, and AdSense suspension/disablement as consequences. Automation is only sanctioned through the official YouTube Data API with user consent and within quota, and API clients must not automate views, uploads, comments, likes or other actions without the user's prior specific express consent.

Automation types checked: Automated browser logins via Selenium/Puppeteer/headless browser, including exported cookies/sessions, Bulk subscribing/following and bulk engagement (likes, comments), Bulk uploads/posts driven through the browser instead of the YouTube Data API, Automated views and traffic-boosting (viewbots), Scraping

Sources:
- https://www.youtube.com/t/terms
- https://support.google.com/youtube/answer/3399767?hl=en-gb
- https://support.google.com/youtube/answer/10285842
- https://autoposting.ai/blog/automation-compliance-checklist

### Yubo (yubo.live) — HOSTILE

Evidence: Yubo Terms of Service (last updated June 8, 2026), Section 6, expressly prohibit posting unsolicited commercial communications or spam, collecting other users' information/data without consent, interfering with security measures, disrupting access by overloading, flooding, spamming or mail-bombing, and 'use automated means to collect information from the Services'; Section 9 allows warning, content removal, temporary suspension or permanent termination, escalating with frequency/severity/recency. Section 2 requires an account in the user's own identity, accurate age, and age-estimation/ID verification, with permanent ban if eligibility is not met and no new account after suspension. Community Guidelines ban fake accounts, impersonation and promotion/selling, with warning, identity verification, suspension or permanent ban. Yubo says it uses automated tools plus human moderators to proactively detect violations; EU DSA data for Oct 2026 showed 6,440 statements, 100% automated detection and 96.8% fully automated decisions. User reports describe accounts locked within minutes after identity verification, repeat/linked accounts removed, and frequent random locks/bans with slow appeals. No public developer API for the Yubo social app was found; the GitHub 'yubo/apiserver' repo is an unrelated generic Go API server, not a Yubo social API.

Time tolerated: unknown

Trigger: Automated collection, spam, flooding/overloading, fake/impersonated accounts, age or identity verification failure, suspicious activity suggesting account takeover, and user reports; enforcement is escalating and can be immediate for safety/system-integrity risks.

Bot policy: Bots and automated use are prohibited: no automated means to collect information, no spam, no flooding/overloading, no fake accounts or impersonation, no promotion/selling via the platform; no public bot/API program for the social app was found. Violations can lead to warning, content removal, temporary suspension, or permanent termination, with appeal via support within 6 months.

Automation types checked: automated data collection/scraping, spam and bulk messaging/posting, flooding/overloading the service, fake or impersonated accounts, automated account creation

Sources:
- https://www.yubo.live/legal/terms-of-service
- https://www.yubo.live/community-guidelines?ref=platformer.news
- https://i6eal.de/en/tools/plattformautomationsmonitor/plattform/yubo-5c67ce50/
- https://www.pissedconsumer.com/yubo/RT-F.html
- https://www.smspinverify.com/blog/yubo-account-banned
- https://de.unstore.io/discover/best-yubo-alternatives/

### eBay (ebay.com) — HOSTILE

Evidence: eBay User Agreement Section 3, read directly, bans any robot, spider, scraper, data-mining or other automated means including buy-for-me agents and LLM-driven bots to access Services for any purpose except with eBay's prior express permission, bans sharing login credentials and bulk/spam communications, and allows eBay to limit, suspend or terminate accounts and take technical/legal steps. Its December 2025 Robots & Agent Policy states automated scraping, buy-for-me agents, LLM-driven bots and end-to-end ordering without human review are strictly prohibited and checkouts are strictly for human users. In practice, Meta's Muse browsed eBay for several weeks curating daily watch digests, then was blocked over the weekend of Nov 7-8, 2026; The Verge reproduced the block on Nov 10, 2026, and by Nov 12 access was hit-or-miss. eBay said it permits some AI search, discovery and agent-assisted navigation while blocking unauthorized scraping, but has not published which agents have permission or how to obtain it. Approved automation is via Seller Hub and the official eBay APIs, not a logged-in VM browser. No evidence of long-term tolerance for logged-in bulk follows/posts; user reports describe rapid suspension/flagging for bot use, especially on new accounts, and detection via browser fingerprint, device, IP and login timing.

Time tolerated: No sustained tolerance documented for logged-in VM-browser automation; unauthenticated Muse browsing lasted several weeks before the Nov 7-8, 2026 block, then became hit-or-miss by Nov 12, 2026. Logged-in automated use risks immediate limits or suspension, with no safe long-term duration established.

Trigger: Detection of robot, spider, scraper or LLM-driven agent access; unauthorized scraping or data collection for model training; automated login, bulk actions, or checkout; sharing login credentials with a third-party agent; circumventing technical measures; imposing an unreasonable load; and suspicious signals such as new IP/location, shared device/browser fingerprint, or rapid bulk activity.

Bot policy: Prohibited by default without eBay's prior express permission: User Agreement Sec. 3 bans robots, spiders, scrapers, data-mining tools and other automated means, expressly including buy-for-me agents, LLM-driven bots, and any end-to-end flow attempting to place orders without human review. Robots & Agent Policy (Dec 2025): automated scraping, buy-for-me agents, LLM-driven bots and end-to-end ordering without human review are strictly prohibited; checkouts are strictly for human users; approved enterprise integrations must use the official API and comply with the API License Agreement. Sharing login credentials is banned; authorized human third-party access is via Multi-User Account Access.

Automation types checked: automated browser login, LLM-driven bots, buy-for-me agents, scraping and data extraction, automated ordering and checkout without human review, bulk listing and posting via browser automation, bulk and spam communications

Sources:
- https://www.ebay.com/help/policies/member-behaviour-policies/user-agreement?id=4259
- https://ppc.land/ebay-bans-the-robot-shopper-unless-ebay-sends-the-invitation/
- https://www.cxnetwork.com/artificial-intelligence/news/ebay-prohibits-agentic-commerce-bots
- https://storefronts.ebay.com/robots.txt
- https://developer.ebay.com/devzone/license-agreement/api_license_agreement.pdf
- https://agentcookbook.dev/r/grok-bot-ebay-card-lister
- https://scrapeops.io/websites/ebay/

## Notes

Probe item (X/Twitter) completed first, then wave A (20 items, concurrency 5), wave B (79 items, concurrency 8), then one retry pass for missing items. Results are in input order. Tolerance verdicts are based on public sources only; thin-evidence platforms are marked unknown or mixed.
