### [JamTopWarning](https://github.com/reyesoft/ngx-jsonapi-material/tree/master/projects/ngx-jsonapi-material/src/lib/top-warning)
```typescript
import { JamTopWarningModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-top-warning

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` opened                 |`boolean`  |`false`  |              |

#### Single top warning
```html
<jam-single-warning
    message="This is a test message"
    link="https://multinexo.com"
></jam-single-warning>
```

#### Top warning

```typescript
import { TopWarningService, IWarning } from 'ngx-jsonapi-material';
.
.
.
public example_warning: IWarning;

public constructor(private topWarningService: TopWarningService) {
    this.example_warning = {
        attributes: {
            message: 'This is a test message',
            link: 'https://multinexo.com'
        },
        id: 'test_message'
    };

    topWarningService.setWarningMessage(this.example_warning);
}
```

```html
<jam-top-warning
    [status]="opened"
></jam-top-warning>
```