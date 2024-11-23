Последовательность шагов для деплоя средствами git actions.

1. Нужно сформировать пару "приватный ключ" и "публичный ключ".  
Для этого на машине, на которой пишу код под пользователем, под которым пишу код, выполняю команду:  
`ssh-keygen -t ed25519 -C "email_address@domane.name" ` (указав свой email).

2. Далее необходимо на удаленный сервер (на тот, на который предполагается деплоить) добавить публичный ключ из этой пары.  
Для этого с машины, на которой создана пара ключей необходимо выполнить команду:  
`ssh-copy-id -i ~/.ssh/id_ed25519.pub remote_user@remote_host -p remote_ssh_port`

3. Далее создаём github action workflow, в котором обязательно делаем следующие шаги:
- Создаём раннер на `ubuntu-latest`
- Делаем на нём чекаут нужного репозитория через `actions/checkout@v4` и указываем название папки в переменной `path`
- Записываем на раннер приватный ключ и заполняем файл с `known hosts`:  
`run: |`  
`mkdir -p ~/.ssh/  `  
`echo "${{ secrets.DEVUSER_SSH_PRIVATE_KEY}}" > ~/.ssh/id_ed25519  `  
`sudo chmod 700 ~/.ssh  `  
`sudo chmod 600 ~/.ssh/id_ed25519  `  
`ssh-keyscan -p ${{ vars.TEST_HOST_PORT}} ${{ vars.TEST_HOST}} > ~/.ssh/known_hosts  `

- Копируем данные с раннера на удалённый сервер через `rsync`:  
`run: rsync -rav -e 'ssh -p ${{ vars.TEST_HOST_PORT}}' --delete build/ ${{ vars.TEST_USERNAME}}@${{ vars.TEST_HOST}}:/home/${{ vars.TEST_USERNAME}}/nhlstats_posting/`

Здесь `vars` и `secrets` переменные, созданные в `Variables` и `Secrets` в разделе `Settings` репозитория.

Основная информация по аутентификации по ssh с использованием Publick key: https://www.ssh.com/academy/ssh/public-key-authentication
