[in progress] explain how to use language files here

1. Create/Use language folder in src/lang/... (e.g. "de")
2. Create .js file for each Vue Component (e.g. searchContent.js)
3. Enter a dictionary like the following:

` module.exports = {
  search_for: 'Suche nach',
  searchResults_for: 'Suchergebnisse für',
  nothing_found: 'keine Ergebnisse gefunden',
  nothing_found_help: 'Probiere es mit einem anderen Schlüsselwort oder anderen Filtern erneut.',
  items_per_page: 'Einträge pro Seite',

  // [Enter more translations here...]

}; `

4. Use the translated string like this:

`{{$lang.searchContent.searchResults_for}}`