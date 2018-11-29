### JamChipsAutocomplete
```typescript
import { JamChipsAutocompleteModule } from 'ngx-jsonapi-material';
```
__Selector:__ jam-chips-autocomplete

##### Properties

| Name    	                    | Value type         | Required|  Description |
|:----------                        |:-----------        |:--------|:-------------|
| `@Input()` multiple               |`boolean`           |`false`    |              |
| `@Input()` parentId    	    |`string`            |`false`    |              |
| `@Input()` toRelate   	    |`Resource`          |`true`     |              |
| `@Input()` placeholder            |`string`            |`false`    |              |
| `@Input()` displayAttribute       |`string`            |`true`     |              |
| `@Input()` collection             |`DocumentCollection`|`true`     |              |
| `@Input()` removeRelationships    |`boolean`           |`false`    |              |
| `@Input()` disabled               |`boolean`           |`false`    |              |
| `@Input()` limit                  |`number`            |`false`    |              |
| `@Output()` toRelateChange        |`EventEmitter<Resource>`|`false`    |              |


#### Simple select