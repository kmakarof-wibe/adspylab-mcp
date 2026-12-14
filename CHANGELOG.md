# Changelog

## Server update — 2026-12-14

No new package version; the hosted server changed.

- Your day's spend is visible. Every paid answer carries `usage.spent_today` (the team's credits
  since 00:00 UTC), `account_balance` shows it too, and the answer that takes the day past 25% or
  50% of the period's allowance starts with a `spend_notice` sentence for the agent to relay.
  Nothing is withheld.
- Two recipes in the skill and the server guide. Market screening: one sorted topic table first, a
  shortlist, then subtopics or brands of the shortlist only. Counting: `top_n: 1` and `page.total`
  instead of paging a list.
- The credit allowance is set by the plan; `account_balance` returns the figure.
- A pinned topic unfolds into its landing domains. `monthly_stats {entity_type: "domain", topic:
  "Tai chi"}` (or a pinned subtopic / format) lists the domains the topic's ads lead to, with ads by
  launch month and growth. Same price: one credit per row per month shown.

## Server update — 2026-12-10

No new package version; the hosted server changed.

- Strong candidate now means "in scale now", and creatives have it too. `strong_candidate` is the
  chance, 0-100, that a creative is in scale right now; a concept family shows its best creative.
  It is null for a creative with no live ad or first launched under a week ago.
  `ads_library_search` and `ads_library_concept` take sort `strong_candidate` and
  `min_strong_candidate`. For historical reproducibility read `potential_winners` / `win_rate`.

## Server update — 2026-12-02

No new package version; the hosted server changed.

- Family cards for Google and TikTok. `google_library_family` and `tiktok_library_family` open one
  concept family: totals, advertisers, domains, texts, newest ads, weekly launches and its creatives
  (one per distinct visual, paged). 1 credit per creative returned; a page past the end is free. All
  three sources now have the same shape: a list, a creative card and a family card.
- Google creatives. `google_library_search` lists the Google tab of the Ads Library — YouTube videos,
  image banners and text snippets — one row per video body, per concept family
  (`group_by: "family"`) or per file, sorted by ads, times shown, YouTube views or their growth.
  `google_library_card` opens one creative: its ads with Transparency Center links, domains, the
  spoken transcript and the YouTube view history. 1 credit per creative returned. Google publishes
  no landing URL, only the domain.
- TikTok creatives. `tiktok_library_search` lists creatives of the TikTok Ads Library — or concept
  families with `group_by: "family"` — by brand, advertiser, domain, category, country, dates, media
  and caption words, sorted by ads, reach, newest or days running. `tiktok_library_card` opens one
  creative: its texts, landing pages, newest ads and family.
- 1 credit per creative returned, like the Meta library.
- The data is the TikTok Commercial Content Library: ads shown in the EEA, UK and Switzerland only.
  TikTok reach does not compare with Meta EU reach; each answer carries the note.
- Meaning search stays Meta only.
- `period_stats` (open to every account since 2026-12-01): Monthly Stats by day, week or month for
  Meta — new ads and visuals, ads running in the period and EU reach gained, per brand, category,
  domain, page, funnel, language or company. EU reach gained is a sum over ads (delivery, not unique
  people). History: launches from 2026-08-03, running ads from 2026-09-01, reach from 2026-10-01.

## Server update — 2026-11-26

No new package version; the hosted server changed.

- Topic coverage is described as it is. Topics are not a 2026-09-30 snapshot: new creative families
  are labelled every night when independent signals agree, families with 5+ ads every week. Most
  families with 20+ ads have a topic, small recent ones often do not, and a family a few days old
  usually has none yet. `family_name` comes only from the weekly pass, so `null` is normal.
- `ads_library_top` takes `include_mixed: true` to list mixed-bag families too, each flagged
  `mixed_bag: true`. The default still leaves them out, and the answer now says so.
- `family_name` was missing for some families that have one; fixed.
- `funnels_library_detail` on large saved funnels and `funnels_library_search` without filters
  failed with an internal error; they answer now.
- When the service is busy the call is retried for you; if it is still busy the error says to wait
  2-3 seconds and repeat the same call. Nothing is charged.

## 1.2.0 — 2026-11-16

Plan the spend: `account_balance` (free) returns the credits left, the renewal date, today's free
allowances and the typical cost of each tool — median and 90th percentile credits and the
approximate answer size in tokens, from real calls of the last 30 days. Every paid tool takes
`max_credits`, a ceiling for that one call: an answer above it is withheld, nothing is charged and
the exact price is returned (`status: "over_budget"`); `max_credits: 0` is an estimate only.
Withheld answers are limited per account per day.

A reminder when a list would do: after three calls in a row to `monthly_stats`, `market_rankings`,
`ads_library_concept` or `research_filters` with only the brand, family or `q` changing, the answer
carries `list_hint` — the single list call covering the values already sent. Same answer, same cost.

## 1.1.0 — 2026-11-13

List inputs: `research_filters` takes `names` (check up to 20 names in one call, `found` /
`not_found`) and `sources`; `monthly_stats` and `market_rankings` take `per: "brand"` with
`brands` (a table per brand); `ads_library_concept` takes `families`. A list call costs what the
separate calls cost. `research_filters` stays free with a daily allowance of lookups per account;
its `q` needs 3+ characters on name catalogues.

TikTok and companies: `market_rankings`, `monthly_stats`, `brand_profile`, `research_filters` and
`recent_updates` take `source: "tiktok"` — the TikTok Commercial Content Library (ads shown in the
EEA, UK and Switzerland), with `page_name` being the advertiser; counts are not comparable across
sources. On every source `entity_type: "company"` ranks the companies behind the landing domains,
`companies` filters by them, and `research_filters {dimension: "companies"}` lists the exact names.

## 1.0.0 — 2026-11-09

First public entry: `server.json` for the official MCP registry, the connection README,
`docs/tools.md` generated from the live tool registry, the Claude Skill, a Claude Code plugin
manifest and `llms.txt`.
