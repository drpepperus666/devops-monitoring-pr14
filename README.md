# Мониторинг: практическая работа № 14

Учебный проект: Prometheus, Grafana, Node Exporter и cAdvisor на отдельной Linux VM. Конфигурация и дашборд находятся в каталоге `monitoring/` ветки и запроса на слияние.

Службы мониторинга привязаны к loopback. Удалённый доступ организуется через SSH-туннель. Не публикуйте интерфейсы в интернет. cAdvisor работает с повышенными привилегиями и доступом к данным узла; используйте только выделенную учебную VM.

Для запуска на VM с Docker Engine и Docker Compose V2:

```sh
cd monitoring
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

При первом входе в Grafana измените начальный пароль. Пароли, содержимое Docker volumes и ключи в Git не включаются. Остановка без удаления томов: `sudo docker compose down`.
