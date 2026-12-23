# Обновления панели RouterVPN

[Текущий подписанный выпуск](https://github.com/barabbaslatro/RouterVPN-Panel-Releases/releases/latest) · [История изменений](CHANGELOG.md)

## Обновление до 3.31.0

Порядок ниже проверен для перехода с 3.30.0 на рабочем OpenWrt. Выпуск включает пакет панели и отдельный комплект служб OpenWrt. Для ускоренного обработчика запросов и актуальной версии автопереключения нужны оба комплекта. [Выпуск 3.31.0](https://github.com/barabbaslatro/RouterVPN-Panel-Releases/releases/tag/v3.31.0)

1. Войдите в панель как владелец, откройте **Настройки → Обновление панели** и установите 3.31.0. Дождитесь сообщения о завершении.
2. Скачайте из выпуска `routervpn-runtime-3.31.0.tar.gz` и `routervpn-runtime-3.31.0.tar.gz.sig`. Скопируйте оба файла в `/tmp` на роутере.
3. Подключитесь по SSH от root. Выполните команды ниже. Архив распаковывается после проверки подписи, а установщик проверяет версию и файлы панели. Дождитесь сообщения `Runtime 3.31.0 installed`. На остановку прежних фоновых процессов и запуск новых может уйти до двух минут.

```sh
(
  set -eu
  umask 077
  stage="$(mktemp -d /tmp/routervpn-331.XXXXXX)"
  cd "$stage"
  asset=routervpn-runtime-3.31.0.tar.gz
  cp "/tmp/$asset" "/tmp/$asset.sig" .
  openssl dgst -sha256 -verify /etc/routervpn/panel-update.pub.pem -signature "$asset.sig" "$asset"
  tar -xzpf "$asset"
  ucode runtime-install.uc check
  ucode runtime-install.uc install
)
```

После установки откройте панель заново и проверьте состояние подключения. Для работы автопереключения нужны как минимум два совместимых сохранённых профиля. Включите **Профили и прокси → Автопереключение серверов** и нажмите **Сохранить**, если хотите разрешить роутеру выбирать между ними. Панель сохраняет выбор владельца из версии 3.30.0. Служба автопереключения требует комплект служб той же версии, что и панель.

При прерывании установки служебных файлов повторите шаг 3. Установщик восстановит незавершённую транзакцию перед новой записью.

### Файлы выпуска 3.31.0

| Файл | Назначение |
| --- | --- |
| `routervpn-update.json` | Манифест с версией, адресом, размером и SHA-256 пакета панели. |
| `routervpn-update.sig` | Подпись манифеста. |
| `routervpn-panel-3.31.0.json` | Пакет с файлами панели. |
| `routervpn-runtime-3.31.0.tar.gz` | Обработчик запросов, монитор VPN, помощник подключения и служба автопереключения. |
| `routervpn-runtime-3.31.0.tar.gz.sig` | Подпись комплекта служб. |

## Файлы первой установки обновлятора

| Файл | Назначение |
| --- | --- |
| `routervpn-bootstrap-3.28.0.tar.gz` | Первая установка обновлятора по SSH на проверенную базу `3.27.0-manual-performance-rc1`. |
| `panel-update.pub.pem` | Публичный ключ RSA‑3072. На роутере хранится в `/etc/routervpn/panel-update.pub.pem`. |
| `routervpn-update.json` | Манифест с версией, адресом, размером и SHA‑256 пакета. |
| `routervpn-update.sig` | Подпись манифеста. |
| `routervpn-panel-3.28.1.json` | Пакет с файлами панели. |

Скачайте файлы первой установки из [выпуска 3.28.1](https://github.com/barabbaslatro/RouterVPN-Panel-Releases/releases/tag/v3.28.1). Приватный ключ хранится у выпускающего и нужен для подписи следующих версий.

## Первая установка обновлятора

Сохраните резервную копию файлов панели. На роутере должны быть `curl`, корневые TLS-сертификаты, `sha256sum`, `ucode` с модулями `fs` и `math` и `openssl` из пакета `openssl-util`. Перенесите архив и публичный ключ в `/tmp`, затем выполните от root.

```sh
tar -xzpf /tmp/routervpn-bootstrap-3.28.0.tar.gz -C /
cp /tmp/panel-update.pub.pem /etc/routervpn/panel-update.pub.pem
chown root:root /etc/routervpn/panel-update.pub.pem
chmod 0644 /etc/routervpn/panel-update.pub.pem
/etc/init.d/routervpn-panel-update enable
```

## Источник обновлений

Роутер получает подписанный выпуск через публичный GitHub Releases. Для своего HTTPS-зеркала выпустите манифест с адресом пакета на зеркале и подпишите его тем же ключом.

Для обновления с GitHub создайте `/etc/routervpn/panel-update.json` со следующим содержимым и правами `0600`.

```json
{
  "manifestUrl": "https://github.com/barabbaslatro/RouterVPN-Panel-Releases/releases/latest/download/routervpn-update.json"
}
```

Панель скачивает пакет после подтверждения владельца, проверяет подпись и контрольную сумму. При сбое записи восстанавливает прежние файлы. Включённая служба восстанавливает незавершённую установку при следующей загрузке OpenWrt.
