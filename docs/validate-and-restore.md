# Validate and Restore Settings

Use this guide to confirm that configuration changes have taken effect and to recover when a change produces an unexpected result.

> **Sample application:** The controls and recovery behavior described here are generic examples. A real application may not provide a reset, export, or restore feature. Check its approved documentation before attempting recovery.

## Validate a configuration change

After changing a setting:

1. Return to the relevant settings category.
2. Confirm that the setting displays the intended value.
3. Save the change, if the application requires a separate save action.
4. Reopen the affected application area.
5. Perform a permitted check that confirms the intended behavior.
6. Record the outcome when the change is part of an approved change process.

**Expected result:** The setting displays the intended value and the affected feature behaves as expected.

A displayed setting value alone may not confirm that a connected service or dependent feature is working correctly.

## Record the previous configuration

Before making a high-impact or shared change:

1. Identify the settings that will change.
2. Record their current values using your organization's approved method.
3. Record the expected values.
4. Identify the users, workspaces, or services that may be affected.
5. Follow the required review or approval process.

Do not copy credentials, tokens, private keys, or other secrets into change records.

## Restore a previous value

If a change causes unexpected behavior:

1. Identify the setting that changed.
2. Compare the current value with the previously recorded value.
3. Confirm that restoring the previous value is appropriate.
4. Restore the approved value using the application's settings interface.
5. Save the change, if required.
6. Repeat the validation procedure.

**Expected result:** The setting returns to its previous approved value and the affected behavior is restored, where the setting was the cause.

If the application provides a documented reset or restore function, use it only after reviewing what it resets. A reset may affect more than the setting you intended to change.

## When to escalate

Contact the application owner, IT administrator, or product support team when:

- You cannot access the setting.
- The setting reverts after you save it.
- A change affects other users unexpectedly.
- The application becomes unavailable.
- The setting depends on organization-managed policy or infrastructure.
- Restoring the previous value does not resolve the issue.

## Change record checklist

For an approved configuration change, record the details required by your organization:

- Change purpose.
- Affected application, account, or workspace.
- Setting changed.
- Previous and new values, excluding secrets.
- Approval or change reference, if applicable.
- Validation performed.
- Outcome and follow-up actions.

## Related information

- [Configuration Overview](configuration-overview.md)
- [Workspace Settings](workspace-settings.md)
- [Connectivity Settings](connectivity-settings.md)
- [Troubleshooting](troubleshooting.md)