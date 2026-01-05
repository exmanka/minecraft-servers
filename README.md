# Prominence II RPG: Hasturian Era

## Server side
> При монтировании Docker Volumes стандартные UID и GUI: 1000 и 1000.

При загрузке некоторых модов с https://www.curseforge.com/api/v1/mods/ возникает HTTP 403 Forbidden, связанная с локацией клиента
в России. Чтобы избежать данной проблемы, недостающие моды были скачаны через VPN следующим образом:
1. Включен VPN-клиент.
2. Поднят dev-сервер на локальной машине через `docker-compose.yaml`.
3. Автоматически скачаны необходимые моды.
4. Все зависимости из `./config/data/mods` были скопированы на сервер при помощи `scp`.

При запуске сборки возникает ошибка: `Install luna any version`. Решение следующее:
1. Скачать с CurseForge необходимую версию мода: https://www.curseforge.com/minecraft/mc-mods/luna
2. Скопировать зависимость в `./config/data/mods`.

## Client side
1. Скачать и установить [TLauncher](https://tlauncher.org/).
2. Скачать и установить [CurseForge App](https://www.curseforge.com/download/app).
3. Скачать [архив текущего модпака](https://www.curseforge.com/minecraft/modpacks/prominence-2-rpg/files/5903112) по кнопке **Download**.
4. Далее все по [видео](https://www.youtube.com/watch?v=bA3dDN-10Lk).
