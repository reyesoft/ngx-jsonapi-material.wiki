### JamRefresh
```typescript
import { JamRefreshModule } from 'ngx-jsonapi-material';
```
__Selector:__ jam-refresh

##### Properties

| Name    	                    | Value type                | Required|  Description |
|:----------                        |:-----------               |:--------|:-------------|
| `@Input()` serviceToRefresh       |`string`                   |`true`   |              |
| `@Input()` collectionToRefresh    |`string`                   |`true`   |              |

#### Should be added in both HTML and TS files

```html
<jam-refresh
    [serviceToRefresh]="someService"
    [collectionToRefresh]="someCollection"
></jam-refresh>
```

```typescript
public ngOnInit() {
    this.jamRefreshService.refreshSubject
        .pipe(this.destroyer.pipe()) // IMPORTANT: remember to unsubscribe in OnDestroy lifecycle hook
        .subscribe(
            () => {
                this.someCollection = this.getNewCollectionFromServer(this.filter); // NOTE: code needed to reload the collection
            }
        );
}

public ngOnDestroy() {
    this.destroyer.destroy();
}
```