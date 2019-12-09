# Notification

Ha notificationöket szeretnél, nincs más dolgod, minthogy a html kódban a body alján elhelyezel egy z-notification bricket.
```html
<div is="z-notification"></div>
```
A bricked regisztrálja önmagát és ezt követően egyszerűen megjeleníthetetsz egy új notification-t az alábbi módon:
```js
ZengularNotification.show(
  ZengularNotification.style.danger, 
  "fal fa-user", 
  "hello", 
  10
);
```

`show(style, icon, message, timeout = 5)`

A `show` metódus egy promise-szal tér vissza, ahol megkapod az üzenet node-ot, így ha szeretnéd, azt tovább cizellálhatod, extra eseménykezelőket köthetsz rá!