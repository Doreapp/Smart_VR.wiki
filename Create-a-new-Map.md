# Create a new Map
In order to add to the game a new city as a playable map, you just need to edit a `JSON` file.

1. Go to `Assets` > `Resources` > `Maps 
2. Open `Data.json` file
*TODO : Explain the content of `Data.json` file*
3. Go to **maps** array
4. Define properties of the map
```json
{
   "name": "<Name of the city/map>",
   "country": "<Country of the city>",
   "lat": <Real latitude>,
   "lon": <Real longitude>,
}
```
5. Define balls, into the `balls` array
```json
{
   "name": "<Name of the ball>",
   "lat": <real latitude>,
   "lon": <real longitude>
}
```