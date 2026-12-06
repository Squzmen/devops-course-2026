# Мониторинг учебной виртуальной машины

Стек рассчитан на выделенную VM с Docker Engine и Docker Compose V2. Установите уникальный пароль Grafana в локальной переменной GRAFANA_ADMIN_PASSWORD или в защищённом файле .env. Запустите проверку docker compose config -q и затем docker compose up -d. В Grafana импортируйте dashboard.json. Все порты слушают loopback ВМ. Для интерфейсов Prometheus и Grafana используйте SSH-туннель на порты 9090 и 3000.

Команда docker compose down сохраняет именованные тома с метриками и базой Grafana. В учебной среде cAdvisor работает с привилегиями и системными монтированиями. Данные и пароли в Git не включаются.
