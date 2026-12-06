# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`ip-lookup` is a single Bash script (`ip-lookup.sh`) that wraps the public ipinfo.io API to print geolocation
data (IP, region, city, nation, zip code, coordinates) for one or more IPs, or for the caller's own WAN IP.
There is no build step, no package manager and no test suite. Runtime dependencies: `bash`, `curl`, `sed`,
`grep`, GNU `date` (uses `date -d`).

## Commands

```bash
bash -n ip-lookup.sh                 # syntax check
shellcheck ip-lookup.sh              # static analysis (not installed by default)
./ip-lookup.sh -h                    # usage
./ip-lookup.sh -f 8.8.8.8            # full output for one IP (real network request)
./ip-lookup.sh -vv -a ./key.txt 8.8.8.8   # trace mode with an API token file; token must stay masked
```

Every run hits ipinfo.io for real; unauthenticated access is rate limited, so avoid looping over many IPs
while testing (use `-t SECONDS` to throttle).

## Script architecture

The script runs top to bottom in this order; keep that order in mind when adding code, because the argument
parser executes before the helper functions below it are defined:

1. **Globals**: color codes, icons, ipinfo constants (`LOOKUP_URL`, `LOOKUP_CURL_ARGS`) and `P_*` option
   flags (`"Y"`/`"N"` strings, not booleans).
2. **`showHelp` / `validateParam` + inline `while`/`case` parser**: fills `P_*` flags and `P_IP_LIST`.
   `-o` and the no-IP case both add the sentinel `LOOKUP_OWN_KEYWORD` (`what-is-my-ip`), which
   `validateIpList` skips.
3. **Functions**: `logMessage` (prints only in verbose mode), `isValidIp` / `validateIpList`, `loadApiKey`
   (first non-blank line, must be strictly alphanumeric), `maskApiKey`, `lookup_ip`.
4. **Main**: apply default output flags (`-i -r -c -n`) when none were given, validate IPs, load the key,
   then call `lookup_ip` per IP with optional throttling and print a summary via `logMessage`.

Security invariants introduced in 1.1.0 (see git history) that must not regress:

- curl is executed from an argument array (`curlArgs`), never via `eval` or string concatenation.
- All IPs are validated before any request is sent; the API key is validated to be alphanumeric, which is
  also what makes it safe to use as a `sed` pattern in `maskApiKey`.
- The token never appears in output: the logged request line uses `***`, and curl's stderr in trace mode
  (`-vv`) is piped through `maskApiKey` via the fd-3 redirection in `lookup_ip`, covering HTTP/1 and HTTP/2
  header formats.
- Requests go over HTTPS.

JSON responses are parsed with `fgrep`/`sed` line matching rather than `jq`, so field extraction depends on
ipinfo's pretty-printed one-field-per-line format.

## Conventions

- On a release, the version and history live in several places that must be kept in sync: the script header
  history, the `Version x.y.z` line in `showHelp`, and the README banner and `## ## History` section.
  (Currently the README banner still says 1.0.0.)
- Licensed CC BY-NC-ND 4.0.
