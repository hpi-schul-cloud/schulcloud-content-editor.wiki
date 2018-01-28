#Export search component
## create component
It's always a good thing to reuse code. So you can export the search-component as a custom html component.
It's as simple as open a command line window and type in

```npm run export```

after running this command you can find a js-file in the ```component-export``` folder called ```searchComponent.js```.

## use component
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

## known bugs
at the moment, not all css is scoped so you might break your design when you include this component. We are working on this.

## screenshot
![image](https://user-images.githubusercontent.com/22987140/35484005-657fa1a6-0449-11e8-8255-907278ab9e25.png)