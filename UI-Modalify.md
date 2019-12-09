# Modalify

Modal window egyszerűen.

Nincs más dolgod, hogy modal window-t jeleníts meg, minthogy használod egy brick-en a `@modalify` dekorátort. Így a modálod pontosan ugyanúgy fog működni, mint egy sima brick, természetesen tartalmazhat "al-brickeket" is.

```js
import {modalify} from "zengular-ui";
import {Brick}    from "zengular";
import twig       from "./my-modal.twig";

@modalify()
@Brick.register('my-modal', twig)
export default class MyModal extends Brick {
}
```

Ezzel deklaráltad a modalt. Láthatod, hogy tartozik hozzá egy twig file is. Ennek a felépítése a következő legyen:

```twig
<div class="modalify form-modal">
  <header>
    <i class="inverse fal"></i>
    <label>MyModal</label>
    <nav>
      <button (close)><i class="fal fa-times"></i></button>
    </nav>
  </header>
  <section>
    Ide jön a modálod tartalma
  </section>
  <footer>
    <button (close)>Mégse</button>
    <button (ok)>Ok</button>
  </footer>
</div>
```

Három fontos szekciót különböztetünk meg a modálban:

- header

> Itt definiálhatod a modal ablakod felécét. Kaphat ikont, címet, illetve gombokat tehetsz a jobb oldalára (tipikusan a close gombot)

- section

> Maga a modal tartalma

- footer

> gombokat szokás ide tenni, használhatod a primary, success, info, warning, danger osztályokat

## Stílus

Fontos tudnod, hogy a modalify, az általad beállított brick tag-et kiegészíti (prepend) `modal--` stringgel. Így például a fent deklarált modal stylesheetjében a következő módon kell hivatkozd a brickedet: `[is=modal--my-modal]`.

A twig-ben a modalod kinézetéhez használhatod a modalify osztályt, de írhatsz saját megjelenést is. 


## Példányosítás

```
Brick.modalify(data=false, onClose=null);
```

Amennyiben a data-ban nem `false` értéket adsz át, akkor a modal meg is fog jelenni. Az onClose callback-ban megadhatod, hogy a modalod bezárásakor milyen egyéb kódok fussanak. 

```js
MyModal.modalify()
```

## Megjelenítés

```js
let modal = MyModal.modalify();
modal.show(someData);
```

Akár példányosításkor jeleníted meg, vagy külön hívod a show metódust, a kapott adatokat a brick render metódusát hívva kapja a modal ablakod, így a renderelési procedúrába ugyanúgy kerülnek be az adatok, mint a sima brickek esetében.

## Bezárás

```js
onRender(){
  this.$$('close').listen('click', ()=>this.close());
}
```
Ez bezárja az ablakot (mindenképpen!). Először meghívja az onClose metódust, ha volt, bezárja az ablakot (400ms alatt), és egy promise-al tér vissza.

## Shake

Hibás adatok megadása esetén meg tudod rázni az ablakot a `shake` metódus meghívásával.