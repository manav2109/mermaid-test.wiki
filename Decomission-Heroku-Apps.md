## Steps for Decommissioning Heroku Apps

### 1. Backup and Data Retrieval
- **Export Postgres Database:**
```bash
heroku pg:backups:capture --app <app-name>
heroku pg:backups:download --app <app-name>
```
- **Export Redis Data (if applicable):**
```bash
heroku redis:credentials --app <app-name>
# Use a Redis client to dump data manually
```
- **Download Logs:**
```bash
heroku logs --tail --app <app-name>
```
- **Backup Environment Variables:**
```bash
heroku config --app <app-name> > config-backup.env
```

### 2. Audit and Documentation
- Identify all Heroku apps, services, and add-ons in use.
- Document dependencies, configurations, and integrations.
- Review access control and API keys.

### 3. Notify Stakeholders
- Inform relevant teams and stakeholders about the decommissioning timeline.
- Plan a maintenance window to minimize disruption.

### 4. Disable Traffic and Services
- Scale down Heroku dynos to 0:
```bash
heroku ps:scale web=0 worker=0 --app <app-name>
```
- Remove web and worker processes.
- Update DNS records to point to the new environment.

### 5. Verify and Test
- Conduct end-to-end testing on the new platform.
- Monitor logs and performance metrics.
- Ensure all external integrations are functional.

### 6. Remove Sensitive Data and Credentials
- Delete environment variables and API keys from Heroku:
```bash
heroku config:unset VAR_NAME --app <app-name>
```
- Clear any caches or temporary storage.

### 7. Delete Add-ons and Resources
- Remove Postgres, Redis, and other add-ons:
```bash
heroku addons:destroy <addon-name> --app <app-name>
```
- Delete file storage or external services linked to the app.
- Remove Splunk, Grafana, and Pingdom Heimdall.

### 8. Remove Documentation from Biz-Ops
- Architecture docs
- Monitoring docs
- Operational Runbooks
- Technical Overview
- Failover
- Troubleshooting
- Backup & Data Recovery

### 9. Delete the Heroku App
```bash
heroku apps:destroy --app <app-name>
```
- Confirm the deletion when prompted.

### 11. Post-Deletion Review
- Confirm the app is no longer accessible.
- Ensure billing has been stopped.
- Archive documentation and logs for future reference.
