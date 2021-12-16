at /etc/systemd/system/slackbots-p2.service

[Unit]
Description=Java
After=network.target

[Service]
User=ubuntu
Group=ubuntu
Type=simple
SuccessExitStatus=143

WorkingDirectory=/home/ubuntu/slackbots-p2
ExecStart=java -Dserver.port=8081 -jar target/csa-0.0.1-SNAPSHOT.jar
ExecStop=/bin/kill -15 $MAINPID

[Install]
WantedBy=multi-user.target