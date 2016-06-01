### There are some examples of how you can customize Terminal.

#### Change font and its size

```css
body.terminal {
    font-name: "Hack" !important;
    font-size: 1rem !important;
}
```

#### Change Terminal background

```css
body.terminal .bg-color-256 {
    background: #202020 !important;
}
```

#### Change Terminal foreground
```css
body.terminal {
    color: #fff !important;
}
```

#### Change colors of different items

There are 16 classes for 16 different element types.
This is **not** a valid CSS style. You could use LESS `for` loop
or create each class manually.

```css
body.terminal .fg-color-${1..16} {
    color: mycolor !important;
}
```