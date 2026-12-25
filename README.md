# Facebook Page post integration

A `repository_dispatch` event with type `facebook-page-post` creates one GitHub issue per Facebook Page post. Duplicate deliveries for the same post ID are ignored.

## Connect Make to this repository

Create a Make scenario with a Facebook Pages trigger for new posts, followed by an HTTP request to GitHub's repository dispatch endpoint:

- **Method:** `POST`
- **URL:** `https://api.github.com/repos/jamasonthielenhouse777-gif/Interactivewebcamwear.com/dispatches`
- **Headers:** `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`, and `Authorization: Bearer <GitHub token>`
- **Body type:** JSON
- **Body:**

```json
{
  "event_type": "facebook-page-post",
  "client_payload": {
    "post_id": "<Facebook post ID>",
    "page_name": "<Facebook Page name>",
    "message": "<Post text>",
    "permalink_url": "<HTTPS post URL>",
    "created_time": "<Post timestamp>"
  }
}
```


Map the values from the Facebook trigger output. `post_id` is required; the other fields are optional. Keep the GitHub token in Make's secure connection/credential storage, not in the request body or a repository file. The token needs access to dispatch events for this repository (`Contents: write` for a fine-grained token, or `repo` scope for a classic token). The workflow itself only has `issues: write` permission.

## Send GitHub activity to Google Analytics

The `GitHub activity to Google Analytics` workflow sends one GA4 event for each push, issue opened/closed/reopened, and pull request opened/closed/reopened/synchronized/marked ready/converted to draft. It sends repository and event metadata only; it does not send usernames, issue or pull request text, or commit messages.

In the repository's **Settings → Secrets and variables → Actions**, add these repository secrets:

- `GA4_MEASUREMENT_ID`: the Measurement ID for your GA4 web data stream (starts with `G-`).
- `GA4_API_SECRET`: an API secret created for that data stream under **Admin → Data streams → [your stream] → Measurement Protocol API secrets**.

Once both secrets are present, GitHub Actions sends the events to the GA4 Measurement Protocol endpoint. Without them, the workflow logs a warning and skips sending.
