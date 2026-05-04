# Wazuh Agent

This folder prepares the Wazuh agent that will forward host, Docker, and EdgeX runtime events to a Wazuh manager.

Before starting the stack, set the manager IP:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
WAZUH_MANAGER_SERVER=192.168.1.100
WAZUH_AGENT_NAME=edgex-runtime-agent
```

The compose service also mounts:

- `/var/run/docker.sock`: Docker event visibility for the Wazuh Docker listener.
- `/var/lib/docker/containers`: Docker JSON container logs.
- `/var/log`: host logs exposed inside the agent as `/host/var/log`.

If your Linux distribution does not use `/var/log/syslog` or `/var/log/auth.log`, adjust `wazuh-agent-conf` to match your host log files.
