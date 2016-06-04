# Document

## PC

### BASE

#### LayoutGlobal

##### Header

###### Directive

- `bool` single-line
- `string` height (px | em | cm | ...etc.)

##### Footer

###### Directive

- `bool` single-line
- `string` height (px | em | cm | ...etc.)

##### Sidebar

###### Directive

- `string` width (px | em | cm | ...etc.)
- `string` align (left | right)

##### Section

#### Layout

##### Row

###### Directive

- `string` type (flex)
- `string` align (top | middle | bottom)
- `string` justify (space-around | start | center | end | space-between)

##### Col

###### Directive

- `int` span (0~24)
- `int` order (0~24)
- `int` offset (0~24)
- `int` push (0~24)
- `int` pull (0~24)

### Form

##### Button

###### Directive

- `string` type
- `bool` disabled
- `bool` loading
- `bool` rounded
- `string` size (lg | sm | xs )
- `boot` active
- `string` addon-left (font-awesome classname)
- `string` addon-right (font-awesome classname)
