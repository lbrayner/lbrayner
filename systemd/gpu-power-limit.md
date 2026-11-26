```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gpu-power-limit.service
nvidia-smi -q -d POWER | grep -i "power limit"
```

Create `/etc/systemd/system/gpu-power-limit.service`:

```ini
[Unit]
Description=Set NVIDIA GPU power limit
After=multi-user.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/bin/nvidia-smi -pl 160
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
