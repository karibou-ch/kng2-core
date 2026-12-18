---
name: verify-kng2-core
description: "Prove one kng2-core service with one Karma spec under src/. Use when a change needs a named spec instead of ng build. Screens are proved in karibou-seed or kio2-admin. HTTP routes are proved in karibou-api."
---

# Verify kng2-core

kng2-core is the shared Angular library. Karma only compiles src/**/*.spec.ts. It does not host Edgar, and it has no feature map imported from pr-assistant.

## Launch

From the repo root. `.nvmrc` is `22`. Source nvm only when `node` is not that major:

```bash
expected="$(tr -d '[:space:]' < .nvmrc)"
actual="$(node -p "process.versions.node.split('.')[0]")"
if [ "$actual" != "$expected" ]; then
  . "$HOME/.nvm/nvm.sh"
  nvm use
fi
NODE_OPTIONS=--openssl-legacy-provider npx ng test --watch=false --browsers=ChromeHeadless --include=<spec>
```

Ready means Karma prints the passing `it` and exits 0. One spec file. Do not run `npm test` (watch mode, whole suite). `npm run build:test` runs every spec. That is not the named proof.

Do not treat port 4200 as a proof surface. `kng2-core` is a library. The apps that render it are `karibou-seed` and `kio2-admin`.

Do not start a second copy of a surface this run did not own. Teardown stops only processes this run started. Never `pkill` by name (`ng`, `node`, `chrome`).

## Doctor

```bash
.cursor/skills/verify-kng2-core/scripts/doctor.sh
```

Read-only. Exit 0 when Node matches `.nvmrc` and no other `ng test` is already using this checkout. The port line is `free`, `busy`, or `unknown`. Start `ng serve` only when it says `free`. `unknown` is not free. A failed doctor (wrong Node, or `ng test` already running) blocks Karma. `nvm` is sourced with nounset and errexit relaxed. Run doctor before every drive.

## Drive

There is no `features/` map in this repo. The Edgar feature map does not apply. Do not generate one.

Name the spec that sits next to the code you changed. The `it` title in that file is the proof. A different `it` does not prove this one.

This library has no screen. Do not start `ng serve` to prove a service. The consumers are `karibou-seed` and `kio2-admin`.

Karma's `tsconfig.spec.json` includes only `src/**/*.spec.ts`. `test/user.service.normalizePhone.spec.ts` is outside that include. It is not this driver. Do not claim it passed.

After an edit, rerun the specs of the same service, still not the whole suite:

| Edit touches | Include |
| --- | --- |
| panier | `src/cart.service.spec.ts` |
| calendrier | `src/calendar.service.spec.ts` |
| compte | `src/user.service.spec.ts` |
| commande | `src/order/order.service.spec.ts` |

`src/config.service.spec.ts` has no active `it`: the `describe` body is commented out. That file does not prove `ConfigService`.


## Evidence

Write proof under `.cursor/skills/verify-kng2-core/artifacts/<spec-id>/`. Keep `karma.txt` (stdout and stderr) and `exit.txt` (exit code). Name the spec path and the `it` title in the note you return.

Proof standards:

- Exercise the behavior the screen or the service actually uses. A private helper call is not the proof unless that helper is the change.
- Karma's `progress` reporter does not print a passing `it` title. A failure names the spec.
- A named `it` is proved when that spec is one Karma runs and the run is green. In the file it is a plain `it(`: not `xit`, `it.skip`, or `pending`, not inside `xdescribe`, and not left out by a `fit` or `fdescribe`. Exit 0, one `--include`, `SUCCESS`, and `Executed N of M` with N at least 1. A skipped sibling does not void that `it`. If the log names that spec as failed, it is not proved.
- A screenshot without a click is not proof of a screen.
- `ng build` and lint are not proof.
- Verdict: `VERIFIED | NOT VERIFIED | INCONCLUSIVE`. Missing Chrome is INCONCLUSIVE env. Do not swap the driver to make it green.

## Cleanup

Karma `--watch=false` ends the process it started. If a run is still alive, kill that PID only. Never `pkill node`.

Cleanup does not delete `.cursor/skills/verify-kng2-core/artifacts/`.
