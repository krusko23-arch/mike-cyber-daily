# Mike's Daily Cybersecurity Advice

An unofficial, zero-build static archive of daily cybersecurity advice from [Mike L (@mlosap)](https://x.com/mlosap), starting with [his introductory post](https://x.com/mlosap/status/2137968822795550999). Each entry preserves the original post and adds implementation guidance and, when useful, a prompt for an AI assistant.

## Local preview

No build step or dependencies are required. From this directory, run:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. The page loads its entries with fetch, so serve it over HTTP rather than opening the file directly.

## Updating the archive

Only `data/advice.json` needs to change for daily updates. The page sorts entries newest first and fetches the file with a cache-busting query parameter.

- Only record daily cybersecurity advice authored by X user ID `158848552` (@mlosap). Exclude the introductory post (`2137968822795550999`), reposts, and unrelated posts.
- Deduplicate by `postId`. Store X IDs as strings to preserve precision.
- Preserve the original post text verbatim, including whitespace and spelling.
- Render all text as plain text; do not include HTML for formatting.
- Update `metadata.lastCheckedAt` after every successful check. Update `metadata.lastUpdatedAt` when an entry is added or changed.
- GitHub Pages may cache files at its CDN for several minutes before a committed change is visible.

### Schema

```text
{
  metadata: {
    lastCheckedAt: string,   // ISO 8601 UTC timestamp
    lastUpdatedAt: string,   // ISO 8601 UTC timestamp
    sourceHandle: "mlosap",
    sourceUserId: "158848552",
    introPostUrl: string     // HTTPS URL
  },
  entries: [
    {
      day: number,           // Sequential advice number, starting at 1
      date: string,          // YYYY-MM-DD, calendar date in America/Toronto
      postedAt: string,      // Original post creation time, ISO 8601 UTC
      postId: string,        // X post ID
      postUrl: string,       // https://x.com/mlosap/status/<postId>
      authorId: "158848552",
      title: string,
      tags: string[],
      originalText: string,  // Verbatim post text
      implementation: {
        whyItMatters: string,
        tools: [
          {
            name: string,
            bestFor: string,
            description: string,
            details: string[],
            url: string | null
          }
        ],
        homeSteps: string[],
        businessSteps: string[],
        loggingAndVerification: string[]
      },
      suggestedPrompt: string | null  // null hides the prompt section
    }
  ]
}
```

See the Day 1 entry in `data/advice.json` for a complete example.
