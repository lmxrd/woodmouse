# Changelog

## [0.5.1](https://github.com/lmxrd/woodmouse/compare/v0.5.0...v0.5.1) (2027-01-02)


### Bug Fixes

* **deps:** bump cookie from 0.18.2 to 0.18.3 in /packages/backend ([#36](https://github.com/lmxrd/woodmouse/issues/36)) ([18e3b22](https://github.com/lmxrd/woodmouse/commit/18e3b22cb97dbb67df5d856a311f8b5259e46195))
* **deps:** bump semver from 6.3.1 to 6.3.2 ([#41](https://github.com/lmxrd/woodmouse/issues/41)) ([a084b24](https://github.com/lmxrd/woodmouse/commit/a084b246600b465cee842f2b48a47fe2828d1c54))
* **deps:** bump the dependencies group ([#32](https://github.com/lmxrd/woodmouse/issues/32)) ([83145be](https://github.com/lmxrd/woodmouse/commit/83145be079ad2e9987e7deb1b5cc946f5e09eee7))

## [0.5.0](https://github.com/lmxrd/woodmouse/compare/v0.4.0...v0.5.0) (2026-11-12)


### ⚠ BREAKING CHANGES

* align the architecture and conventions with potoo ([#28](https://github.com/lmxrd/woodmouse/issues/28))
* **frontend:** DATABASE_URL, WOODMOUSE_SWAGGER_UI, WOODMOUSE_SECURE_COOKIES, OIDC_DISPLAY_NAME and OIDC_ENABLED are no longer read; single sign-on no longer asks for the profile scope by default; X-Forwarded-For is ignored without TRUST_PROXY.
* DATABASE_URL, WOODMOUSE_SWAGGER_UI, WOODMOUSE_SECURE_COOKIES, OIDC_DISPLAY_NAME and OIDC_ENABLED are no longer read; single sign-on no longer asks for the profile scope by default; X-Forwarded-For is ignored without TRUST_PROXY.

### Features

* **auth:** two-factor authentication, single sign-on only, and API keys ([#17](https://github.com/lmxrd/woodmouse/issues/17)) ([763cf76](https://github.com/lmxrd/woodmouse/commit/763cf7614967e1b512be3ce4646d16a319330ff0))
* community crates, and woodmouse aligned with potoo ([#22](https://github.com/lmxrd/woodmouse/issues/22)) ([92caa2d](https://github.com/lmxrd/woodmouse/commit/92caa2deb58ea53a3f91092548938a77eca0ac8c))


### Bug Fixes

* automated security updates and vulnerability scans ([#18](https://github.com/lmxrd/woodmouse/issues/18)) ([d6227ac](https://github.com/lmxrd/woodmouse/commit/d6227acfdde7065ccc13ef61ea506172368bc0b4))
* **deps:** bump the dependencies group ([#31](https://github.com/lmxrd/woodmouse/issues/31)) ([9006f49](https://github.com/lmxrd/woodmouse/commit/9006f497b11589bcff7fb9584801ad5488fcaa23))
* **deps:** bump the npm-minor-and-patch group across 1 directory with 18 updates ([#27](https://github.com/lmxrd/woodmouse/issues/27)) ([b0b0cd3](https://github.com/lmxrd/woodmouse/commit/b0b0cd3db413664d985a9e95d43d7df310ddf27b))
* **deps:** bump zip ([#21](https://github.com/lmxrd/woodmouse/issues/21)) ([d94f1d1](https://github.com/lmxrd/woodmouse/commit/d94f1d1514e89ceffd166850758e061e9f3b4490))
* **deps:** the open Dependabot updates, and every version update in one weekly pull request ([#30](https://github.com/lmxrd/woodmouse/issues/30)) ([7f14afb](https://github.com/lmxrd/woodmouse/commit/7f14afb2eb53dd04d069d760ba7e1d9d4777767f))


### Code Refactoring

* align the architecture and conventions with potoo ([#28](https://github.com/lmxrd/woodmouse/issues/28)) ([7db088d](https://github.com/lmxrd/woodmouse/commit/7db088d5a0d85209997f40fced871dc709253c0c))
* **frontend:** shadcn on Base UI instead of Radix ([#25](https://github.com/lmxrd/woodmouse/issues/25)) ([fe74733](https://github.com/lmxrd/woodmouse/commit/fe74733d416e6ce9e87851d31f5e440c80854b1e))

## [0.4.0](https://github.com/lmxrd/woodmouse/compare/v0.3.1...v0.4.0) (2026-11-03)


### Features

* **auth:** single sign-on through OpenID Connect ([#14](https://github.com/lmxrd/woodmouse/issues/14)) ([cd8b2a9](https://github.com/lmxrd/woodmouse/commit/cd8b2a9f74acd76926d8fb75e84338a845c0f689))

## [0.3.1](https://github.com/lmxrd/woodmouse/compare/v0.3.0...v0.3.1) (2026-10-20)


### Bug Fixes

* oci chmod issue on copy ([c57558a](https://github.com/lmxrd/woodmouse/commit/c57558a33f9ec39dc7be8204b5db16cd0ddeb0be))

## [0.3.0](https://github.com/lmxrd/woodmouse/compare/v0.2.0...v0.3.0) (2026-10-20)


### Bug Fixes

* release ([f3ebd35](https://github.com/lmxrd/woodmouse/commit/f3ebd3511f46a1895a92daa729be7b1b35d6814b))


### Miscellaneous Chores

* release 0.3.0 ([dbbbc9e](https://github.com/lmxrd/woodmouse/commit/dbbbc9ecf932d39b5ebe6098080ce7d0377ee7eb))

## [0.2.0](https://github.com/lmxrd/woodmouse/compare/v0.1.0...v0.2.0) (2026-10-19)


### Features

* add projects from a "+" next to the Projects title in the sidebar ([2c0c9fc](https://github.com/lmxrd/woodmouse/commit/2c0c9fc588c0e000d106abb570dc98b2e94f5f33))
* added super admin page ([fbda9a3](https://github.com/lmxrd/woodmouse/commit/fbda9a31c418f122d9b45f086f7abaea3844e0d2))
* all-or-nothing import with user mapping ([74fd96c](https://github.com/lmxrd/woodmouse/commit/74fd96ccf1903233406b98ac2bd89fe5c21daf13))
* **backend:** session auth, workspace access control, and API foundation ([a06555a](https://github.com/lmxrd/woodmouse/commit/a06555ade61cb917a9d33039e6fe21453f3c9f2d))
* calendar and timeline (Gantt) views, project inbox ([fc9ac9b](https://github.com/lmxrd/woodmouse/commit/fc9ac9b1e52aa6a28178a2ae9f63932219bd85ff))
* calendar links (read-only iCalendar feeds) ([df55115](https://github.com/lmxrd/woodmouse/commit/df551150b77e47b9f9ba76584476f8af42d70bf6))
* **client:** heyapi generation pipeline for the woodmouse-client package ([794527f](https://github.com/lmxrd/woodmouse/commit/794527f37e11d1bfc0fe6b1dfb5b84fc49109201))
* complete Phase 1 (tasks, views, members, settings, my tasks) ([da5e023](https://github.com/lmxrd/woodmouse/commit/da5e0233638b828b905edb4d885f141ce835c7b3))
* create tasks from the List and Timeline views ([88de872](https://github.com/lmxrd/woodmouse/commit/88de872c81c748b7251a142a84aa28ae1aad9310))
* email (SMTP settings, instant email, daily digest, deadlines) ([74fd96c](https://github.com/lmxrd/woodmouse/commit/74fd96ccf1903233406b98ac2bd89fe5c21daf13))
* estimated and actual work time on tasks; single baseline migration ([f095f86](https://github.com/lmxrd/woodmouse/commit/f095f8668e0c998618c7e63ff2e82b9d466deefa))
* file versions and soft delete ([74fd96c](https://github.com/lmxrd/woodmouse/commit/74fd96ccf1903233406b98ac2bd89fe5c21daf13))
* **frontend:** adopt shadcn/ui with a Woodmouse design layer ([5fcb401](https://github.com/lmxrd/woodmouse/commit/5fcb4018ec9cd49afda189c5c49ee6f95718e47d))
* **frontend:** login/bootstrap flow and workspaces home ([de9c79b](https://github.com/lmxrd/woodmouse/commit/de9c79b0b95eeb91f20cb17deca58078e85d8398))
* **frontend:** toast on failed saves, redirect on expired session ([a33dab1](https://github.com/lmxrd/woodmouse/commit/a33dab1604a623ed46c4e58bd40b8998ec55ef03))
* full-text search with a ⌘K palette ([c71ef1b](https://github.com/lmxrd/woodmouse/commit/c71ef1b9e1b381cf7130ea101256de78a8d01fba))
* full-text search with a ⌘K palette ([13f729f](https://github.com/lmxrd/woodmouse/commit/13f729fd58e6ef5e3edab3faad0c05c749ef9b21))
* import and export (JSON parts, tasks CSV) ([74fd96c](https://github.com/lmxrd/woodmouse/commit/74fd96ccf1903233406b98ac2bd89fe5c21daf13))
* inline file blocks and page attachment audit entries ([afbc1d0](https://github.com/lmxrd/woodmouse/commit/afbc1d05ed0ff3aa3a353c56fdb367799f13fb0a))
* keep all project view state in the URL ([fc9ac9b](https://github.com/lmxrd/woodmouse/commit/fc9ac9b1e52aa6a28178a2ae9f63932219bd85ff))
* list view, workspace settings with invite links ([63e11a5](https://github.com/lmxrd/woodmouse/commit/63e11a5e2c517d54c27ffdf3b6d0ca977926cc18))
* live collaborative page editing with manual-save fallback ([6be81a8](https://github.com/lmxrd/woodmouse/commit/6be81a845440c623127803892e3fe13afd048bf8))
* notifications and watching ([74fd96c](https://github.com/lmxrd/woodmouse/commit/74fd96ccf1903233406b98ac2bd89fe5c21daf13))
* page and task references, drag-and-drop page tree, comment search ([4cf0444](https://github.com/lmxrd/woodmouse/commit/4cf0444de6675d56f167d3fcce1719d641b65632))
* Phase 2 — subtasks, comments, files, activity, trash, saved views ([2909b15](https://github.com/lmxrd/woodmouse/commit/2909b15bef07f93a37aa75383238da4b9aab0517))
* projects, lists, tasks and labels with a project board UI ([bb8960a](https://github.com/lmxrd/woodmouse/commit/bb8960a862b19bc89eb60bbdcaf02550bb115fb9))
* rename and delete projects and lists; gate edits by role ([e02e308](https://github.com/lmxrd/woodmouse/commit/e02e308df63e7f3c7865c4d96189365eff70551a))
* settings shell, site admin overhaul, seed command, shutdown checkpoint ([9fa0039](https://github.com/lmxrd/woodmouse/commit/9fa0039bff88530c06a38485bc8887e8f59516c4))
* sprints ([c94f123](https://github.com/lmxrd/woodmouse/commit/c94f123746b1dc4c772cad3734a9167ff965d6bc))
* task detail dialog, workspace members API, mobile layout ([7a903c3](https://github.com/lmxrd/woodmouse/commit/7a903c360b47330b308437a0f164a2640f36428a))
* themes (palettes, accent colour, workspace and personal) ([aa879bf](https://github.com/lmxrd/woodmouse/commit/aa879bf27bdc02b06f0dcf4bb03442c80c5fd56a))
* wiki pages, block editor, conflict checks and link pickers ([c0dee90](https://github.com/lmxrd/woodmouse/commit/c0dee90c3be3eb53507528fc8338efa1c9dab45b))


### Bug Fixes

* adapt to argon2 0.6 and sha2 0.11 APIs ([6c37caa](https://github.com/lmxrd/woodmouse/commit/6c37caa06924153cfedebdb98e676a5c60610cc7))
* **build:** decouple spec generation from the embedded frontend ([d1c0c5c](https://github.com/lmxrd/woodmouse/commit/d1c0c5c3d7ca96aa3129749b9202725a4c2235e9))
* fixed loose ends from refactor ([d4ce528](https://github.com/lmxrd/woodmouse/commit/d4ce5284e198eff449762c25a3722ecc5e56305e))
* pin typescript 6 for the openapi-ts generator, in and out of the image ([c0b2693](https://github.com/lmxrd/woodmouse/commit/c0b26937070382e7e42114508185cd71dd5d9dae))
