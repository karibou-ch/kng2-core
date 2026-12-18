# README.CURSOR.md

Cursor sur kng2-core. Pas de skill verify, pas de doctor, pas de pstack.

Cette librairie exporte les services que `karibou-seed` et `kio2-admin` appellent. Elle n'a pas d'écran. L'API est `karibou-api`.

Prudence de code : `.cursor/rules/CLAUDE.mdc`, sur demande.

Un spec, quand il en faut un :

```bash
NODE_OPTIONS=--openssl-legacy-provider npx ng test --watch=false --browsers=ChromeHeadless --include=<src/….spec.ts>
```

Karma ne charge pas `test/user.service.normalizePhone.spec.ts` (`tsconfig.spec.json` n'inclut que `src/**/*.spec.ts`). `src/config.service.spec.ts` n'a aucun `it` actif.

Jamais `npm test`. Pas de `ng serve` comme preuve. Node 22 (`.nvmrc`).
