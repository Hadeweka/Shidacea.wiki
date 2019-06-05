# Documentation of Shidacea functions

## Window class

The window class provides the main game window, with the title `title`. The size of the window can be defined using the parameters `width` and `height`. Fullscreen can be activated by setting `fullscreen` as `true`.

```ruby
w = Window.new(title, width, height, fullscreen = false)
```

### clear

This method clears the window. Should be called each frame before drawing.

```ruby
w.clear
```

### display

Displays the content drawn to the window.

```ruby
w.clear
```

### enable_vertical_sync

```ruby
w.clear
```

### is_open?

```ruby
value = w.is_open?
```

### close

```ruby
w.close
```

### poll_event

```ruby
event = w.poll_event
```