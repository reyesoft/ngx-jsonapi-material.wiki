### JamMenu
```typescript
import { JamMenuModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-menu

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` menu                   |`Menu`                 |`true`   |              |
| `@Input()` source_data            |`Array<Resource>`      |`true`   |              |
| `@Output()` selected              |`EventEmitter<Object>` |`true`   |              |