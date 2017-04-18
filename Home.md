# Welcome to the smartGL wiki! #

Here are some advanced uses of smartGL library.

* [Animated Sprite Textures](https://github.com/smart-fun/smartGL/wiki/Animated-Sprite-Textures)
* [Collisions with Sprites](https://github.com/smart-fun/smartGL/wiki/Collisions-with-Sprites)
* [Take a Screenshot](https://github.com/smart-fun/smartGL/wiki/Take-a-Screenshot)
* [Texts as Textures](https://github.com/smart-fun/smartGL/wiki/Texts-as-Textures)

## Transparent Background ##

Some people asked me how to have a transparent background for the SmartGLView. OpenGL on Android allows to do that with a kind of workaround: you have to put the surface on top of the window. The counterpart is that there is no way to display a standard Android layout on top of the surface (like to do a Hud in a game).

```java
smartGLView.setZOrderOnTop(true);
smartGLView.getSmartGLRenderer().setClearColor(0,0,0,0);
```