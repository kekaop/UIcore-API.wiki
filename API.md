# Подключение Java API UIcore

API позволяет открыть и закрыть меню, менять элементы и состояние игрока, управлять слотами и получать события. Публичные типы находятся в пакете `org.orvencraft.uicore.api`.

## Получите сервис UIcore

Добавьте `uicore-api` как зависимость со scope `provided` (см. [README](../README.md)). После загрузки UIcore получите сервис через Bukkit:

```java
import org.orvencraft.uicore.api.UIcoreApi;
import org.orvencraft.uicore.api.UIcoreProvider;

UIcoreApi api = UIcoreProvider.get();
if (api != null) {
    api.openMenu(player, "my_menu");
}
```

`get()` возвращает `null`, если сервис не зарегистрирован. Вызывайте операции с игроком в его серверном потоке. На обычном Paper это главный поток сервера; на Folia используйте scheduler региона игрока.

## Управляйте меню и элементами

```java
api.openMenu(player, "my_menu");
api.closeMenu(player);

api.addElement(player, "my_menu",
    MenuElementSpec.builder("welcome")
        .text("<green>Привет!")
        .position(0.0, 0.2, 3.5)
        .textSize(0.5)
        .build());

api.editElement(player, "my_menu", "welcome",
    edit -> edit.text("<yellow>С возвращением!"));

api.removeElement(player, "my_menu", "welcome");
```

Перегрузки без `Player` меняют загруженное меню для всех зрителей до перезагрузки UIcore. Перегрузки с `Player` меняют только представление этого игрока. Методы изменения элемента возвращают `MenuMutationResult`; проверьте `success()` и `message()`.

## Храните состояние меню

```java
api.setState(player, "my_menu", "page", "2");
String page = api.getState(player, "my_menu", "page").orElse("1");
api.clearState(player, "my_menu", "page");
```

Состояние привязано к игроку и меню. Для выбора подготовленного шаблона в слоте используйте `setSlot(player, menuId, slotId, templateId)`; глобальный вариант не принимает `Player`. Подробности о слотах приведены в [руководстве](SLOTS_AND_TEMPLATES.md).

## Обрабатывайте события

Пакет `org.orvencraft.uicore.api.event` содержит `MenuOpenEvent`, `MenuCloseEvent`, `MenuSwitchEvent`, `MenuClickEvent`, `MenuHoverEvent` и `MenuInputEvent`. Регистрируйте обработчики через обычный Bukkit `Listener`. Например:

```java
@EventHandler
public void onMenuClick(MenuClickEvent event) {
    if (event.getMenuId().equals("my_menu")
        && event.getElementId().equals("welcome")) {
        event.getPlayer().sendMessage("Нажато!");
    }
}
```

Для полного списка методов и полей смотрите [интерфейс `UIcoreApi`](../uicore-api/src/main/java/org/orvencraft/uicore/api/UIcoreApi.java) и исходники типов API в этом репозитории.
