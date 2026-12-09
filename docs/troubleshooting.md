# Troubleshooting

Use this guide to investigate common configuration problems in the sample desktop productivity application.

> **Sample application:** These scenarios and recovery suggestions are generic. Actual error messages and behavior depend on the product and your organization's configuration policies.

## I cannot open the settings page

1. Confirm that you are signed in.
2. Check that you are using the intended account or workspace.
3. Confirm whether your role provides access to the settings.
4. Contact the workspace owner or administrator if the settings remain unavailable.

## I cannot change a setting

The setting may be controlled by an administrator or organization policy.

1. Review any message displayed by the application.
2. Confirm that you have the required permission.
3. Check whether the setting is marked as managed or read-only.
4. Contact the responsible administrator if you need the value changed.

Do not attempt to bypass administrator-managed controls.

## My changes are not saved

1. Check whether the application requires you to select **Save** or **Apply**.
2. Confirm that the application displays a successful save message, if one is provided.
3. Reopen the settings page and review the value.
4. Check your network connection if settings are stored by an online service.
5. Contact support if the setting continues to revert.

## A configuration change affects other users

1. Stop making additional changes.
2. Identify the setting that changed.
3. Determine whether the setting applies to a workspace or organization.
4. Notify the responsible administrator or workspace owner.
5. Follow the approved process to restore the previous value, if appropriate.

Do not make further shared changes until the impact is understood.

## The application cannot connect to a service

1. Record the displayed error message.
2. Confirm that the service is available through the approved status or support channel.
3. Check whether the workstation has network access.
4. Confirm proxy or connection values with your IT administrator.
5. Contact the service owner if the connection remains unavailable.

Do not disable security controls or enter unverified server details.

## A setting is missing

1. Confirm that you opened the correct settings category.
2. Check whether the feature is available for your application version or account type.
3. Confirm whether the setting is controlled by an administrator.
4. Review approved product documentation or contact the product owner.

## Information to include in a support request

Provide only information permitted by your organization's support process:

- Application name and version.
- Account or workspace context, where appropriate.
- Setting category and name.
- Expected and observed behavior.
- Date and approximate time of the issue.
- Exact error message, excluding secret values.
- Steps already taken.
- Whether other users are affected.

Never include passwords, authentication codes, access tokens, private keys, or other credentials.

## Related information

- [Configuration Overview](configuration-overview.md)
- [General Settings](general-settings.md)
- [Workspace Settings](workspace-settings.md)
- [Connectivity Settings](connectivity-settings.md)
- [Validate and Restore Settings](validate-and-restore.md)