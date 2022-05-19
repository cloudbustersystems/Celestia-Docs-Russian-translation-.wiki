
Это гайд по настройке лайт-ноды Celestia, которая сможет позволить вам выполнять сэмплирование данных в сети доступности данных (Data Availability, DA).

## Обзор лайт-ноды

Лайт-ноды (Celestia Light Nodes, CLN) обеспечивают доступность данных. Это наиболее распространенный способ взаимодействия с сетью Celestia.

> Примечание: В будущих имплементациях лайт-ноды смогут также публиковать транзакции (см. [ADR](https://github.com/celestiaorg/celestia-node/blob/main/docs/adr/adr-004-state-interaction.md)), хотя в Devnet’e транзакциями занимаются бридж-ноды.

![](https://docs.celestia.org/assets/images/LightNodes-6e065ce02c37e36a01707b9b1edd36b3.png)

Лайт-ноды обладают следующими свойствами:

1. Подключение к бридж-нодам в сети доступности данных (DA). Примечание: лайт-ноды не общаются друг с другом, а только с бридж-нодами.
2. Получают ExtendedHeaders, т.е. обернутые "сырые" заголовки, которые уведомляют ноды Celestia о новых заголовках блоков и соответствующих метаданных DA.
3. Выполняют сэмплирование доступности данных (Data Availability Sampling, DAS) над полученными заголовками.

## Требования к оборудованию

Для работы лайт-ноды рекомендуются следующие минимальные требования к аппаратному обеспечению:

* Оперативная память: 2 GB RAM
* CPU: 1 ядро
* Жесткий диск: 5 GB SSD Storage
* Пропускная способность: 56 Kbps на скачивание/56 Kbps на загрузку

## Установка лайт-ноды

Этот гайд протестирован на примере сервера с ОС Ubuntu Linux 20.04 (LTS) x64.

### Установка зависимостей

После того, как вы настроили свой сервер, подключитесь к нему по ssh, чтобы начать настройку вместе со всеми необходимыми зависимостями для работы лайт-ноды.

Во-первых, обязательно обновите ОС:

```sudo apt update && sudo apt upgrade -y```

Это установит важные пакеты, которые необходимы для выполнения многих задач, таких как загрузка файлов, компиляция и мониторинг ноды:

```
sudo apt install curl tar wget clang pkg-config libssl-dev jq \
build-essential git make ncdu -y
```

### Установите Golang:

Установим Golang на этой машине для того, чтобы мы могли собрать необходимые бинарные файлы для работы лайт-ноды. В частности, Golang необходим для компиляции Celestia Light Node.

```
ver="1.17.2"
cd $HOME
wget "https://golang.org/dl/go$ver.linux-amd64.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go$ver.linux-amd64.tar.gz"
rm "go$ver.linux-amd64.tar.gz"
Теперь нам нужно добавить каталог /usr/local/go/bin в $PATH:
echo "export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.bash_profile
source $HOME/.bash_profile
```

Чтобы проверить правильность установки Go, выполните команду:

```go version```

В выводе должна быть указана установленная версия:

```go version go1.17.2 linux/amd64```

## Установите Celestia Node

> Примечание: Убедитесь, что у вас есть не менее 5+ Гб свободного места для установки лайт-ноды Celestia.

Установите бинарный файл Celestia Node. Убедитесь, что у вас установлены ```git``` и ```golang```.

```
git clone https://github.com/celestiaorg/celestia-node.git
cd celestia-node/
git checkout tags/v0.2.0 -b v0.2.0
make install
```

### Запустите лайт-ноду

> Если вы хотите подключиться к бридж-ноде Celestia и начать синхронизацию лайт-ноды Celestia с не-genesis хэша, то рассмотрите возможность редактирования файла ```config.toml```.

Более подробную информацию о ```config.toml``` можно найти [здесь](https://github.com/celestiaorg/networks/blob/master/config-toml.md).

Инициализируйте лайт-ноду

Выполните следующую команду:

```celestia light init```

Запустите лайт-ноду

Запустите лайт-ноду в качестве процесса-демона в фоновом режиме.

```
sudo tee <<EOF >/dev/null /etc/systemd/system/celestia-lightd.service
[Unit]
Description=celestia-lightd Light Node
After=network-online.target

[Service]
User=$USER
ExecStart=$HOME/go/bin/celestia light start
Restart=on-failure
RestartSec=3
LimitNOFILE=4096

[Install]
WantedBy=multi-user.target
EOF
```

Если файл был создан успешно, вы сможете увидеть его содержимое:

```cat /etc/systemd/system/celestia-lightd.service```

Запустите демона

Включите и запустите демон celestia-lightd:

```
sudo systemctl enable celestia-lightd
sudo systemctl start celestia-lightd
```

Проверьте состояние демона

Проверьте, правильно ли запущен демон:

```sudo systemctl status celestia-lightd```

Проверье логи демона

Проверяйте логи демона в режиме реального времени:

```sudo journalctl -u celestia-lightd.service -f```

Теперь лайт-нода Celestia начнет процесс синхронизации заголовков. После завершения синхронизации лайт-ноду выполнит сэмплирование доступности данных (DAS) с бридж-ноды.

## Сэмплирование доступности данных (DAS)

### Предварительные условия:

Для продолжения, вам понадобятся:
* Лайт-нода Celestia, подключенная к бридж-ноде
* Кошелек Celestia

Откройте 2 окнатерминала, чтобы посмотреть на то, как работает сэмплирование доступности данных:

1. В 1 окне терминала откройте журнал логов лайт-ноды
2. В 2 окне терминала используйте CLI приложения Celestia для отправки в сеть платной транзакции payForMessage

### Создайте кошелек

Во-первых, вам нужен кошелек, чтобы оплатить транзакцию.

Вариант 1: Используйте кошелек Keplr, который имеет бета-поддержку Celestia.

Ознакомьтесь с эксплорером [здесь](https://staking.celestia.observer/)

Вариант 2: Загрузите бинарный файл Celestia App, в котором есть CLI для создания кошельков. 

В случае выбора 2 варианта проделайте следующие шаги:

Скачайте бинарный файл Celestia-App

Скачайте бинарный файл celestia-appd в папку ```$HOME/go/bin```, который будет использоваться для создания кошельков.

```
git clone https://github.com/celestiaorg/celestia-app.git
cd celestia-app/
git checkout tags/v0.1.0 -b v0.1.0
make install
```

Проверьте корректность комплияции бинарного файла

Чтобы проверить, корректно ли скомпилировался бинарный файл, вы можете запустить его, используя флаг ```--help```:

```celestia-appd –help```

Создайте кошелек

Создайте кошелек с любым произвольным именем кошелька, например mywallet:
 
```celestia-appd keys add mywallet```

Сохраните мнемоник (сид-фразу), так как это единственный способ восстановить кошелек валидатора в случае его потери!

### Пополните кошелек

Вы можете пополнить созданный кошелек через Discord, отправив это сообщение в канале #faucet:

```!faucet celes1xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx```

Дождитесь подтверждения об успешной отправке токенов. Чтобы проверить, успешно ли токены прибыли на кошелек получателя, выполните приведенную ниже команду, заменив публичный адрес на свой собственный:

```celestia-appd q bank balances celes1xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx```

### Отправьте транзакцию

Во втором окне терминала отправьте транзакцию ```payForMessage``` с помощью ```celestia-appd``` (или сделайте это в кошельке):

```
celestia-appd tx payment payForMessage <hex_namespace> <hex_message> \
--from <wallet_name> --keyring-backend <keyring-name> \
--chain-id <chain_name>
```

Например:

```
celestia-appd tx payment payForMessage 0102030405060708 \
68656c6c6f43656c6573746961444153 --from myWallet --keyring-backend test \
--chain-id devnet-2
```

### Наблюдайте за работой сэмплирования доступности данных (DAS) в действии

В логах лайт-ноды вы должны будете увидеть, как работает сэмплирование доступности данных:
Например:

```
INFO das das/daser.go:96 sampling successful {“height”: 81547, “hash”: \
“DE0B0EB63193FC34225BD55CCD3841C701BE841F29523C428CE3685F72246D94”, \
“square width”: 2, “finished (s)”: 0.000117466}
```