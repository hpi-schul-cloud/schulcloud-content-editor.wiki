## 1. create new Filter Dialog
1. create a new component (.vue-file) at `\src\components\dialogs\filter`
2. copy the following template into your new component 
```javascript
<template>  
    <md-dialog :md-active.sync="isActive">
      <!-- TODO - add your texts to the language file -->
      <md-dialog-title>{{$lang.filter.provider.modal_title}}</md-dialog-title>
      <div>
        <h1>TODO - ENTER PICKER FOR FILTER HERE</h1>
      </div>

      <md-dialog-actions>
        <md-button @click="onCancle">{{$lang.buttons.cancel}}</md-button>
        <md-button class="md-primary" @click="onConfirm">{{$lang.buttons.add}}</md-button>
      </md-dialog-actions>
    </md-dialog>
</template>

<script>
export default {
  name: 'filterTitle', // TODO - change title
  props: ['identifier', 'active'],
  data() {
    return {
      isActive: false,
      apiQuery: {},
      urlQuery: {},
    };
  },
  created: function(){
    this.$parent.$on('reset', this.reset);
  },
  methods: {
    onConfirm () {

      // TODO
      // fill this.apiQuery, this.urlQuery and displayString here
      // this.apiQuery is using feathersJS
      //   https://docs.feathersjs.com/api/databases/querying.html
      // this.urlQuery is displayed in URL (obviously)
      // displayString is shown in the filter-component as a chip

      this.$emit('set', this.identifier, {
        apiQuery: this.apiQuery,
        urlQuery: this.urlQuery,
        displayString: displayString,
      });
    },
    onCancle () {
      this.$emit('cancle');
    },
    reset(key){
      if(key == this.identifier){
        // TODO
        // reset dialog data here
      }
    },
  },
  watch:{
    active: function(to, from){
      this.isActive = to;
    },
    isActive: function(to){
      if(to == false){
        this.onCancle();
      }
    }
  },
}
</script>

<style lang="scss" scoped>
</style>
```
3. implement your modal everywhere where you find the `TODO` text.
4. please use [language-files](https://github.com/schul-cloud/schulcloud-content-editor/wiki/language-files) for all your strings. For filters there is already an language-file called "filter". Please extend this.

## 2. register your modal
1. open `\src\components\filter.vue`
### include your filter
include your new filter component to the filter file. Use the following code to load it only when it's used.
```javascript
const YOURFILTERNAMEFilterDialog = () => import(
  /* webpackChunkName: "YOURFILTERNAMEFilterDialog" */ './dialogs/filter/[yourfilter].vue'
);
```

### register your component
Then add it to the used components.
```javascript
export default {
  components: {
    'provider-filter-dialog': providerFilterDialog,
    'createdat-filter-dialog': createdAtFilterDialog,
    // ADD YOUR COMPONENT HERE
  },
  ...
```

### make your filter visible
To make your filter usable, you obviously need to create some buttons for it.
Simply add the following line to the `<md-menu-content>` html tag.
Additionaly you need to give your filter an unique name. Replace `UNIQUE-NAME` with your unique name and replace `TITLE` to. 
```html
<md-menu-item v-if="!isApplied('UNIQUE-NAME')"  v-on:click="visibleProvider = 'UNIQUE-NAME'">TITLE</md-menu-item>
``` 

Lastly add your component to the end of the component-template.
```html
<provider-filter-dialog  @set="setFilter" @cancle="cancle" identifier="UNIQUE-NAME"  v-bind:active="visibleProvider == 'UNIQUE-NAME'" />
```

DONE 👍 
