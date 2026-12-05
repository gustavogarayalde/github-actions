# NPM release regressions

Install `python3 -m pip install -r tests/requirements.txt`, then run `python3 -m unittest discover -s tests -v`.

The tests run local lifecycle hooks with a local devDependency, under NODE_ENV=production and npm_config_omit=dev, verify the prerelease version and packaged build output, check that npm ci preserves the lockfile, and validate shell syntax and nested action references. They do not publish, push, or use production services.

The source and all nested action references are prepared for v0.0.38. Publish that actions release before enabling its consumer references. Release v0.0.33 mixed v0.0.33 orchestration with v0.0.32 release implementations, so its NPM release did not check occupied remote versions. Normal release preparation must keep all nested references on the same tag. Run the full suite before publishing the tag; `test_nested_action_references_use_the_prepared_release` rejects mixed versions and already runs in Action checks CI. Rerunning an older workflow keeps its pinned action version.

Build and npm publication use npm ci --include=dev. Consumers must commit an up-to-date package-lock.json; peer policy is taken from their npm configuration. The action no longer forces legacy-peer-deps or rewrites their lockfile during CI. Tagging reuses the checked-out validated commit and its artifacts instead of running a second checkout.


NPM coverage reporting supports Jest and Vitest through the shared Istanbul
`coverage/coverage-summary.json` format (`coverageReporters: ['json-summary']`
for Jest; `coverage.reporter: ['json-summary']` for Vitest). `test:ci` remains
responsible for running tests and generating coverage; its nonzero exit status
stops the build. The action writes coverage to the job summary and updates one
marked PR comment, without requiring a runner-specific JSON test report or
claiming a comparison with the base branch. Existing coverage badges consume
the same summary file. `skip-tests` skips all coverage steps.

Node 22.x resolves to the latest Node 22 release, meeting Vite 8 and Vitest 5's
22.12 minimum. Sentry uses `.next` for Next.js and `dist` for Vite and UI libraries.
Build, package publishing and Storybook still use the consumer's npm scripts.
## Pull request release retries

Version v0.0.38 adds the run attempt to PR tag names so a rerun can use the
same checkout even if an earlier attempt left a local tag. If pushing fails,
the action checks the exact remote tag, accepts it when it points to the same
commit, retries a missing tag up to three total push attempts, and stops on a
conflict. Publish v0.0.38 before updating consumers to the new action tag.


## Vite runtime environment

The Docker publisher copies the Dockerfile and startup script from the same
checked-out action release (`github.action_path`); Docker assets no longer use
a separately pinned v0.0.30 URL. Next.js keeps its existing startup script.
Vite images install jq and use Nginx's executable `/docker-entrypoint.d/` hook
to regenerate `/usr/share/nginx/html/environment.json` before Nginx starts.
Only variables whose names start with `NEXT_PUBLIC_` or `VITE_` are exported,
with all values preserved as JSON strings. Never put secrets under public prefixes.
Changing container environment variables and restarting is sufficient: no
frontend rebuild or environment.json volume mount is needed. Existing
NEXT_PUBLIC_* consumers continue to read the same keys from `/environment.json`;
VITE_* entries in this JSON are runtime data, not replacements for Vite's
build-time `import.meta.env` substitution. The endpoint returns JSON, disables
caching and returns 404 if the file is absent instead of the SPA fallback.

`test_vite_environment.py` checks JSON escaping, public-variable filtering,
regeneration, and Docker asset selection for all supported app types without
publishing an image or calling external services. Changes must be included in
a new published action release before consumers can use them; existing tags
continue to resolve to their original assets.


## Java security baseline (v0.0.37)

CVE-2026-114938 requires Corretto 25.0.5.1.2 for Maven and Spring Boot,
and Corretto 17.0.21.1.2 for Gradle. CI uses Corretto with `check-latest: true`
to resolve the latest available release for Java 25 (Maven) and Java 17 (Gradle).

Docker publishing uses `pull: true` to fetch the latest available
`amazoncorretto:25-alpine` base image. Builds do not enforce a minimum
Corretto patch version.
Rebuild and redeploy existing application images after updating consumer action
references to v0.0.37; existing containers do not receive the fix automatically.
Verify `java -version` and the JDK release file inside the deployed image.

Vendor releases:
- https://github.com/corretto/corretto-25/releases/tag/25.0.5.1.2
- https://github.com/corretto/corretto-17/releases/tag/17.0.21.1.2
