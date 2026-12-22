# TradeRipple preview privacy notice

Updated 22 December 2026. TradeRipple is operated by Anson Joseph for a limited, supervised Jira preview. Use synthetic or explicitly approved non-sensitive inputs.

## Data and access

Saving a review stores the shipment ledger, scenario settings and results, reviewer note, date and author Atlassian account ID in Atlassian Forge storage. Storage is separated by app installation and Jira project. Users with Browse Projects can read the full saved ledger and use authorized read-only Rovo actions. Edit Issues is required to publish a review; Administer Projects is required for in-app erasure. Issue restrictions do not conceal content copied into the shared ledger.

The app stores linked Jira issue IDs. Current issue details are fetched using the viewing user's Jira permissions; inaccessible issues are omitted. Jira tasks created through the native form have Jira's own access and retention controls.

## Retention and privacy operations

Saved review bodies and author reporting indexes expire after 365 days. Read-time expiry checks supplement platform deletion. A project administrator can erase an individual saved review earlier. Minimal revision markers remain to prevent number reuse and contain no ledger, note or author identity.

Daily Forge Privacy API reporting handles stored Atlassian author identifiers. Closed accounts cause authored review bodies to be removed; profile changes refresh account reporting metadata. Supplier/owner names and free text imported into the ledger require separate administrator review. This retention default is not a statement of statutory recordkeeping compliance.

Browser drafts/preferences, downloaded CSV/JSON exports, Jira issues, attachments, platform logs and backups have separate lifecycles. In-app erasure cannot recall a downloaded export or remove a Jira task. Backup removal timing is controlled by Atlassian.

## External processing

The scheduled monitor retrieves a fixed public European Commission page. Shipment records are not sent to that website. Rovo runs within the configured Atlassian product and reads only authorized saved app context; Atlassian's platform and AI terms also apply. The app does not add a separate advertising tracker or external ledger-processing backend.

## Requests and support

Contact the administrator of the Jira project for access, correction, export or erasure. The administrator should verify identity and entitlement and handle related Jira/export copies separately.

Technical support for the preview is available through this repository's issue tracker. Do not post ledgers, account IDs, tokens, personal information or confidential evidence in a public issue. Ask your project administrator to coordinate private handling through an approved organizational channel.

## Preview limits

The preview is a bounded 2026 screening aid. It does not authenticate supplier documents, file declarations or provide legal clearance. It has a supported maintenance ceiling of 5,000 lifetime sequence/index records per installation; operators should investigate capacity before 4,000. Public incident paging and service-level commitments are not established.

A customer production rollout requires the operator to review and adapt this notice to the actual deployment, applicable law and customer agreement.
