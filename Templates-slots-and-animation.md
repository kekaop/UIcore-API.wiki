# Шаблоны, слоты и анимации

Шаблон (\`templates\`) описывает элемент, но сам по себе не отображается. Слот (\`slots\`) задаёт позицию и выбирает шаблон через \`content\`, PlaceholderAPI или \`{state.key}\`. Назначение игрока имеет приоритет над глобальным, а глобальное — над YAML.

\`\`\`text
/uicore slot set <player> <menu> <slot> <template>
/uicore slot clear <player> <menu> <slot>
/uicore slot reset <player> <menu> <slot>
/uicore slot refresh <player> <menu>
\`\`\`

Для движения используются \`entrance-animation\`, \`floating-animation\` и блок \`animation\`. Динамические координаты принимают выражения с \`t\`, \`ticks\`, \`sin\`, \`cos\`, \`lerp\`, \`clamp\` и другими функциями. Ошибочное выражение оставляет последнюю корректную координату.

Подробные примеры: [руководство автора меню](Menu-authoring). Английская версия: [templates, slots, and animation](https://github.com/kekaop/UIcore-API/blob/main/docs/PLUGIN_GUIDE_EN.md#templates-slots-and-carousel-transitions).
