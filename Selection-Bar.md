### [JamSelectionBar](#)
```typescript
import { JamSelectionBarModule } from 'ngx-jsonapi-material';
```
#### SelectionBarConfig
Configuration for opening a modal selection bar with the SelectionBar service.

##### Properties

| Name      | Value type           | Required   | Description |
|:----------|:-----------          |:--------   |:------------|
| selection |`SelectionModel<any>` |`true`      |             |
| label     |`string`              |`false`     |             |

__Selector:__ jam-selection-bar-container

This component will render the content of the selection bar.
```html
<jam-selection-bar-container></jam-selection-bar-container>
```

#### Simple selection bar
This component makes use of the form of selection of angular material, so for it make sure to have in the code of the parent component, that is to say from where it will be called the selection bar, the code that of selection of material.

##### Parent component
```html
<table>
    <thead>
        <tr>
           <th>
               <mat-checkbox
                   name="master"
                   (change)="callCheckboxEvents($event)"
                   [checked]="selection.hasValue() && isAllSelected()"
                   [indeterminate]="selection.hasValue() && !isAllSelected()"
                ></mat-checkbox>
           </th>
           <th>...</th>
           <th>...</th>
        </tr>
    <thead>
    <tr *ngFor="let book of books.data">
        <td>
            <mat-checkbox
                (dblclick)="$event.stopPropagation()"
                (change)="callCheckboxEvents($event, book)"
                [checked]="selection.isSelected(book)"
            ></mat-checkbox>
        </td>
        <td>...</td>
        <td>...</td>
    </tr>
<table>
```