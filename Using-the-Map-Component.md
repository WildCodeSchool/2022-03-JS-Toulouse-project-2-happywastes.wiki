First, import the Map component :
`import Map from './components/Map/Map;`

Then, you can add your component to JSX : `<Map |options| />`

Options for the Map component are 

* size => "big" | "small" (optionnal, default = "big") (Set Map to "fullscreen" with "big")
* center => [lat, long] (required) (Center the map at start on this coords)
* zoom => Number (optionnal, default = 17) (Set the Map zoom at start)
* userPos => [lat, long] (optionnal, default no icon) (Place a default icon to show the user position on the map + add an icon to reset map center on user position)
* data => Array of Object (optionnal) (Place markers on the map) (Object schema => {id, title, content for popup, coords})

When use for showing user position, _center_ and _userPos_ can have the same coords.

ex. : 

`<Map size="big" center={[45.23544, 0.844541]} zoom={17} userPos={[45.23544, 0.844541]} data={apiData} />`