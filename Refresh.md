### [JamRefresh](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/refresh)
```typescript
import { JamRefreshModule } from 'ngx-jsonapi-material';
```
__Selector:__ jam-refresh

##### Properties

| Name    	                    | Value type                | Required|  Description |
|:----------                        |:-----------               |:--------|:-------------|
| `@Input()` serviceToRefresh       |`Service`                  |`true`   |              |
| `@Input()` collectionToRefresh    |`Collection`               |`true`   |              |

#### Should be added in both HTML and TS files

```html
<jam-refresh
    [serviceToRefresh]="someService"
    [collectionToRefresh]="someCollection"
></jam-refresh>
```

```typescript
import { JamRefreshService, Destroyer } from 'ngx-jsonapi-material';

public destroyer = new Destroyer();

public constructor(public jamRefreshService: JamRefreshService) {}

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