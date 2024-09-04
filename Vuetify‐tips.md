## v-switch
To have a customized inset v-switch, here are the style classes to be changed:<br/>
| Description          | Image                                                                 |
|----------------------|----------------------------------------------------------------------|
| Default v-switch:    | ![Default v-switch](https://github.com/user-attachments/assets/467ca251-b140-4cc2-8ea8-0d039bdf5a61) |
| Customized v-switch: | ![Customized v-switch](https://github.com/user-attachments/assets/a523dc4b-81c0-4eea-a8b3-ee1f707b6f4d) |

* When customizing Vuetify components, applying styles directly to Vuetify classes can unintentionally affect those styles globally across your application. To restrict the style changes to a specific component, you would typically use the scoped attribute in the <style> tag. However, scoped styles alone don't work with Vuetify's deeply nested structure, resulting in no visible style changes. To address this, you can use the ::v-deep combinator (or **:deep()** syntax) within the **scoped styles**. This allows you to effectively apply the desired styles to Vuetify components in the current component only, without impacting other parts of your application.
```
<style scoped>
 :deep() .v-switch--inset .v-switch__track {
    border-radius: 20px;
    height: 34px ;
    width: 57px;
    border: 2px solid black;
 }
 :deep(.v-switch__track) {
    background-color: white;
 }
 :deep(.v-switch__thumb) {
  background-color: black;
 }
</style>
```
## v-text-field
* for changing the width of the v-text-field, the best approach is to wrap it in a v-sheet element and use max-width props for the sheet to adjust the width of the v-text-field. 


