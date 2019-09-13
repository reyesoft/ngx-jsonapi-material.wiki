### [JamFloatingInput](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/floating-input)
```typescript
import { JamFloatingInputModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-floating

##### Properties

| Name    	                    | Value type            | Required |  Description  |
|:----------                        |:-----------           |:---------|:--------------|
| `@Input()` horPosition            |`start \| end`         |`false`   |               |
| `@Input()` entryValue             |`number`               |`true`    |               |
| `@Input()`resource                |`Resource`             |`false`   |               |
| `@Input()` lock                   |`boolean`              |`false`   |               |
| `@Output()`entryValueChange       |`EventEmitter<number>` |`true`    |               |
| `@Output()`resourceChange         |`EventEmitter<Resource>`|`false`  |               |

#### Simple floating input
```html
<jam-floating-input
    [entryValue]="example_number"
    (entryValueChange)="updateNumber($event)"
></jam-floating-input>
```