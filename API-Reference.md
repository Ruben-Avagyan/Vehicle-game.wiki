# Native API and inheritance

[Offroad](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  /  Engineering  ·  **Source review**

Every project type in the nine domain headers is indexed below. Follow a declaration to the exact baseline line. The module header and build rules are covered in [Runtime module and dependencies](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Architecture).

```mermaid
classDiagram
    UCommonUserWidget <|-- UPrimitiveWidget
    UPrimitiveWidget <|-- UPrimitiveScreen
    UPrimitiveScreen <|-- UMainScreen
    UPrimitiveWidget <|-- UPrimitiveButton
    UPrimitiveButton <|-- UMainScreenButton
    UPrimitiveButton *-- UButton : ClickableBtn
    UMainScreen --> UMainScreenButton : three bindings
    ALevelScriptActor <|-- ABaseMenuScriptActor
    ABaseMenuScriptActor ..> UMainScreen : creates
    UGameInstance <|-- UVehicleGameInstance
    UObject <|-- UButtonNavigationManager
    UButtonNavigationManager o-- FButtonNavigationEntry
    FButtonNavigationEntry --> UPrimitiveButton
    FPrimitiveButtonVisualStateData <|-- FMainScreenButtonVisualStateData
    UPrimitiveButton --> EButtonVisualState
```

| Type or group | Responsibility |
| --- | --- |
| [ABaseMenuScriptActor](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/BaseMenuScriptActor) | Level entry and creation contract |
| [UVehicleGameInstance](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/VehicleGameInstance) | Available project GameInstance type and configuration gap |
| [UPrimitiveWidget](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveWidget) | Construction, binding lifecycle and enabled flag |
| [UPrimitiveScreen](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveScreen) | Screen base |
| [UMainScreen](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/MainScreen) | Menu commands and owning player |
| [UPrimitiveButton](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveButton) | Click delegate, child controls, event handlers and base style |
| [UMainScreenButton](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/MainScreenButton) | Extended style and image bindings |
| [EButtonVisualState](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/ButtonVisualState) | Ordinals, sentinel and iteration |
| [UButtonNavigationManager](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/ButtonNavigationManager) | Navigation entries and editor validation |

The native delegate is single-cast. The UFUNCTION handlers are reflection-visible for event binding. The reviewed public API has no explicit `BlueprintCallable` commands. Widget Designer bindings and C++ calls have different roles here. See [Build and debug a menu widget](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/UI-Framework).

---

[← Runtime module and dependencies](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Architecture)  ·  [All pages](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  ·  [Epic C++ coding and documentation standard →](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Coding-Standard)
