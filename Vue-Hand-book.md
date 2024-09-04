# Event Handling
> [Vuejs documentation](https://vuejs.org/guide/essentials/event-handling)
## Event Modifiers
```
<!-- the click event's propagation will be stopped -->
<a @click.stop="doThis"></a>

<!-- the submit event will no longer reload the page -->
<!-- When a user clicks the button to submit, the default event onSubmit() is fired as well as submitting to the URL. With ajax you prevent the default behavior and send the data to the backend via an http request. -->
<form @submit.prevent="onSubmit"></form>

<!-- modifiers can be chained -->
<a @click.stop.prevent="doThat"></a>

<!-- just the modifier -->
<form @submit.prevent></form>

<!-- only trigger handler if event.target is the element itself -->
<!-- i.e. not from a child element -->
<div @click.self="doThat">...</div>
```