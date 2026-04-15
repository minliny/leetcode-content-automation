# leetcode-content-automation

LeetCode content generation, review, scheduling, and blog delivery automation.

## GitHub Actions Configuration

Required secret:
- `DELIVERY_GITHUB_TOKEN`

Repository variables:
- `BLOG_TARGET_OWNER=minliny`
- `BLOG_TARGET_REPO=blog-amytis`
- `BLOG_TARGET_BASE_BRANCH=main`
- `BLOG_TARGET_CONTENT_ROOT=content/posts`

## Notes

- Use a fine-grained PAT with only the minimum permissions needed for blog delivery.
- Do not embed tokens in remotes, source files, or workflow logs.