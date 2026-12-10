# StatefulSet concepts

The handout describes StatefulSets for workloads that need stable Pod identities and persistent storage, with databases and distributed systems as examples.

Key topics to practise:

- Stable ordinal Pod names such as `app-0`, `app-1`.
- Headless Services and stable network identities.
- PersistentVolumeClaims created from `volumeClaimTemplates`.
- Ordered rollout and scaling behavior.
- Backup, restore and database-specific operations.

The supplied tutorial explains the concept but does not contain a complete StatefulSet manifest. Add a tested example after choosing a StorageClass and a database/application image appropriate for your lab.
