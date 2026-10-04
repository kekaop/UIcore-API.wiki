# Установка и настройка

UIcore устанавливается как готовый плагин. Положите JAR UIcore и PacketEvents в папку \`plugins/\` сервера и перезапустите сервер.

Обязательные условия:

- Paper, Folia, Purpur или Leaf совместимой версии Minecraft;
- Java, которую требует выбранная версия сервера;
- PacketEvents 2.14.0.

PlaceholderAPI, FancyNpcs, SkinsRestorer, FancyNpcsModel, BetterModel и CraftEngine подключаются только для соответствующих дополнительных возможностей.

После первого запуска редактируйте меню в \`plugins/UIcore/menu/*.yml\`:

\`\`\`text
/uicore reload
/uicore run demo_main
/uicore stop
\`\`\`

\`/uicore reload\` перечитывает меню, конфигурацию и настройки дополнительных модулей. Если YAML содержит ошибку, UIcore сообщит о ней в журнале; исправьте файл и повторите reload.

## Файлы плагина

- \`config.yml\` — камера, курсор, звуки, вход в меню и безопасность команд;
- \`menu/*.yml\` — меню, элементы, шаблоны и слоты;
- \`items.yml\` и \`text.yml\` — отдельные display-элементы;
- \`wasd_config.yml\` и \`npc_config.yml\` — дополнительные модули;
- \`commands.yml\` — разрешённые команды во время активной сцены.

Полное описание полей находится в [руководстве автора меню](Menu-authoring). Английская версия опубликована в [репозитории](https://github.com/kekaop/UIcore-API/blob/main/docs/PLUGIN_GUIDE_EN.md).
