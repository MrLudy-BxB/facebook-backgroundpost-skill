# Facebook Text Post Runbook

Use this when an agent needs to publish a Facebook Page text post where the main post is short, a relevant background is used by default, and longer supporting content is added as comments.

Facebook UI changes often. Treat these steps as the default path, but verify the visible page state after each important action and retry with the closest stable UI control when labels or DOM nodes change.

## Fill Before Posting

- Facebook URL: `https://www.facebook.com/`
- Acting profile/page: `[PAGE_OR_PROFILE_NAME]`
- Page/profile URL, if known: `[PAGE_OR_PROFILE_URL]`
- Main post content: `[SHORT_MAIN_POST_CONTENT]`
- Comment part 1: `[LONG_CONTENT_PART_1]`
- Comment part 2: `[LONG_CONTENT_PART_2_IF_ANY]`
- Additional comment parts: `[LONG_CONTENT_PARTS_IF_ANY]`
- Background style: `[RELEVANT_BACKGROUND_STYLE]`
- Background override: `[ONLY_IF_USER_EXPLICITLY_REQUESTS_NO_BACKGROUND]`
- Publish confirmation needed before clicking `Post`: `[YES_OR_NO]`

## Content Rules

- Keep the main post short and hook-like.
- Put the headline, summary, or most important message in the main post.
- Put the rest of the content in one or more comments under the post.
- If the content has multiple sections, split each section into a separate comment.
- Use a relevant Facebook background for every text post unless the user explicitly requests no background.
- Keep the main post very short. Facebook may drop the background after text is entered if the text is too long.
- If the background disappears, shorten the hook and retry. In practice, a very short hook is safer than a paragraph.
- Do not publish a plain text post when background is required. If repeated retries fail, stop and report the blocker.
- Do not publish until the target page/profile and content have been verified.

## Identity And Page Setup

1. Open Google Chrome.
2. Go to `facebook.com`.
3. Open the top-right `Your profile` menu.
4. If the current identity is not `[PAGE_OR_PROFILE_NAME]`, switch to the target page/profile.
   - Click `Switch to [PAGE_OR_PROFILE_NAME]` if it appears.
   - If it does not appear, click `See all profiles` and choose `[PAGE_OR_PROFILE_NAME]`.
5. Confirm Facebook now shows you are acting as `[PAGE_OR_PROFILE_NAME]`.
6. Open the target page/profile:
   - Use `[PAGE_OR_PROFILE_URL]` if provided.
   - Otherwise open `Your profile` and click `[PAGE_OR_PROFILE_NAME]`.
7. Confirm the page header, page name, and any page id or URL all point to `[PAGE_OR_PROFILE_NAME]`.

## Create Main Post

1. Find the `Create a post`, `Share a thought...`, or `What's on your mind, [PAGE_OR_PROFILE_NAME]?` composer.
2. Open the composer and verify the post will be created as `[PAGE_OR_PROFILE_NAME]`, not a personal profile.
3. Verify privacy/audience, usually `Public`, unless the user requested another audience.
4. If the user explicitly requested no background:
   - Enter `[SHORT_MAIN_POST_CONTENT]`.
5. Otherwise, background is mandatory:
   - Start with an empty composer.
   - Click `Show background options` or `Background Options`.
   - Choose `[RELEVANT_BACKGROUND_STYLE]`.
   - If no style was specified, choose a relevant available background for the post topic.
   - Prefer a professional tone: dark/blue/black for risk, geopolitics, oil, inflation, or rate stories; brighter but still professional backgrounds for positive growth or earnings stories.
   - Avoid cute, meme-like, celebratory, or unrelated backgrounds for serious investment posts.
   - Enter `[SHORT_MAIN_POST_CONTENT]`.
   - Visually verify the background remains visible after text entry and the hook is readable.
6. If the background disappears after typing:
   - Clear the composer text.
   - Reopen or reselect the background option.
   - Shorten the main hook.
   - Type the shorter hook.
   - Visually verify again.
7. If the background still disappears after retries:
   - Use a much shorter hook.
   - Remove low-value text like `read more in comments`.
   - Keep the explanatory content in comments.
   - Continue only after the background is visibly active.
   - If the background cannot be made visible, stop and report the blocker instead of publishing plain text.
8. Click `Next` if Facebook shows a next step.
9. On the final screen, verify:
   - Page/profile is `[PAGE_OR_PROFILE_NAME]`.
   - Audience is correct.
   - Schedule is correct, usually `Publish now`.
   - The selected background is still visible if the final screen previews the post.
   - The `Post` button is the final publish action.
10. Stop before final publish if `Publish confirmation needed before clicking Post` is `YES`.
11. Click `Post`.
12. Wait until the composer closes and the published post appears on the page.

## Add Comments

1. Find the newly published post.
2. Verify the main post text matches `[SHORT_MAIN_POST_CONTENT]`.
3. Verify the background is visible on the published post unless the user explicitly requested no background.
   - If the background is missing, stop before adding comments and report that the post was published without the required background.
4. Find the comment field under that same post, usually labeled `Comment as [PAGE_OR_PROFILE_NAME]`.
5. Enter `[LONG_CONTENT_PART_1]`.
6. Submit the comment:
   - Press `Enter` / `Return`, or
   - Click `Post comment` if Facebook shows a button.
7. Wait until any `Posting...` indicator disappears.
8. Verify the comment appears under the same post.
9. Repeat for each additional content part:
   - Use the comment field under the same post.
   - Enter the next content part.
   - Submit the comment.
   - Wait until posting completes.
   - Verify the comment appears before adding the next one.

## Verification

- The post appears on `[PAGE_OR_PROFILE_NAME]`.
- The post was published by `[PAGE_OR_PROFILE_NAME]`, not the wrong personal/profile identity.
- The main post text is short, readable, and matches the final approved hook.
- The selected background is visible unless the user explicitly requested no background.
- All long content parts appear as comments under the same post.
- The comments are in the intended order.
- There is no remaining `Posting...` indicator.
- The browser is left on the published post or page for user inspection.

## Retry And Edge Cases

- If the composer closes or the handoff tab returns to the page, reopen the page composer and rebuild the post.
- If Facebook redirects to a Pages management list, use the target page's own `Create post` control.
- If search does not find the page, use the profile/page switcher or the Pages list.
- If DOM node ids become stale after selecting a background, refresh the visible DOM and continue from the new controls.
- If the background control is hidden after text entry, clear the text first; Facebook may only show background options on an empty or very short composer.
- If a selected background is not obvious in the DOM, take a screenshot or otherwise visually verify it.
- If the chosen background makes the hook hard to read, clear the text, select a more readable professional background, and retry.
- If the published post has no background, do not continue as if the run succeeded. Report the failure and note that the hook may need to be shortened further or recreated.
- If `Enter` does not submit a comment, look for and click `Post comment`.
- If a comment shows `Posting...`, wait before entering the next comment.
- If the wrong page/profile is visible at any point, stop and switch identity before continuing.

## Agent Notes

- Use stable Facebook UI labels first: `Your profile`, `Switch to ...`, `See all profiles`, `Create post`, `What's on your mind`, `Show background options`, `Background Options`, `Next`, `Post`, `Leave a comment`, and `Comment as ...`.
- Facebook UI changes often, so verify the visible page/profile identity before publishing and before commenting.
- If the user has not explicitly approved publishing, pause before clicking `Post`.
- If content is sensitive, private, or externally visible, ask for confirmation before posting.
- Background is mandatory unless the user explicitly says no background. Do not accept a normal text-only composer as success. Keep shortening and retrying until the background is visible, or report the blocker.
