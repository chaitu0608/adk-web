# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Build and 807 tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 37s | `npm ci --no-audit --no-fund` |
| build | PASS | 26s | `npm run build 2>&1 \| tail -8` |
| test | PASS | 73s | `npx ng test --watch=false --browsers=ChromeHeadless 2>&1 \| tail -12` |

## What this means

`npm ci`, the production Angular build and the full Karma test suite in headless Chrome all pass: 807 of 844 tests executed, 37 skipped by the project itself, 0 failures.

## Output

<details><summary>install — PASS</summary>

```text
npm warn deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported
npm warn deprecated glob@7.2.3: Old versions of glob are not supported, and contain widely publicized security vulnerabilities, which have been fixed in the current version. Please update. Support for old versions may be purchased (at exorbitant rates) by contacting i@izs.me
npm warn deprecated inflight@1.0.6: This module is not supported, and leaks memory. Do not use it. Check out lru-cache if you want a good and tested way to coalesce async requests by a key value, which is much more comprehensive and powerful.
npm warn deprecated uuid@8.3.2: uuid@10 and below is no longer supported.  For ESM codebases, update to uuid@latest.  For CommonJS codebases, use uuid@11 (but be aware this version will likely be deprecated in 2028).
npm warn deprecated @angular/platform-browser-dynamic@21.2.22: @angular/platform-browser-dynamic is deprecated. Use `@angular/platform-browser` instead.
npm warn deprecated @angular/animations@21.2.22: @angular/animations is deprecated. Use `animate.enter` and `animate.leave` instead. For more information see: https://v22.angular.dev/guide/animations.
added 1129 packages in 36s
```

</details>

<details><summary>build — PASS</summary>

```text
▲ [WARNING] Module 'fastdom/extensions/fastdom-promised.js' used by 'node_modules/mermaid/dist/chunks/mermaid.core/chunk-GMAD6QVW.mjs' is not ESM
  CommonJS or AMD dependencies can cause optimization bailouts.
  For more information see: https://angular.dev/tools/cli/build#configuring-commonjs-dependencies
Output location: ./dist/agent_framework_web
```

</details>

<details><summary>test — PASS</summary>

```text
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 800 of 844 (skipped 37) SUCCESS (0 secs / 10.337 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 801 of 844 (skipped 37) SUCCESS (0 secs / 10.337 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 802 of 844 (skipped 37) SUCCESS (0 secs / 10.338 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 803 of 844 (skipped 37) SUCCESS (0 secs / 10.338 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 804 of 844 (skipped 37) SUCCESS (0 secs / 10.338 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 805 of 844 (skipped 37) SUCCESS (0 secs / 10.338 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 806 of 844 (skipped 37) SUCCESS (0 secs / 10.338 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 807 of 844 (skipped 37) SUCCESS (0 secs / 10.338 secs)
[1A[2KChrome Headless 158.0.0.0 (Mac OS 10.15.7): Executed 807 of 844 (skipped 37) SUCCESS (10.789 secs / 10.338 secs)
TOTAL: 807 SUCCESS
TOTAL: 807 SUCCESS
✔ Browser application bundle generation complete.
```

</details>


## Agent Stack guide check

`google-adk` exists on PyPI (2.15.1) and provides `adk web`.
