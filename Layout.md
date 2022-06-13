# Layout API

Entries are displayed based on a Layout or Layout Preview as defined in their collection. All layouts have a `type` element, and many accept extra elements to modify their appearance.

Elements which accept a `{string}` value point to Entries' attributes. For example,

> `"value": "name"`

is populated with an Entry's name.

If an element should render a static value instead, prefix the value with `!`:

> `"value": "!This is a string"`

---

## Grouping Elements

### Horizontal

> `"type": "horizontal"`

> `"elements": [...]`  
> A list of elements to display horizontally.

### Vertical

> `"type": "vertical"`

> `"elements": [...]`  
> A list of elements to display vertically.

---

## Basic Elements

### String

> `"type": "string"`

> `"value": {string}`  
> The string to display.

> `"color": {string}`  
> The text color. Defaults to black.  
> _Optional_

> `"backgroundColor": {string}`  
> The background color. Defaults to none.  
> _Optional_

### Ratio

### Percent

---

## Image Elements

### Sprite

---

## Map Elements

### Map

---

## Relation Elements

### Link

---