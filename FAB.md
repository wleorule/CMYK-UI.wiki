The FABComponent is a custom made Floating action button. The user can decide how many buttons it reveals on click. Its tightly bound to the FAM component (Floating action menu), which is used as a "storage" view for the buttons.

![FAB Gif](https://media.giphy.com/media/2Uy0d46vh11QLTjo0C/giphy.gif)

## Options
The user can manipulate the FAB in many ways, for instance:
* change the color of the button

By selecting the color:
```
fab:color="@color/colorAccent"
```
* decide how many buttons to use

By inserting the FABComponents into the FABMenu.

* change the icon on each of the buttons
* set the animation reveal direction of the buttons - up or down

By using
```
<hr.foi.air.cmykui.component.FAMComponent
        fab:fab_position="bottom">
```

if you want to expand the buttons from the bottom or

```
<hr.foi.air.cmykui.component.FAMComponent
        fab:fab_position="top">
```

if you want to expand them from the top.
* set the size of the buttons

Like this:
```
<hr.foi.air.cmykui.component.FABComponent
        fab:fab_height="50"
        fab:fab_width="50">
```
* set the animation distance to which the buttons expand to

Like this:
```
<hr.foi.air.cmykui.component.FAMComponent
        fab:animation_distance="50">
```