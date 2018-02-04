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

## 2. 
ask [Emanuel Metzenthin](https://github.com/emanuel-metzenthin)> 