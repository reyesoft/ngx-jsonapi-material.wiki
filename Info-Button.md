### [JamInfoButton](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/info-button)
```typescript
import { JamInfoButtonModule } from 'ngx-jsonapi-material';
```

__Selector:__ [jam-info-button](https://github.com/reyesoft/ngx-jsonapi-material/blob/master/projects/ngx-jsonapi-material/src/lib/info-button/info-button.component.ts)

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` externalUrl            |`string`               |`true`   |              |
| `@Input()` icon                   |`info \| help`         |`false`  |              |
| `@Input()` jamTooltip             |`string`               |`false`  |              |

#### Simple submit

```html
<jam-info-button
    [externalUrl]="//reyesoft.com"
></jam-info-button>
```