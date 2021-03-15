### [JamListBaseCommon](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/list-base/list-base-common)
```typescript
import { ListBaseCommonComponent } from 'ngx-jsonapi-material';
```
__Selector:__ jam-list-base-common

##### Properties

| Name    	                    | Value type           | Required|  Description |
|:----------                        |:-----------          |:--------|:-------------|
| `@Input()` tableColumns            |`Array<Column>`              |`true`  |              |
| `@Input()` service    	    |`Service`            |`true`   |              |
| `@Input()` beforePath   	    |`string`              |`optional`  |              |


#### Simple list base

```html
<jam-list-base-common
     [tableColumns]="tableColumns"
     [service]="$any(accountsService)"
     beforePath="users/{{userId}}"
>
</jam-list-base-common>
```