# Overlay

Ha overlay-t szeretnél, nincs más dolgod, minthogy a html kódban a body alján elhelyezel egy z-overlay bricket.
```
<div is="z-overlay"></div>
```
A bricked regisztrálja önmagát és ezt követően egyszerűen megjeleníthete, illetve eltüntetheted:
```
ZengularOverlay.show("message");
ZengularOverlay.hide();
```