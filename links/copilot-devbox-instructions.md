# Devbox environment

This Linux devbox (Azure VM) is deallocated every Sunday at 23:55 Pacific by
`devbox-weekly-deallocate.timer`, which stops every running process, including
Copilot and Agency sessions.

- Before starting long-running or unattended work that may still be running at
  that time, tell the user and ask whether to skip this week's shutdown.
- `touch ~/.no-weekly-shutdown` skips the shutdown until the file is removed.
  Only create it with the user's approval, and remind the user to delete it
  once the work is done.
- Check the next scheduled shutdown with
  `systemctl list-timers devbox-weekly-deallocate.timer`.
- The resource group is deleted by the janitor if it is not renewed within a
  month. The login banner shows the remaining time and the `janitor_reset`
  command to renew it.
