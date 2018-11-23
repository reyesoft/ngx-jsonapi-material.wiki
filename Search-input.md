### JamSearchInput
__Selector:__ jam-search-input

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` text                   |`string`               |`true`   |              |
| `@Input()` textChange    	    |`EventEmitter<string>` |`false`  |              |

#### Simple search input

```html
<jam-search-input
    [(text)]="filter_search"
></jam-search-input>
```

```html
<table *ngFor="let book of books.data | filter: filter_search">
    <!-- code... -->
</table>
```

#### FilterPipe
```typescript
this.book.data = this.filterPipe.transform(this.books.data, filter_search);
```
