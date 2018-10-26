### JamFloatingFilters
__Selector:__ jam-floating-filters

##### Properties

| Name    	                    | Description|
|:----------                    |:------------|
| `@Input()` hasAdvancedFilters | It indicates if you use advanced filters that must be hidden to show them later by means of the button more filters. 	         |
| `class` jam-filter-header 	| Indicates the header section for filters or other options that will always be visible                                 	 |
| `class` jam-filter-content 	| Indicates the content section for filters or other options that may or may not be visible   	 |

The `jam-filter-header` and `jam-filter-content` classes that have the `ng-container` tags are mandatory, but you don't need to define them in your css. These are so that the `jamFloatingFilter` component can correctly locate the header and the content of the filters.

#### Simple floating filters

```
<jam-floating-filter [hasAdvancedFilters]="false">
    <ng-container class="jam-filter-header">
        your code...
    </ng-container>
</jam-floating-filter>
```

#### Complete floating filters

```
<jam-floating-filter>
    <ng-container class="jam-filter-header">
        your code...
    </ng-container>
    <ng-container class="jam-filter-content">
        your code...
    </ng-container>
</jam-floating-filter>
```