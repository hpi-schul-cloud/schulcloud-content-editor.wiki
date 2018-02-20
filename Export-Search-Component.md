# Usage
## Create/Export Component
It's always a good thing to reuse code. So you can export the search-component as a custom html component.
It's as simple as open a command line window and type in

```npm run export```

after running this command you can find a js-file in the ```component-export``` folder called ```searchComponent.js```.

## include component
```
<html>
  <header></header>
  <body>
    <content-search/>
    <script src="path/to/searchComponent.js"></script>
  </body>
</html>
```
you can find an example in the root directory of this repo called "demo.html"

## screenshot
![image](https://user-images.githubusercontent.com/22987140/35484005-657fa1a6-0449-11e8-8255-907278ab9e25.png)

#known bugs
At the moment, not all css is scoped so you might break your design when you include this component. We are working on this. [#59](https://github.com/schul-cloud/schulcloud-content-editor/issues/59)

# Background
currently we are using [Vue custom element](https://github.com/karol-f/vue-custom-element) to export the search module. But recently the [vue web component wrapper](https://github.com/vuejs/vue-web-component-wrapper) was published wich should be the first choice. So we should consider to switch.

## how it is implemented
I've found [this awesome guide](http://vuetips.com/vue-web-components) and [this repo](https://github.com/kartsims/vue-customelement-bundler). On these two pages I've found everything I need to export an .vue component. The webpack file is almost completly identical to the repo. Only css & sass handling was added. 
Furthermore I wrote an custom ```SearchComponent.vue``` file where I included everything we need from ```App.vue``` to be able to compile ```components/searchContent.vue```. Before compiling, please check that they are almost identical (except the router and the last initialize method).

## current call tree
if you type in `npm run export` webpack is called with the specific configuration that you can find [here](https://github.com/schul-cloud/schulcloud-content-editor/blob/master/build/webpack-export.config.js). It's mostly identical to the normal build config, except it is using another entry point. (consider to combine them) The search component itself doesn't need any header, footer and so on. So we created a [new index file](https://github.com/schul-cloud/schulcloud-content-editor/blob/master/src/exportSearch.js) that is used as an entry to our app together with [this file](https://github.com/schul-cloud/schulcloud-content-editor/blob/master/src/SearchComponent.vue). 