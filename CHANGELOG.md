

## 4.0.3 (2026-12-27)

### :bug: Bug Fixes

* set package-lock based on working-directory or install-working-directory ([16c7ba8](https://github.com/aspithost/actions/commit/16c7ba817b8d2a6e31b197df0b7919f5a0eafee7))

## 4.0.2 (2026-12-14)

### :recycle: Code Refactoring

* use install-working-directory param to determine package-lock location ([2f50bb4](https://github.com/aspithost/actions/commit/2f50bb4b013195beb315c4c68227c1fb192894fb))

## 4.0.1 (2026-12-14)

### :bug: Bug Fixes

* remove upload-vitest-coverage-report param from cicd flow ([fadf251](https://github.com/aspithost/actions/commit/fadf25195b1b9754217e506c976ac669e1ce446d))
* use correct artifact id from ci outputs ([da87c07](https://github.com/aspithost/actions/commit/da87c07b6d4edfecaa23ab7d2dda881bde91e7b5))

### :books: Documentation

* inform users that sonar scan uses coverage report if uploaded ([971408c](https://github.com/aspithost/actions/commit/971408ccc47334e69b58dfdcd9d63b0903f3198e))

## 4.0.0 (2026-12-14)

### ⚠ BREAKING CHANGES

* node-release: download artifact by id. not by dir, path and name
* build: drops support of artifact name and path, uses hardcoded values
* node-ci: remove support of build and coverage artifact name and path
* node-cicd: removes artifact name and path params, uses output id instead
* simplifies sonar scan to download artifact by id. drop support of other params
* upload vitest coverage report only by artifact id, drop support for other action params

### :sparkles: Features

* build: adds outputs for build and coverage report artifacts ([12944de](https://github.com/aspithost/actions/commit/12944de4e3516f04dd27ca01b371e17322c8dab3))
* node-ci, node-cicd: allow separate coverage report upload and vitest pr report upload ([d5ae8ae](https://github.com/aspithost/actions/commit/d5ae8aebfdd62883b9d6bf1043e19653efa5c9a3))
* simplifies sonar scan to download artifact by id. drop support of other params ([e6b5e4f](https://github.com/aspithost/actions/commit/e6b5e4faeeef87a01a92d80c142c4f19d4e3fad1))
* upload vitest coverage report only by artifact id, drop support for other action params ([5518f78](https://github.com/aspithost/actions/commit/5518f789de0f5726ada585d6a6c889b35ffa9b95))

### :bug: Bug Fixes

* exclude devDependencies from npm audit command ([319748d](https://github.com/aspithost/actions/commit/319748ddff0b82250bad7392552c8a36682a01b7))

### :recycle: Code Refactoring

* node-release: download artifact by id. not by dir, path and name ([844203c](https://github.com/aspithost/actions/commit/844203c5f1db1fee87ce7c8411ea09d14a8f19ca))
* build: drops support of artifact name and path, uses hardcoded values ([5e612f4](https://github.com/aspithost/actions/commit/5e612f4441a5343993cc8604ecadd9d62bedcdcf))
* node-ci: remove support of build and coverage artifact name and path ([ad75280](https://github.com/aspithost/actions/commit/ad75280d908b89ff13da095177ff2d400ed06e73))
* node-cicd: removes artifact name and path params, uses output id instead ([269462b](https://github.com/aspithost/actions/commit/269462bec11eab6ff1151f67e2dba5d80582d93b))

## 3.2.0 (2026-12-09)

### :sparkles: Features

* adds support for monorepo root level npm ci command ([ddf12df](https://github.com/aspithost/actions/commit/ddf12df08cc12aa080e6871fd16c30a4d1a47493))

## 3.1.0 (2026-12-09)

### :sparkles: Features

* adds support for monorepos where package-lock is not in working directory ([fdac263](https://github.com/aspithost/actions/commit/fdac263e69be1dbce0d05420607ab8013549ee67))

### :books: Documentation

* adds changelog ([e113a01](https://github.com/aspithost/actions/commit/e113a0114f835bf55247ac37cdd76ae52c1fa06a))

## 3.0.1 (2026-11-06)

### :recycle: Code Refactoring

* move checkout steps to workflow level ([2a3d910](https://github.com/aspithost/actions/commit/2a3d910395ce057a70fb18d48bceb4deb59e3402))

## 3.0.0 (2026-11-06)

### :sparkles: Features

* adds node build action ([2e34590](https://github.com/aspithost/actions/commit/2e34590d6b9c9df43416eb937f210394a358171d))
* create annotated tag ([3258c15](https://github.com/aspithost/actions/commit/3258c1599d9ddbe79f809aa9598f7e1bf84d4afc))

### :recycle: Code Refactoring

* remove node-build workflow. node-ci now uses build composite action instead of workflow ([502c4ad](https://github.com/aspithost/actions/commit/502c4adf20361162cc1eb1f6930612093f8d015e))

### :construction_worker: Continuous Integration

* automatically push git tag versions on merge to main ([5c3532f](https://github.com/aspithost/actions/commit/5c3532f629a6edc2e40a0ecfcf6082745d182104))

### :books: Documentation

* update actions version ([865f02b](https://github.com/aspithost/actions/commit/865f02b071eeb8c5648b3e7af3b8cb436f89bfd3))
* updates readmes ([6fe01f6](https://github.com/aspithost/actions/commit/6fe01f64ef59395b636ab04c5ee6dbc4fe415db6))

## 2.0.17 (2026-10-04)

### :bug: Bug Fixes

* coverage report path ([73c2edb](https://github.com/aspithost/actions/commit/73c2edb1af6a885726275701d820c1b9e402185f))

## 2.0.16 (2026-10-04)

### :bug: Bug Fixes

* allows sonar scan to run if coverage report download fails ([ab216c9](https://github.com/aspithost/actions/commit/ab216c9cbc03782c7ac8dee3bfb131435389bc9f))

## 2.0.15 (2026-10-04)

### :bug: Bug Fixes

* adds coverage report download in sonar scan job ([bcea6fc](https://github.com/aspithost/actions/commit/bcea6fc7c0ea3009c0555a0e306b874951b24010))

## 2.0.14 (2026-10-04)

## 2.0.13 (2026-10-04)

### :bug: Bug Fixes

* adds always statements to jobs ([464fe2d](https://github.com/aspithost/actions/commit/464fe2d694ed0773df4f6b891204fd65caffb9d2))
* adds braces around if statements ([6b9e56b](https://github.com/aspithost/actions/commit/6b9e56bb87ec61ccc82dde80b32969fd4218ca93))

## 2.0.11 (2026-10-04)

### :bug: Bug Fixes

* needs conditionals ci jobs ([c968c14](https://github.com/aspithost/actions/commit/c968c14a128885eddc08a6473ddb2792154d338c))

## 2.0.10 (2026-10-04)

### :bug: Bug Fixes

* always upload cov report when specified ([a82706b](https://github.com/aspithost/actions/commit/a82706b42ed29671dbe04f94d782a72540022fbb))

## 2.0.9 (2026-10-04)

### :bug: Bug Fixes

* only run sonar after build completes ([7077d38](https://github.com/aspithost/actions/commit/7077d3841e5448bb2d8b70f6bb6547ac2e8b0028))

## 2.0.8 (2026-06-03)

### :bug: Bug Fixes

* forward sonar token to ci workflow ([f662c79](https://github.com/aspithost/actions/commit/f662c79210d0a7f329287167bdce8b650c680f30))

## 2.0.7 (2026-06-03)

### :bug: Bug Fixes

* gives pr write permissions to cicd ([4f271bd](https://github.com/aspithost/actions/commit/4f271bd73f6278cf3b085cfd290a4b6b7f76dd11))

## 2.0.6 (2026-06-02)

### :bug: Bug Fixes

* converts vitest-cov-report jobs to use steps ([d3f33a4](https://github.com/aspithost/actions/commit/d3f33a4b76ab5b6440138cc859f6c985bcd9cf0d))

## 2.0.5 (2026-06-02)

### :bug: Bug Fixes

* convert dependency review to job with steps ([f62728d](https://github.com/aspithost/actions/commit/f62728d56a0610f2b6a25c7a768a71c75a4c5bc9))
* correct reference to action ([566a34c](https://github.com/aspithost/actions/commit/566a34cb679ba60f2fda51591c071c6b88d68ac5))

## 2.0.4 (2026-06-02)

### :bug: Bug Fixes

* use correct github actions path for vitest coverage report ([968cfe5](https://github.com/aspithost/actions/commit/968cfe54cd2eb90ac336d2b2e6cc2c69734aba99))

## 2.0.3 (2026-06-02)

### :bug: Bug Fixes

* removes unnecessary pr write permissions from ci job in cicd ([db0c7cc](https://github.com/aspithost/actions/commit/db0c7cc312a2571c5ba2633275a7196b31151d6f))

## 2.0.2 (2026-06-02)

### :bug: Bug Fixes

* upload dist by default for cicd workflow ([8c53b40](https://github.com/aspithost/actions/commit/8c53b400d56d64cec0e72b4a89bc4b55103e2a63))

## 2.0.1 (2026-06-02)

### :bug: Bug Fixes

* default values vitest test coverage ([2e2d1e6](https://github.com/aspithost/actions/commit/2e2d1e66c61b0939482885ada6357f23de03c2b9))

## 2.0.0 (2026-06-02)

### ⚠ BREAKING CHANGES

* new workflows, renames existing, breaking changes

### :sparkles: Features

* new workflows, renames existing, breaking changes ([8f82d75](https://github.com/aspithost/actions/commit/8f82d7585294a5bac37de76659496fa69269732b))

### :books: Documentation

* updates readme ([bd1c9f5](https://github.com/aspithost/actions/commit/bd1c9f5a1e90b6e2e684ba5b2523d19aa2247a64))

## 1.6.2 (2026-05-26)

## 1.6.1 (2026-05-26)

### :bug: Bug Fixes

* only run dependency review on PR ([c2781ac](https://github.com/aspithost/actions/commit/c2781ac78081c44a6ac5f0ee6376598f78f6bad3))

## 1.6.0 (2026-05-26)

### :sparkles: Features

* adds separate workflow for vitest-coverage-report ([34a067e](https://github.com/aspithost/actions/commit/34a067e6b26ba6ed3f916d1b8ad1f9f8b7baedfa))

## 1.5.1 (2026-05-26)

### :bug: Bug Fixes

* scope pull requests write permissions to separate job ([df5c246](https://github.com/aspithost/actions/commit/df5c246706471c5c63637a4024c8b4d6ea234581))

## 1.5.0 (2026-05-19)

### :sparkles: Features

* adds optional vitest coverage report ([87837fd](https://github.com/aspithost/actions/commit/87837fd25868a854c6b892a86259d43cbd26ae8a))

## 1.4.0 (2026-05-19)

### :sparkles: Features

* adds optional dependency review to build node workflow ([7a65230](https://github.com/aspithost/actions/commit/7a65230037e94335200aedd18b00b51c718ba4ee))

## 1.3.4 (2026-05-18)

### :bug: Bug Fixes

* switches order to build first, then lint ([c836126](https://github.com/aspithost/actions/commit/c836126a86e3f239563fa4dc74ff3c6beff58e79))

## 1.3.3 (2026-04-15)

## 1.3.2 (2026-04-15)

## 1.3.1 (2026-02-18)

### :bug: Bug Fixes

* node build audit step ([3f32d2c](https://github.com/aspithost/actions/commit/3f32d2c67acf1e227793ad62193d71a85c46944f))

## 1.3.0 (2026-02-18)

### :sparkles: Features

* adds audit step to build-node ([9a68b57](https://github.com/aspithost/actions/commit/9a68b57132772f9d80c9c54625eac14dd72f486f))

## 1.2.2 (2026-02-17)

### :bug: Bug Fixes

* sets default sonar url in build-node ([531a012](https://github.com/aspithost/actions/commit/531a0120287bef981b5ee4b6596a17367c88d7d0))

## 1.2.1 (2026-02-17)

## 1.2.0 (2026-02-17)

### :sparkles: Features

* adds optional sonar step to build-node ([61e6bbc](https://github.com/aspithost/actions/commit/61e6bbc735a88944ce80d58e40b6c4ae8fade75a))

## 1.1.2 (2026-02-17)

## 1.1.1 (2026-02-17)

### :bug: Bug Fixes

* sets explicit read only permissions ([8deb1dc](https://github.com/aspithost/actions/commit/8deb1dc25e7685345ce2eb47eb7f6b895da02df0))

## 1.1.0 (2026-02-17)

### :sparkles: Features

* adds sonar action ([2bc3819](https://github.com/aspithost/actions/commit/2bc3819eabe316e7768d107175f5fa5dfc139f40))

## 1.0.0 (2026-02-16)

### ⚠ BREAKING CHANGES

* renames build pipeline
* scope release workflow to npm only

### :sparkles: Features

* renames build pipeline ([fa13af0](https://github.com/aspithost/actions/commit/fa13af03ea9df5101eb4db5195b40c9e05f2c943))
* scope release workflow to npm only ([979870d](https://github.com/aspithost/actions/commit/979870d7858685199e5042ec2b062a9e34d6bdeb))

## 0.3.0 (2026-02-16)

## 0.2.0 (2026-02-16)

### :sparkles: Features

* adds a flow to build a ts project ([cdf6de3](https://github.com/aspithost/actions/commit/cdf6de381ac0fc3dda6430dc1107f32cc24a711c))

## 0.1.0 (2026-02-16)

### :sparkles: Features

* adds optional artifact download ([33a31d1](https://github.com/aspithost/actions/commit/33a31d17e3e545c167e0a47f979049d82ba2018a))

## 0.0.4 (2026-02-11)

## 0.0.3 (2026-02-11)

## 0.0.2 (2026-02-11)

### :bug: Bug Fixes

* sanitized user input, uses env instead of inputs ([2f4eab4](https://github.com/aspithost/actions/commit/2f4eab43c55604d14e0dfbd34f7c3f9ba1357056))

## 0.0.1 (2026-02-11)

## 0.0.0 (2026-02-11)

### :recycle: Code Refactoring

* simplifies release workflow ([4526a50](https://github.com/aspithost/actions/commit/4526a50d43456705daa366e7f1202ffc3efcfcb2))
* simplify create and push tag action ([cb0ebfd](https://github.com/aspithost/actions/commit/cb0ebfd0dbcbd154598b143c9829ad9921d50fcc))
