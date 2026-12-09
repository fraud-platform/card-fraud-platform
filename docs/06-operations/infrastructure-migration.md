# Local storage and messaging migration

The migration targets SeaweedFS 4.56, Redpanda 26.3.1, and Redpanda Console 3.15.0. These were the latest stable target releases available on December 6, 2026. Verify image tags, digests, and security advisories again before deploying. Use the vendor's supported intermediate versions for an existing Redpanda volume. [SeaweedFS releases](https://github.com/seaweedfs/seaweedfs/releases) · [Redpanda release notes](https://docs.redpanda.com/streaming/current/reference/releases/redpanda/) · [Console releases](https://github.com/redpanda-data/console/releases)

## Isolated rehearsal

Use a separate Compose project, fresh named volumes and loopback-only ports. The rehearsal uses ports 19001 and 19000 for the source and destination S3 endpoints, 19092 for Kafka, and 18083 for Console. Seed synthetic artifacts and records. Recheck broker health, Kafka record ordering and consumer-group offsets after every Redpanda upgrade. Verify Console lists the migrated topic at the final version.

For S3, verify that every copied object's SHA-256, content type, and user metadata match. Verify that the application identity can write to the destination bucket. Verify that the dedicated MCP identity can list and read the destination bucket and receives HTTP 403 for writes and reads outside that bucket. Anonymous access must also receive HTTP 403.

The December 6 rehearsal copied three artifacts and verified their hashes and metadata after replacing the SeaweedFS container with the OS-patched image. The access checks passed. The Redpanda rehearsal preserved three ordered records and consumer offset 2 across the version sequence, finalized logical version 20, and confirmed that Console returned the migrated topic. The Java Kafka client used by the rule engine also received a broker acknowledgment for a new synthetic record on 26.3.1.

| Target | Upstream image digest used in the rehearsal |
| --- | --- |
| SeaweedFS 4.56 | `sha256:01e431db4f26c46be5c9a038e52931e7a067066b4d1fa3cbf08f720481f8466d` |
| Redpanda 26.3.1 | `sha256:260532f70fd840bf2159106bd4ef900f199c1f5ca2a23cb362642320513b90f5` |
| Console 3.15.0 | `sha256:aa055a971965606f89c00cc2367e38c95f93f0cb3a4ff96701cbb117af8e23f8` |

## MinIO to SeaweedFS

1. Inventory the MinIO buckets, prefixes, versioning, retention, object tags, policies, and service accounts. Record which objects the rule engines need at startup. Keep the existing MinIO volume as the rollback source.
2. Provision a new SeaweedFS volume and pre-create the `fraud-gov-artifacts` bucket. Configure Doppler-managed identities for application access and the dedicated MCP reader. Map the reader to bucket-scoped list and read actions.
3. Copy objects through the S3 APIs while services continue to use MinIO. Preserve metadata and compare the destination manifest of keys, sizes, and hashes. A copy of current objects covers the active artifact namespace. Include an explicit history, tag, and retention migration if the inventory shows those features are in use.
4. Pause artifact writers, copy the final changes, and compare the manifests again. Update service endpoints and infrastructure health probes as one change. Run rule compilation and publication, reload the AUTH and MONITORING rulesets, and verify MCP list and read operations.
5. Resume writers after verification. If verification fails before writers resume, restore the MinIO endpoint and restart the affected services. If writers have resumed, reconcile any SeaweedFS-only changes before rolling back.

## Redpanda 24.3 to 26.3

Use one feature release at a time. For this environment the rehearsal sequence is `24.3.11 → 25.1.12 → 25.2.14 → 25.3.18 → 26.1.21 → 26.2.8 → 26.3.1`. Move Console from 2.3.4 to 3.15.0 after the broker reaches the target. [Redpanda upgrade procedure](https://docs.redpanda.com/streaming/current/upgrade/rolling-upgrade/)

1. Record topics, partition configurations, retained offsets, and consumer-group offsets. Quiesce producers and consumers, stop the broker cleanly, and take a restorable backup of its volume and configuration.
2. Start each intermediate broker with the same volume. Confirm cluster health and readiness, compare topic and offset state, and verify a synthetic produce and consume round trip. Query the broker's Admin API at `GET /v1/features` and wait until `cluster_version` matches `node_latest_version` before advancing. For 26.2.8, both must be 19. The rehearsal showed that the broker can report healthy while the feature version is still 18, which causes the 26.3.1 startup check to reject the upgrade. Keep the advertised internal and host Kafka endpoints compatible with the applications.
3. At the target version, verify Console and test the rule-engine decision publisher and the transaction-management consumer with a synthetic transaction. Confirm that consumer progress resumes from the recorded offsets.
4. Stop at the first failed check. Restore the pre-upgrade backup into a separate volume for rollback. Keep clients quiesced until the restored broker has passed health and offset checks.

## Release gate

Run an image vulnerability scan and the platform quality gate with the final images. Complete the application integration and browser tests before cutting over shared storage or messaging. The isolated rehearsal uses only synthetic data. Shared volumes require a separate cutover.

The rehearsal rebuilt storage and Console with current Alpine packages and rebuilt the broker with current Debian packages. Trivy reported zero critical findings across the three rebuilt images. Storage and Console had zero high findings. The broker retained 51 high findings for which Trivy reported no fixed Debian package version. These findings remain open.

The Jaeger image rebuilds the pinned 2.23.0 release with patched OpenTelemetry Collector modules and the matching, checksum-verified UI. The December 8 isolated check ingested a synthetic span over OTLP HTTP and found its service through the query API. The UI loaded and Trivy reported zero high or critical findings. [OpenTelemetry Collector advisory](https://github.com/advisories/GHSA-vf52-ppm4-c35w)

The December 8 Redpanda rescan still reported 51 high-severity package findings across 13 advisories, with no fixed Debian versions reported for the scanned image. The direct engine E2E tests passed with compiled fixtures. The JWT E2E checks still require an authenticated test gateway configured through `FRAUD_ENGINE_GATEWAY_BASE_URL`. Keep both items open for infrastructure cutover.
