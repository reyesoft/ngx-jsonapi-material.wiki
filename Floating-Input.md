### JamFloatingInput
```typescript
import { JamFloatingInputModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-floating

##### Properties

| Name    	                    | Value type            | Required |  Description  |
|:----------                        |:-----------           |:---------|:--------------|
| `@Input()` horPosition            |`start` | `end`          |`false`   |               |
| `@Input()` entryValue             |`number`               |`true`    |               |
| `@Output()`resource               |`Resource`             |`false`   |               |
| `@Input()` disabled               |`boolean`              |`false`   |               |
| `@Output()`entryValueChange       |`EventEmitter<number>` |`true`    |               |
| `@Output()`resourceChange         |`EventEmitter<Resource>`|`false`  |               |