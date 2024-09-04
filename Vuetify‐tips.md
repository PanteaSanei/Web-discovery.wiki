## v-switch
To have a customized inset v-switch, here are the style classes to be changed:<br/>
| Description          | Image                                                                 |
|----------------------|----------------------------------------------------------------------|
| Default v-switch:    | ![Default v-switch](https://github.com/user-attachments/assets/467ca251-b140-4cc2-8ea8-0d039bdf5a61) |
| Customized v-switch: | ![Customized v-switch](https://github.com/user-attachments/assets/a523dc4b-81c0-4eea-a8b3-ee1f707b6f4d) |

* the <style> element doesn't work if it's "scoped".
```
<style>
.v-switch--inset .v-switch__track {
    border-radius: 20px;
    height: 34px ;
    width: 57px;
    border: 2px solid black;
 }
 .v-switch__track {
    background-color: white;
 }
 .v-switch__thumb {
  background-color: black;
 }
</style>
```
## v-text-field
* for changing the width of the v-text-field, the best approach is to wrap it in a v-sheet element and use max-width props for the sheet to adjust the width of the v-text-field. 
