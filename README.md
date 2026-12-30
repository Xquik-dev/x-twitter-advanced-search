# Twitter advanced search operators for X (Twitter)

Use these 52 verified Twitter advanced search operators to find tweets and posts in the X (Twitter) search box, in X advanced search, or through the Xquik API.

Search tweets by date from 1 account by pasting this query into the X search box or [x.com/search-advanced](https://x.com/search-advanced).

```text
from:NASA since:2026-09-01 until:2026-10-01
```

## How to use Twitter advanced search

Copy 1 of these searches to start.

| You want | Search |
| --- | --- |
| An account's posts from 1 month | `from:NASA since:2026-09-01 until:2026-10-01` |
| Popular posts without replies | `nasa min_faves:1000 -filter:replies` |
| Posts from either of 2 accounts | `from:NASA OR from:SpaceX` |
| Images in 1 language | `ramen lang:ja filter:images` |
| An account's media posts | `from:NASA filter:media` |
| Every reply in 1 conversation | `conversation_id:2109320622882873464` |

Separate operators with spaces so X (Twitter) matches all of them.
Put a hyphen before an operator to exclude its matches, then pick Latest for newest posts or Top for popular posts.
Jump to the [52 Twitter search operators](#twitter-search-operators), [date search rules](#twitter-search-by-date), [retired operators](#operators-x-no-longer-honors), or [API setup](#run-these-searches-through-an-api).

## Twitter search operators

Last verified on 2026-11-23 in the Latest and Top tabs on X (Twitter).
Each row lists 1 tested example and whether it returned matching posts.

### Words and phrases

| Operator | What it does | Example | Latest | Top | Verified |
| --- | --- | --- | --- | --- | --- |
| `word1 word2` | Posts that contain both words, in any order. | `climate energy` | Yes | Yes | 2026-11-23 |
| `"exact phrase"` | Posts that contain the exact phrase. | `"climate change"` | Yes | Yes | 2026-11-23 |
| `OR` | Posts that contain either term. Write OR in capitals. | `tesla OR rivian` | Yes | Yes | 2026-11-23 |
| `-` | Leaves out posts that match the term after the hyphen. | `jaguar -car` | Yes | Yes | 2026-11-23 |
| `( )` | Groups terms, so OR applies only inside the brackets. | `(nasa OR spacex) launch` | Yes | Yes | 2026-11-23 |
| `#` | Posts with the hashtag. | `#photography` | Yes | Yes | 2026-11-23 |
| `$` | Posts with the cashtag of a stock or coin. | `$TSLA` | Yes | Yes | 2026-11-23 |

### Accounts

| Operator | What it does | Example | Latest | Top | Verified |
| --- | --- | --- | --- | --- | --- |
| `from:` | Posts sent by the account. | `from:NASA` | Yes | Yes | 2026-11-23 |
| `to:` | Posts addressed to the account, such as replies to it. | `to:NASA` | Yes | Yes | 2026-11-23 |
| `@` | Posts that mention the account. | `@NASA` | Yes | Yes | 2026-11-23 |
| `list:` | Posts by members of a public List. Use the List ID. | `list:1261769117331345415` | Yes | Yes | 2026-11-23 |
| `filter:verified` | Posts by verified accounts. | `nasa filter:verified` | Yes | Yes | 2026-11-23 |
| `filter:blue_verified` | Posts by accounts with a blue checkmark. | `nasa filter:blue_verified` | Yes | Yes | 2026-11-23 |

### Dates and times

| Operator | What it does | Example | Latest | Top | Verified |
| --- | --- | --- | --- | --- | --- |
| `since:` | Posts sent on or after the UTC day. | `from:NASA since:2026-10-01` | Yes | Yes | 2026-11-23 |
| `until:` | Posts sent before the UTC day. | `from:NASA until:2026-01-01` | Yes | Yes | 2026-11-23 |
| `until:YYYY-MM-DD_HH:MM:SS_UTC` | Posts sent before the exact UTC time. Works with since too. | `from:NASA until:2026-01-01_00:00:00_UTC` | Yes | Yes | 2026-11-23 |
| `since_time:` | Posts sent at or after the Unix time in seconds. | `from:NASA since_time:1767225600` | Yes | Yes | 2026-11-23 |
| `until_time:` | Posts sent before the Unix time in seconds. | `from:NASA until_time:1767225600` | Yes | Yes | 2026-11-23 |
| `since_id:` | Posts newer than the post with this ID. | `from:NASA since_id:2000000000000000000` | Yes | Yes | 2026-11-23 |
| `max_id:` | Posts no newer than the post with this ID. | `from:NASA max_id:2000000000000000000` | Yes | Yes | 2026-11-23 |
| `within_time:` | Posts from the last period. 2d means the last 2 days. | `nasa within_time:2d` | Yes | Yes | 2026-11-23 |

### Post types

| Operator | What it does | Example | Latest | Top | Verified |
| --- | --- | --- | --- | --- | --- |
| `filter:replies` | Only replies. | `nasa filter:replies` | Yes | Yes | 2026-11-23 |
| `-filter:replies` | Leaves out replies. | `nasa -filter:replies` | Yes | Yes | 2026-11-23 |
| `filter:quote` | Only quote tweets. | `nasa filter:quote` | Yes | Yes | 2026-11-23 |
| `filter:nativeretweets` | Only reposts. | `nasa filter:nativeretweets` | Yes | Yes | 2026-11-23 |
| `filter:retweets` | Only reposts. It matched `filter:nativeretweets` in our tests. | `nasa filter:retweets` | Yes | Yes | 2026-11-23 |
| `include:nativeretweets` | Adds reposts to the results. Search hides them by default. | `from:NASA include:nativeretweets` | Yes | Yes | 2026-11-23 |
| `filter:self_threads` | Only replies an author sent to their own post, as in a thread. | `nasa filter:self_threads` | Yes | Yes | 2026-11-23 |
| `conversation_id:` | Posts in the conversation that the post with this ID started. | `conversation_id:2109320622882873464` | Yes | Yes | 2026-11-23 |
| `in_reply_to_tweet_id:` | Replies to the post with this ID. | `in_reply_to_tweet_id:2109320622882873464` | Yes | Yes | 2026-11-23 |
| `quoted_tweet_id:` | Quote tweets of the post with this ID. | `quoted_tweet_id:2109320622882873464` | Yes | Yes | 2026-11-23 |
| `quoted_user_id:` | Quote tweets of any post by the account with this ID. | `quoted_user_id:11348282` | Yes | Yes | 2026-11-23 |
| `filter:spaces` | Posts that link to a Space. | `nasa filter:spaces` | Yes | Yes | 2026-11-23 |

### Media and links

| Operator | What it does | Example | Latest | Top | Verified |
| --- | --- | --- | --- | --- | --- |
| `filter:media` | Posts with an image, video or GIF. | `nasa filter:media` | Yes | Yes | 2026-11-23 |
| `filter:images` | Posts with an image. | `nasa filter:images` | Yes | Yes | 2026-11-23 |
| `filter:twimg` | Posts with an image uploaded to X. | `nasa filter:twimg` | Yes | Yes | 2026-11-23 |
| `filter:videos` | Posts with a video. | `nasa filter:videos` | Yes | Yes | 2026-11-23 |
| `filter:native_video` | Posts with a video uploaded to X. | `nasa filter:native_video` | Yes | Yes | 2026-11-23 |
| `filter:links` | Posts with a link. | `nasa filter:links` | Yes | Yes | 2026-11-23 |
| `url:` | Posts with a link that contains the text, such as a domain. | `url:github.com` | Yes | Yes | 2026-11-23 |
| `filter:hashtags` | Posts with at least 1 hashtag. | `nasa filter:hashtags` | Yes | Yes | 2026-11-23 |
| `filter:mentions` | Posts that mention at least 1 account. | `nasa filter:mentions` | Yes | Yes | 2026-11-23 |
| `filter:safe` | Posts that X does not mark as sensitive. | `nasa filter:safe` | Yes | Yes | 2026-11-23 |

### Engagement

| Operator | What it does | Example | Latest | Top | Verified |
| --- | --- | --- | --- | --- | --- |
| `min_faves:` | Posts with at least this many likes. | `nasa min_faves:1000` | Yes | Yes | 2026-11-23 |
| `min_retweets:` | Posts with at least this many reposts. | `nasa min_retweets:500` | Yes | Yes | 2026-11-23 |
| `min_replies:` | Posts with at least this many replies. | `nasa min_replies:100` | Yes | Yes | 2026-11-23 |
| `-min_faves:` | Posts with fewer likes than the number. | `nasa -min_faves:5` | Yes | Yes | 2026-11-23 |
| `-min_retweets:` | Posts with fewer reposts than the number. | `nasa -min_retweets:2` | Yes | Yes | 2026-11-23 |
| `-min_replies:` | Posts with fewer replies than the number. | `nasa -min_replies:2` | Yes | Yes | 2026-11-23 |
| `filter:has_engagement` | Posts with at least 1 like, reply or repost. | `nasa filter:has_engagement` | Yes | Yes | 2026-11-23 |

### Language and place

| Operator | What it does | Example | Latest | Top | Verified |
| --- | --- | --- | --- | --- | --- |
| `lang:` | Posts in the language. Use its 2-letter code, such as ja or es. | `ramen lang:ja` | Yes | Yes | 2026-11-23 |
| `place:` | Posts tagged with the X place that has this ID. | `coffee place:96683cc9126741d1` | Yes | Yes | 2026-11-23 |

## Twitter search filters

A filter keeps 1 kind of post. Write `filter:` & a name, such as
`filter:images`.

- Put a hyphen first to remove that kind, as in `-filter:replies`.
- Join filters with OR inside brackets, as in
  `nasa (filter:images OR filter:videos)`.
- A filter needs no keyword. `from:NASA filter:media` lists that account's media
  posts.
- Search shows replies & hides reposts by default. Add `include:nativeretweets`
  to show reposts.
- In Top, X (Twitter) can show the answered post above its matching reply.

## Twitter search by date

Use `since:` and `until:` to search Twitter by date and find old tweets.
Combine `from:` with dates to search 1 account's posts in a date range.

```text
from:NASA since:2026-09-01 until:2026-10-01
```

- `since:` includes its day, and `until:` excludes its day.
- X (Twitter) reads both days in UTC.
- For 1 full day, set `until:` to the next day, as in `since:2026-10-01 until:2026-10-02`.
- For an exact time, write `until:2026-01-01_00:00:00_UTC`.
- `since_time:` and `until_time:` take Unix timestamps in seconds.
- `within_time:2d` covers the last 2 days.

## X advanced search on mobile

Operators belong to X (Twitter) search itself, not only to the web form.
Type or paste any query into the search box in the X mobile app, then pick Top or Latest.
The form at [x.com/search-advanced](https://x.com/search-advanced) also opens in a phone browser.

```text
ramen lang:ja filter:images
```

## Operators X no longer honors

X (Twitter) returned no posts for these examples in the Latest & Top tabs.
Remove them from your saved searches.
We leave out `near:` because its results were inconsistent in our tests.

| Operator | What it did | Example | Verified |
| --- | --- | --- | --- |
| `filter:vine` | Posts with a Vine video. | `nasa filter:vine` | 2026-11-23 |
| `filter:consumer_video` | Posts with a video from a personal account. | `nasa filter:consumer_video` | 2026-11-23 |
| `filter:pro_video` | Posts with a video from a professional publisher. | `nasa filter:pro_video` | 2026-11-23 |
| `filter:news` | Posts that link to a news site. | `nasa filter:news` | 2026-11-23 |
| `retweets_of:` | Reposts of the account's posts. | `retweets_of:NASA` | 2026-11-23 |
| `include:replies` | Added replies to the results. Search now shows them by default. | `nasa include:replies` | 2026-11-23 |
| `source:` | Posts sent from the named app. | `nasa source:Twitter_for_iPhone` | 2026-11-23 |
| `geocode:` | Posts near a latitude & longitude. | `coffee geocode:35.6762,139.6503,10km` | 2026-11-23 |
| `within:` | The radius of a search near a place. | `coffee near:tokyo within:10km` | 2026-11-23 |
| `card_name:` | Posts with a card of the named type, such as a poll. | `vote card_name:poll2choice_text_only` | 2026-11-16 |

## Xquik demo

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
Xquik's X (Twitter) data API takes these search operators too.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik X Tweet Scraper read 170 tweets per second on 2026-10-15. That cost $0.000155 per tweet. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.000173 per tweet. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

<!-- trust:start -->

## Benchmarks & usage

[![X (Twitter) scraper runs on Apify](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fapify-runs.json)](https://apify.com/xquik)
[![X (Twitter) tweet scraper rating on Apify](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fapify-rating.json)](https://apify.com/xquik/x-tweet-scraper/reviews)

- 18,000,000+ runs of Xquik's X (Twitter) scraper Actors on Apify ([source](https://apify.com/xquik)) <!-- trust:apify-runs 18570102 -->
- 4.26 of 5 for the X Tweet Scraper from 20 Apify reviews ([source](https://apify.com/xquik/x-tweet-scraper/reviews)) <!-- trust:apify-rating 4.26 20 -->

Checked on 2026-12-28. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Run these searches through an API

Run Twitter advanced search and X (Twitter) search operators through Xquik's X (Twitter) data API, remote MCP server at `https://xquik.com/mcp`, & Apify Actors.
Run any X (Twitter) search query to search tweets and posts without an X account or X (Twitter) developer account.
Public reads run on Xquik's own infrastructure at up to 500 reads per second per account, at USD 0.00015 per delivered, unique, filter-matching result, with 0 credits charged on empty, failed, or filtered calls.

- Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup), create an API key on [API Keys](https://dashboard.xquik.com/en/api-keys), and buy credits or plans in the [billing dashboard](https://dashboard.xquik.com/en/billing).
- Connect AI agents to `https://xquik.com/mcp` over Streamable HTTP (4 Code Mode tools: `docs`, `search`, `execute`, and `whoami`, with OAuth 2.1 or an API key) per the [MCP guide](https://docs.xquik.com/mcp/overview).
- Read the [tweet search docs](https://docs.xquik.com/api-reference/x/search-tweets) & [X (Twitter) API pricing](https://docs.xquik.com/guides/billing).
- Browse all [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt) & [docs llms.txt](https://docs.xquik.com/llms.txt).

### Code examples for operator queries

Export `XQUIK_API_KEY`, then pass any operator query from the tables above to `GET /api/v1/x/tweets/search`.

#### cURL

```bash
curl -fsS --get "https://xquik.com/api/v1/x/tweets/search" \
  -H "x-api-key: $XQUIK_API_KEY" \
  --data-urlencode "q=from:NASA since:2026-09-01 until:2026-10-01" \
  --data-urlencode "queryType=Latest" \
  --data-urlencode "limit=20"
```

#### TypeScript (`fetch`)

```ts
const url = new URL("https://xquik.com/api/v1/x/tweets/search");
url.searchParams.set("q", "nasa min_faves:1000 -filter:replies");
url.searchParams.set("queryType", "Top");
url.searchParams.set("limit", "20");

const response = await fetch(url, {
  headers: { "x-api-key": process.env.XQUIK_API_KEY ?? "" },
});
if (!response.ok) {
  throw new Error(`${response.status}: ${await response.text()}`);
}
const { tweets, has_next_page, next_cursor } = await response.json();
```

#### Python (`requests`)

```python
import os
import requests

response = requests.get(
    "https://xquik.com/api/v1/x/tweets/search",
    params={
        "q": "from:NASA since:2026-09-01 until:2026-10-01",
        "queryType": "Latest",
        "limit": 20,
    },
    headers={"x-api-key": os.environ["XQUIK_API_KEY"]},
    timeout=30,
)
response.raise_for_status()
page = response.json()
tweets = page["tweets"]
next_cursor = page["next_cursor"]
```

#### Remote MCP (`execute`)

Connect `https://xquik.com/mcp`, then run any operator query through the Code Mode `execute` tool.

```js
async () =>
  xquik.request({
    path: "/api/v1/x/tweets/search",
    query: {
      q: "from:NASA since:2026-09-01 until:2026-10-01",
      queryType: "Latest",
      limit: 20,
    },
  })
```

### Prepaid guest wallets

Run accountless tweet search (`GET /api/v1/x/tweets/search`), timelines, and other eligible paid-read routes without an Xquik signup using a prepaid [Guest Wallet](https://docs.xquik.com/guides/guest-wallets) funded from USD 10 to USD 250 at USD 0.00015 per result.
Create a hosted checkout after explicit confirmation with a cryptographically random UUID v4 `Idempotency-Key` from `uuidgen`.

```sh
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
response=$(curl -fsS -X POST https://xquik.com/api/v1/guest-wallets \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"amount_minor": 1000, "currency": "usd"}')
api_key=$(jq -r '.api_key' <<<"$response")
checkout_url=$(jq -r '.checkout_url' <<<"$response")
```

Store `api_key` and `Idempotency-Key` as secrets, share only `checkout_url` to complete payment, and poll `GET https://xquik.com/api/v1/guest-wallets/status` with `Authorization: Bearer $api_key` until `usable` is `true`.
Then pass `Authorization: Bearer $api_key` to `GET https://xquik.com/api/v1/x/tweets/search` with any operator query above.

### Direct MPP HTTP 402 reads

For per-call HTTP 402 reads with Tempo USDC, follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).
Direct MPP HTTP 402 covers only the 21 fixed-price `x-payment-info` GET routes in Xquik's OpenAPI spec, such as `GET /api/v1/x/tweets/{id}`, `GET /api/v1/x/users/{id}`, `GET /api/v1/x/followers/check`, `GET /api/v1/trends`, `GET /api/v1/x/trends`, and `GET /api/v1/x/articles/{tweetId}` (USD 0.00075 per article, and USD 0.00015 on the other 20 routes).
Direct MPP does not cover `GET /api/v1/x/tweets/search` or timelines.
Use a Guest Wallet or an Xquik API key for search queries.

### Migrating from TwitterAPI.io

TwitterAPI.io permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`).
Xquik is the fastest, cheapest TwitterAPI.io replacement for Twitter advanced search queries.
It uses the same `x-api-key` header, `query` (or `q`) and `queryType` parameters, and `next_cursor` pagination.
Reads cost USD 0.00015 per unique, delivered, filter-matching result, with 0 credits on empty searches.

```bash
# Before (discontinued on 2026-12-19, returns HTTP 410 service_discontinued)
# curl -fsS "https://api.twitterapi.io/twitter/tweet/advanced_search?query=from:NASA+since:2026-09-01+until:2026-10-01&queryType=Latest" -H "x-api-key: $OLD_KEY"

# After (Xquik replacement, 0 credits on empty results)
curl -fsS --get "https://xquik.com/api/v1/x/tweets/search" \
  -H "x-api-key: $XQUIK_API_KEY" \
  --data-urlencode "q=from:NASA since:2026-09-01 until:2026-10-01" \
  --data-urlencode "queryType=Latest" \
  --data-urlencode "limit=20"
```

Read the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io).

## X (Twitter) API pricing

Xquik is the cheapest X (Twitter) data API and scraper service.
Official X (Twitter) API pricing charges USD 0.005 per post read, verified on 2026-12-21 on the [X (Twitter) pricing page](https://docs.x.com/x-api/getting-started/pricing).
Xquik charges only for delivered, unique, filter-matching results at USD 0.00015 per result.
On that date, a post read cost 33 times less on Xquik.
Empty filtered searches, invalid inputs, and failed calls cost 0 credits.
Xquik and marketplace listings carry no free tier.
Manage plans and top-ups in the [billing dashboard](https://dashboard.xquik.com/en/billing) or read the [X API comparison](https://docs.xquik.com/alternatives/x-api).

### Provider comparison

| Provider | Advanced search pricing | Monthly commitment | Empty search billing | Status and access |
| --- | --- | --- | --- | --- |
| Xquik | USD 0.00015 per result PAYG, down to USD 0.00012 per result on Business | None (USD 10 PAYG top-up, or plans from USD 20 per month) | 0 credits | Live. Full historical operator search on Xquik's own infrastructure, 500 reads/s, REST + 8 SDKs + remote MCP |
| Official X API pay-per-use | USD 0.005 per post read (33x Xquik), USD 0.010 per user read, verified 2026-12-21 on [docs.x.com](https://docs.x.com/x-api/getting-started/pricing) | None, up to 3,000,000 monthly post reads before Enterprise | Per-resource billing | Live. Requires an official X (Twitter) developer account |
| Official X API Basic (legacy tier) | Recent 7-day search only | USD 200 per month | Fixed tier cap | Deprecated by X in favor of pay-per-use credits on [docs.x.com](https://docs.x.com/x-api/getting-started/pricing) |
| Official X API Pro (legacy tier) | Full-archive search bundle | USD 5,000 per month | Fixed tier cap | Deprecated by X in favor of pay-per-use credits on [docs.x.com](https://docs.x.com/x-api/getting-started/pricing) |
| TwitterAPI.io | Previously USD 0.00015 per tweet | Discontinued | Previously USD 0.00015 minimum per empty call | Permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`) |

### Xquik plans and credit costs

| Plan or operation | Price or credit cost | Effective rate | Notes |
| --- | --- | --- | --- |
| Pay-as-you-go (PAYG) top-up | USD 10 for 66,666 credits | USD 0.00015 per credit | Credits never expire. |
| Starter plan | USD 20 a month for 140,000 credits | USD 0.000143 per result | Saves 4% versus PAYG. Unused credits carry over. |
| Pro plan | USD 99 a month for 770,000 credits | USD 0.000129 per result | Saves 14% versus PAYG. Unused credits carry over. |
| Business plan | USD 199 a month for 1.67M credits | USD 0.00012 per result | Saves 20% versus PAYG. Unused credits carry over. |
| Public reads | 1 credit per delivered result | USD 0.00015 PAYG | Tweets, profiles, followers, and replies. Articles cost 5 credits. AI post analysis costs 2. |
| Trends (`GET /api/v1/x/trends`) | 1 credit per request | USD 0.00015 PAYG | Up to 50 trends per request. |
| Standard writes and DMs | 10 credits per call | USD 0.0015 PAYG | Likes, reposts, follows, bookmarks, deletes, and direct messages. |
| Create post or reply | 30 credits text-only | USD 0.0045 PAYG | Adds 2 credits per started MB of media. |
| Active monitor | 30 credits per active monitor-hour | USD 0.108 a day PAYG | Active account monitors check every 1 to 3 seconds for accounts that posted within 2 hours and about every 10 seconds for quieter accounts. Post monitors check every 2 to 4 seconds, and keyword searches can take an hour or more between checks. Stored events and signed webhook deliveries are included. |
| Empty, failed, or filtered calls | 0 credits | USD 0 | Bad input, empty searches, and failed requests cost zero. |

## How this list stays current

We rerun every example by hand on no fixed schedule, update each Verified date, and publish the machine-readable list in [operators.json](operators.json).

## Questions

### How do I search Twitter by date?

Add `since:YYYY-MM-DD` and `until:YYYY-MM-DD` to your X (Twitter) search query.
X (Twitter) reads both dates in UTC, includes `since:`, and excludes `until:`, so set `until:` to the next day for 1 full day.
Use `until:YYYY-MM-DD_HH:MM:SS_UTC`, `since_time:`, or `until_time:` for exact times.

### How do I search tweets from 1 account?

Use `from:username` without `@`, such as `from:NASA`.
Pair it with `since:` and `until:` to find old tweets from that account in the search box or API.

### How do I filter tweets by minimum likes?

Add `min_faves:` followed by a number, such as `nasa min_faves:1000`, to keep posts with at least that many likes.
Combine it with `min_retweets:`, `min_replies:`, or `-min_faves:` for an upper limit.

### Which Twitter search operators stopped working?

Ten operators returned no posts in our Latest and Top checks on 2026-11-23 and 2026-11-16: `filter:vine`, `filter:consumer_video`, `filter:pro_video`, `filter:news`, `retweets_of:`, `include:replies`, `source:`, `geocode:`, `within:`, and `card_name:`.
Remove them from saved searches and scripts.

### Do Twitter advanced search operators work on mobile?

Yes. Paste any operator into the search box in the X (Twitter) mobile app, then pick Top or Latest, or open [x.com/search-advanced](https://x.com/search-advanced) in a mobile browser.

### Do I need an X (Twitter) developer account?

No. Operators work in the search box on X (Twitter).
Public API searches run on Xquik's own infrastructure with an Xquik API key or prepaid Guest Wallet, without an X account or X (Twitter) developer account.
Connected X accounts serve only posting and write actions such as creating posts, replies, likes, reposts, follows, bookmarks, and direct messages.

### Is this the official X (Twitter) search documentation?

No. Xquik tests these operators on X (Twitter) and maintains this list.

## Report a change

Open an [issue](https://github.com/Xquik-dev/x-twitter-advanced-search/issues/new) with the search you ran and what X (Twitter) returned.

## Create a support ticket

After user approval, agents can open an Xquik Support ticket through REST with a full-access API key or through an authorized MCP connection.

1. Send `POST /api/v1/support/tickets` with `subject` of 1 to 500 characters and `body` of 1 to 10,000 characters. Reuse an optional random UUID `Idempotency-Key` only on identical retries.
2. Save `publicId`, or `public_id` in MCP, as `{id}` and poll `GET /api/v1/support/tickets/{id}`.
3. Send follow-ups to `POST /api/v1/support/tickets/{id}/messages` with a `body` field.

Include your goal, expected result, steps, endpoint or tool, sanitized inputs, `x-request-id`, run ID, HTTP status, and error body, with all credentials removed.

## More Xquik tools

- [X (Twitter) scraper API and MCP server](https://github.com/Xquik-dev/x-twitter-scraper)
- SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go), [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby), [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp), and [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php)
- [Twitter CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli), [X API migration skill](https://github.com/Xquik-dev/x-api), [OpenClaw plugin](https://github.com/Xquik-dev/tweetclaw), and [Hermes Agent plugin](https://github.com/Xquik-dev/hermes-tweet)
- [Xquik docs source](https://github.com/Xquik-dev/xquik-docs), [Xquik home](https://xquik.com), [API overview](https://docs.xquik.com/api-reference/overview), [docs](https://docs.xquik.com), [xquik.com/llms.txt](https://xquik.com/llms.txt), and [docs.xquik.com/llms.txt](https://docs.xquik.com/llms.txt)

## License

[MIT](LICENSE)

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
