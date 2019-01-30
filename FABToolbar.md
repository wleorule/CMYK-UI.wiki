The FABToolbar is a custom made toolbar that can easily be integrated.

![FAB Gif](https://media.giphy.com/media/1dPJedCtK4vJ8wU2E2/giphy.gif)

## Options
The user can:
* change the color of the toolbar

Like so:
```
<hr.foi.air.cmykui.component.FABToolbar
        fab_toolbar:color_toolbar="@color/insert_color"
```

* replace the icons of the three buttons on the toolbar

Like so:
```
<hr.foi.air.cmykui.component.FABToolbar
        fab_toolbar:firstIcon="@drawable/insert_drawable"
        fab_toolbar:secondIcon="@drawable/insert_drawable"
        fab_toolbar:thirdIcon="@drawable/insert_drawable"
```
* manipulate the hide/reveal animation of the component the toolbar is tied to (in our case the FABComponent)

Like so:
```
FabToolbar.expandFab(fromY,toY,fromX,toX);
FabToolbar.contractFab(fromY,toY,fromX,toX););
```
Where the attributes **fromY**,**toY**,**fromX**,**toX** represent the locations from which the object will animate towards its original place, and vice versa with regards to axis.
