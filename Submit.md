### JamSubmit
```typescript
import { JamSubmitModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-submit

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` opened                 |`boolean`              |`false`  |              |

#### Simple submit

```html
<jam-submit
    (cancelFc)="cancel()"
    (saveFc)="accept()"
    [resource]="book"
></jam-submit>
```