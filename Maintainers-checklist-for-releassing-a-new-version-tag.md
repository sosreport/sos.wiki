WIP

1. check if latest commit does not break some tests
2. optionally, run some own smoke tests on the current `main`
3. do a commit bumping release, like https://github.com/sosreport/sos/commit/c1e0741844c8854e6d68389280700a688be515cf
  - TODO: prepare commands to do this semi-automatically
4. in https://github.com/sosreport/sos/releases , draft a new release:
  - Choose a tag *without* `sos-` prefix, i.e. just like 4.6.1 and not sos-4.6.1
  - Release title = `sos-<tag>` (i.e. `sos-4.6.1`)
  - for the release text, follow structure from e.g. https://github.com/sosreport/sos/releases/tag/4.6.0
5. announce it with the same text on the [sos-devel](https://www.redhat.com/mailman/listinfo/sos-devel) mailing list

- something else..?