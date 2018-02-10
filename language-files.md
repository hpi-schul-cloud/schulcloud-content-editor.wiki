## Lang file
Create/Use language folder in ```src/lang/... (e.g. "de")```
Create .js file for each Vue Component (e.g. searchContent.js)
Enter a dictionary like the following:
```
`module.exports = { search_for: 'Suche nach', searchResults_for: 'Suchergebnisse für', nothing_found: 'keine Ergebnisse gefunden', nothing_found_help: 'Probiere es mit einem anderen Schlüsselwort oder anderen Filtern erneut.', items_per_page: 'Einträge pro Seite',

// [Enter more translations here...]

};`
```
## Usage

Use the translated string (in vue components) like this:
```{{$lang.{file}.{key}}}```

Example: 

```<h1>{{$lang.searchContent.searchResults_for}}</h1>```

Results in: 

```<h1>Suche nach</h1>```

## add language
1. create new folder at ```\src\lang``` and name it with abbreviation of new language, e.g. 'en' for English
2. copy js-files from ```\src\lang\de``` in new folder
```
└── lang
    ├── de
    |  └──buttons.js
    |  └──contentCard.js
    |  └──edit.js
    |  └──...
    └── en
       └──buttons.js
       └──contentCard.js
       └──edit.js
       └──...
```
3. translate text in js-files

## set language

inside vue instance ```this.$lang.setLang('en')```

## set new default language

1. open ```\src\router\main.js```
2. change default language by editing ```Vue.use(VueLang, {default:'de'});```