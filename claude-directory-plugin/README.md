# FetchSandbox Rehearsal

Rehearse one integration failure before changing or merging a workflow. For
example, check that retrying a delivery after a worker stops leaves one email
effect. Start with a rule for what must stay true, agree on the planned test,
and read the resulting receipt to compare expected and observed behavior.

The bundled skill guides Claude through a rehearsal in a disposable test
environment. The remote connector at `https://fetchsandbox.com/mcp/claude`
uses FetchSandbox account authorization. The connector sends the declared test
contract and approved test requests to FetchSandbox, and returns rehearsal
state and receipts. Use synthetic inputs and test applications you own or are
authorized to test. Keep credentials out of prompts and receipts. The account
owner reviews and approves the exact prepared rehearsal before it can run.

## Data handling

Claude sends the tool inputs you provide to FetchSandbox, including test-app
details, synthetic inputs, expected behavior and job or run IDs. FetchSandbox
uses the connected account to authorize tool calls and stores run history and
usage records. An approved run can send requests to the declared test app and
configured twins. The skill itself uses only the declared FetchSandbox MCP
connector. It does not need production credentials or customer records.

Review receipts before sharing their links. The FetchSandbox privacy policy
describes account data, retention and deletion options.

[Setup](https://fetchsandbox.com/mcp) ·
[Privacy](https://fetchsandbox.com/privacy) ·
[Support](https://github.com/fetchsandbox/mcp/issues)
