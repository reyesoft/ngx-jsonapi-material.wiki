### JamTopWarning
```typescript
import { TopWarningModule } from 'ngx-jsonapi-material';
```

__Selector:__ jam-top-warning

##### Properties

| Name    	                    | Value type            | Required|  Description |
|:----------                        |:-----------           |:--------|:-------------|
| `@Input()` status                 |`'opened' \| 'closed'`  |`false`  |              |

#### Top warning

```typescript
import { TopWarningService, IWarning } from 'ngx-jsonapi-material';
```

```typescript
public example_warning: IWarning;

public constructor(private topWarningService: TopWarningService) {
    this.example_warning = {
        attributes: {
            message: 'This is a test message'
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