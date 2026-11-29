# uptime

An outside check of hiremarlow.com, run by GitHub Actions every 5 minutes
([.github/workflows/uptime.yml](.github/workflows/uptime.yml)). It runs on GitHub's machines,
so it still reports when the server itself is down.

A run fails, and GitHub emails the repository owner, when:

- `https://www.hiremarlow.com/api/health?deep=1` (web app + database) does not answer 200 for
  about a minute, or
- the site's certificate has fewer than 14 days left.

Test the email: Actions → Uptime → Run workflow → tick "Fail on purpose".

GitHub pauses scheduled workflows in public repositories after 60 days without activity, so a
weekly job updates [STATUS.md](STATUS.md).
