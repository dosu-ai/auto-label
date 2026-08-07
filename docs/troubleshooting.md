# Troubleshooting

## The workflow never triggers on new issues
Check that the compiled lock file is committed and Actions is enabled.

## Runs fail immediately
The engine secret is usually missing or misnamed for the selected engine.

## Labels are applied but corrections never land on the memory branch
A branch protection rule may be matching the memory branch; exclude it.

## Where do I see what the bot learned?

The corrections live on the memory branch as plain JSONL files.
