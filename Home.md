# Welcome to the smartGL wiki! #

## Transparent Background ##

Some people asked me how to have a transparent background for the SmartGLView. OpenGL on Android allows to do that with a kind of workaround: you have to put the surface on top of the window. The counterpart is that there is no way to display a standard Android layout on top of the surface (like to do a Hud in a game).

```java
smartGLView.setZOrderOnTop(true);
smartGLView.getSmartGLRenderer().setClearColor(0,0,0,0);
```


TODO:
* document sources with javadoc (start with touch events)
* document wiki with advanced usage
* add VBO
* add lightning
* check if can go lower that api 14