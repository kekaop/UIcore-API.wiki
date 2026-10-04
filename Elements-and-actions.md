# Элементы, стили и действия

В \`layout\` можно размещать текст, предметы, головы игроков, полосы (\`bar-text\`) и поля ввода. Общие поля — \`name\`, \`x\`, \`y\`, \`z\`, \`text-size\`, \`hitbox\`, \`permission\`, \`visible-if\` и команды.

Команды выполняются с префиксами \`[player]\`, \`[console]\`, \`[message]\`, \`[actionbar]\`, \`[sound]\` и другими поддерживаемыми UIcore действиями. Кнопки могут открывать другое меню через \`next-menu\`, закрывать сцену через \`stop-menu\`, использовать cooldown и разные ответы при отказе в permission.

Текст поддерживает MiniMessage, цвета, стили, hover- и pressed-состояния, typewriter и анимации. Для \`type: item\` доступны \`material\`, \`custom-model-data\`, \`scale\`, \`transform\`, \`billboard\`, \`glow\` и вращение. Для \`player-avatar\` можно выбрать игрока, режим \`face-only\` и поворот.

Примеры и точные значения находятся в [полном руководстве](Menu-authoring). Английская версия: [elements, styles, and actions](https://github.com/kekaop/UIcore-API/blob/main/docs/PLUGIN_GUIDE_EN.md#element-types).
