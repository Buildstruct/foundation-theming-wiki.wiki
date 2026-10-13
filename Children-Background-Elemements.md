> ⚠️ WARNING: Children and Background elements do **NOT** derive automatically from your theme or fallback. This means a missing variable can cause errors with your theme!
You are able to have custom elements in predefined ones, such as a custom background to nametags, or if you want you can have just lines all over your menu. **You can only have a stack of 8. This means you cannot have something like the following:**
```yaml
nametags:
    name:
        elements:
            myfirstelement:
                mysecondelement:
                    mythirdelement:
                        myfourthelement:
                            myfifthelement:
                                mysixthelement:
                                    myseventhelement:
                                        myeightthelement:
                                            mynineththelement: << this is past the stack limit, and thus your theme will fail to load.
                
```
This is to prevent people from "fork bombing" or otherwise creating themes that can crash your game.

Children/Background elements automatically derive from the parent's color, this can be easily overridden by setting a color variable inside of the child.

## ELEMENT.children:
Whenever you define "children" inside of a element, that will be rendered **on top** of the element.
It's recommend you use "children" for things like borders, extra text, or even shapes on something like the background of the main menu.

## ELEMENT.background:
Whenever you define "background" inside of a element, that will be rendered **behind** an element
It's recommended you use this on things like nametags when you want to create a custom background. **Background elements get covered by anything above them, so if you have something like a fully opaque square, it will cover your background element.**

## Types
Currently, there are **two** types of elements you can define as a child/background.

### rect
Draws a rectangle based on the "Rectangle" type defined in this wiki. You are given one variable for the X Y W and H, {{1}}, which is the parent's X Y W and H.

### text
Draws a text label based on the "Text" type defined in this wiki. You are given one variable for the X and Y, {{1}}, which is the parent's X and Y. **Alignment does not properly carry over to children, so you may need to account for differences in alignment**