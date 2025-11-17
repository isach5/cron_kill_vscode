# Auto-Kill Idle VSCode Server

This script automatically terminates the VSCode Server process if it has been running for more than 1 hour, helping keep your server clean and avoid unnecessary resource usage.

## 📌 Installation

Copy and run the following command in your server terminal:
```bash
cat > /usr/local/bin/kill-vscode-idle.sh << 'EOF'
#!/bin/bash
LOG_FILE="/var/log/vscode-auto-kill.log"
while true; do
  if pgrep -f vscode-server > /dev/null; then
    VSCODE_PID=$(pgrep -f vscode-server | head -1)
    IDLE_TIME=$(ps -p $VSCODE_PID -o etimes= 2>/dev/null | awk '{print $1}')
    if [ -n "$IDLE_TIME" ] && [ "$IDLE_TIME" -gt 3600 ]; then
      pkill -f vscode-server
      echo "$(date '+%Y-%m-%d %H:%M:%S') - VSCode Server cerrado (Tiempo: ${IDLE_TIME}s)" >> $LOG_FILE
    fi
  fi
  sleep 300
done
EOF
chmod +x /usr/local/bin/kill-vscode-idle.sh \
&& (crontab -l 2>/dev/null; echo "@reboot nohup /usr/local/bin/kill-vscode-idle.sh > /dev/null 2>&1 &") | crontab - \
&& nohup /usr/local/bin/kill-vscode-idle.sh > /dev/null 2>&1 &
```

## 🛠️ What this does

- Creates a script at `/usr/local/bin/kill-vscode-idle.sh`
- Checks every 5 minutes (`sleep 300`)
- If VSCode Server has been running for more than 3600 seconds (1 hour):
  - ✅ Automatically kills it
  - ✅ Logs the event in `/var/log/vscode-auto-kill.log`
- Adds the script to crontab with `@reboot`
- Starts the script immediately in the background

## 📄 Log File

You can view the log entries with:
```bash
cat /var/log/vscode-auto-kill.log
```

## 🗑️ Uninstallation

To remove the script and stop the service:
```bash
pkill -f kill-vscode-idle.sh
crontab -l | grep -v "kill-vscode-idle.sh" | crontab -
rm /usr/local/bin/kill-vscode-idle.sh
rm /var/log/vscode-auto-kill.log
```

## ⚙️ Configuration

To change the idle timeout, edit the script and modify the `3600` value (in seconds):
```bash
nano /usr/local/bin/kill-vscode-idle.sh
```

Then restart the service:
```bash
pkill -f kill-vscode-idle.sh
nohup /usr/local/bin/kill-vscode-idle.sh > /dev/null 2>&1 &
```
