Bashblog stores the blog post date in two places:

- file timestamps 
- an HTML comment inside the blogpost (new as of 2.7, as per [#96](/cfenollosa/bashblog/issues/96))

On `rebuild`, the system tries to sync both, in case the file timestamp was messed with by an external utility. If the HTML comment is not present, as it is the case for old blogposts, `rebuild` will create the HTML comment based on the file timestamp. 

This timestamp inside the HTML comment, if present, takes precedence over the file timestamp.

It is recommended that you run `bb.sh rebuild` upon updating to 2.7 to keep your blog post dates safe.

### Why file timestamps?

Bashblog uses file timestamps to sort blog posts in numerous places in the code. For example, to list posts, create the index page, etc. This is a key feature to avoid processing 100s of files in disk just to get a post date. Please don't mess with this system. The new feature added in 2.7 is aimed at recovering from the data loss produced by accidental file timestamp tampering by other utilities, not as a means to keep two parallel systems.


### How to manually adjust the date of a published post? How to create a new post with a specific date?

This can be done manually, but please be careful, as this messes with bashblog's internal data. Always make a backup first.

1. Use an existing post. If you want to create a new post and give it a date in the pase, you will need to create it first with the current date: `bb.sh post`
2. Manually edit the .html file, and delete the line `<!-- bashblog_timestamp: #202610161044.40# -->` (your timestamp will be different, just delete the whole line)
3. Change the file dates for the .html file (and the .md file too, if you wrote using Markdown). For example: `touch -d "2020-01-02 03:45" post-title.md post-title.html`
4. Run `bb.sh rebuild`. It will regenerate the `bashblog_timestamp` comment on the .html file, and place the post on its right position along the whole blog timeline: front page, RSS, post list, tags, etc.