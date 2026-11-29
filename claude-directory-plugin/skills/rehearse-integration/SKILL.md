---
name: rehearse-integration
description: Plan and verify one API integration behavior before merging a workflow change, especially retries, duplicate delivery and partial failures.
---

# Rehearse an integration

1. Identify the application under test, the failure boundary, the starting
   state, and one expected effect or state change. For a PR, use the changed
   revision and keep the inputs and rule fixed across comparisons. Ask for
   missing details that affect what will be measured.
2. Use the FetchSandbox `plan_rehearsal` tool with a disposable test application
   the user is authorized to test. Use synthetic inputs and isolated provider
   twins. Check that the prepared contract captures the intended behavior.
3. Use `prepare_rehearsal`, then ask the owner to review and approve the exact
   prepared contract in FetchSandbox. Keep temporary credentials in the
   protected setup flow. Proceed with `run_rehearsal` only after approval.
4. Use `get_rehearsal` or `get_job` to read the completed result. Report the
   expected and observed effect, any failed or unmeasured checks, and the
   receipt link. A queued run, tool response, or report without the required
   state evidence does not establish the expected behavior.
