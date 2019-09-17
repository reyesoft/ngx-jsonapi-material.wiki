### [JamInfoButton](#)
```typescript
import { JamInfoButtonModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-info-button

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