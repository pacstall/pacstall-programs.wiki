In pacstall, specifically this repo, we have a couple coined terms.

### Mass pacup
This is where one of the repo maintainers goes through [repology](https://repology.org/projects/?inrepo=pacstall&outdated=1) and updates anything they can with `pacup -s --no-test path/to/pkg.pacscript` on every single outdated package and creates massive amounts of PRs that will be merged when they succeed and worked on individually if they fail the CI.