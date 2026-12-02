# scholarship-data

The **scholarship snapshot** shown on [pimavn.com/hoc-bong/](https://pimavn.com/hoc-bong/): one file, `scholarships.json`, written by the aggregator and read by the build of pimavn.com ([`pima-academy/summer-camp-landingpage`](https://github.com/pima-academy/summer-camp-landingpage)).

- **The contract**: [`docs/scholarship-snapshot.md`](https://github.com/pima-academy/summer-camp-landingpage/blob/main/docs/scholarship-snapshot.md) in the website's repository sets the file's shape and rules, with a JSON Schema next to it. A snapshot that breaks it fails the website's build, and the last good deploy stays live.
- **A push to `main` publishes**: `.github/workflows/rebuild-site.yml` asks the website to rebuild with that exact commit, and the new data is live within minutes.
- **Other branches are for trials**: they never reach pimavn.com. Preview one locally from a clone of the website with `SCHOLARSHIPS=https://raw.githubusercontent.com/pima-academy/scholarship-data/<commit SHA>/scholarships.json npm run dev`.

The repository started with an empty snapshot, until the aggregator's first run.
