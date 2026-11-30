# Stop request producers

Deploy this branch through the existing order-generator and indexer pipelines. Complete the indexer production update before approving the generator production update, so low-traffic alarms are muted first. Do not create missing stacks.

`order-generator-base:STOPPED: true` scales generator services to zero, disables random-requestor schedules, blocks load-test Lambda invocation with reserved concurrency zero, and mutes generator alarm actions. Resources, logs, secrets and pipelines remain managed.

The protocol sunset now disables all indexer alarm actions, including customer, market and service alarms. Metrics and alarm state continue updating.

To resume, set the generator flag to false and deploy. Restoring alerts also requires reverting the sunset-wide alarm disablement and the 19 producer/volume overrides in `infra/indexer/alarmConfig.ts`. Existing desired counts still apply, including zero counts on previously stopped networks.

Already running standalone tasks and in-flight Lambda invocations are not cancelled by these settings. Verify they have exited before declaring generation stopped. The live inventory on October 28, 2026 found none in the scheduled/load-test clusters.

Signal has a separate stop branch based on `willpote/initial-signal`. Kailua launcher/watchdog changes have a separate branch based on `zeroecco/kailua_cleanup`; do not deploy the older Kailua project from main for this change.

Run `python3 infra/test-producer-stop.py og-service og-schedule load-test indexer` after installing each affected project's locked npm dependencies. The tests use Pulumi mocks to check generator stop/resume, the configured indexer alarm actions, and retention of resource identities and other inputs. They do not replace a live deployment preview.

## Retire the dedicated service stacks

