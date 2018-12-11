### JamFloatingButton
```typescript
import { JamFloatingButtonModule } from 'ngx-jsonapi-material';
```
__Selector:__ jam-floating-button

##### Properties

| Name    	                    | Value type                | Required|  Description |
|:----------                        |:-----------               |:--------|:-------------|
| `@Input()` iconName               |`string`                   |`false`  |              |
| `@Input()` tooltip    	    |`string`                   |`true`   |              |
| `@Input()` target      	    |`_blank  \| _self(default)`|`false`  |              |
| `@Input()` rsRouterLink           |`Array<string>`            |`false`  | Not required only if binding is used (click) on jam-floating-button              |
| `@Input()` rsQueryParams          |`{ [key: string]: any }`   |`false`  | Not required only if binding is used (click) on jam-floating-button            |



#### Simple floating button
```html
<jam-floating-button tooltip="Add book"
    (click)="openDialog()"
></jam-floating-button>
```