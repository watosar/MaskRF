# Building a release

[日本語](releasing.ja.md)

Hatch VCS reads the package version from Git. To build version `0.1.0`, check out the release commit with a clean working tree and run the following commands.

```bash
git tag -a v0.1.0 -m "Release v0.1.0"
uv build --out-dir tmp/dist
```

GitHub Actions checks builds when `v*` tags are pushed.

Untagged commits produce development versions. A source distribution retains the version recorded when it was built. A source snapshot with neither Git metadata nor a recorded package version uses `0.0.0.dev0`.
