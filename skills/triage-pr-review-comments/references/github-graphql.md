# GitHub review reference

Snippets for fetching, replying to, and resolving PR review threads, and for
fetching review summaries, via the GitHub GraphQL API. Run through
`gh api graphql` so auth is handled by `gh`.

## Fetch unresolved review threads for a PR

```bash
gh api graphql -f query='
query($owner:String!, $repo:String!, $pr:Int!) {
  repository(owner:$owner, name:$repo) {
    pullRequest(number:$pr) {
      reviewThreads(first:100) {
        nodes {
          id
          isResolved
          isOutdated
          path
          line
          comments(first:20) {
            nodes {
              databaseId
              author { login }
              body
              path
              line
            }
          }
        }
      }
    }
  }
}' -f owner=OWNER -f repo=REPO -F pr=PR_NUMBER
```

Keep only nodes where `isResolved == false`. The **first** comment's `author.login`
determines whether the thread is a review-bot thread (e.g. `cursor`,
`coderabbitai`) or a human thread. `id` is the thread node id used to resolve;
`databaseId` on a comment is used to reply in-thread.

## Fetch review summaries and top-level comments for a PR

Review bots can raise findings in a review's top-level body, or in a top-level
PR comment, without an inline thread. Fetch those alongside the threads:

```bash
gh api graphql -f query='
query($owner:String!, $repo:String!, $pr:Int!) {
  repository(owner:$owner, name:$repo) {
    pullRequest(number:$pr) {
      headRefOid
      reviews(last:30) {
        nodes {
          id
          url
          author { login }
          state
          body
          submittedAt
          commit { oid }
        }
      }
      comments(last:50) {
        nodes {
          id
          url
          author { login }
          body
          createdAt
        }
      }
    }
  }
}' -f owner=OWNER -f repo=REPO -F pr=PR_NUMBER
```

- `reviews` are review submissions: `body` is the top-level summary and
  `state` is `APPROVED` / `CHANGES_REQUESTED` / `COMMENTED`. Compare
  `commit.oid` to `headRefOid` to tell whether a review covers the latest push.
- `comments` are top-level PR comments, where some bots post their summary.
  Your own earlier answers show up here too, which is how a re-run tells a
  summary was already answered.
- Neither has a thread id, so neither can be replied to in-thread or resolved.
  Answer them with a top-level PR comment (below).

## Post a top-level PR comment

```bash
gh pr comment PR_NUMBER --body-file /path/to/body.md
```

Use `--body-file` for multi-line bodies so the shell doesn't mangle them.

## Reply to a review thread

```bash
gh api graphql -f query='
mutation($threadId:ID!, $body:String!) {
  addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$threadId, body:$body}) {
    comment { id url }
  }
}' -f threadId=THREAD_NODE_ID -f body="…reply text…"
```

## Resolve a review thread

```bash
gh api graphql -f query='
mutation($threadId:ID!) {
  resolveReviewThread(input:{threadId:$threadId}) { thread { isResolved } }
}' -f threadId=THREAD_NODE_ID
```

## Notes

- Resolve a **bot** thread only after its outcome is live: replies post
  immediately (resolve right after); valid-bug fixes are not live until pushed
  (resolve only after the push succeeds).
- Never resolve a **human** thread automatically — leave it for the reviewer.
- `gh pr comment <n> --body "…"` posts a top-level PR comment (used to re-trigger
  a review bot, and to answer summary findings); the mutations above post
  *in-thread* replies.
