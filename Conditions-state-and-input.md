# Условия, состояния и ввод

\`visible-if\` скрывает элемент, если не выполнено условие. Доступны permission, PlaceholderAPI, состояние меню и составные условия \`all\`, \`any\`, \`not\`.

Состояния \`states\` меняют текст, стиль, видимость или свойства предмета для конкретного игрока. \`toggle-content\` предназначен для переключателя на самой кнопке. Состояние очищается при закрытии меню, если конфигурация не задаёт другой сценарий.

Поле ввода получает следующее сообщение игрока из чата:

\`\`\`yaml
nickname:
  type: input-field
  name: "<gray>Ник: <white>{input.nickname}"
  field: nickname
  input-field:
    prompt: "<yellow>Введите ник в чат"
\`\`\`

Значение можно использовать в тексте, условиях, командах и Java API. Для чувствительных полей UIcore маскирует отображение, но команды получают исходное значение.

Английская версия: [conditions, state, and input](https://github.com/kekaop/UIcore-API/blob/main/docs/PLUGIN_GUIDE_EN.md#visibility-conditions).
