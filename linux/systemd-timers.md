# systemd timers instead of cron
    systemctl list-timers
Pair a foo.service with foo.timer; `OnCalendar=daily`, `Persistent=true`
to catch missed runs after downtime.
