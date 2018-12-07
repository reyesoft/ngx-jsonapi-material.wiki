### JamMenu
```typescript
import { JamMenuModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-menu

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` options                |`Array<Option>`        |`true`   |              |
| `@Input()` selected               |`EventEmitter<string>` |`true`   |              |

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
import { Button, Option } from "ngx-jsonapi-material";

export const menu_options_model: Array<Option> = [
    {
        section: 'Edición',
        buttons: [
            new Button('edit')
                .addButtonAttributes({
                    label: 'Edit author',
                    icon: 'edit'
                })
            new Button('newAuthor')
                .addButtonAttributes({
                    label: 'New author',
                    icon: 'person_add'
                })
        ]
    },
    {
        section: 'Otros',
        buttons: [
            new Button('removeRelationship')
                .addButtonAttributes({
                    label: 'Remove relationship',
                    icon: 'delete'
                })
        ]
    }
]
```

```html
<jam-menu
    [options]="menu_options"
    (selected)="selectedOption($event)"
></jam-menu>
```

```typescript
import { menu_options_model } from './author-button.model';
.
.
.
public menu_options: Array<Option> = menu_options_model;
.
.
.
public selectedOption(option: string): void {
    this[option](); // output: edit, newAuthor or removeRelationship...
}

private edit(): void { ... }

private newAuthor(); void { ... }

private removeRelationship():void { ... }
```
