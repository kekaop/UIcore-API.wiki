# Камера, координаты и hitbox

UIcore строит сцену относительно камеры. \`x\` — вправо, \`y\` — вверх, \`z\` — вперёд. Камера может быть фиксированной (\`type: fixed\`) или привязанной к игроку (\`type: player\`).

\`\`\`yaml
camera-position:
  type: player
  distance: 1.5
layout:
  button:
    name: "<green>Кнопка"
    x: 0.0
    y: 0.2
    z: 3.5
    hitbox:
      width: 1.0
      height: 0.4
      depth: 0.3
\`\`\`

\`hitbox.width\`, \`hitbox.height\` и \`hitbox.depth\` задают область наведения и клика. Для текстового элемента высота начинается от координаты элемента и продолжается вверх; это совпадает с визуальным якорем текста. Для предмета область центрируется вокруг предмета.

Настройки диапазона курсора находятся в \`config.yml\` в секции \`cursor-item\`. Если кнопка не нажимается, проверьте PacketEvents, глубину элемента, размер hitbox и отсутствие перекрытия с соседними областями.

Английская версия: [camera, coordinates, and hitboxes](https://github.com/kekaop/UIcore-API/blob/main/docs/PLUGIN_GUIDE_EN.md#camera-coordinates-and-cursor).
