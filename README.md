# Review settings

This repository supplies the [shared review settings](https://docs.coderabbit.ai/configuration/guides/all-repositories) for Kosh repositories without a local override. The GitHub App reads the root configuration on the default branch.

Review draft and ready pull requests on any base branch, then review changes on each push. Keep author-written pull request descriptions intact. Leave feedback in review threads. Keep builds and tests independent of review availability. A skipped or rate-limited check does not count as a review.

For a missed review, check the pull request status and included usage before requesting one review. The [service limits](https://docs.coderabbit.ai/faq) apply across repositories. Do not run retry loops or enable paid overages. The local CLI uses the developer's own login. Never put that login in a workflow.

Validate changes against the [V2 schema](https://coderabbit.ai/integrations/schema.v2.json). A repository with a local configuration can opt in to the shared defaults with `inheritance: true`.
