# Overlay

Ha overlay-t szeretnél, nincs más dolgod, minthogy a html kódban a body alján elhelyezel egy z-overlay bricket.
```html
<div is="z-overlay"></div>
```
A bricked regisztrálja önmagát és ezt követően egyszerűen megjeleníthete, illetve eltüntetheted:
```js
ZengularOverlay.show("message");
ZengularOverlay.hide();
```