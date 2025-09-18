# Оглавление

- [О проекте](#о-проекте)  
  - [Цели](#цели)  
- [Terraform cкрипт `terraform_pre_run.sh`](#terraform-cкрипт-terraform_pre_runsh)  
  - [Назначение](#назначение)  
  - [Логика работы](#логика-работы)  
  - [Важные моменты](#важные-моменты)  
- [1 Ansible скрипт `add_ips_to_hosts.sh`](#1-ansible-скрипт-add_ips_to_hostssh)  
  - [Назначение](#назначение-1)  
  - [Логика работы](#логика-работы-1)  
  - [Важные моменты](#важные-моменты-1)  
- [2 Ansible cкрипт `sync_to_master.sh`](#2-ansible-cкрипт-sync_to_mastersh)  
  - [Назначение](#назначение-2)  
  - [Логика работы](#логика-работы-2)  
  - [Важные моменты](#важные-моменты-2)  
- [3 Ansible скрипт `run_ansible_on_master.sh`](#3-ansible-скрипт-run_ansible_on_mastersh)  
  - [Назначение](#назначение-3)  
  - [Логика работы](#логика-работы-3)  
  - [Важные моменты](#важные-моменты-3)  

---

# О проекте

Этот репозиторий — демонстрация промышленной автоматизации с помощью **bash-скриптов** для веб-приложения [`health-api`](https://github.com/vikgur/health-api-for-microservice-stack). Скрипты управляют инфраструктурой в **Yandex Cloud**: подготавливают окружение `Terraform`, формируют **Ansible-инвентарь**, синхронизируют файлы на мастер-ноду и запускают `Ansible`-деплой. Скрипты являются частью GitOps-паттерна автоматизированного поднятия окружений для `stage` и `prod` с помощью [`Terraform`](https://github.com/vikgur/terraform-yandex-cloud-health-api) и установки необходимых зависимостей с помощь [`Ansible`](https://github.com/Vikgur/ansible-gitops-bootstrap-health-api).

## Цели

* Показать, как с помощью простых bash-утилит можно автоматизировать ключевые DevOps-задачи.
* Обеспечить воспроизводимую схему развёртывания окружений `stage` и `prod`.
* Продемонстрировать интеграцию CLI Yandex Cloud, Terraform и Ansible через оболочку.
* Дать примеры реальных инструментов подготовки IaC, мастер-ноды и воркеров для дальнейшего использования в CI/CD.
* Показать, что серии команд легко интегрировать в **Makefile**. Например, через [`Ansible`](https://github.com/Vikgur/ansible-gitops-bootstrap-health-api) поднятие и запуск `stage`:

  ```bash
  chmod +x add_ips_to_hosts.sh
  ./add_ips_to_hosts.sh stage
  chmod +x sync_to_master.sh
  ./sync_to_master.sh stage
  chmod +x run_ansible_on_master.sh
  ./run_ansible_on_master.sh stage
  ```

  — может выполняться одной командой `make stage` из основного монорепозитория.

---

# Terraform cкрипт `terraform_pre_run.sh`

## Назначение

Подготавливает окружение для запуска [`Terraform`](https://github.com/vikgur/terraform-yandex-cloud-health-api) в директориях `terraform/stage` или `terraform/prod`. Автоматически получает параметры из Yandex Cloud CLI, обновляет `terraform.tfvars` и выполняет базовые команды Terraform.

## Логика работы

1. Проверяет текущую директорию.

   * Скрипт должен выполняться только из `terraform/stage` или `terraform/prod`.
2. Устанавливает переменную окружения `TF_CLI_CONFIG_FILE`.
3. Получает параметры из Yandex Cloud CLI:

   * `TOKEN` — IAM-токен (`yc iam create-token`).
   * `IMAGE_ID` — ID готового образа `ubuntu-24-04` из `standard-images`.
   * `CLOUD_ID` — идентификатор облака.
   * `FOLDER_ID` — идентификатор папки.
   * `ZONE` — первая доступная зона.
4. Функция `set_var()`:

   * Если ключ уже есть в `terraform.tfvars` — заменяет значение.
   * Если ключа нет — добавляет новую строку.
5. Записывает все полученные параметры в `terraform.tfvars`:

   * `yc_token`
   * `image_id`
   * `yc_cloud_id`
   * `yc_folder_id`
   * `yc_zone`
6. Запускает базовые команды Terraform:

   * `terraform init -upgrade`
   * `terraform validate`
   * `terraform plan -var-file=terraform.tfvars`

## Важные моменты

* Скрипт гарантирует, что `terraform.tfvars` всегда содержит актуальные значения из Yandex Cloud.
* Автоматизирует процесс подготовки окружения, избавляя от ручного поиска ID образов, cloud-id и folder-id.
* Используется как обязательный pre-run перед любым применением Terraform.

# 1 Ansible скрипт `add_ips_to_hosts.sh`

## Назначение

Автоматически собирает IP-адреса мастер- и воркер-нод из **Yandex Cloud** и формирует корректный `hosts.yaml` для Ansible-инвентаря. Это упрощает подключение [`Ansible`](https://github.com/Vikgur/ansible-gitops-bootstrap-health-api) к нужному окружению (`stage` или `prod`).

## Логика работы

1. Принимает параметр окружения: `stage` или `prod`.

   * Если параметр не указан или неверный — выводит подсказку и завершает работу.
2. Функция `get_ip()`:

   * Вызывает `yc compute instance get <имя>` и получает IP-адрес через `jq`.
3. Определяет имена воркер-нод:

   * `k3s-worker-1-<env>`
   * `k3s-worker-2-<env>`
4. Получает IP-адреса этих нод.

   * Если IP не найдены — выводит ошибку и завершает работу.
5. Создаёт каталог `ansible/inventories/<env>`, если его нет.
6. Генерирует `hosts.yaml` для `ansible/inventories/<env>`:

   ```yaml
   stage:
     children:
       master:
         hosts:
           k3s-master:
             ansible_host: 127.0.0.1
             ansible_connection: local
       workers:
         hosts:
           k3s-worker-1:
             ansible_host: <IP воркера 1>
           k3s-worker-2:
             ansible_host: <IP воркера 2>
   ```
7. Сообщает о готовности инвентаря.

## Важные моменты

* Обеспечивает **динамическую генерацию инвентаря** под текущее окружение.
* Мастер всегда локальный (`127.0.0.1`), так как Ansible запускается с него.
* Воркеры подставляются с реальными внешними IP из Yandex Cloud.

---

# 2 Ansible cкрипт `sync_to_master.sh`

## Назначение

Копирует необходимые каталоги (`ansible/`, `helm/`, `bitnami_charts/`) с локальной машины на мастер-ноду в **Yandex Cloud**. Используется для подготовки окружения перед запуском [`Ansible`](https://github.com/Vikgur/ansible-gitops-bootstrap-health-api).

## Логика работы

1. Принимает параметр окружения: `stage` или `prod`.

   * Если параметр неверный — выводит подсказку и завершает работу.
2. Определяет имя мастера: `k3s-master-<env>`.
3. Получает внешний IP мастера из Yandex Cloud (`yc compute instance get …`).

   * Если IP не найден — выводит ошибку и завершает работу.
4. Через SSH создаёт на мастере структуру каталогов:

   ```bash
   ~/health-api/{ansible,helm,bitnami_charts}
   ```
5. С помощью `rsync` копирует:

   * `ansible/` → `~/health-api/ansible/`
   * `helm/` → `~/health-api/helm/` (с учётом `helm/rsync-exclude.txt`)
   * `bitnami_charts/bitnami/postgresql` → `~/health-api/bitnami_charts/`
6. Сообщает об успешном копировании.

## Важные моменты

* Использует приватный ключ `~/.ssh/id_ed25519_yacloud` для подключения.
* На мастер попадает только PostgreSQL из bitnami-чартов, остальные чарты исключены.
* Защита от случайного копирования лишних файлов реализована через `rsync --exclude` и `--include`.
* Мастер-нода становится центральной точкой для запуска Ansible и деплоя Helm.

---

# 3 Ansible скрипт `run_ansible_on_master.sh`

## Назначение

Запускает установку **k3s-кластера** и деплой через [`Ansible`](https://github.com/Vikgur/ansible-gitops-bootstrap-health-api) прямо с мастер-ноды в **Yandex Cloud**. Готовит окружение (SSH, yq, файлы для воркеров), устанавливает k3s на мастере и запускает плейбук в зависимости от заданного окружения (`stage` или `prod`).

## Логика работы

1. Принимает параметр окружения: `stage` или `prod`.

   * Если параметр неверный — выводит подсказку и завершает работу.
2. Получает внешний IP мастера через `yc compute instance get …`.

   * Если IP не найден — завершает работу.
3. Подключается по SSH к мастеру и выполняет шаги:

### 0. (Закомментированный шаг) Получение Let's Encrypt сертификата

* Планировался автоматический выпуск TLS-сертификата для домена `health-api` ещё **до запуска k3s**:

  * Установка certbot.
  * Выпуск сертификата в standalone-режиме.
  * Проверка наличия `fullchain.pem`.
* Сейчас шаг отключён (закомментирован), так как реализован паттерн, где сертификат ставится вручную для контроля. Задуман для защиты API через HTTPS с самого начала.

### 1. Копирование SSH-ключей

* Создаёт `~/.ssh`.
* Добавляет публичный ключ в `authorized_keys` (если ещё не добавлен).
* Записывает приватный ключ в `id_ed25519_yacloud`.
* Настраивает права доступа на файлы и директорию.

### 2. Установка `yq`

* Скачивает бинарь `yq` в `/usr/local/bin/`.
* Дает права на исполнение.
* Проверяет установленную версию.

### 3. Получение IP воркеров

* Извлекает адреса `k3s-worker-1` и `k3s-worker-2` из `hosts.yaml` с помощью `yq`.

### 4. Установка k3s на мастере

* Скачивает скрипт установки k3s.
* Запускает установку с отключением `traefik`, `cloud-controller`, `network-policy`.
* Настраивает kubeconfig с правами `644`.

### 5. Проверка установки k3s

* Проверяет наличие бинаря `/usr/local/bin/k3s`.

### 6. Проверка `kubectl`

* Выполняет `k3s kubectl get nodes` и проверяет корректность работы.

### 7. Подготовка файлов для воркеров

* Копирует бинарь `k3s` в `~/k3s-agent`.
* Создаёт `k3s-agent.env` с:

  * `K3S_URL` (адрес мастера).
  * `K3S_TOKEN` (токен из `node-token`).

### 8. Копирование файлов в роль Ansible

* Копирует `k3s` и `k3s-agent.env` в `ansible/roles/k3s/files/`.

### 9. Получение/обновление конфигурации `argocd-config-health-api`

* Клонирует репозиторий `argocd-config-health-api`, если он отсутствует.
* Иначе выполняет `git pull` для обновления.

### 10. Получение/обновление `gitops-apps-health-api`

* Клонирует репозиторий `gitops-apps-health-api`, если он отсутствует.
* Иначе выполняет `git pull` для обновления.

### 11. Установка Ansible

* Устанавливает ansible через `apt`.
* Переходит в `~/health-api/ansible`.

### 12. Запуск Ansible: установка ролей и применение плейбука

* Ставит зависимости коллекций через `ansible-galaxy`.
* Определяет версию автоматически:

  * для **prod** берётся последний git-тег (`git describe --tags --abbrev=0`),
  * для **stage** формируется тег `stage-<shortsha>` (`git rev-parse --short HEAD`).
* Запускает playbook с найденной версией.

## Важные моменты

* Мастер становится точкой входа: с него и запускается Ansible.
* Предусмотрен сценарий полной изоляции воркеров без интернета (через локальные бинарь и env).
* Есть закомментированный блок для интеграции с Let's Encrypt с автоустановкой и автообновлением сертификата (на будущее).
* Полностью автоматизирует установку и конфигурацию мастер-ноды + запуск ansible-деплоя.
