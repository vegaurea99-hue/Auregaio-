# Auregaio-
[Unit] Description=JDTHECUANTUMM-001 Service After=network.target  [Service] Type=simple User=youruser  # IMPORTANT: Change this to a real user WorkingDirectory=/opt/jdt_quantummm/app ExecStart=/usr/bin/python3 /opt/jdt_quantummm/app/jdt_quantummm.py Restart=on-failure RestartSec=5 Environment=PYTHONUNBUFFERED=1  [Install] WantedBy=multi-user.targe