The six indexer stacks kept for the public explorer through 30 November 2026 are now retired too: `l-prod-1`, `l-prod-8453`, `l-prod-167000`, `l-staging-84532`, `l-staging-11155111`, and `l-staging-167000`. See [Retire the indexers](#retire-the-indexers). Shared bootstrap networking and the indexer pipeline stay until those stacks are empty.

The inactive indexers `l-prod-84532` and `l-prod-11155111` had no databases or ECS services, as confirmed live and in their 26 August checkpoints. Their corresponding order-stream checkpoints were already empty on 4 June. A retired indexer config deletes the stack's remaining resources and sets `ORDER_STREAM_ENABLED` to false, without looking up database secret versions.

`RETIRED: true` makes distributor, slasher, order-stream, order-generator, requestor-lists and the old Bento `cw-monitoring` programs register no service resources. Normal pipeline updates delete their dedicated infrastructure without building container images. The requestor lists are not an indexer dependency; existing external brokers configured to fetch them will lose those endpoints. The four retired service images are also removed from Docker CI.

All 24 launch service configs, both requestor-list configs, both old monitoring configs and eleven legacy distributor/order-stream configs are marked retired. On 12 November, the ten legacy checkpoints were empty; `order-stream/test` had no checkpoint. Do not create missing stacks. Empty checkpoints with pending operations are not confirmed clean until those operations are reconciled.

### Deployment order

1. Keep the wallet backup outside this repository. No other service data needs retaining.
2. Before merging the inactive-indexer cleanup, reconcile its stale pending operations and prepare both inactive indexer stacks with `prepare-retirement.py indexer <stack>`. Their pending records are failed Docker image builds plus stale certificate validations, not running workloads. Verify that against the current checkpoint before removing them. Preparation permits deletion of the cache buckets' contents and logs. Deploy through the existing indexer pipeline, which still owns the two cleanup actions until the final pipeline update. Verify the six active indexers and the retired testnet outputs. `ORDER_STREAM_ENABLED` must be false before order-stream retirement; its safety check remains in place.
3. Reconcile pending operations, then prepare the nonempty order-stream and requestor-list stacks with `prepare-retirement.py` before their normal pipeline updates. Review fresh deletion previews and use the usual production approvals. Other service stacks need preparation only if they still contain protected resources.
4. Run the old `l-prover-ansible` pipeline while it still exists. Its prover entry point now stops/disables Bento and Vector, removes their Compose containers and removes the Bento unit on inventory hosts. Unreachable hosts are reported and skipped so removed machines do not block CloudWatch retirement; cleanup failures on reachable hosts still fail the deployment. Monitoring and firewall entry points no longer reconfigure hosts. There is no execution/indexer guard and no image build. Host volumes remain. The Latitude owner has separately scheduled the execution hosts' removal for approximately 16 November; this playbook does not cancel leases. Run it before that removal if the hosts are still reachable. The nightly stage applies production CloudWatch retirement before the manual production approval gate; authorize that action before merging a change that unblocks this pipeline.
5. Only after service, inactive-indexer and monitoring retirement has finished, preview and apply the `pipelines` ops stack. Its new program removes the seven obsolete service/KOG/Ansible pipelines and their dedicated build/notification resources, plus the two inactive testnet actions and CodeBuild projects from the indexer pipeline. It retains all six active indexer targets, shared IAM, artifact/state buckets, KMS and notifications. Applying it earlier would remove the pipelines needed for steps 2–4. It also avoids redeploying the stale KOG definition from `main`; KOG retirement already completed from its owning branch.
6. After obsolete pipelines are gone, remove confirmed-empty retired checkpoints with the helper's `--remove-empty` option. Keep the retired config files so old stacks cannot be recreated accidentally.

Staging deployments must use the existing pipeline, not local applies. State preparation does not apply or delete infrastructure.

### Prepare deletion settings

The existing deployment state controls delete-time behavior even when a retired program returns no resources. From the appropriate `infra/<service>` directory, use:

```bash
AWS_PROFILE=boundless-ops python3 ../prepare-retirement.py <service> <stack>
```

The helper checks the retired flag, known stack/config, checkpoint ownership and pending operations. For order-stream it also checks the matching deployed indexer's output. It imports an encrypted checkpoint with protection removed, CloudWatch `skipDestroy` disabled, Redshift and Aurora final snapshots disabled, requestor-list/indexer bucket `forceDestroy` enabled, and indexer image repository `forceDelete` enabled. This prevents retaining logs/snapshots or failing on extra bucket objects. It does not delete AWS resources. Exported secrets stay encrypted and the private temporary file is removed on exit.

Prepare all four nonempty launch order-stream stacks, not only the two protected production stacks. Prepare requestor-lists `l-prod` and `l-staging` too. Do not run the helper concurrently with a pipeline or deploy an older revision between preparation and retirement. The normal pipeline refresh preserves these delete-only settings.

After a stack has no service resources or pending operations, the same helper can remove its empty checkpoint:

```bash
AWS_PROFILE=boundless-ops python3 ../prepare-retirement.py <service> <stack> --remove-empty
```

This mode refuses bootstrap/pipeline stacks and any checkpoint that still owns a non-Pulumi resource. It never forces stack removal.

The 12 November inactive-indexer previews plan 33 and 68 resource deletions, including components, with no creates or replacements. No deletion overlaps the 661 active indexer/shared resource identities checked. These previews use copied state with the stale pending operations reconciled locally; live preparation is still required before deployment.

### Retire the indexers

Do this only after the explorer redirects away from the indexer APIs. The new staking portal does not call them. The `boundless` CLI's indexer-backed rewards commands call `l-prod-1` and stop working. The SDK's default price lookup and `prover generate-config` call the market indexers; those requests fail and the callers fall back to on-chain pricing or a manual prompt.

Merging this change starts the indexer pipeline, which updates the three staging stacks without approval and waits for approval before production. Prepare every stack before merging.

1. Hold other merges to `main` until this change merges. Reject any older pipeline execution still waiting for production approval, and wait until every earlier execution has finished or been stopped, including one still fetching its source. Until this change merges, `main` still deploys the full indexer program, which restores the previous delete settings.
2. Confirm no stack has pending operations. From a checkout of this change, run `prepare-retirement.py indexer <stack>` for all six stacks. The helper reads the retired flag from the local stack config and exits with an error if it changed nothing. It enables cache-bucket, log and image-repository deletion, and the databases are deleted without a final snapshot. If any commit lands on `main` after preparation, repeat steps 1 and 2.
3. Merge and let the pipeline delete the staging stacks. Check that each staging checkpoint holds no service resources.
4. Remove the public DNS records for `indexer.eth-mainnet.boundless.network`, the only hostname the six stacks own, and for its certificate validation. They are managed outside this repository.
5. Review the production deletion previews, then approve the production stage. Continue only after all three production actions succeed and each production checkpoint holds no service resources.
6. This change removes the indexer pipeline. Its Docker image build in `docker-services.yml` is left for a later cleanup. Apply its `pipelines` ops stack before merging it, because the pipeline runs on every push to `main`. The indexer program and its retired configs stay, like the other retired services, so the old stacks cannot be recreated by accident.
7. Remove the empty checkpoints with `--remove-empty`.

The six stacks were retired on 30 November 2026. Four cache buckets held millions of objects and could not be emptied within the one-hour deployment credentials: `l-staging-84532-indexer-84532-base-cache`, `l-staging-167000-indexer-167000-base-cache`, `l-prod-8453-indexer-8453-base-cache` and `l-prod-167000-indexer-167000-base-cache`. They were removed from Pulumi state and given a one-day expiry rule. Delete them by hand once S3 has emptied them.

A deletion can fail and need a rerun of the same pipeline action. Known causes: a scheduled backfill or market-efficiency task still running in the ECS cluster, network interfaces of the VPC Lambdas still attached to the security group, or a large cache bucket outlasting the one-hour deployment credentials.

No indexer data is retained. Reverting this change redeploys empty stacks that re-index from chain; the off-chain order data is not recoverable.

### Unmanaged leftovers

Each market indexer's `-service` and `-market-efficiency` log groups, and the `/aws/lambda/...` groups of its trigger Lambdas, are not in Pulumi state. Delete them with the reviewed AWS cleanup after the stacks are gone.

The active execution log groups use older names outside `cw-monitoring` ownership: `/boundless/bento/explorer-8453-prod-release` in production and `/boundless/bento/execution-84532-staging-release` in staging. Delete these exact groups only after Vector/hosts stop, using the normal reviewed AWS cleanup. They are not removed by the Pulumi monitoring plan. Previously orphaned logs or snapshots also need explicit inventory and deletion; the helper changes only resources still owned by the selected stack.

The current HLC prover and Signal have separate ownership/deployment paths. This PR retires the legacy Bento inventory and does not claim to cancel unrelated leases or retire another repository's deployment.

### Validation

Run `python3 infra/test-retirement.py` after installing the service packages, plus `python3 ansible/tests/test_retirement.py` and Ansible lint. Tests cover retired programs, post-deploy behavior, indexer preservation, delete-only state settings, pending-operation refusal and safe empty-stack removal. Copied-state previews model the required indexer output and reconciled pending operations; they do not establish live health or resolve cloud drift.

On 12 November, all 25 nonempty-stack previews passed with Pulumi 3.193.0 and the locked AWS provider versions. They plan 292 distributor, 104 slasher, 186 order-stream, 681 order-generator, 26 requestor-list, 306 old-monitoring and 99 pipeline deletions, including components. No deletion overlaps the 750 retained resource identities checked. There are no creates or replacements. The pipeline preview also updates the unchanged shared notification Lambda bundle; its eight tests pass. Fourteen existing empty checkpoints have no resources to preview, and the legacy `test` checkpoint is absent.
