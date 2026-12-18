# README.CURSOR.md

Cursor sur kng2-core. Tu donnes un but et une preuve. L'agent suit `verify.mdc`.

Cette librairie exporte les services que `karibou-seed` et `kio2-admin` appellent. Elle n'a pas d'écran. L'API est `karibou-api`. Ce dépôt n'héberge pas Edgar.

## 0. Une fois

```
/add-plugin pstack
/setup-pstack
```

La preuve est `.cursor/skills/verify-kng2-core/`. Doctor : `.cursor/skills/verify-kng2-core/scripts/doctor.sh`.

Il n'y a pas de carte `features/`. Le driver est un spec sous `src/**/*.spec.ts`.

## 1. Chaque chat

1. But + preuve.
2. « Fini » sans le spec nommé n'est pas fini.

## 2. Quoi taper

| Situation | Commande |
| --- | --- |
| Service exporté | `/poteto-mode <but>. preuve = verify.mdc + verify-this` |
| Bug | le spec du service, rouge d'abord |
| Question, ne pas coder | le dire. Ne pas éditer. |
| Écran | le correctif d'écran est dans `karibou-seed` ou `kio2-admin` |
| Route HTTP | la preuve est le mocha de `karibou-api` |

## 3. Preuve

| Driver | Commande | Fini quand |
| --- | --- | --- |
| Spec | `NODE_OPTIONS=--openssl-legacy-provider npx ng test --watch=false --browsers=ChromeHeadless --include=<src/….spec.ts>` | exit 0, `Executed N of N SUCCESS`, pas de `skipped`, le `it` nommé est bien lancé |

Karma ne charge pas `test/user.service.normalizePhone.spec.ts` (`tsconfig.spec.json` n'inclut que `src/**/*.spec.ts`).

Jamais `npm test`. Pas de `ng serve` comme preuve. Node 22 (`.nvmrc`). Doctor avant Karma.
