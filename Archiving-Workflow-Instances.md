Workflow instance archiving is a maintenance process that moves finished workflow hierarchies that have been inactive for some time period to archive tables in the database. The purpose of archiving is to avoid growing the database table infinitely to maintain nFlow performance.

nFlow does not automatically perform archiving, it must be triggered either programmatically or manually via Java or REST API. There are two parameters controlling the archiving process: `olderThan` defines how long the workflow must have been inactive to be eligible for archiving, and `batchSize` defines how many workflow hierarchies are moved to archive tables in one transaction.

Workflows hierarchies are always archived as one unit. If any workflow in the hierarchy has been modified after the `olderThan` limit, the hierarchy will not be archived. The hierarchy will also be counted as one regarding the `batchSize` limit, regardless of how many child workflows it has.

Archiving moves data from tables `nflow_workflow`, `nflow_workflow_action` and `nflow_workflow_state` to tables `nflow_archive_workflow`, `nflow_archive_workflow_action` and `nflow_archive_workflow_state`. The archive tables contain exactly the same columns as the source tables.
