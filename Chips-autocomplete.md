### [JamChipsAutocomplete](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/chips-autocomplete)
```typescript
import { JamChipsAutocompleteModule } from 'ngx-jsonapi-material';
```
__Selector:__ jam-chips-autocomplete

##### Properties

| Name    	                    | Value type           | Required|  Description |
|:----------                        |:-----------          |:--------|:-------------|
| `@Input()` placeholder            |`string`              |`false`  |              |
| `@Input()` resource    	    |`Resource`            |`true`   |              |
| `@Input()` remoteFilter   	    |`Params`              |`false`  |              |
| `@Input()` service                |`Service<Resource>`   |`true`   |              |
| `@Input()` attributesDisplay      |`Array<string>`       |`true`   |              |
| `@Input()` relationAlias          |`string`              |`true`   |              |
| `@Input()` appearance             |`'standard' \| 'outline' \| 'legacy' \| 'fill'` |`false`    |              |
| `@Input()` matLabel               |`string`            |`false`    |              |


#### Chips autocomplete

```html
<jam-chips-autocomplete
    matLabel="Search and add a book"
    placeholder="A Storm of Swords, A Feast for Crows, A Dance with Dragons"
    appearance="outline"
    relationAlias="books"
    [attributesDisplay]="['title', 'date_published', 'isbn']"
    [resource]="author"
    [service]="booksService"
></jam-chips-autocomplete>
```