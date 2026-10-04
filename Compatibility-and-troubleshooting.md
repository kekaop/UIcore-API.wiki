# Совместимость и устранение проблем

UIcore рассчитан на Paper, Folia, Purpur и совместимые Leaf-сборки. Точная версия Java определяется версией Minecraft; PacketEvents 2.14.0 обязателен.

## Частые проблемы

- **Кнопка не реагирует.** Проверьте PacketEvents, координату \`z\`, размеры hitbox и перекрытие соседних элементов.
- **Курсор движется неправильно.** Проверьте \`cursor-item.sensitivity\`, \`smoothing\`, \`movement-range\` и \`camera-position.distance\`.
- **Плейсхолдер не работает.** Установите PlaceholderAPI и проверьте, что расширение плейсхолдера загружено.
- **Folia сообщает о регионе.** Камера, игрок и элементы должны обслуживаться scheduler-ом региона игрока.
- **NPC не появляется.** Проверьте FancyNpcs, провайдер модели и \`npc_config.yml\`; NPC — необязательный модуль.

После изменения YAML выполните \`/uicore reload\` и проверьте журнал сервера. Полный чек-лист находится в [английском руководстве](https://github.com/kekaop/UIcore-API/blob/main/docs/PLUGIN_GUIDE_EN.md#troubleshooting).
