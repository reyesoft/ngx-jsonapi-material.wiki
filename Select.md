### JamSelect
```typescript
import { JamSelectModule } from 'ngx-jsonapi-material';
```
__Selector:__ jam-select

##### Properties

| Name    	                    | Value type                     | Required  |  Description |
|:----------                        |:-----------                    |:--------  |:-------------|
| `@Input()` multiple               |`boolean`                       |`false`    |              |
| `@Input()` parentId    	    |`string`                        |`false`    |              |
| `@Input()` toRelate   	    |`Resource \| null`              |`true`     |              |
| `@Input()` placeholder            |`string`                        |`false`    |              |
| `@Input()` displayAttribute       |`string`                        |`true`     |              |
| `@Input()` collection             |`DocumentCollection<Resource>`  |`true`     |              |
| `@Input()` removeRelationships    |`boolean`                       |`false`    |              |
| `@Input()` disabled               |`boolean`                       |`false`    |              |
| `@Input()` limit                  |`number`                        |`false`    |              |
| `@Output()` toRelateChange        |`EventEmitter<Resource \| null>`|`false`    |              |


#### Simple select

```html
<jam-select
    displayAttribute="name"
    [collection]="categories"
    [(toRelate)]="productResource.relationships.categories.data"
></jam-select>
```

[JamSelect code](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/select)