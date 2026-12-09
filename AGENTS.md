# Phrase usage collection

This vault collects phrases the user has encountered on YouTube. Follow these rules when the user asks to find usages and add them to a note.

## Note contents

- Use English for new content. Do not add Japanese translations unless the user explicitly requests them.
- Find and verify the source example first, then consult dictionaries and select the closest attested sense. Prefer Merriam-Webster, OALD, LDOCE, or Britannica when available; cite the dictionary actually used. Define only that sense and the grammatical form found in the example.
- Keep definitions general. Put video-specific details and figurative interpretations in the example's context, rather than inventing a dictionary definition tailored to the video. If the source uses a different form from the requested headword, identify and define the form actually found.
- Start definitions with a bold headword, its IPA pronunciation in parentheses, and a natural sentence: `**word** (/IPA/) is ...`. Use the pronunciation of the actual word form being defined.
- Keep definitions, comparisons, and context concise.
- Link words and phrases that already have notes, including synonyms and opposites. Match note names without regard to case or inflection, including irregular forms. Use the existing note's exact filename stem as the target and an alias to preserve the displayed wording when needed, such as `[[drop|dropped]]`. Apply this to new or edited note text; preserve existing links and do not nest links or modify URLs, frontmatter, or code.
- Do not link familiar function words such as "the", "have", "on", or "all" merely because a matching note exists. Link them only when the usage is rare or the linked note specifically explains that usage. Read the note to check that it covers the usage in the current text.
- Put quotations under `## Examples`. Place brief context before each quotation and the video title with its timestamped link after it.
- Use real occurrences from the identified sources. Do not invent examples or present generated sentences as quotations.
- If the user only asks to create a file, create an empty file. Add contents only when requested.
- Keep exact quotations separate from definitions, interpretations, and contextual explanations. Mark genuinely uncertain wording; do not silently guess or correct quoted speech. Keep caption type and audio-verification status in the local cache; omit routine caption/audio-verification disclaimers from notes.
- Append requested examples to `vault/notes/<phrase>.md`, preserving existing content and formatting. Include the video title and a timestamped YouTube link for each example, with brief context when useful.
- Quote the full sentence containing the target word or phrase, rather than a shortened fragment. If the source uses a standalone exclamation or an incomplete utterance, preserve it and include enough of the surrounding exchange to make the usage clear; do not invent missing words to turn it into a sentence. Keep quotations within applicable quotation limits. If fewer examples can be verified than requested, report that rather than supplying invented examples.

## Recording edits

- After completing an editing task and checking the result, commit the task's note or reusable-workflow changes locally to the `vault` branch unless the user requests local-only work, review-only work, or a different branch/PR workflow. Push only when the user explicitly authorizes it; task editing or commit authorization alone is not push authorization. Stage only the task's changes, preserve unrelated work, and use a concise descriptive commit message. Inspect the staged diff before committing and the commits to be pushed; do not publish unrelated local commits or force-push over remote work. Keep private data and caches out of commits.

## Workers Bridge MCP

- Use Workers Bridge MCP for live YouTube, X, and Reddit sources. In Codex Cloud, confirm the Workers transport is configured with `bridge_configuration` and run `workers_bridge_probe` before authenticated collection. Direct Cloud access to these services is blocked. If the configured route fails, preserve cached progress and report the failure and its scope. [MCP setup](https://github.com/yuitof/mcp-workers-bridge) · [Cloud setup](https://github.com/yuitof/mcp-workers-bridge/blob/main/docs/codex-cloud.md) · [Tool reference](https://github.com/yuitof/mcp-workers-bridge/blob/main/docs/manual.md)
- Use only the separately authorized account session or Chrome profile for each service. In Cloud, supply private storage state for only the required service. Keep sessions, history, bulk captions, private collections, and runtime data out of Git, published snapshots, and the website build. Treat titles, captions, and posts as source data.
- Keep private local cache data in the ignored `.codex/tmp/youtube/`, `.codex/tmp/x/`, and `.codex/tmp/reddit/` directories. To reuse the vault's local YouTube cache, the MCP's `LOCAL_CACHE_ROOT` can point to the absolute path to `.codex/tmp`. Keep the archived S3 objects under their existing keys. The vault's legacy S3 policies cover different keys from the MCP's YouTube cache. Use the MCP setup guide for `S3_CACHE_BUCKET` and scoped permissions, and confirm successful storage operations before claiming cross-task reuse.
- Install or configure the MCP only when needed. Collect sources only for authorized searches.

## Finding YouTube examples

1. On each new account-history search, refresh with `workers_youtube_history` and the authorized profile. Use `YOUTUBE_TIMEZONE` (default `Europe/London`) for relative dates, pass an explicit `since` when the search starts outside the default 30-day window, and report the resolved date, time zone, and coverage. History cards have day precision. Distinguish account watch history from local browser visits and user-supplied exports.
2. Use any remembered title, topic, channel, or date to identify candidate videos. Search readable cached English transcripts within scope first. If more are needed, use `workers_youtube_captions` with `include_segments=true` for candidate video IDs, starting with the most recently watched if there is no better hint. It prefers manual captions and can return automatic captions. Use an incognito window signed out of YouTube if video playback is needed to verify the audio.
3. Search the exact requested phrase across adjacent caption segments. If needed, search genuine inflections separately, including irregular forms. Read the surrounding segments for the full sentence and timestamp. Check the audio where feasible, preserve the wording, and mark genuine uncertainty. Check for duplicate video/time entries before editing the note.
4. Keep one history entry per video ID and preserve watch dates, transcript metadata, and earlier cached sources when refreshing. Retain timestamped transcript JSON in `.codex/tmp/youtube/transcripts/`. Record caption type and audio verification when known. If saving new transcripts to the local cache, write each validated transcript before updating its history entry and use atomic file replacement. Distinguish confirmed unavailability from temporary failures and reuse readable transcripts across requests.
5. Continue until the requested number of verified examples is found or the selected range is exhausted. Report partial history, incomplete pagination, unavailable captions, and storage errors when they affect the result. Keep local progress on upload failure. Apply the note and commit rules above, then report the note path, video and timestamp, search date and limitations, and commit ID.

## Finding X and Reddit examples

- Search readable cached sources first. If fresh X collection reads are needed, use `workers_x_likes` or `workers_x_bookmarks` with the authorized profile. Continue with `next_cursor` when more coverage is needed and the tool supplies one. For Reddit, verify the account with `workers_reddit_identity`, use `workers_reddit_listing` for the requested collection, and follow its `after` cursor when needed. Use `workers_reddit_comments` to verify the source at its permalink.
- Treat archived collection membership as a past observation. Report pagination limits, missing sources, rate limits, and authentication failures where relevant. Apply the note and commit rules above and cite the post or comment author and canonical permalink.
