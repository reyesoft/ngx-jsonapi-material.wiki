### [JamSearchInput](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/search-input)
```typescript
import { JamSearchInputModule } from 'ngx-jsonapi-material';
```
__Selector:__ jam-search-input

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` text                   |`string`               |`true`   |              |
| `@Output()` textChange    	    |`EventEmitter<string>` |`false`  |              |

#### Simple search input

```html
<jam-search-input
    [(text)]="filter_search"
></jam-search-input>

<table *ngFor="let book of books.data | filter: filter_search">
    <!-- code... -->
</table>
```

### [FilterPipe](https://github.com/reyesoft/ngx-jsonapi-material/blob/master/projects/ngx-jsonapi-material/src/lib/search-input/search-text.pipe.ts)
```typescript
import { FilterPipe } from 'ngx-jsonapi-material';
.
.
.
public filter_search: string: '';

public constructor(private filterPipe: FilterPipe) {
    this.book.data = filterPipe.transform(this.books.data, filter_search);
}
```
