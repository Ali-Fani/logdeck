# Changelog

All notable changes to LogDeck are documented here.

## [0.13.0](https://github.com/Ali-Fani/logdeck/compare/v0.12.0...v0.13.0) (2026-12-10)


### Features

* add API access tokens for external tools and CLI ([cc09b1c](https://github.com/Ali-Fani/logdeck/commit/cc09b1cbb0cde1806de6e7d85864e2ec26f1a1b6))
* add compose stack start/stop/restart actions ([bd5db6f](https://github.com/Ali-Fani/logdeck/commit/bd5db6f8e73f66d68422250deb2eab08ff83f8cb))
* add Podman support ([9e09065](https://github.com/Ali-Fani/logdeck/commit/9e09065ed342f9a01e559b4cdf60707185faf2db))
* add read-only images, volumes, and networks views ([78059f3](https://github.com/Ali-Fani/logdeck/commit/78059f35da412b88847b2c9348de6fdd45b563d6))
* add read-only scope for API tokens ([bb6f507](https://github.com/Ali-Fani/logdeck/commit/bb6f50701a3ecad23acd3abeeae724ec37b3b30d))
* add resource-limit and restart-policy editing for containers ([b57b747](https://github.com/Ali-Fani/logdeck/commit/b57b747e26582876fe6e11192859637fe314114e))
* add router-level error boundary ([9f82327](https://github.com/Ali-Fani/logdeck/commit/9f82327f31016f85410e7f67947ae8cca51575b1))
* aggregated multi-container log view for compose stacks ([bb1a28d](https://github.com/Ali-Fani/logdeck/commit/bb1a28d02c2d8d477587c7a4044ea0ad54579acd))
* aggregated multi-container log view for compose stacks ([854d7be](https://github.com/Ali-Fani/logdeck/commit/854d7be203850baae3658dffdbb7f1a784f38a42))
* alert when a container becomes unhealthy ([0125efa](https://github.com/Ali-Fani/logdeck/commit/0125efac8a1b58f1a30d66d1fe203c2be9cce9d7))
* alerting (event rules, log rules, webhook, history) ([a0e92dd](https://github.com/Ali-Fani/logdeck/commit/a0e92dd6bd44a81b0ea358de051c542064696ce5))
* **alerts:** add container health as an event alert trigger ([2761064](https://github.com/Ali-Fani/logdeck/commit/276106498094d631269040e8c9f44c7d1cd828dc))
* **alerts:** add ntfy, Gotify, and Telegram notification channels ([4090c8a](https://github.com/Ali-Fani/logdeck/commit/4090c8a8dd5d6ce4aaf9378af36eaaa3b2adbbcf))
* **alerts:** add Slack, Discord, email, PagerDuty and Opsgenie channels ([974634a](https://github.com/Ali-Fani/logdeck/commit/974634aad84261303e72b3d0faaa5f9d59f87f4b))
* **alerts:** add Slack, Discord, email, PagerDuty and Opsgenie channels ([8b25c41](https://github.com/Ali-Fani/logdeck/commit/8b25c4174ee3045e5260b5bda3db55b9e93d5ce8))
* **alerts:** alert on sustained CPU/memory use and restart loops ([0be9558](https://github.com/Ali-Fani/logdeck/commit/0be955899caadd67fdefa6529415679b5ca9075e))
* **alerts:** alert on sustained CPU/memory use and restart loops ([020d884](https://github.com/Ali-Fani/logdeck/commit/020d88408c65a0a1f8f9ac0b09ee425525b3c78a))
* **alerts:** implement the alerting engine behind the skeleton API ([e9a408a](https://github.com/Ali-Fani/logdeck/commit/e9a408a7c7a434eb37b1157273add604f61fbc1c))
* **alerts:** silence alerts and schedule maintenance windows ([134c5f1](https://github.com/Ali-Fani/logdeck/commit/134c5f1a0ceb25daeebd17fca27525873d8bae75))
* **alerts:** silence alerts and schedule maintenance windows ([aecac1f](https://github.com/Ali-Fani/logdeck/commit/aecac1fce293707136442a6c5bc6025bafa747c5))
* API access tokens ([34ae769](https://github.com/Ali-Fani/logdeck/commit/34ae769ce0ba5a2422a98f40e56f03ad13895c28))
* **api:** add HTTP query API for stored logs ([e85585a](https://github.com/Ali-Fani/logdeck/commit/e85585ae3b2a9d96f9e6f254f9417e717d8bffa4))
* **api:** implement alerting HTTP handlers ([5d7a659](https://github.com/Ali-Fani/logdeck/commit/5d7a6598100e7d74029b9159f8620fed114984a6))
* **audit:** name the silence and image update actions ([14b4b55](https://github.com/Ali-Fani/logdeck/commit/14b4b55c8281e548e02d8f3c1977f580f2760787))
* **audit:** record container and settings changes in an audit log ([24a07d2](https://github.com/Ali-Fani/logdeck/commit/24a07d222c6cc2096d2fbb925656cb2af065c6ea))
* **audit:** record container and settings changes in an audit log ([96827d4](https://github.com/Ali-Fani/logdeck/commit/96827d4b1a150fc3535f8ab1df54440b4dfef909))
* **auth:** add multiple users with roles and OIDC sign-in ([e65ff98](https://github.com/Ali-Fani/logdeck/commit/e65ff9864c5a425a94be9f06f82253ae28a165af))
* **auth:** add multiple users with roles and OIDC sign-in ([c65a39c](https://github.com/Ali-Fani/logdeck/commit/c65a39c86be7c568bcb90e0980dd95a6452974c0))
* **backup:** add backup and restore to Settings ([5e8853c](https://github.com/Ali-Fani/logdeck/commit/5e8853c24e15c7151607abe25dd1d29e25240123))
* **backup:** add backup and restore to Settings ([0f0b5ff](https://github.com/Ali-Fani/logdeck/commit/0f0b5ff32e91839c2d526a465c0a957fa05440c2))
* **cli:** add logdeck alerts command ([09f3b18](https://github.com/Ali-Fani/logdeck/commit/09f3b186e5ae02d7a81008d33d19deaf24e849a8))
* **cli:** add logdeck command-line client ([258f7d8](https://github.com/Ali-Fani/logdeck/commit/258f7d875619bc7f50fa38801d8ea5b94762eddc))
* **cli:** add logdeck mcp subcommand (read-first MCP server over stdio) ([d668413](https://github.com/Ali-Fani/logdeck/commit/d668413ba890f9a0a0cbcdbf04f39b6bd776eadb))
* **cli:** add persistent contexts with login and logout ([45555ae](https://github.com/Ali-Fani/logdeck/commit/45555aefbf38d565701433255a0178cb7ec2639f))
* **cli:** page through the audit log with --offset ([b85d5fd](https://github.com/Ali-Fani/logdeck/commit/b85d5fd4285ecf95d2cf15d588dd8c99437f3f2c))
* **cli:** version flag, release workflow, and curl installer ([f368db8](https://github.com/Ali-Fani/logdeck/commit/f368db8dc58a7fcb0460245171019d5882eb3a00))
* compose stack start/stop/restart actions ([b2c9489](https://github.com/Ali-Fani/logdeck/commit/b2c948965ade0b4d6d66f71cbc947c91a66fa417))
* container health status in the UI ([1708bb0](https://github.com/Ali-Fani/logdeck/commit/1708bb003febfff8f321c35db58355793c0ce989))
* **containers:** say which platform recreates a managed container ([59e8bba](https://github.com/Ali-Fani/logdeck/commit/59e8bba34d4f60fe033c6f902ab94d57ad24c17c))
* **containers:** say which platform recreates a managed container ([0d8ec38](https://github.com/Ali-Fani/logdeck/commit/0d8ec383df85ec32a6cf2c0516e00be0d9b82362))
* **dashboard:** collapsible project groups ([4b8216b](https://github.com/Ali-Fani/logdeck/commit/4b8216b2af0385bd80a373884e1df91536e13998))
* **dashboard:** history toggle in the logs sheet ([e3df945](https://github.com/Ali-Fani/logdeck/commit/e3df945cbd72a9b734bc6554fb8d5d9b377b9b29))
* **dashboard:** history toggle in the logs sheet ([72d8256](https://github.com/Ali-Fani/logdeck/commit/72d825605065f97a1d658c3bedc2bae305fe1098))
* **dashboard:** logs sheet reuses the detail page header and panels ([926c50e](https://github.com/Ali-Fani/logdeck/commit/926c50ef16dbb6838c23db6c2ae40aa30371327c))
* **dashboard:** logs sheet reuses the detail page header and panels ([d003a0c](https://github.com/Ali-Fani/logdeck/commit/d003a0c5ecab0cbfd7cc24f5bce00af6fafcbc6b))
* **dashboard:** redesign the containers page ([c958ec3](https://github.com/Ali-Fani/logdeck/commit/c958ec3bb8d04be71db803a85be7a2ffc4ca7622))
* **dashboard:** redesign the containers page ([6d92db0](https://github.com/Ali-Fani/logdeck/commit/6d92db0373cd57507fbe1c572927ffba4f2d76c9))
* **dashboard:** redesign the containers page ([8878bd7](https://github.com/Ali-Fani/logdeck/commit/8878bd7ebc4cb2a7c7a5f699461c40521d2cc2c6))
* **dashboard:** show memory as a meter against its limit ([df41acc](https://github.com/Ali-Fani/logdeck/commit/df41acc84af5e3d0766782e170cbcab6a47ac630))
* **dashboard:** sortable columns, host column, collapsible groups ([8d6567e](https://github.com/Ali-Fani/logdeck/commit/8d6567ea0879bcae6cd014e133f705092606739d))
* **dashboard:** sortable columns, host column, column toggles ([2fa9460](https://github.com/Ali-Fani/logdeck/commit/2fa94603df9aa20a545be6a9f2050c9b1fc9af7c))
* **detail:** build the panels from the inspect payload ([0970e64](https://github.com/Ali-Fani/logdeck/commit/0970e64971e1a03c0e72b20640b2de07632ec812))
* **detail:** edit env in place, surface header actions ([6cfe2b3](https://github.com/Ali-Fani/logdeck/commit/6cfe2b3f5b1549b692c4716e2999338dac194d65))
* **detail:** read memory against its limit ([1df4f7c](https://github.com/Ali-Fani/logdeck/commit/1df4f7cb6b474c6dfe1535cdc72caa98c8e33248))
* **detail:** rebuild the container detail page ([1ddd91b](https://github.com/Ali-Fani/logdeck/commit/1ddd91b3b74d0309c9bb8dfafc0925aec76c139f))
* **detail:** rebuild the container detail page ([77ffb19](https://github.com/Ali-Fani/logdeck/commit/77ffb194b75b5c6b2962c78aa1f6d35ecea0b2f5))
* **docs:** bring the interactive demo to parity with the app ([52fa287](https://github.com/Ali-Fani/logdeck/commit/52fa28768c3d536bf475f73c4987e7b4404b8cc2))
* **docs:** rebuild docs on markdown for SEO and agents ([37931ee](https://github.com/Ali-Fani/logdeck/commit/37931ee808ae7b7a77a6ec536abe17757618385a))
* **docs:** rebuild docs on markdown for SEO and agents ([b76a868](https://github.com/Ali-Fani/logdeck/commit/b76a86845c085cf4c059ca0d70e77e74408ac8ab))
* **docs:** rebuild the landing page with a live demo hero ([ba0e1fb](https://github.com/Ali-Fani/logdeck/commit/ba0e1fb79132715bbfa25b7ac07fa2fc238bb57b))
* **docs:** render the live demo dashboard in the landing hero ([9ab2a10](https://github.com/Ali-Fani/logdeck/commit/9ab2a10bf52501ff2b0b9b481808706dba0c7285))
* **dokploy:** edit saved environments for Dokploy deployments ([b833ab2](https://github.com/Ali-Fani/logdeck/commit/b833ab2154af5f555b7e2ab3ee77868faa1aa9ab))
* **dokploy:** edit saved environments for Dokploy deployments ([30b8060](https://github.com/Ali-Fani/logdeck/commit/30b80604bdc81593d25ad239a9017683e97c887e)), closes [#165](https://github.com/Ali-Fani/logdeck/issues/165)
* **dokploy:** follow deployments through Swarm's rollout ([6f58d3c](https://github.com/Ali-Fani/logdeck/commit/6f58d3c0bc23019b448535079de66ff89544e678))
* **dokploy:** follow deployments through Swarm's rollout ([049be0c](https://github.com/Ali-Fani/logdeck/commit/049be0c48b5924b266e21913ced73b7900b7b8e1))
* **env:** show what is not deployed yet and confirm saves ([7febb37](https://github.com/Ali-Fani/logdeck/commit/7febb37ace4df10d7c3b170207f5c49efe49207c))
* **env:** show what is not deployed yet and confirm saves ([610d30e](https://github.com/Ali-Fani/logdeck/commit/610d30ead8afecb23899e7162c28fc3a4c6c9562))
* **exec:** non-interactive run endpoint; MCP run_command uses it ([96f3b3b](https://github.com/Ali-Fani/logdeck/commit/96f3b3bd5eae5d963851ab53700dc7b4a2a21178))
* **frontend:** add Alerts section to settings page ([fed30ad](https://github.com/Ali-Fani/logdeck/commit/fed30ad9dcadf71923c5d0d48c5bcd79c2659821))
* **frontend:** add Jalali calendar option with dual date pickers ([09cd274](https://github.com/Ali-Fani/logdeck/commit/09cd2749a1a09bf689f631590ebd3fdbf5b07f80))
* **frontend:** add stats history sparklines to containers table and system card ([226c389](https://github.com/Ali-Fani/logdeck/commit/226c389e8d26a9690c9c533eb99359f9e2d34456))
* **frontend:** group podman-compose projects in compose view ([0f8f97b](https://github.com/Ali-Fani/logdeck/commit/0f8f97bd75797a1a11ef1d7db90debe79ae8bf40))
* **frontend:** manage stored log history from the UI ([01c332a](https://github.com/Ali-Fani/logdeck/commit/01c332a260c8f03848359080fd8638259eb9f47c))
* **frontend:** smooth sparklines with curves, area fill, and draw-in ([2ef1555](https://github.com/Ali-Fani/logdeck/commit/2ef155583559810b2b51be4405b99c2a6637a7c4))
* **frontend:** suppress shift-click text selection and add shortcut help overlay ([ae0b10c](https://github.com/Ali-Fani/logdeck/commit/ae0b10c55e544c9cf392d7bc33fa452884f1c0cf))
* **frontend:** surface removed containers with stored logs on the dashboard ([c5708e5](https://github.com/Ali-Fani/logdeck/commit/c5708e5c0a8ccb61d7d55d727f856bdcc01e1e26))
* **health:** show collection health and alert when collection fails ([640da63](https://github.com/Ali-Fani/logdeck/commit/640da63b95248a26b2e1cc847887d6fa24d0198f))
* **health:** show collection health and alert when collection fails ([a74fd2d](https://github.com/Ali-Fani/logdeck/commit/a74fd2d6b8a77873a7b40d07a57f9a1dbca409c5))
* **history:** add a delete-all for stored logs ([3f36964](https://github.com/Ali-Fani/logdeck/commit/3f3696476877cee86ce5b60ea82510cbb776f660))
* **history:** page and search stored containers server-side ([03ac0fc](https://github.com/Ali-Fani/logdeck/commit/03ac0fc80814aa05bb641fb0ccad850c00440875))
* **history:** search stored logs across containers and stacks ([fad7415](https://github.com/Ali-Fani/logdeck/commit/fad7415d225268ce82a86e35d82dd6c4633de368))
* **history:** search stored logs across containers and stacks ([2234c1f](https://github.com/Ali-Fani/logdeck/commit/2234c1f677543ac2aef4b5e4c14f05ed9bafc3a7))
* **history:** server-side paging and delete-all for stored logs ([1dbb9d5](https://github.com/Ali-Fani/logdeck/commit/1dbb9d5062bcb325bcbc44f65057ce461ca86ac0))
* **images:** show image updates and update containers from LogDeck ([6938a29](https://github.com/Ali-Fani/logdeck/commit/6938a295fb1e2f7848b014d1b22c502314c10748))
* **images:** show image updates and update containers from LogDeck ([7033361](https://github.com/Ali-Fani/logdeck/commit/7033361c9331c1e9bd1cc54fc0280c70aa0d3c68))
* log persistence and historical search ([02f874d](https://github.com/Ali-Fani/logdeck/commit/02f874d007b41fecfcc773220b7f77e14a5dad2d))
* logdeck CLI ([2da1abf](https://github.com/Ali-Fani/logdeck/commit/2da1abf322bc5dfce397dd1cf00e6f69fa6292a2))
* logdeck mcp server (read-first, over stdio) ([388239d](https://github.com/Ali-Fani/logdeck/commit/388239de03607fef13c6ffa37764c33d99674cfe))
* **logs:** add History mode to the container log viewer ([d120462](https://github.com/Ali-Fani/logdeck/commit/d1204626385242663c64891b2c7f3e1ace0cc3bf))
* **logs:** filter structured log lines by field ([91de0b8](https://github.com/Ali-Fani/logdeck/commit/91de0b83bd475819270bb3d08fda68ff863f7ea4))
* **logs:** fullscreen view and adjustable text size ([d1bf596](https://github.com/Ali-Fani/logdeck/commit/d1bf596cd41ba18950c63ce63dfd242784ae921a))
* **logs:** fullscreen view and adjustable text size ([4fa31f8](https://github.com/Ali-Fani/logdeck/commit/4fa31f8632a871fecd5bdafa3909acd57a6aa84d))
* **logs:** search logs by structured fields ([f793cc9](https://github.com/Ali-Fani/logdeck/commit/f793cc937e00c272a7293574da5c0bc7d89f5c99))
* **logstore:** add stored-log purge endpoint and storage stats ([b34e523](https://github.com/Ali-Fani/logdeck/commit/b34e5236b60c9570f9d12b7d96ef6745ffd2e27d))
* **logstore:** compress stored history into sealed blocks ([f9982ab](https://github.com/Ali-Fani/logdeck/commit/f9982abf0edabc5671bfc12f5dfc253c4dcce0ef))
* **logstore:** expire removed containers' logs after 30 days ([c2c565b](https://github.com/Ali-Fani/logdeck/commit/c2c565b5ee55fa514ec02dc4b942fd39df6622d5))
* **logstore:** expire removed containers' logs after 30 days ([5292142](https://github.com/Ali-Fani/logdeck/commit/52921429db1cb91b4c69c83dd80e5b99352d74ad))
* **logstream:** implement the log tailing hub behind the skeleton API ([66ae38d](https://github.com/Ali-Fani/logdeck/commit/66ae38d46efdafe9457ab08c606e9792893f0c59))
* **mcp:** add env and settings tool tiers ([b5d7799](https://github.com/Ali-Fani/logdeck/commit/b5d77996007ccc9c240bfd162fa5d2a9695918e0))
* **mcp:** env + settings tiers, and fix env edits on Podman ([15b83f3](https://github.com/Ali-Fani/logdeck/commit/15b83f3703441603a0b34250bda8770001492ed9))
* native notification channels (ntfy, Gotify, Telegram) ([4706e64](https://github.com/Ali-Fani/logdeck/commit/4706e6456d6dda8af0583c639c207fa55fffce37))
* per-host system stats ([502e871](https://github.com/Ali-Fani/logdeck/commit/502e871e27b66f1f156055b15b651ff69bcabb75))
* **podman:** group Quadlet containers by pod or stack label ([0f5dc70](https://github.com/Ali-Fani/logdeck/commit/0f5dc705ed961d231fab9354e5756d350ccaf65a))
* **podman:** group Quadlet containers by pod or stack label ([b39011d](https://github.com/Ali-Fani/logdeck/commit/b39011dba4399e2c02b47d699d352eb5d263dd70)), closes [#124](https://github.com/Ali-Fani/logdeck/issues/124)
* read-only images, volumes, and networks views ([3e2fa16](https://github.com/Ali-Fani/logdeck/commit/3e2fa163127c4c8077e29c707f568a52e2898407))
* **redaction:** mask secrets in logs before storage and delivery ([7dadebc](https://github.com/Ali-Fani/logdeck/commit/7dadebcbaf3746c09a732993cfbb56deca11bdc1))
* **redaction:** mask secrets in logs before storage and delivery ([4c0b700](https://github.com/Ali-Fani/logdeck/commit/4c0b7009dd0fbc1b93162177c736223083ffd1c1)), closes [#168](https://github.com/Ali-Fani/logdeck/issues/168)
* resource-limit and restart-policy editing ([bb6b3ca](https://github.com/Ali-Fani/logdeck/commit/bb6b3cad6c9074307cb892bca7d1a19361cef238))
* **resources:** save managed-container limits in Coolify and Dokploy ([7298b99](https://github.com/Ali-Fani/logdeck/commit/7298b99b0f0429bed12d5a8dfa696bc4ea33f64a))
* **resources:** save managed-container limits in Coolify and Dokploy ([452c82c](https://github.com/Ali-Fani/logdeck/commit/452c82c6c76bec8d1d2d6c7c2a15d4af74497201))
* scoped read-only API tokens ([ce33e4b](https://github.com/Ali-Fani/logdeck/commit/ce33e4bc50188aa945b2e2f91abe8ecebc3cb9ef))
* **server:** add alerting base primitives ([c9d788a](https://github.com/Ali-Fani/logdeck/commit/c9d788a768d2ad816efd058656041a0e01e5286e))
* **server:** add per-host system stats endpoint and dashboard cards ([cc02a76](https://github.com/Ali-Fani/logdeck/commit/cc02a762c62809d9f4e4091a321289bc61405caf))
* **server:** add public GET /api/v1/auth/config endpoint ([7579054](https://github.com/Ali-Fani/logdeck/commit/7579054b8bdfb4a093977fbe99b27740d3281eca))
* **server:** audit exec terminal sessions with structured logs ([5a7d2b8](https://github.com/Ali-Fani/logdeck/commit/5a7d2b8772b00b3f96e37fefec460020d7a147b5))
* **server:** auto-detect local Docker or Podman socket ([4174e91](https://github.com/Ali-Fani/logdeck/commit/4174e912073aacba0bcd5b2fd533b881d87a82b8))
* **server:** persist container logs in a local SQLite store ([eb5c513](https://github.com/Ali-Fani/logdeck/commit/eb5c513d5329a7d8754af514499b644e8f0a3b62))
* **server:** PPROF_ADDR exposes Go runtime profiles ([dc4ff28](https://github.com/Ali-Fani/logdeck/commit/dc4ff28c804bc6ace668acd44e0ee3d373b73acd))
* **server:** warn at startup when the data directory is ephemeral ([37d97c4](https://github.com/Ali-Fani/logdeck/commit/37d97c4f9709e5dbf8c9a8e28af46a6b6b51b7f1))
* **settings:** filter stored containers, delete all removed at once ([23d3239](https://github.com/Ali-Fani/logdeck/commit/23d32399fc56b95f78e21f482d6932ee5597b9a8))
* **settings:** filter stored containers, delete all removed at once ([999370b](https://github.com/Ali-Fani/logdeck/commit/999370bf241cf50498fdfccbc926fa23368e058b))
* **settings:** make log retention caps editable from the UI ([7c1e646](https://github.com/Ali-Fani/logdeck/commit/7c1e6463dac01f4ed4c51f38da150397d29bcad7))
* **settings:** match the dashboard's layout and paginate stored logs ([38993ca](https://github.com/Ali-Fani/logdeck/commit/38993ca220c75b7a632a968978924b0d10f645b4))
* **settings:** match the dashboard's layout and paginate stored logs ([9327cf2](https://github.com/Ali-Fani/logdeck/commit/9327cf27510f706209958c482dfc2854781e7878))
* **settings:** redesign alert rule creation as a guided dialog ([3e2c66a](https://github.com/Ali-Fani/logdeck/commit/3e2c66abddbc73a8d20bdaffb6e46e3fed5a3778))
* **settings:** replace alert-rule target disclosures with multi-select comboboxes ([cad1aab](https://github.com/Ali-Fani/logdeck/commit/cad1aab2d11534ca6cda81219de92e61a00320cf))
* **settings:** report engine name in host connection test ([64713b1](https://github.com/Ali-Fani/logdeck/commit/64713b1404e46031c9cc94944c2aea8c0befdcf3))
* **settings:** truncate host values and make retention caps editable ([397c896](https://github.com/Ali-Fani/logdeck/commit/397c896d644a530bc9c7bad8daa44833b7485ace))
* stats history sparklines and instantaneous CPU ([9b7615a](https://github.com/Ali-Fani/logdeck/commit/9b7615aed923051181902bea0c2ca022f58951b0))
* stream Docker container events for push-based UI updates ([a50de5e](https://github.com/Ali-Fani/logdeck/commit/a50de5e173d0654d129252a2042de519f03c2008))
* surface container health status in the containers UI ([076caf2](https://github.com/Ali-Fani/logdeck/commit/076caf210c63abafedfff7ce38000b540d1f5939))
* URL-persisted log view state and time-range filtering ([4be519d](https://github.com/Ali-Fani/logdeck/commit/4be519d3e89342bfed019097d8215bc541dc4c71))


### Bug Fixes

* **alerts:** address review feedback on notification channels ([7c75266](https://github.com/Ali-Fani/logdeck/commit/7c7526677907e6074cb11d033262c5bf323567d4))
* **alerts:** apply review findings to alerts settings UI ([deecc78](https://github.com/Ali-Fani/logdeck/commit/deecc78cf095a34db347aa568391961b6b94a3c8))
* **alerts:** apply review fixes to the integrated alerting feature ([206387c](https://github.com/Ali-Fani/logdeck/commit/206387c2d676784716c156cd02533d9c05065745))
* **alerts:** check the decode error in the webhook test server ([e9ec622](https://github.com/Ali-Fani/logdeck/commit/e9ec622bd476861184135c47239aa12f64749b67))
* **alerts:** don't fire died alerts on stops and restarts ([9480a2e](https://github.com/Ali-Fani/logdeck/commit/9480a2e0ff963a63acab5b5b9dea8242f269e94b))
* **alerts:** resolve Podman health state via container inspect ([6d42374](https://github.com/Ali-Fani/logdeck/commit/6d42374d7fbb968f06dd80804b8d7a153d0b6da1))
* **alerts:** use the existing alert triangle icon ([9af28fb](https://github.com/Ali-Fani/logdeck/commit/9af28fbd50dcf100674eb38fd51ad185589b9607))
* **alerts:** widen the maintenance window start time input ([15143b3](https://github.com/Ali-Fani/logdeck/commit/15143b39b6c25ba29c210f723d9bd03997db6b4a))
* **alerts:** widen the resource rule metric select ([c6a7fff](https://github.com/Ali-Fani/logdeck/commit/c6a7fff7cbb6a70e738e2ce82a8fd13798a5315c))
* **alerts:** wrap long rule targets and triggers instead of scrolling ([d9eda42](https://github.com/Ali-Fani/logdeck/commit/d9eda42f78a10231eb555ede5c5ccd77d66ba9b9))
* **api:** bound the login body and the hostname lookup ([8a3b91a](https://github.com/Ali-Fani/logdeck/commit/8a3b91a1d0e04d7566aa5ce31e44f270bb4a9db9))
* **api:** deny read-scoped tokens access to the alert routes ([c8d6e86](https://github.com/Ali-Fani/logdeck/commit/c8d6e860ba003a09287a4536bea297e0417b473b))
* **api:** hide container env from read tokens ([07c880f](https://github.com/Ali-Fani/logdeck/commit/07c880faf470e904a0c90744acfae72262904fb8))
* **api:** reopen the events stream after a host change ([1a860a8](https://github.com/Ali-Fani/logdeck/commit/1a860a8caee226e6637cb6dba93f6dd1c25a95b7))
* **audit:** clamp the page only on fresh results ([498993c](https://github.com/Ali-Fani/logdeck/commit/498993cd26055f9a0c787466e6be2dc531a9b384))
* **audit:** drop the every-change claim from the settings copy ([d9e24e5](https://github.com/Ali-Fani/logdeck/commit/d9e24e50aad569d76e239a12fb43242bb9206ba8))
* **audit:** keep entries across oversized and unterminated lines ([57d0861](https://github.com/Ali-Fani/logdeck/commit/57d0861f7d1553af52377714de2bb5c143d31ec8))
* **audit:** return to a valid page when the results shrink ([bf5cf73](https://github.com/Ali-Fani/logdeck/commit/bf5cf73c065ade61fbaad5bf58ee954cc992b9cd))
* **audit:** shorten filter placeholders so they fit ([33ca8d3](https://github.com/Ali-Fani/logdeck/commit/33ca8d39e1cf312f5d4dfe090a54c685a688fe69))
* **audit:** start a new line after a failed write ([439512c](https://github.com/Ali-Fani/logdeck/commit/439512c4c2dd0fbd18fbe8834587a99e8206cbdd))
* **auth:** clear cached data on logout ([b4a47ad](https://github.com/Ali-Fani/logdeck/commit/b4a47ad34ba4b61202b3220fb710cc4656cd4ece))
* **auth:** keep a legacy admin in the config so a rollback still requires login ([be3565d](https://github.com/Ali-Fani/logdeck/commit/be3565d64394f600aaa29dcc202ff26f6c078f98))
* **auth:** keep env auth closed to the file's old admin and bind SSO tokens to the tab ([2f1ea31](https://github.com/Ali-Fani/logdeck/commit/2f1ea31cc89f81bcc680bdf02f6d21ab7378c85b))
* **auth:** name user changes in the audit log and disable actions for read-only users ([1414899](https://github.com/Ali-Fani/logdeck/commit/14148992709f340a6da11bbe683877ab51cfef38))
* **auth:** reject backslashes in the login redirect ([02e3a14](https://github.com/Ali-Fani/logdeck/commit/02e3a145bf54bc7d9dbc0a9119ddbb43e29cf3ac))
* **auth:** return to the same page after signing in ([7220fdd](https://github.com/Ali-Fani/logdeck/commit/7220fdd3ad326a01bbcb1ed0fc35ae3e8f99a277))
* **auth:** sign out sessions when the password changes ([25e9294](https://github.com/Ali-Fani/logdeck/commit/25e9294eb75250818cc266a61b9e1e239f9368f6))
* **auth:** validate env bcrypt hash at startup and fix hash instructions ([92ea918](https://github.com/Ali-Fani/logdeck/commit/92ea918f24c5e32216f48f8f8992508e7cacc811))
* backend bugs from the review pass ([4723138](https://github.com/Ali-Fani/logdeck/commit/472313844b777f9d8d914e620fb63bcb91fbf320))
* **blog:** restore the share image on the blog pages ([f881514](https://github.com/Ali-Fani/logdeck/commit/f8815142508ef49b9baabc3adf006bccf37df2c6))
* **blog:** restore the share image on the blog pages ([e9cd4dd](https://github.com/Ali-Fani/logdeck/commit/e9cd4dd2ebde443b00ef7538f8feaa1e6f879e5e))
* **blog:** satisfy oxlint in the figure components ([5e964dc](https://github.com/Ali-Fani/logdeck/commit/5e964dc29344ddc037feb26b8c1850327f037978))
* bugs surfaced by the quality pass ([a33ce6c](https://github.com/Ali-Fani/logdeck/commit/a33ce6c5d5b7eb5cb30dead07ea3a22c67261da1))
* **cli:** polish output UX surfaced during quality pass ([20fdd1f](https://github.com/Ali-Fani/logdeck/commit/20fdd1f81bc7389a6ecedf6065f43ece7eb1b4b1))
* **cli:** rename channel flags to avoid clashing with global --url/--token ([b8f1b16](https://github.com/Ali-Fani/logdeck/commit/b8f1b165333d9cdddb7017eac288f29a94834581))
* **cli:** suppressed is a count, not a boolean ([1cddd04](https://github.com/Ali-Fani/logdeck/commit/1cddd047e89dd40e0e09997f431b4d45b8698932))
* consolidate auth detection, fail closed, and close security gaps ([5b7aff5](https://github.com/Ali-Fani/logdeck/commit/5b7aff5f4a193bff7029bfbbda7ddc3706c6e6c2))
* **containers:** only say not found after the store answers ([7ab4b2f](https://github.com/Ali-Fani/logdeck/commit/7ab4b2f3e12b80cdb65ab8e8a1ed41e90347ba81))
* **containers:** say when a container can't be found ([55b12aa](https://github.com/Ali-Fani/logdeck/commit/55b12aac6509b3ed4dad6c5e661bf1a8123520ce))
* **coolify:** preserve secrets when replacements are cleared ([84ee55c](https://github.com/Ali-Fani/logdeck/commit/84ee55c9fd781bc13e6fd895bc7977b1df5e9315))
* **coolify:** save environment changes before deploying ([474470b](https://github.com/Ali-Fani/logdeck/commit/474470bc2b50a37f0bb8996d6c32f8949d49fed6))
* **coolify:** save environment changes before deploying ([24178a8](https://github.com/Ali-Fani/logdeck/commit/24178a8b86a17560c516f472141a141b8a6b41f9)), closes [#164](https://github.com/Ali-Fani/logdeck/issues/164)
* **dashboard:** keep the logs sheet in sync with the container ([e0dc5ea](https://github.com/Ali-Fani/logdeck/commit/e0dc5ea57d8571d5d2387bf3d8bcf2ca410f027f))
* **dashboard:** open on running containers by default ([863ce18](https://github.com/Ali-Fani/logdeck/commit/863ce182c04b9b5b7570d853271a1078e928aba0))
* **dashboard:** survive blocked or full localStorage ([036e2a7](https://github.com/Ali-Fani/logdeck/commit/036e2a77c73633563dac811252b73e6790002a62))
* **detail:** open the container on the host that was clicked ([73caa51](https://github.com/Ali-Fani/logdeck/commit/73caa5108847a359423fb5a67c4b55355123d489))
* DOCKER_HOST overriding configured hosts, and settings toggle layout ([f03f0ff](https://github.com/Ali-Fani/logdeck/commit/f03f0ff2472327a82b17d8359d197c506733f4f4))
* **docker:** drop conflicting NanoCPUs when recreating for an env edit ([7ee944c](https://github.com/Ali-Fani/logdeck/commit/7ee944c9083ae812e8b374d20f3abd15f22d9a72))
* **docker:** forget the stop mark when a stop fails ([dc17d30](https://github.com/Ali-Fani/logdeck/commit/dc17d30ffc4df9adc4b62e3024c237a742271088))
* **docker:** keep anonymous volumes when editing env ([fbabb25](https://github.com/Ali-Fani/logdeck/commit/fbabb25b3c28ea8df6a9ab3e73e4c5361914d4e8))
* **docker:** multiplex SSH hosts over one connection ([d9ca8cb](https://github.com/Ali-Fani/logdeck/commit/d9ca8cb956c8f7940580484a2e229255e49e2b3b))
* **docker:** serialize SSH handshakes per host ([b05c28c](https://github.com/Ali-Fani/logdeck/commit/b05c28c8f895c00e258b63358ff11e81d11b94c9))
* **docker:** stop DOCKER_HOST from overriding configured hosts, and correct the sample config ([b0219d4](https://github.com/Ali-Fani/logdeck/commit/b0219d4cd5e4c3f07a23977d39bb2bcea32cc50e))
* **docker:** stop waiting on hosts that don't answer ([4662b05](https://github.com/Ali-Fani/logdeck/commit/4662b055bcf46192ddc987b937ad425637150be8))
* **docs:** satisfy oxlint and oxfmt ([91e454c](https://github.com/Ali-Fani/logdeck/commit/91e454c173c3f8d12a91ff807ff4646cbbbdc704))
* **docs:** suppress biome XSS rule for static JSON-LD script ([4e42871](https://github.com/Ali-Fani/logdeck/commit/4e4287139e422b408369188c60234b7896a3b2f6))
* **docs:** warn about open ports and plain TCP hosts ([fd4fffe](https://github.com/Ali-Fani/logdeck/commit/fd4fffe139d356befb85512181baae5a5a57542f))
* **dokploy:** check hosts side by side, keep earlier confirmations ([b0da365](https://github.com/Ali-Fani/logdeck/commit/b0da365a7d698c42baf2cd70087dabf74b32fc30))
* **dokploy:** open the dashboard, not /api, from the env panel ([5d6b1a0](https://github.com/Ali-Fani/logdeck/commit/5d6b1a0cb9d72f6f3eba8bd610718929947960f0))
* **dokploy:** recognize Dokploy's Swarm services ([c3503be](https://github.com/Ali-Fani/logdeck/commit/c3503bee607d0db8f5a2cef6b4c26ba330b81aa2))
* **dokploy:** recognize Dokploy's Swarm services ([1ac28f3](https://github.com/Ali-Fani/logdeck/commit/1ac28f35bca3fe0de5e2e01a7fc2134466011cfb))
* **dokploy:** use status constants and lowercase client errors ([f6ee33b](https://github.com/Ali-Fani/logdeck/commit/f6ee33bb8f7625f6a14dc8c3bed1f3f57e178397))
* **env:** show remove on any touch screen ([f5a2e51](https://github.com/Ali-Fani/logdeck/commit/f5a2e51d682c61f07001e2abc04e4624ff8a1492))
* exclude never-displayed drops from the pin-shift counter ([c9e4de2](https://github.com/Ali-Fani/logdeck/commit/c9e4de279459b943ae219cb2c70bc4bc75c4f8f6))
* **exec:** report truncated output and the real exit code ([77387dd](https://github.com/Ali-Fani/logdeck/commit/77387dd84ad80a960ee7284b5243e42892e8d944))
* frontend bugs from the review pass ([79cd8c7](https://github.com/Ali-Fani/logdeck/commit/79cd8c7f8638340215bafbf55dc5d35d2f010200))
* **frontend:** auto-reconnect dead log streams and skip heartbeats ([129bb19](https://github.com/Ali-Fani/logdeck/commit/129bb19af3f32954af510d6c362c73e6acb33c51))
* **frontend:** auto-scale sparklines to the data range ([2bf3610](https://github.com/Ali-Fani/logdeck/commit/2bf3610a8a925d496b91f9c863c2e080c42b2c8e))
* **frontend:** guard masked Coolify token when renaming a host ([303c862](https://github.com/Ali-Fani/logdeck/commit/303c8622b9d95365c38afeeacbde1632cd404a42))
* **frontend:** keep container states live on dashboard and detail pages ([95bf7a1](https://github.com/Ali-Fani/logdeck/commit/95bf7a1210575dafb24f2b98254ba88ed3f7442f))
* **frontend:** keep dashboard state on back-nav and persist stats history ([11cfb14](https://github.com/Ali-Fani/logdeck/commit/11cfb14daed0d383afc8983ef4a8a105c79113e4))
* **frontend:** keep the session on server errors, show env errors ([6f8dc64](https://github.com/Ali-Fani/logdeck/commit/6f8dc64d154da9e7e704d4d4c36f5133e8580906))
* **frontend:** label icon buttons, keep loaded data on refetch errors ([66963a3](https://github.com/Ali-Fani/logdeck/commit/66963a381e380f5f153af043adae139bbd2687e4))
* **frontend:** poll containers while event stream is disconnected ([67ed360](https://github.com/Ali-Fani/logdeck/commit/67ed360a5b7b4b07d6749bbe7922ee856ea05fae)), closes [#61](https://github.com/Ali-Fani/logdeck/issues/61)
* **frontend:** run the unit tests again, and in CI ([d7bb912](https://github.com/Ali-Fani/logdeck/commit/d7bb9122be056102966877d6c259f37f55a6e0ca))
* **frontend:** run the unit tests again, and in CI ([8e6efbc](https://github.com/Ali-Fani/logdeck/commit/8e6efbcb727f420c9a795faa701b5687909badcd))
* **frontend:** send real host name when testing a Docker host ([6b24269](https://github.com/Ali-Fani/logdeck/commit/6b242691531afeb64ea4b7346bec4ca85cd2a8c1))
* **frontend:** show engine status as uptime, not container age ([69dc297](https://github.com/Ali-Fani/logdeck/commit/69dc297cddd1794cc233a9258613f686e3507a32))
* **frontend:** surface backend message in host error toast ([168def8](https://github.com/Ali-Fani/logdeck/commit/168def8fd12fb1c14daa46b54a5177f80dd372c5))
* **frontend:** track pending container actions per container ([5c234db](https://github.com/Ali-Fani/logdeck/commit/5c234db1ce783f8fcf704d15e77cfeb1930b4e4c))
* harden read-scope token enforcement per review ([82c0d04](https://github.com/Ali-Fani/logdeck/commit/82c0d0447d49862cde7ab675b33e3242722d7cfb))
* **install:** verify the download against checksums.txt ([2bf5e7c](https://github.com/Ali-Fani/logdeck/commit/2bf5e7c569475f33a9da6589764bc00b1cff8bb2))
* **logs:** arrow keys scroll the page unless the log list has focus ([8f54f46](https://github.com/Ali-Fani/logdeck/commit/8f54f4614c9035532d6c14f9f8a09ac2d00d4fc5))
* **logs:** correct History mode filtering, pagination, and scroll behaviour ([422d44a](https://github.com/Ali-Fani/logdeck/commit/422d44a99894c96549a8b4a2f87a93c64953ba71))
* **logs:** drop log fetches that resolve after a newer one ([7cbddb7](https://github.com/Ali-Fani/logdeck/commit/7cbddb7d3a1dbc90e3e5fff40d3b24e3970e02a3))
* **logs:** fold multi-line events into one row ([0152836](https://github.com/Ali-Fani/logdeck/commit/015283607700fca5658781979d32fae96c161b1e))
* **logs:** fold multi-line events into one row ([941e5e9](https://github.com/Ali-Fani/logdeck/commit/941e5e98d8a0031ca2c851d04ca64781d1905655))
* **logs:** fold Postgres detail lines only within one PID ([aee1a44](https://github.com/Ali-Fani/logdeck/commit/aee1a44ee1eb45c55fb0bab900aa2af418f6b766))
* **logs:** keep focus out of the page behind fullscreen ([97c7013](https://github.com/Ali-Fani/logdeck/commit/97c7013d8c8c6c3ce640b7998f0837db267d8e02))
* **logs:** keep stack traces whole, sharpen level fallback ([c418434](https://github.com/Ali-Fani/logdeck/commit/c418434d776a5853c18c65ef28f97ab3b4483a71))
* **logs:** keep stack traces whole, sharpen level fallback ([d1b0625](https://github.com/Ali-Fani/logdeck/commit/d1b06258be3750bc28b06ccecb7374d46186a26f))
* **logs:** key aggregate folds by container id too ([ff650e1](https://github.com/Ali-Fani/logdeck/commit/ff650e1bfcabe913a642421c688a4a0cdb3b31a3))
* **logs:** read Redis levels, fold Postgres detail lines ([faf19f3](https://github.com/Ali-Fani/logdeck/commit/faf19f380f957917b8742ac4b2c256183b57822d))
* **logs:** read Redis levels, fold Postgres detail lines ([d14c7f4](https://github.com/Ali-Fani/logdeck/commit/d14c7f4c62f3cf969f407b265bd0ca54c2aed773))
* **logs:** read TTY containers' live logs ([a4bb082](https://github.com/Ali-Fani/logdeck/commit/a4bb08222a4081170a67cc9179ff9af52882886f))
* **logs:** refresh moves relative time ranges to now ([4304733](https://github.com/Ali-Fani/logdeck/commit/43047333da51e2c21bd9da0f821a8d76432052c1))
* **logs:** report omitted sources and partial failures in combined logs ([bd92fca](https://github.com/Ali-Fani/logdeck/commit/bd92fcab967d462575e59771f365686b292c737a))
* **logs:** report omitted sources and partial failures in combined logs ([b285f6a](https://github.com/Ali-Fani/logdeck/commit/b285f6ab5b5d83719103a77ef2a7d02cc4a9edcf))
* **logs:** surface history fetch failures and cover history mode in tests ([b9bd113](https://github.com/Ali-Fani/logdeck/commit/b9bd113c414ba7586a86b0bdf69767828591b386))
* **logstore-stress:** measure true ingestion and prove eviction in the test ([1a4327c](https://github.com/Ali-Fani/logdeck/commit/1a4327c0faccf973ab48bf7178aaed90adb0a709))
* **logstore:** address review findings on log persistence ([87a5c3b](https://github.com/Ali-Fani/logdeck/commit/87a5c3b54d0114ef6394bb745b35f0867394f4c3))
* **logstore:** advance both watermarks after a full read ([56217ab](https://github.com/Ali-Fani/logdeck/commit/56217ab65cea1d108956fedabdb90b8ce3b18af9))
* **logstore:** advance both watermarks after a full read ([6d27190](https://github.com/Ali-Fani/logdeck/commit/6d2719023de1aeb1ec9b069bba2fe7a12d8086b1)), closes [#155](https://github.com/Ali-Fani/logdeck/issues/155)
* **logstore:** back off the writer after a failed commit ([92be29b](https://github.com/Ali-Fani/logdeck/commit/92be29b263b0046fe5c922ec1d450057d270b744))
* **logstore:** bound the container listing so an unreachable host cannot stall persistence ([22c3151](https://github.com/Ali-Fani/logdeck/commit/22c3151198ee7beb8394fcaf56bb7d7e76f5cb94))
* **logstore:** close data-integrity holes in log persistence ([b681988](https://github.com/Ali-Fani/logdeck/commit/b681988b68943aaf8b127e260b03c8d73e333e46))
* **logstore:** correct sealed-block reads when timestamps arrive out of order ([75c5f72](https://github.com/Ali-Fani/logdeck/commit/75c5f729689f77067cca889cd6bf73608c188411))
* **logstore:** make retention honest about bytes and order ([4571480](https://github.com/Ali-Fani/logdeck/commit/45714801de0110825bba9dfd481932ad8c44cc63))
* **logstore:** preserve initial backfill boundary ([9ddee3c](https://github.com/Ali-Fani/logdeck/commit/9ddee3c26f4a5e2cdd8c1b83666ae5d166a82bd7))
* **logstore:** preserve initial backfill boundary ([1a6cfc4](https://github.com/Ali-Fani/logdeck/commit/1a6cfc47ce61a2affb4624eb38f23766c6c3dbf5))
* **logstore:** reconcile recovery and live attachment gaps ([02702d7](https://github.com/Ali-Fani/logdeck/commit/02702d72c868e4671c9d06cbdaec7c0d27ff9f21))
* **logstore:** reconcile recovery hints immediately ([b06a1ed](https://github.com/Ali-Fani/logdeck/commit/b06a1ed63c007cdcdb8be65942ee540612d9d636))
* **logstore:** recover live stream gaps ([ec89831](https://github.com/Ali-Fani/logdeck/commit/ec898313afcccc823e81b41c2a919b0f76784fb0))
* **logstore:** recover live stream gaps ([7689d95](https://github.com/Ali-Fani/logdeck/commit/7689d9571dabd772362de4b89c5585cf750f476c))
* **logstore:** route retention through the writer to hold the cap under load ([f2f3c26](https://github.com/Ali-Fani/logdeck/commit/f2f3c264c6f3508c5c4e5e45f944f6816ef038e7))
* **logstore:** serialize writes and reuse batch inserts ([52d1dd7](https://github.com/Ali-Fani/logdeck/commit/52d1dd7fb335c5e5ce783b938b7fc69fd4efeb23))
* **logstore:** serialize writes and reuse batch inserts ([7eeb3ca](https://github.com/Ali-Fani/logdeck/commit/7eeb3ca603e2adac42f79d3d8a84d22570f8bdff))
* **logstream:** stop tails for removed hosts ([1bf24dc](https://github.com/Ali-Fani/logdeck/commit/1bf24dcf728309aff6ddbb277a1896efe639f792))
* **oidc:** tidy the SSO settings form and login spacing ([16d589e](https://github.com/Ali-Fani/logdeck/commit/16d589e735b856cefd84c09c27edd3e711eac940))
* **podman:** address review on Quadlet grouping ([0cb32a6](https://github.com/Ali-Fani/logdeck/commit/0cb32a6801eeb4256d906ac8d360683c81948f70))
* reconcile the live log attachment boundary ([58b3e4b](https://github.com/Ali-Fani/logdeck/commit/58b3e4b2452236ead273318c9b5418a1adbc73b6))
* remove max width constraint from container detail page ([5655621](https://github.com/Ali-Fani/logdeck/commit/5655621c67e7aa590ad821feaafc45eb87819a69))
* resolve oxlint and anti-slop findings ([9114614](https://github.com/Ali-Fani/logdeck/commit/9114614452ee8026b0cad5482d8ff5951bc46318))
* server-side level filtering, stray demo route, polling and dependency cleanup ([32c0288](https://github.com/Ali-Fani/logdeck/commit/32c02883076e5d5a506fce1080a6db160f0cb32e))
* **server:** address PR [#63](https://github.com/Ali-Fani/logdeck/issues/63) review findings ([e3f3386](https://github.com/Ali-Fani/logdeck/commit/e3f3386807f769dbc08024dae6396b88b09d6d8d))
* **server:** apply CPU limits as quota/period for Podman compatibility ([655395a](https://github.com/Ali-Fani/logdeck/commit/655395a59f366f90be92e347aaf1838f216c7c26))
* **server:** check deferred rollback and drain errors flagged by the linter ([7a66264](https://github.com/Ali-Fani/logdeck/commit/7a662647b330ae5e0635205b665bd9415b46c07c))
* **server:** check write error in log stream test ([3f5e302](https://github.com/Ali-Fani/logdeck/commit/3f5e3024e0783a03112c1b0b8c444c067023e368))
* **server:** compute instantaneous CPU from poll deltas on Podman ([239fe3c](https://github.com/Ali-Fani/logdeck/commit/239fe3c1269c57922d6d2a612096cf36015374d3))
* **server:** copy container config instead of mutating shared inspect response ([9ecb5c7](https://github.com/Ali-Fani/logdeck/commit/9ecb5c7f6749b854a83edf30adbf53443d1e8555))
* **server:** end open streams on shutdown ([87ba1a0](https://github.com/Ali-Fani/logdeck/commit/87ba1a03c0e75813f9a4621ca4621571a5ecfb19))
* **server:** hash UI-set passwords with bcrypt ([71b341c](https://github.com/Ali-Fani/logdeck/commit/71b341c8dc92731bba081239834d6f9d1c56a3f6))
* **server:** honor level query param when fetching logs ([dd6bc5e](https://github.com/Ali-Fani/logdeck/commit/dd6bc5e0112488542113e46c8952d8f34868bb25))
* **server:** keep the module on Go 1.24 and repair a stale test call site ([1751cca](https://github.com/Ali-Fani/logdeck/commit/1751cca5dd39e7898681a5c96ea03b67a7a05069))
* **server:** key login rate limit on real client IP behind proxies ([c53988c](https://github.com/Ali-Fani/logdeck/commit/c53988c9fd724c4a156439eb25aa12002ecc7e13))
* **server:** panic recovery, graceful shutdown, context propagation, and safe env edits ([185d01a](https://github.com/Ali-Fani/logdeck/commit/185d01a50549d8855af34fe0fa50f5616c6fab08))
* **server:** preserve restart policy on partial resource updates ([dbf5571](https://github.com/Ali-Fani/logdeck/commit/dbf5571fc6c079bdb1583f83bfa78734e2d84991))
* **server:** refuse a non-loopback PPROF_ADDR ([58ddcfa](https://github.com/Ali-Fani/logdeck/commit/58ddcfad9c12ea9e498376dba5340f5416bd97e2))
* **server:** security hardening - terminal teardown, bcrypt verification, CORS, rate limiting ([5136382](https://github.com/Ali-Fani/logdeck/commit/5136382c6cd0d8170ffa570c5594f8d7a0c4cfd0))
* **server:** tear down log streams when the docker daemon dies ([a749283](https://github.com/Ali-Fani/logdeck/commit/a7492834e44d94adf180f8b9be9465daab92a9d2))
* **server:** watch health_status events and correct health parsing comment ([e06af0b](https://github.com/Ali-Fani/logdeck/commit/e06af0bde9519937c1a53cc3353341808c4dcb69))
* **settings:** derive host revision from the served config ([aab4df8](https://github.com/Ali-Fani/logdeck/commit/aab4df8d934ededdbef3fd02ddc8e71be5c0b82c))
* **settings:** move section toggles into card header action slot ([3608f71](https://github.com/Ali-Fani/logdeck/commit/3608f7193b10a1ccdf43778ea1c44e30fea1b222))
* **settings:** reject stale host list writes ([c60f068](https://github.com/Ali-Fani/logdeck/commit/c60f068e0d46822814ddc92421e52b72105b4de5))
* **settings:** reject stale host list writes ([b332887](https://github.com/Ali-Fani/logdeck/commit/b332887efda366030830d241596db16af6a67966))
* **settings:** respect read-only mode and refresh containers ([33cfac6](https://github.com/Ali-Fani/logdeck/commit/33cfac6ec29c0636615b850dc985869541ee5b8e))
* shift-click selection highlight and keyboard-shortcut help overlay ([185064e](https://github.com/Ali-Fani/logdeck/commit/185064e0cd227178482f2a16628b6d3e5f27bfb2))
* show the right hostname on the dashboard and container page ([7028f13](https://github.com/Ali-Fani/logdeck/commit/7028f13f7bf9980f18dfaa6cb83994daa1841f5f))
* slow hosts, stack streams and smaller UI bugs ([c55c176](https://github.com/Ali-Fani/logdeck/commit/c55c176370c8244d975f20e50e77b61518b9252a))
* **stacks:** restart the merged stream when a member starts ([f0d9854](https://github.com/Ali-Fani/logdeck/commit/f0d9854436a582a907b0d8a233a514db6c2b7e48))
* **stacks:** restart the stream on a quick member restart ([218aa28](https://github.com/Ali-Fani/logdeck/commit/218aa28ed535fa001e0fb65038df8f67812c3b76))
* **stats:** correct container memory on cgroup v2 hosts ([b9029a8](https://github.com/Ali-Fani/logdeck/commit/b9029a807fc52cfcc36f4b00f28773372e88d79d))
* **stats:** fetch each host's stats as soon as it lists ([6aea8de](https://github.com/Ali-Fani/logdeck/commit/6aea8de60376ac074978a9b3caa9cfd180f931d2))
* **stats:** list hosts in parallel ([6d1d4cb](https://github.com/Ali-Fani/logdeck/commit/6d1d4cbb17bff0a251ea66db84d9a21732e7b274))
* stop stream self-abort on start and animate the correct rows ([107ef82](https://github.com/Ali-Fani/logdeck/commit/107ef82179078b1964285d042af434f372df6ae8))
* **system:** report the machine's hostname from a container ([ed04eff](https://github.com/Ali-Fani/logdeck/commit/ed04eff0a96347ea5b1b162b5f4e07fb58345bb7))
* tear down and auto-recover log streams when the Docker daemon dies ([6eccfc2](https://github.com/Ali-Fani/logdeck/commit/6eccfc2241a864c7ba9622187f437ff92be0fa93))
* **ui:** cap alert history height with internal scrolling ([a8fd91b](https://github.com/Ali-Fani/logdeck/commit/a8fd91b28de3b2f2edec1b4721e069b6ff9c6e25))
* **ui:** use an icon button to clear the rate condition ([50b3a8b](https://github.com/Ali-Fani/logdeck/commit/50b3a8bddb64173c0406fab44ca33c8d67cdae93))
* **web:** declare zod and replace deprecated packages ([b38d1d3](https://github.com/Ali-Fani/logdeck/commit/b38d1d3b3f9a6987cac3d99b46f47eab51db023c))
* **web:** pause system stats polling when tab is hidden ([eea92ae](https://github.com/Ali-Fani/logdeck/commit/eea92ae48e37df257ce694e6682b68161aec686b))
* **web:** remove leftover /demo/tanstack-query route ([8d4a98f](https://github.com/Ali-Fani/logdeck/commit/8d4a98f0b9ba02aed85d9bb4814548f53dad7b67))


### Performance

* **dokploy:** read records in parallel, wait on the first refresh only ([e6a3e37](https://github.com/Ali-Fani/logdeck/commit/e6a3e3706ca483506707dc14424222461f4da47c))
* **frontend:** batch log stream rendering and cap the log buffer ([e8c8274](https://github.com/Ali-Fani/logdeck/commit/e8c82746e3416e9cc9b2cf93d0a5d40088bc4950))
* hold the retention cap under load and speed up history queries ([d62945f](https://github.com/Ali-Fani/logdeck/commit/d62945f56895595d60fe91b32c6b6e15a5cda3d6))
* **logs:** parse the leading token before scanning prefixes ([05cb11d](https://github.com/Ali-Fani/logdeck/commit/05cb11d50a4b16cf6327c08f55088c5edf23871b))
* **logs:** parse the leading token before scanning prefixes ([92524d8](https://github.com/Ali-Fani/logdeck/commit/92524d8a95ad49dc549ad2175aeff822af2a8b29))
* **logs:** skip level regexes when no keyword is present ([d89850f](https://github.com/Ali-Fani/logdeck/commit/d89850fda95ec720c1180d8400be7b0bddba01e3))
* **logs:** skip level regexes when no keyword is present ([54a4491](https://github.com/Ali-Fani/logdeck/commit/54a4491d863d19b228f9aae866e0b975181f2b0e))
* **logstore:** add sustained-write stress harness ([1a32b5e](https://github.com/Ali-Fani/logdeck/commit/1a32b5e309e6393adda07423cecb48e72db9f729))
* **logstore:** cache decoded blocks across a commit ([d397ade](https://github.com/Ali-Fani/logdeck/commit/d397adefc9f409c0246427e392a37d386dc20929))
* **logstore:** speed up stored-line parsing to cut query latency under load ([b9cf6e0](https://github.com/Ali-Fani/logdeck/commit/b9cf6e0ad779b60686425534d3a1c9f69bc1918e))
* **models:** skip level and grouping regexes that cannot match ([d91e7cc](https://github.com/Ali-Fani/logdeck/commit/d91e7cc32bb41ef0a455f1ec8f34b1844d000bc8))
* serialize SSH dials and cache decoded blocks ([62cd03f](https://github.com/Ali-Fani/logdeck/commit/62cd03f3ff7de6f1fe8672e8a1c6ab0bd770395d))

## [0.12.0](https://github.com/AmoabaKelvin/logdeck/compare/v0.11.0...v0.12.0) (2026-11-18)


### Features

* **dokploy:** follow deployments through Swarm's rollout ([6f58d3c](https://github.com/AmoabaKelvin/logdeck/commit/6f58d3c0bc23019b448535079de66ff89544e678))
* **dokploy:** follow deployments through Swarm's rollout ([049be0c](https://github.com/AmoabaKelvin/logdeck/commit/049be0c48b5924b266e21913ced73b7900b7b8e1))

## [0.11.0](https://github.com/AmoabaKelvin/logdeck/compare/v0.10.0...v0.11.0) (2026-10-31)


### Features

* **alerts:** add Slack, Discord, email, PagerDuty and Opsgenie channels ([974634a](https://github.com/AmoabaKelvin/logdeck/commit/974634aad84261303e72b3d0faaa5f9d59f87f4b))
* **alerts:** add Slack, Discord, email, PagerDuty and Opsgenie channels ([8b25c41](https://github.com/AmoabaKelvin/logdeck/commit/8b25c4174ee3045e5260b5bda3db55b9e93d5ce8))
* **alerts:** alert on sustained CPU/memory use and restart loops ([0be9558](https://github.com/AmoabaKelvin/logdeck/commit/0be955899caadd67fdefa6529415679b5ca9075e))
* **alerts:** alert on sustained CPU/memory use and restart loops ([020d884](https://github.com/AmoabaKelvin/logdeck/commit/020d88408c65a0a1f8f9ac0b09ee425525b3c78a))
* **alerts:** silence alerts and schedule maintenance windows ([134c5f1](https://github.com/AmoabaKelvin/logdeck/commit/134c5f1a0ceb25daeebd17fca27525873d8bae75))
* **alerts:** silence alerts and schedule maintenance windows ([aecac1f](https://github.com/AmoabaKelvin/logdeck/commit/aecac1fce293707136442a6c5bc6025bafa747c5))
* **audit:** name the silence and image update actions ([14b4b55](https://github.com/AmoabaKelvin/logdeck/commit/14b4b55c8281e548e02d8f3c1977f580f2760787))
* **audit:** record container and settings changes in an audit log ([24a07d2](https://github.com/AmoabaKelvin/logdeck/commit/24a07d222c6cc2096d2fbb925656cb2af065c6ea))
* **audit:** record container and settings changes in an audit log ([96827d4](https://github.com/AmoabaKelvin/logdeck/commit/96827d4b1a150fc3535f8ab1df54440b4dfef909))
* **auth:** add multiple users with roles and OIDC sign-in ([e65ff98](https://github.com/AmoabaKelvin/logdeck/commit/e65ff9864c5a425a94be9f06f82253ae28a165af))
* **auth:** add multiple users with roles and OIDC sign-in ([c65a39c](https://github.com/AmoabaKelvin/logdeck/commit/c65a39c86be7c568bcb90e0980dd95a6452974c0))
* **cli:** page through the audit log with --offset ([b85d5fd](https://github.com/AmoabaKelvin/logdeck/commit/b85d5fd4285ecf95d2cf15d588dd8c99437f3f2c))
* **images:** show image updates and update containers from LogDeck ([6938a29](https://github.com/AmoabaKelvin/logdeck/commit/6938a295fb1e2f7848b014d1b22c502314c10748))
* **images:** show image updates and update containers from LogDeck ([7033361](https://github.com/AmoabaKelvin/logdeck/commit/7033361c9331c1e9bd1cc54fc0280c70aa0d3c68))
* **logs:** filter structured log lines by field ([91de0b8](https://github.com/AmoabaKelvin/logdeck/commit/91de0b83bd475819270bb3d08fda68ff863f7ea4))
* **logs:** search logs by structured fields ([f793cc9](https://github.com/AmoabaKelvin/logdeck/commit/f793cc937e00c272a7293574da5c0bc7d89f5c99))


### Bug Fixes

* **alerts:** widen the maintenance window start time input ([15143b3](https://github.com/AmoabaKelvin/logdeck/commit/15143b39b6c25ba29c210f723d9bd03997db6b4a))
* **alerts:** widen the resource rule metric select ([c6a7fff](https://github.com/AmoabaKelvin/logdeck/commit/c6a7fff7cbb6a70e738e2ce82a8fd13798a5315c))
* **alerts:** wrap long rule targets and triggers instead of scrolling ([d9eda42](https://github.com/AmoabaKelvin/logdeck/commit/d9eda42f78a10231eb555ede5c5ccd77d66ba9b9))
* **audit:** clamp the page only on fresh results ([498993c](https://github.com/AmoabaKelvin/logdeck/commit/498993cd26055f9a0c787466e6be2dc531a9b384))
* **audit:** drop the every-change claim from the settings copy ([d9e24e5](https://github.com/AmoabaKelvin/logdeck/commit/d9e24e50aad569d76e239a12fb43242bb9206ba8))
* **audit:** keep entries across oversized and unterminated lines ([57d0861](https://github.com/AmoabaKelvin/logdeck/commit/57d0861f7d1553af52377714de2bb5c143d31ec8))
* **audit:** return to a valid page when the results shrink ([bf5cf73](https://github.com/AmoabaKelvin/logdeck/commit/bf5cf73c065ade61fbaad5bf58ee954cc992b9cd))
* **audit:** shorten filter placeholders so they fit ([33ca8d3](https://github.com/AmoabaKelvin/logdeck/commit/33ca8d39e1cf312f5d4dfe090a54c685a688fe69))
* **audit:** start a new line after a failed write ([439512c](https://github.com/AmoabaKelvin/logdeck/commit/439512c4c2dd0fbd18fbe8834587a99e8206cbdd))
* **auth:** keep a legacy admin in the config so a rollback still requires login ([be3565d](https://github.com/AmoabaKelvin/logdeck/commit/be3565d64394f600aaa29dcc202ff26f6c078f98))
* **auth:** keep env auth closed to the file's old admin and bind SSO tokens to the tab ([2f1ea31](https://github.com/AmoabaKelvin/logdeck/commit/2f1ea31cc89f81bcc680bdf02f6d21ab7378c85b))
* **auth:** name user changes in the audit log and disable actions for read-only users ([1414899](https://github.com/AmoabaKelvin/logdeck/commit/14148992709f340a6da11bbe683877ab51cfef38))
* **oidc:** tidy the SSO settings form and login spacing ([16d589e](https://github.com/AmoabaKelvin/logdeck/commit/16d589e735b856cefd84c09c27edd3e711eac940))

## [0.10.0](https://github.com/AmoabaKelvin/logdeck/compare/v0.9.1...v0.10.0) (2026-10-30)


### Features

* **backup:** add backup and restore to Settings ([5e8853c](https://github.com/AmoabaKelvin/logdeck/commit/5e8853c24e15c7151607abe25dd1d29e25240123))
* **backup:** add backup and restore to Settings ([0f0b5ff](https://github.com/AmoabaKelvin/logdeck/commit/0f0b5ff32e91839c2d526a465c0a957fa05440c2))
* **containers:** say which platform recreates a managed container ([59e8bba](https://github.com/AmoabaKelvin/logdeck/commit/59e8bba34d4f60fe033c6f902ab94d57ad24c17c))
* **containers:** say which platform recreates a managed container ([0d8ec38](https://github.com/AmoabaKelvin/logdeck/commit/0d8ec383df85ec32a6cf2c0516e00be0d9b82362))
* **env:** show what is not deployed yet and confirm saves ([7febb37](https://github.com/AmoabaKelvin/logdeck/commit/7febb37ace4df10d7c3b170207f5c49efe49207c))
* **env:** show what is not deployed yet and confirm saves ([610d30e](https://github.com/AmoabaKelvin/logdeck/commit/610d30ead8afecb23899e7162c28fc3a4c6c9562))
* **health:** show collection health and alert when collection fails ([640da63](https://github.com/AmoabaKelvin/logdeck/commit/640da63b95248a26b2e1cc847887d6fa24d0198f))
* **health:** show collection health and alert when collection fails ([a74fd2d](https://github.com/AmoabaKelvin/logdeck/commit/a74fd2d6b8a77873a7b40d07a57f9a1dbca409c5))
* **redaction:** mask secrets in logs before storage and delivery ([7dadebc](https://github.com/AmoabaKelvin/logdeck/commit/7dadebcbaf3746c09a732993cfbb56deca11bdc1))
* **redaction:** mask secrets in logs before storage and delivery ([4c0b700](https://github.com/AmoabaKelvin/logdeck/commit/4c0b7009dd0fbc1b93162177c736223083ffd1c1)), closes [#168](https://github.com/AmoabaKelvin/logdeck/issues/168)
* **resources:** save managed-container limits in Coolify and Dokploy ([7298b99](https://github.com/AmoabaKelvin/logdeck/commit/7298b99b0f0429bed12d5a8dfa696bc4ea33f64a))
* **resources:** save managed-container limits in Coolify and Dokploy ([452c82c](https://github.com/AmoabaKelvin/logdeck/commit/452c82c6c76bec8d1d2d6c7c2a15d4af74497201))


### Bug Fixes

* **alerts:** use the existing alert triangle icon ([9af28fb](https://github.com/AmoabaKelvin/logdeck/commit/9af28fbd50dcf100674eb38fd51ad185589b9607))
* **logs:** report omitted sources and partial failures in combined logs ([bd92fca](https://github.com/AmoabaKelvin/logdeck/commit/bd92fcab967d462575e59771f365686b292c737a))
* **logs:** report omitted sources and partial failures in combined logs ([b285f6a](https://github.com/AmoabaKelvin/logdeck/commit/b285f6ab5b5d83719103a77ef2a7d02cc4a9edcf))

## [0.9.1](https://github.com/AmoabaKelvin/logdeck/compare/v0.9.0...v0.9.1) (2026-10-17)


### Bug Fixes

* **dokploy:** check hosts side by side, keep earlier confirmations ([b0da365](https://github.com/AmoabaKelvin/logdeck/commit/b0da365a7d698c42baf2cd70087dabf74b32fc30))
* **dokploy:** recognize Dokploy's Swarm services ([c3503be](https://github.com/AmoabaKelvin/logdeck/commit/c3503bee607d0db8f5a2cef6b4c26ba330b81aa2))
* **dokploy:** recognize Dokploy's Swarm services ([1ac28f3](https://github.com/AmoabaKelvin/logdeck/commit/1ac28f35bca3fe0de5e2e01a7fc2134466011cfb))


### Performance

* **dokploy:** read records in parallel, wait on the first refresh only ([e6a3e37](https://github.com/AmoabaKelvin/logdeck/commit/e6a3e3706ca483506707dc14424222461f4da47c))

## [0.9.0](https://github.com/AmoabaKelvin/logdeck/compare/v0.8.3...v0.9.0) (2026-10-05)


### Features

* **dokploy:** edit saved environments for Dokploy deployments ([b833ab2](https://github.com/AmoabaKelvin/logdeck/commit/b833ab2154af5f555b7e2ab3ee77868faa1aa9ab))
* **dokploy:** edit saved environments for Dokploy deployments ([30b8060](https://github.com/AmoabaKelvin/logdeck/commit/30b80604bdc81593d25ad239a9017683e97c887e)), closes [#165](https://github.com/AmoabaKelvin/logdeck/issues/165)


### Bug Fixes

* **coolify:** preserve secrets when replacements are cleared ([84ee55c](https://github.com/AmoabaKelvin/logdeck/commit/84ee55c9fd781bc13e6fd895bc7977b1df5e9315))
* **coolify:** save environment changes before deploying ([474470b](https://github.com/AmoabaKelvin/logdeck/commit/474470bc2b50a37f0bb8996d6c32f8949d49fed6))
* **coolify:** save environment changes before deploying ([24178a8](https://github.com/AmoabaKelvin/logdeck/commit/24178a8b86a17560c516f472141a141b8a6b41f9)), closes [#164](https://github.com/AmoabaKelvin/logdeck/issues/164)
* **dokploy:** open the dashboard, not /api, from the env panel ([5d6b1a0](https://github.com/AmoabaKelvin/logdeck/commit/5d6b1a0cb9d72f6f3eba8bd610718929947960f0))
* **dokploy:** use status constants and lowercase client errors ([f6ee33b](https://github.com/AmoabaKelvin/logdeck/commit/f6ee33bb8f7625f6a14dc8c3bed1f3f57e178397))

## [0.8.3](https://github.com/AmoabaKelvin/logdeck/compare/v0.8.2...v0.8.3) (2026-09-28)


### Bug Fixes

* **auth:** clear cached data on logout ([b4a47ad](https://github.com/AmoabaKelvin/logdeck/commit/b4a47ad34ba4b61202b3220fb710cc4656cd4ece))
* **auth:** reject backslashes in the login redirect ([02e3a14](https://github.com/AmoabaKelvin/logdeck/commit/02e3a145bf54bc7d9dbc0a9119ddbb43e29cf3ac))
* **auth:** return to the same page after signing in ([7220fdd](https://github.com/AmoabaKelvin/logdeck/commit/7220fdd3ad326a01bbcb1ed0fc35ae3e8f99a277))
* **containers:** only say not found after the store answers ([7ab4b2f](https://github.com/AmoabaKelvin/logdeck/commit/7ab4b2f3e12b80cdb65ab8e8a1ed41e90347ba81))
* **containers:** say when a container can't be found ([55b12aa](https://github.com/AmoabaKelvin/logdeck/commit/55b12aac6509b3ed4dad6c5e661bf1a8123520ce))
* **docker:** stop waiting on hosts that don't answer ([4662b05](https://github.com/AmoabaKelvin/logdeck/commit/4662b055bcf46192ddc987b937ad425637150be8))
* **logs:** arrow keys scroll the page unless the log list has focus ([8f54f46](https://github.com/AmoabaKelvin/logdeck/commit/8f54f4614c9035532d6c14f9f8a09ac2d00d4fc5))
* **logs:** refresh moves relative time ranges to now ([4304733](https://github.com/AmoabaKelvin/logdeck/commit/43047333da51e2c21bd9da0f821a8d76432052c1))
* slow hosts, stack streams and smaller UI bugs ([c55c176](https://github.com/AmoabaKelvin/logdeck/commit/c55c176370c8244d975f20e50e77b61518b9252a))
* **stacks:** restart the merged stream when a member starts ([f0d9854](https://github.com/AmoabaKelvin/logdeck/commit/f0d9854436a582a907b0d8a233a514db6c2b7e48))
* **stacks:** restart the stream on a quick member restart ([218aa28](https://github.com/AmoabaKelvin/logdeck/commit/218aa28ed535fa001e0fb65038df8f67812c3b76))

## [0.8.2](https://github.com/AmoabaKelvin/logdeck/compare/v0.8.1...v0.8.2) (2026-09-26)


### Bug Fixes

* **alerts:** don't fire died alerts on stops and restarts ([9480a2e](https://github.com/AmoabaKelvin/logdeck/commit/9480a2e0ff963a63acab5b5b9dea8242f269e94b))
* **api:** bound the login body and the hostname lookup ([8a3b91a](https://github.com/AmoabaKelvin/logdeck/commit/8a3b91a1d0e04d7566aa5ce31e44f270bb4a9db9))
* **api:** hide container env from read tokens ([07c880f](https://github.com/AmoabaKelvin/logdeck/commit/07c880faf470e904a0c90744acfae72262904fb8))
* **api:** reopen the events stream after a host change ([1a860a8](https://github.com/AmoabaKelvin/logdeck/commit/1a860a8caee226e6637cb6dba93f6dd1c25a95b7))
* **auth:** sign out sessions when the password changes ([25e9294](https://github.com/AmoabaKelvin/logdeck/commit/25e9294eb75250818cc266a61b9e1e239f9368f6))
* backend bugs from the review pass ([4723138](https://github.com/AmoabaKelvin/logdeck/commit/472313844b777f9d8d914e620fb63bcb91fbf320))
* **dashboard:** keep the logs sheet in sync with the container ([e0dc5ea](https://github.com/AmoabaKelvin/logdeck/commit/e0dc5ea57d8571d5d2387bf3d8bcf2ca410f027f))
* **docker:** forget the stop mark when a stop fails ([dc17d30](https://github.com/AmoabaKelvin/logdeck/commit/dc17d30ffc4df9adc4b62e3024c237a742271088))
* **docker:** keep anonymous volumes when editing env ([fbabb25](https://github.com/AmoabaKelvin/logdeck/commit/fbabb25b3c28ea8df6a9ab3e73e4c5361914d4e8))
* **env:** show remove on any touch screen ([f5a2e51](https://github.com/AmoabaKelvin/logdeck/commit/f5a2e51d682c61f07001e2abc04e4624ff8a1492))
* **exec:** report truncated output and the real exit code ([77387dd](https://github.com/AmoabaKelvin/logdeck/commit/77387dd84ad80a960ee7284b5243e42892e8d944))
* frontend bugs from the review pass ([79cd8c7](https://github.com/AmoabaKelvin/logdeck/commit/79cd8c7f8638340215bafbf55dc5d35d2f010200))
* **frontend:** keep the session on server errors, show env errors ([6f8dc64](https://github.com/AmoabaKelvin/logdeck/commit/6f8dc64d154da9e7e704d4d4c36f5133e8580906))
* **frontend:** label icon buttons, keep loaded data on refetch errors ([66963a3](https://github.com/AmoabaKelvin/logdeck/commit/66963a381e380f5f153af043adae139bbd2687e4))
* **logs:** drop log fetches that resolve after a newer one ([7cbddb7](https://github.com/AmoabaKelvin/logdeck/commit/7cbddb7d3a1dbc90e3e5fff40d3b24e3970e02a3))
* **logs:** read TTY containers' live logs ([a4bb082](https://github.com/AmoabaKelvin/logdeck/commit/a4bb08222a4081170a67cc9179ff9af52882886f))
* **logstream:** stop tails for removed hosts ([1bf24dc](https://github.com/AmoabaKelvin/logdeck/commit/1bf24dcf728309aff6ddbb277a1896efe639f792))
* **server:** end open streams on shutdown ([87ba1a0](https://github.com/AmoabaKelvin/logdeck/commit/87ba1a03c0e75813f9a4621ca4621571a5ecfb19))
* **settings:** respect read-only mode and refresh containers ([33cfac6](https://github.com/AmoabaKelvin/logdeck/commit/33cfac6ec29c0636615b850dc985869541ee5b8e))
* **stats:** fetch each host's stats as soon as it lists ([6aea8de](https://github.com/AmoabaKelvin/logdeck/commit/6aea8de60376ac074978a9b3caa9cfd180f931d2))
* **stats:** list hosts in parallel ([6d1d4cb](https://github.com/AmoabaKelvin/logdeck/commit/6d1d4cbb17bff0a251ea66db84d9a21732e7b274))

## [0.8.1](https://github.com/AmoabaKelvin/logdeck/compare/v0.8.0...v0.8.1) (2026-09-25)


### Bug Fixes

* **logstore:** advance both watermarks after a full read ([56217ab](https://github.com/AmoabaKelvin/logdeck/commit/56217ab65cea1d108956fedabdb90b8ce3b18af9))
* **logstore:** advance both watermarks after a full read ([6d27190](https://github.com/AmoabaKelvin/logdeck/commit/6d2719023de1aeb1ec9b069bba2fe7a12d8086b1)), closes [#155](https://github.com/AmoabaKelvin/logdeck/issues/155)

## [0.8.0](https://github.com/AmoabaKelvin/logdeck/compare/v0.7.0...v0.8.0) (2026-09-24)


### Features

* **podman:** group Quadlet containers by pod or stack label ([0f5dc70](https://github.com/AmoabaKelvin/logdeck/commit/0f5dc705ed961d231fab9354e5756d350ccaf65a))
* **podman:** group Quadlet containers by pod or stack label ([b39011d](https://github.com/AmoabaKelvin/logdeck/commit/b39011dba4399e2c02b47d699d352eb5d263dd70)), closes [#124](https://github.com/AmoabaKelvin/logdeck/issues/124)


### Bug Fixes

* **podman:** address review on Quadlet grouping ([0cb32a6](https://github.com/AmoabaKelvin/logdeck/commit/0cb32a6801eeb4256d906ac8d360683c81948f70))

## [0.7.0](https://github.com/AmoabaKelvin/logdeck/compare/v0.6.0...v0.7.0) (2026-09-23)


### Features

* **history:** search stored logs across containers and stacks ([fad7415](https://github.com/AmoabaKelvin/logdeck/commit/fad7415d225268ce82a86e35d82dd6c4633de368))
* **history:** search stored logs across containers and stacks ([2234c1f](https://github.com/AmoabaKelvin/logdeck/commit/2234c1f677543ac2aef4b5e4c14f05ed9bafc3a7))


### Performance

* **models:** skip level and grouping regexes that cannot match ([d91e7cc](https://github.com/AmoabaKelvin/logdeck/commit/d91e7cc32bb41ef0a455f1ec8f34b1844d000bc8))

## [0.6.0](https://github.com/AmoabaKelvin/logdeck/compare/v0.5.0...v0.6.0) (2026-09-23)


### Features

* **dashboard:** history toggle in the logs sheet ([e3df945](https://github.com/AmoabaKelvin/logdeck/commit/e3df945cbd72a9b734bc6554fb8d5d9b377b9b29))
* **dashboard:** history toggle in the logs sheet ([72d8256](https://github.com/AmoabaKelvin/logdeck/commit/72d825605065f97a1d658c3bedc2bae305fe1098))
* **history:** add a delete-all for stored logs ([3f36964](https://github.com/AmoabaKelvin/logdeck/commit/3f3696476877cee86ce5b60ea82510cbb776f660))
* **history:** page and search stored containers server-side ([03ac0fc](https://github.com/AmoabaKelvin/logdeck/commit/03ac0fc80814aa05bb641fb0ccad850c00440875))
* **history:** server-side paging and delete-all for stored logs ([1dbb9d5](https://github.com/AmoabaKelvin/logdeck/commit/1dbb9d5062bcb325bcbc44f65057ce461ca86ac0))
* **logstore:** expire removed containers' logs after 30 days ([c2c565b](https://github.com/AmoabaKelvin/logdeck/commit/c2c565b5ee55fa514ec02dc4b942fd39df6622d5))
* **logstore:** expire removed containers' logs after 30 days ([5292142](https://github.com/AmoabaKelvin/logdeck/commit/52921429db1cb91b4c69c83dd80e5b99352d74ad))
* **settings:** filter stored containers, delete all removed at once ([23d3239](https://github.com/AmoabaKelvin/logdeck/commit/23d32399fc56b95f78e21f482d6932ee5597b9a8))
* **settings:** filter stored containers, delete all removed at once ([999370b](https://github.com/AmoabaKelvin/logdeck/commit/999370bf241cf50498fdfccbc926fa23368e058b))


### Bug Fixes

* **frontend:** run the unit tests again, and in CI ([d7bb912](https://github.com/AmoabaKelvin/logdeck/commit/d7bb9122be056102966877d6c259f37f55a6e0ca))
* **frontend:** run the unit tests again, and in CI ([8e6efbc](https://github.com/AmoabaKelvin/logdeck/commit/8e6efbcb727f420c9a795faa701b5687909badcd))

## [0.5.0] - 2026-09-22

### Added

**Settings page.** Settings uses the same layout as the containers and container pages: full width, ruled sections instead of cards, and a side nav in place of the tab pills. Inline forms for adding a host, token or channel sit in recessed wells and stack on phones. Log storage shows used space, the per-container cap and the stored container count as a readings strip, and the stored containers table is paginated, 10 per page. It used to render every row, which froze the page once the store held a few hundred containers.

**Logs sheet.** Opening logs from the dashboard shows a slice of the container page: the name and state in the title, the same CPU, memory, uptime and ports strip, and the same Overview, Network, Environment and Limits panels. The live stream fills the rest of the sheet instead of a fixed 400px box. The old details card, label list and environment toggle are gone, since the panels cover them. Open page links to the full container page.

### Changed

- The dashboard opens on running containers. With log history kept, exited and removed containers were crowding out the default view. All states is one click away in the state filter.
- Redis logs get a level from Redis's single-character marker, and Postgres DETAIL, HINT and STATEMENT lines fold into the ERROR or LOG line above them. Both used to show as separate UNKNOWN rows.
- Multi-line stack traces stay in one row under the right level. A Go panic used to split into seven rows and a Python traceback into three, and an exception printed after an INFO line was folded into that INFO entry, so an ERROR filter never showed it. Exception class names like `TypeError` count as ERROR, phrases like `0 failed`, `err=nil` and `error handler` no longer count as a level, and access log lines take their level from the status code (5xx ERROR, 4xx WARN).
- The README is a quick start with links; the full feature tour lives on logdeck.dev.

### Fixed

- A burst of parallel requests to an SSH host spawned an ssh process per request before the master socket was ready, which tripped sshd's MaxStartups and dropped connections. Dials to a host now go one at a time until the connection is up.
- Replaying a batch of interleaved containers into the log store decompressed the same block once per line switch. Decoded blocks are now cached across a commit, capped at 16 MB.

## [0.4.0] - 2026-09-17

### Added

**Sortable container table.** Every column header sorts: name, host, status, uptime, created, ports, and usage. Usage sorts by CPU or memory, picked from a small menu beside the header, and re-sorts as new stats arrive. Containers with nothing to sort on, such as stopped ones under CPU, stay at the bottom in both directions. The sort is part of the URL, so a bookmarked or shared link opens the same view.

**Host column and a Columns menu.** The table can show which host each container runs on. The column is off by default. A Columns menu in the toolbar shows or hides every column except the name and the row actions, and the choice is remembered in the browser.

**Collapsible project groups.** With grouping on, each compose project has a header with a chevron, a container count, and how many are running. Its containers are indented under it. Click a header to fold the project away, or use Collapse all and Expand all in the grouping menu. Collapsed projects are remembered in the browser.

**Fullscreen logs and text size.** The log viewer on the container and stack pages can fill the screen from a toolbar button (`f` toggles, `Esc` leaves). The stream, scroll position, and selection carry over, and `?fullscreen=true` in the URL reopens it after a refresh. Text size is in the View menu, 11 to 20px, and `+` and `-` also work.

### Changed

- Grouping by project covers the whole filtered list, and pagination is hidden while it is on. Groups used to be built one page at a time, so a project could be split across pages and show the wrong count.

### Fixed

- With the same container name on two hosts, the container page always opened the first host's container. The header named the wrong host, and the logs and actions went to the wrong container as well. Links to the page now carry the host. Old links without one behave as before.
- The dashboard read "LogDeck on logdeck", or a container ID, when LogDeck ran in a container, because the hostname it reported was the container's own. It now reports the machine's name, taken from the local Docker or Podman engine.
- The toolbar above the container table overflowed the screen on phones. Its controls wrap now.
- A browser with localStorage blocked or full could fail to load the dashboard. Table preferences that cannot be saved now last for the session.

## [0.3.1] - 2026-09-16

### Fixed

- Every followed log, stats, and event stream over an SSH host died after ten seconds and reconnected through a new `ssh` process, and each stats poll opened one more process per container. Remote sshd throttled the handshakes. Streams now stay open, and every connection to a host is multiplexed over one OpenSSH ControlMaster session, so the remote sees a single login.
- LogDeck could sit at 140% CPU logging `database is locked`. Container metadata updates competed with log ingestion for SQLite's write lock during heavy backfills, and a failed commit was retried at full speed, which re-read and dropped the same batch in a tight loop. Writes are serialized on one connection now, and the writer backs off 1s to 5s after a failed commit.
- Two admins or agents saving the Docker or Coolify host list at the same time silently lost one of the changes. The settings response carries a revision per host list and a stale write is rejected with 409. The MCP host tools require it; the HTTP endpoint accepts it but does not insist, so older clients keep working.

## [0.3.0] - 2026-09-15

### Added

**MCP server.** `logdeck mcp` runs a Model Context Protocol server over stdio, so an AI assistant can list containers, read live and stored logs, check stats and history, edit environment variables and settings, and start, stop, restart, remove, or run commands in containers through the same API the CLI uses. Every tool is registered. The API token you hand it decides what works. A read-scoped token gets a read-only assistant, an admin token gets everything, and the server checks the scope on each call. See the MCP server docs page for client setup.

**Notification channels.** The single alert webhook is now a list of channels: generic webhook (Slack and Discord accept it as-is), ntfy, Gotify, and Telegram. Each alert goes to every enabled channel. Every channel has a test button in Settings and `logdeck alerts channels test`. An existing webhook config becomes a webhook channel on upgrade.

**Unhealthy alerts.** Event rules can fire when a container's healthcheck goes unhealthy, next to died and OOM-killed, with a "Health check failing" preset. Recoveries do not fire. Works on Podman, which leaves the state out of the event.

**Container detail page.** It opens with the container itself: name, state, image, host, live CPU, memory, and uptime, with the lifecycle actions in the header and the log stream taking the rest of the page. Panels below show what Docker's inspect payload always carried but the UI never read: restart count, exit code, OOM state, the healthcheck probe and its last five results with output, published ports as links, networks with addresses, mounts, a filterable environment editor that masks credential-looking values, and memory and CPU limits drawn against live usage. The terminal is a full-height dialog.

**Multi-line log events.** Stack traces, progress bars, and other spill-over lines fold into the entry they belong to instead of showing as separate rows with their own timestamps. The grouping recognises Python, Java, and Go tracebacks, and a progress bar rewritten with carriage returns shows its final state. Live streams fold on the server too, so live and history agree.

**Published ports** in the container list and the API.

**`PPROF_ADDR`** exposes Go heap and goroutine profiles on a loopback address. Off unless set.

### Changed

- Dashboard redesign. Navigation and global actions moved into a header, filters share one toolbar row, and status has its own column. Memory shows as an absolute against its limit (`52 MB of 64 MB`) instead of a percentage of an unstated ceiling, amber past 75% and rose past 90%. Long sha256 image references show in the short form Docker prints.
- Stored log history is compressed. Once a container has a thousand stored lines, the store seals them into one zstd block. On real Docker output that holds 8 to 16 times more history under the same retention cap, and full-history search reads far fewer pages. Lines stay byte-for-byte what the engine sent. The database file does not shrink, since SQLite reuses freed pages, but the caps now bound the compressed size.
- Log parsing costs a fraction of what it did. A line used to spend about 400 allocations on failed timestamp parses and seven regex passes on level detection. It now takes 3 allocations, and a line with no level keyword skips the regexes. A backfill that allocated 8 GB now allocates 0.8 GB, and memory after startup is about a third lower.
- The Docker image ships a stripped binary, 22 MB down to 16 MB.
- Go 1.25.

### Fixed

- Retention could not keep up under sustained writes. Its separate transaction lost the SQLite write lock to ingestion, nothing was evicted, and the file grew past the cap. Eviction now runs on the writer and the file stays near the cap under load.
- Stored logs had silent gaps. A container that stopped could lose lines Docker still had buffered, a burst that overflowed the live buffer dropped its oldest lines without repair, and a container that logged between its first backfill and the live stream attaching could lose that window. All three are detected now and re-read from the engine, with duplicates dropped.
- LogDeck over-reported container memory on cgroup v2 hosts, the modern default, by counting page cache as used. It now matches `docker stats`.
- Editing environment variables on Podman failed with `NanoCpus conflicts with CpuPeriod and CpuQuota` for any container with a CPU limit, from the web UI as well.
- Removing an environment variable you had just added still counted as a change and offered to recreate the container.

### Upgrading

The log database migrates itself. After the upgrade, every stored container is re-read once from the engine so the first-backfill fix takes effect. Inserts are deduplicated, so nothing is stored twice. Expect one burst of engine reads on first start.

An existing alert webhook becomes a webhook channel automatically. `logdeck alerts channels` manages the list.

## [0.2.0] - 2026-07-14

### Added

**Log persistence and history.** Container logs are stored on disk, so they stay readable after a container is restarted, rebuilt, or removed. A rebuilt container keeps one continuous timeline under its name, even though the engine gives it a new ID. A `Live | History` toggle in the log viewer pages back through stored logs with server-side level, regex, and time-range filtering. Containers that no longer exist appear on the dashboard under a "Removed" filter, and their logs remain readable until you delete them. Retention defaults to 50 MB per container and 1 GB total, editable in Settings.

**Alerting.** Rules fire on container events (died, OOM-killed) or on log output (level threshold plus an optional regex). A rate condition ("5 in 60 seconds") ignores noise, and a per-rule cooldown means a crash-looping container sends one alert instead of hundreds — repeat occurrences are counted and reported on the next alert. Alerts go to a JSON webhook that Slack, Discord, and ntfy accept as-is, and every alert is recorded in a history you can browse. Manage rules from Settings or the `logdeck alerts` CLI.

**Scoped API tokens.** Tokens are now `admin` or `read`. A read token can fetch logs, stats, events, and container details, but cannot mutate anything, use the web terminal, or read container environment variables, settings, or alert configuration — safe to hand to a CI job or an AI agent.

**Container health.** Healthy, unhealthy, and starting badges from Docker healthchecks, in the containers table and on the container page. (Podman's Docker-compatible list API does not report health, so badges there are Docker-only.)

### Changed

- Settings is organized into tabs: Connections, Access, Alerts, and Log storage. Each tab is linkable (`/settings?tab=alerts`).
- The `logdeck` CLI gains `alerts` (rules, history, webhook, test).

### Fixed

- `DOCKER_HOST` silently overrode every configured non-SSH host, collapsing a multi-host setup onto a single socket. An explicitly configured host now always wins.
- Read-scoped tokens could read the alert webhook URL, which is a secret.
- `env.example` advertised `BACKEND_PORT` and `FRONTEND_PORT`, which the server never reads, and omitted `CONFIG_PATH`, `READONLY_MODE`, and the retention caps.
- Documentation examples omitted the `/data` volume, so following them cost you your configuration on every upgrade.

### Upgrading

**Mount a volume at `/data`.** It holds the config file (Docker hosts, API tokens, alert rules), the stored logs, and the alert history. Without it, all of that is lost every time the container is recreated. LogDeck now warns at startup if the directory is not a mounted volume.

```
-v logdeck-data:/data
```

Log persistence is enabled by default. To turn it off, set `LOG_STORE_ENABLED=false`.

If you script the CLI with a read-scoped token, note that `logdeck alerts` now requires an admin token.

## [0.1.0] - 2026-07-10

First release. Multi-host Docker and Podman support, live and historical log viewing with level classification and search, compose stack grouping and actions, container lifecycle actions, environment and resource editing, a web terminal, image/volume/network views, host and container stats, read-only mode, authentication, API tokens, and the `logdeck` CLI.

[0.3.0]: https://github.com/AmoabaKelvin/logdeck/releases/tag/v0.3.0
[0.2.0]: https://github.com/AmoabaKelvin/logdeck/releases/tag/v0.2.0
[0.1.0]: https://github.com/AmoabaKelvin/logdeck/releases/tag/v0.1.0
