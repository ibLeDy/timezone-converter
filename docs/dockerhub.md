# Timezone Converter

Compare a full day across timezones in a Rich CLI table. The image includes
Python and timezone data and supports Linux amd64 and arm64.

## Quick start

```bash
docker run --rm -it bledy/timezone-converter:1.0.0 \
  tijuana new_york --local Europe/Madrid --zone --order
```

Docker options (`--rm`, `-it`, `-e`) go **before the image name**.
Application options such as `--local`, `--zone` and `--order` go **after it**.
`--local` selects the `LOCAL` column's timezone without a `TZ` environment
variable. Replace `Europe/Madrid` with your IANA timezone; short names such
as `madrid` and `new_york` also work.

The container defaults to UTC and does not inherit your host's local timezone.
Alternatively, set `-e TZ=Europe/Madrid` before the image name. An explicit
`--local` overrides `TZ`. See the
[README Docker section](https://github.com/ibLeDy/timezone-converter#docker)
for a shell function that saves your zone for repeated use.

## Other commands

Show one local hour:

```bash
docker run --rm -it bledy/timezone-converter:1.0.0 \
  tijuana new_york --local Europe/Madrid --hour 14
```

Search, list groups, or check the installed version:

```bash
docker run --rm -it bledy/timezone-converter:1.0.0 --search york
docker run --rm -it bledy/timezone-converter:1.0.0 --list tbd
docker run --rm bledy/timezone-converter:1.0.0 --version
```

For machine-readable output, omit `-it` and add `--format json`:

```bash
docker run --rm bledy/timezone-converter:1.0.0 \
  new_york --local Europe/Madrid --format json
```

Local calendar days follow daylight-saving rules, including 23/25-hour days
and both occurrences of a repeated hour. Use `--date YYYY-MM-DD` to compare
another day.

## Tags and documentation

- `1.0.0`: select the 1.0.0 release.
- `1.0`: follow releases in the 1.0 series.
- `latest`: follow the latest release.

Python package installs require Python 3.11+; the Docker image includes its
own interpreter. CI tests Python 3.11-3.15 on Linux, macOS and Windows, and
builds and smoke-tests both image architectures natively.

[Source and usage](https://github.com/ibLeDy/timezone-converter) ·
[Changelog](https://github.com/ibLeDy/timezone-converter/blob/main/CHANGELOG.md) ·
[PyPI](https://pypi.org/project/timezone-converter/)

## License

[MIT](https://github.com/ibLeDy/timezone-converter/blob/main/LICENSE).
