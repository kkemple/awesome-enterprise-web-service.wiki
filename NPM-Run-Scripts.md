```json
{{
  "audit": "nsp check",
  "compile": "rimraf lib && babel src --out-dir lib --source-maps inline",
  "db:migrate": "sequelize db:migrate",
  "db:migrate:undo": "sequelize db:migrate:undo",
  "db:migrate:undo:all": "sequelize db:migrate:undo:all",
  "db:migration:create": "sequelize migration:create",
  "db:seed": "sequelize db:seed",
  "db:seed:all": "sequelize db:seed:all",
  "db:seed:create": "sequelize seed:create",
  "db:seed:undo": "sequelize db:seed:undo",
  "db:seed:undo:all": "sequelize db:seed:undo:all",
  "lint": "eslint .",
  "package": "npm shrinkwrap --dev && node bin/fix-shrinkwrap && shrinkpack",
  "pretest": "npm run lint",
  "pretest:unit": "npm run lint",
  "serve": "nodemon",
  "start": "node lib/index.js",
  "test": "npm run db:migrate && npm run db:seed:all && istanbul cover tape -- -r babel-register \"src/**/*.test.js\"",
  "test:coverage": "npm run test && codeclimate-test-reporter < coverage/lcov.info",
  "test:unit": "tape -r babel-register \"src/**/unit.test.js\""
}
```