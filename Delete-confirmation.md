### JamDeleteConfirmation
```typescript
import { JamDeleteConfirmationModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-delete-confirmation

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` icon                   |`string`               |`false`  |              |
| `@Input()` tooltip                |`string`               |`false`  |              |
| `@Input()` msg                    |`string`               |`false`  |              |
| `@Input()` text                   |`string`               |`false`  |              |
| `@Input()` title                  |`string`               |`false`  |              |
| `@Input()` classed                |`string`               |`false`  |              |
| `@Input()` styled                 |`object`               |`false`  |              |
| `@Input()` styleIcon              |`string`               |`false`  |              |
| `@Input()` accept                 |`string`               |`false`  |              |
| `@Output()` deleteFc              |`EventEmitter()`       |`true`   |              |

#### Basic delete confirmation
```html
<jam-delete-confirmation
    (deleteFc)="delete(item)"
></jam-delete-confirmation>
```