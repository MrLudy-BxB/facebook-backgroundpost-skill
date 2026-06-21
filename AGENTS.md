# Agents Index

Use these files together for the full news-to-Facebook workflow.

## 1. Find And Shape The News

Use [`agents-news.md`](agents-news.md) first when the task starts with finding current market, stock, investment, crypto, commodity, or business news.

It covers:

- Using sub-agents for parallel news research.
- Comparing and choosing the best story.
- Separating confirmed facts from interpretation.
- Turning the chosen story into a short hook and comment parts.
- Preparing the final handoff fields for Facebook posting.

Output from this step should be:

```text
Main post content: [FINAL_HOOK]
Comment part 1: [FINAL_COMMENT_1]
Comment part 2: [FINAL_COMMENT_2]
Additional comment parts: [FINAL_COMMENT_3_IF_ANY]
Background style: [RELEVANT_BACKGROUND_STYLE]
Background override: [ONLY_IF_USER_EXPLICITLY_REQUESTS_NO_BACKGROUND]
Publish confirmation needed before clicking Post: [YES_OR_NO]
```

## 2. Publish To Facebook

Use [`facebook-textpost.md`](facebook-textpost.md) after the post content is ready.

It covers:

- Verifying the correct Facebook page/profile identity.
- Creating the main text post.
- Applying mandatory relevant background styling and short-hook retries.
- Publishing the post.
- Adding each comment part under the same post.
- Verifying final post/comment order.

## End-To-End Order

1. Run the news process in [`agents-news.md`](agents-news.md).
2. Choose one story.
3. Draft the hook and comments.
4. Choose a relevant background and confirm source-link rules.
5. Run the posting process in [`facebook-textpost.md`](facebook-textpost.md).
6. Verify the post, background, comments, order, and no pending `Posting...` state.

## Rule Of Thumb

- If the agent still needs to decide what to post, use [`agents-news.md`](agents-news.md).
- If the content is ready and the task is to post it, use [`facebook-textpost.md`](facebook-textpost.md).
- If doing the full workflow, use both in the order above.
- Background is mandatory for every Facebook text post unless the user explicitly says no background.
