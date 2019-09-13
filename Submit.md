### [JamSubmit](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/submit)
```typescript
import { JamSubmitModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-submit

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` disabled               |`boolean`              |`false`  |              |
| `@Input()` noCancel               |`boolean`              |`false`  |              |
| `@Input()` submitLabel            |`string`               |`false`  |              | 
| `@Input()` loaded                 |`boolean`              |`false`  |              |
| `@Output()` accept                |`EventEmitter<any>`    |`true`   |              |
| `@Output()` cancel                |`EventEmitter<any>`    |`false`  |              |

#### Simple submit

```html
<jam-submit
    (cancel)="cancel()"
    (accept)="save()"
    [loaded]="book.is_saving"
></jam-submit>
```