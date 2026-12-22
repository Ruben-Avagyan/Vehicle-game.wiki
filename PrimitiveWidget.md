# UPrimitiveWidget

[Offroad](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  /  C++ reference  ·  **Source review**

[Documented header](https://github.com/Ruben-Avagyan/Vehicle-game/blob/docs/offroad-wiki/Source/VehicleGame/Public/UI/PrimitiveWidget.h) · Baseline [PrimitiveWidget.h](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h) · [PrimitiveWidget.cpp](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Private/UI/PrimitiveWidget.cpp)

This abstract `UCommonUserWidget` base pairs delegate setup with widget construction. A widget may leave and re-enter the hierarchy. A derived override should call its parent during registration and release its own subscriptions before calling the parent during cleanup.

The local flag is initially true. The setter only assigns this flag. It does not call the base setter, propagate to `ClickableBtn` or invalidate the visual state. Confirm both actual input blocking and displayed disabled state when using this API. See [UPrimitiveButton](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveButton) and [Known gaps and open decisions](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Known-Issues).

## Declaration reference

| Declaration in the reviewed source | Caller or designer contract |
| --- | --- |
| [`class UPrimitiveWidget : public UCommonUserWidget`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L7) | Pairs input bindings with the lifetime of a project widget in the viewport. |
| [`virtual bool GetIsEnabled() const`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L12) | Returns the enabled flag maintained by this wrapper. |
| [`virtual void SetIsEnabled(bool bInIsEnabled) override`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L13) | Sets the wrapper flag without refreshing child controls. `bInIsEnabled` — True to mark the wrapper as enabled. |
| [`virtual void NativeConstruct() override`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L16) | Registers widget bindings after the parent has constructed its controls. |
| [`virtual void NativeDestruct() override`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L17) | Releases widget bindings before the parent tears down its controls. |
| [`virtual void RegisterBindings()`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L20) | Connects widget events for this construction cycle. Override together with UnRegisterBindings. |
| [`virtual void UnRegisterBindings()`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L22) | Releases subscriptions created by RegisterBindings for this construction cycle. |
| [`bool bIsEnabled = true`](https://github.com/Ruben-Avagyan/Vehicle-game/blob/511442dfad44b0fd49665f92cb682558903cc07e/Source/VehicleGame/Public/UI/PrimitiveWidget.h#L24) | Enabled flag read when the wrapper selects a visual state. |

See [Native API and inheritance](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/API-Reference) for inheritance, dependencies and callers.

---

[← UVehicleGameInstance](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/VehicleGameInstance)  ·  [All pages](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  ·  [UPrimitiveScreen →](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveScreen)
