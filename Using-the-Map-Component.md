First, import the Map component :
`import Map from './components/Map/Map;`

Then, you can add your component to JSX : `<Map |options| />`

Options for the Map component are 

* **size => "big" | "small"** _(optionnal, default = "big") (Set Map to "fullscreen" with "big")_
* **center => [lat, long]** _(required) (Center the map at start on this coords)_
* **zoom => Number** _(optionnal, default = 17) (Set the Map zoom at start)_
* **userPos => [lat, long]** _(optionnal, default no icon) (Place a default icon to show the user position on the map + add an icon to reset map center on user position)_
* **data => Array of Object** _(optionnal) (Place markers on the map) (Object schema => {id, title, content for popup, coords})_
* **favourites => Array of Object** _(optionnal) (show the list of favourites places and add a button to center the map on it)_

When use for showing user position, _center_ and _userPos_ can have the same coords.

ex. : 

`<Map size="big" center={[45.23544, 0.844541]} zoom={17} userPos={[45.23544, 0.844541]} data={apiData} />`