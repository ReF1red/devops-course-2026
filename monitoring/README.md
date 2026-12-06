# Мониторинг VM

Prometheus, Grafana, Node Exporter и cAdvisor запускаются в ~/monitoring на devops-vm.
Данные Prometheus и Grafana остаются в именованных томах.

```bash
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

С Mac открыть туннель:

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 devops@10.37.129.101
```

Prometheus: http://127.0.0.1:9090, Grafana: http://127.0.0.1:3000.
Дашборд импортируется из dashboard.json. Пароль задаётся локально.
Остановка: sudo docker compose down. Тома до защиты не удалять.
