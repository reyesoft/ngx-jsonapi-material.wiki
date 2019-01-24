### JamMenu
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

##### Properties buttons
```typescript
public id = 'string';
public attributes: {
    label: string,
    icon?: string,
    class?: string
}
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
