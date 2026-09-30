# IT 123 - Week 5 System Initialization and Service Management
**Names:** Marcelo, Franco B. & Barajas, Angela R.

## Commands Used & Explanations

* **`systemctl get-default`**: Displays the default target (runlevel) the system boots into (e.g., multi-user.target).
* **`systemctl list-units --type=target`**: Lists all available targets on the Ubuntu server.
* **`sudo systemctl isolate <target>`**: Switches the system immediately to a different target (like rescue.target for maintenance).
* **`systemctl list-units --type=service --state=running`**: Shows all currently active and running background services.
* **`sudo systemctl start/stop/restart <service>`**: Manually controls the current active state of a specific service.
* **`sudo systemctl enable/disable <service>`**: Configures whether a service should start automatically when the server boots up.
* **`systemctl is-enabled <service>`**: Verifies the current boot configuration (enabled or disabled) for a service.
* **`journalctl -u <service> --since "5 minutes ago"`**: Pulls the recent system logs for a specific service, which is essential for troubleshooting why a service failed to start.