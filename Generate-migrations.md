When you need to generate a migration because an entity was changed (e.g. a column was added).

1. change `nest-cli.json` to `"webpack": false,`
2. `yarn build api`
3.  `yarn typeorm-migration-generate MIGRATION_NAME`
4. change `nest-cli.json` to `"webpack": true,`