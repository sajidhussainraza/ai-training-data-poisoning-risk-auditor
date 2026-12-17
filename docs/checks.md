# Checks

## Dataset source provenance not tracked

Key `source_provenance_tracked`, severity critical, weight 20. Unknown-origin data carries unknown intent. Fix: Record source, licence and collector per dataset.

## Label integrity not checked

Key `label_integrity_checked`, severity critical, weight 16. Flipped labels teach the model the attacker lesson. Fix: Sample-audit labels and measure annotator agreement.

## No poisoning anomaly screening

Key `anomaly_screening_applied`, severity high, weight 14. Backdoor triggers hide as statistical outliers. Fix: Screen for trigger patterns and distribution anomalies.

## Deduplication not done

Key `deduplication_done`, severity high, weight 10. Duplicated poisoned samples outweigh clean data. Fix: Deduplicate exact and near-duplicate records.

## Datasets not versioned

Key `dataset_versioning`, severity high, weight 12. Unversioned data makes poisoning impossible to roll back. Fix: Version datasets with hashes per training run.

## Contributor access uncontrolled

Key `contributor_access_controlled`, severity medium, weight 10. Open write access invites targeted poisoning. Fix: Gate contributions with review and identity checks.

## No canary or holdout tests

Key `holdout_canary_tests`, severity medium, weight 12. Backdoors pass accuracy tests and fail only on triggers. Fix: Keep canary sets that probe known trigger families.

## Data-to-model lineage not recorded

Key `lineage_to_model_recorded`, severity low, weight 6. Affected models cannot be found after a poisoning report. Fix: Record which dataset version trained which model.
