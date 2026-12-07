# Практика 11 — Ansible

Управляющий узел: WSL/Linux с Ansible и ключом ~/.ssh/devops_vm.
Управляемый: отдельная учебная Ubuntu Server 24.04 amd64, порт SSH 22.
Используйте чистый клон снимка 01-clean-install. Существующую VM с ПР 5–8 не перезаписывайте.
Консоль VirtualBox оставьте открытой до проверки ключевого доступа.

- base: пакеты, официальный репозиторий Docker, службы.
- ssh: учётка devops, открытый ключ, sudo, проверка и перезапуск SSH, UFW.
- nginx: отдельный reverse proxy и проверка конфигурации перед reload.
- app: сначала pull образа по SHA, затем контейнер на 127.0.0.1:5000 и /health.

На управляющем узле укажите фактические значения (SHA — из опубликованных тегов GHCR):
```bash
export VM_HOST=IP_ЧИСТОГО_КЛОНА
export PR10_IMAGE_SHA=ПОЛНЫЙ_SHA_ИЗ_GHCR
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-inventory -i inventory/bootstrap.ini --graph
ansible-inventory -i inventory/prod.ini --graph
ansible-playbook -i inventory/bootstrap.ini site.yml --syntax-check
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ssh -i ~/.ssh/devops_vm -o BatchMode=yes "devops@$VM_HOST" 'whoami && sudo -n true'
curl --fail --show-error "http://$VM_HOST/health"
ansible-playbook site.yml
ansible-playbook verify.yml
ansible-playbook verify.yml
```

До bootstrap проверь отпечаток ключа хоста по консоли VM и сохрани проверенный ключ в known_hosts; не отключай host_key_checking.
На повторном site.yml и двух проверках verify.yml зафиксируй реальные PLAY RECAP.
Проверь sshd -T, прямой порт 5000 только на loopback и отказ password-only SSH.

Два опыта только на этом учебном клоне:
1. После штатного запуска имитируй drift по шагу 5.1 методички: удали только devops-ci-app
   и измени upstream его отдельного сайта на 5001. Зафиксируй 502. Запусти site.yml:
   плейбук вернёт контейнер и конфигурацию Nginx. Зафиксируй 200 и затем повтор без изменений.
2. Запусти ansible-playbook site.yml -e app_tag=no-such-image-pr11. Зафиксируй ошибку pull
   и доступность прежнего контейнера через Nginx. Повтори без -e. Остановленный вручную
   контейнер должен провалить verify.yml; site.yml возвращает его в работу.
