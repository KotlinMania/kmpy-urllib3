# kmpy-urllib3

Kotlin Multiplatform transliteration scaffold for [urllib3 `v2.8.0`][upstream].

- **Upstream archive**: `urllib3-2.8.0.tar.gz`
- **SHA-256**: `63bf2ead4c879426ebf22ef2a781eeb4aa3b4ae798a0435506f8687fd5bb9b63`
- **License**: `MIT`
- **Kotlin namespace**: `io.github.kotlinmania.urllib3`
- **Package source root**: `tmp/urllib3-2.8.0/src/urllib3/` (36 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 42 `.py`
- **Sibling `kmpy-*` dependencies**: none (zero-dependency leaf)

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://pypi.org/project/urllib3/
