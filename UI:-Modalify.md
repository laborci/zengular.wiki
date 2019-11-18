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

# Példányosítás



