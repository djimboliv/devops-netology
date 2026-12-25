# devops-netology
### Игнорируемые файлы (terraform/.gitignore)
Благодаря добавленному `.gitignore` в каталоге `terraform`, Git не будет отслеживать:
- локальные директории `.terraform/` с загруженными провайдерами и модулями;
- файлы состояния `*.tfstate` и их резервные копии `*.tfstate.*`;
- логи аварийного завершения `crash.log` и `crash.*.log`;
- файлы переменных `*.tfvars` и `*.tfvars.json` (могут содержать пароли и секреты);
- локальные файлы переопределения конфигурации (`override.tf`, `override.tf.json`, `*_override.tf`, `*_override.tf.json`);
- конфигурационные файлы CLI (`.terraformrc`, `terraform.rc`).
Изменение в ветке fix
Коммит 1 из PyCharm
Коммит 2 из PyCharm