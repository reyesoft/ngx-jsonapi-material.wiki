### [JamMenu](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/menu)
```typescript
import { JamMenuModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-menu

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` menu                   |`Menu`                 |`true`   |              |
| `@Input()` source_data            |`Array<Resource>`      |`true`   |              |
| `@Output()` selected              |`EventEmitter<Object>` |`true`   |              |

##### Button properties
```typescript
public id = 'string';
public attributes: {
    label: string
    icon?: string
    class?: string
    hidden?: boolean
    disabled?: boolean
    svg_icon?: string
    icon_font?: string
}

public addAttributes(attributes: MenuButtonAttributes): Button
public setAttributes(
        attribute: 'label' | 'icon' | 'class' | 'hidden' | 'disabled' | 'svg_icon' | 'icon_font',
        value: string | boolean
    ): Button
public show(): Button
public hide(): Button
public enable(): Button
public disable(): Button
```

##### Section properties
```typescript
public id = 'string';
public data = Array<Button>
public findButton: (arg: string) => Button
public show(): Section
public hide(): Section
```

#### Example menu
```typescript
import { Menu, Section, Button } from "ngx-jsonapi-material";

export const ITEMS_MENU: Menu = new Menu().addSections([
    new Section('Edición').addButtons([
        new Button('goToProductEdit').addAttributes({
            label: 'Editar producto',
            icon: 'mode_edit'
        }),
        new Button('goToUpdatePrices').addAttributes({
            label: 'Modificar precios',
            icon: 'icon-price_edit'
        })
    ]),
    new Section('Otros').addButtons([
        new Button('goToInventory').addAttributes({
            label: 'Inventario',
            icon: 'assignment'
        }),
        new Button('restoreProduct').addAttributes({
            label: 'Activar producto',
            icon: 'restore_from_trash'
        })
    ])
]);
```

```html
<jam-menu
    [menu]="menu_options"
    (selected)="selectedOption($event)"
></jam-menu>
```

```typescript
import { ITEMS_MENU } from './menu.model';
.
.
.
public menu: Menu = ITEMS_MENU;
.
.
.
public selectedOption(option: {[key: string]: any}): void {
    this[option](); // output: edit, newAuthor or removeRelationship...
}

private edit(): void { ... }

private newAuthor(); void { ... }

private removeRelationship():void { ... }
```
