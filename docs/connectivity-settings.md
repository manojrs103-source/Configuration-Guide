# Connectivity Settings

Use this guide to review connectivity-related settings for the sample desktop productivity application.

> **Sample application:** The controls and examples in this article are generic. They are not verified requirements for a real product. Obtain network, proxy, and integration values from the responsible IT administrator or approved product documentation.

## Before you begin

Make sure that:

- You know which application service or integration you need to access.
- You have the approved configuration details.
- You have permission to change the relevant settings.
- You understand your organization's network and security requirements.

Do not guess server addresses, ports, proxy values, certificates, or authentication settings.

## Open connectivity settings

1. Launch the application.
2. Open **Settings**.
3. Select **Connectivity**, **Network**, or the equivalent category, if available.
4. Review the displayed options.

**Expected result:** The application displays the connectivity options available to your account.

## Review network or proxy configuration

Some applications use the operating system's network configuration. Others provide application-specific proxy settings.

1. Check whether the application uses system network settings or provides its own controls.
2. Obtain any required proxy details from your IT administrator.
3. Enter values only when the application requires them and the administrator has approved them.
4. Save the changes, if required.
5. Follow your organization's process to test the connection.

**Expected result:** The application uses the approved network configuration.

Do not disable certificate validation, endpoint protection, or other security controls to resolve a connection issue.

## Review connected services

If the application connects to organization-managed services:

1. Open the connected services or integrations section.
2. Review the services listed.
3. Confirm that each connection is expected and approved.
4. Follow the service owner's instructions to connect, update, or disconnect a service.
5. Confirm the connection status shown by the application.

**Expected result:** The application displays the current status of the configured services.

Never enter access tokens, passwords, or client secrets into an unapproved location. Do not publish credentials in screenshots, configuration examples, or support requests.

## Validate connectivity

1. Confirm that the required service is available according to the service owner's status information.
2. Check that the application displays a connected or healthy status, if provided.
3. Perform an approved, non-destructive action that uses the connection.
4. Record any error message without including secret values.
5. Contact IT support if the connection remains unavailable.

## Related information

- [Workspace Settings](workspace-settings.md)
- [Validate and Restore Settings](validate-and-restore.md)
- [Troubleshooting](troubleshooting.md)