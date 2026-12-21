---
'openapi': major
---

**labels**: Remove `rejected` from `LabelSubmissionBulkOutcome` and `LabelSubmissionEventOutcome` enums and replace the 422 response schema for `POST /labels` and `POST /labels/bulk` with the new `LabelSubmissionRejectedError` shape
