## A lot of docs reading
About the implementation of Mapbox into the project, used Tim Ruiterkamp's repo for reference. The first thing I did was getting a Mapbox map show up on the page. Therefore I had to read the Mapbox docs. Fortunately there was a simple setup to get up and running with Mapbox.

## Plotting static datapoints onto the map
The next thing I had to figure out was how to plot datapoints onto the Mapbox map. It not only had to plot it statically, since that would bring all points just on the map but not in the right place. I also had to update it right when the map was rendered. I saw that the lat and long from the DB where not that precise, therefore I searched the interwebs for a geonames lat long per country. I found a csv from [Google](https://developers.google.com/public-data/docs/canonical/countries_csv) and put it in the `data` folder so I could use it inside the project.

## Mapping country names to the precise lat and long from the csv file
I decided that the best way to go is to write a script that takes in a country name and returns the lat and long for that specific country. Therefore I wrote [this function](https://github.com/kriskuiper/frontend-data/blob/master/src/lib/get-geo-countries.js). It takes in a countryname and returns an object with the lat and long for that country. I had to use this function in my `cleanData` function to be able to use it further into the project:

```js
const coords = await getGeoCountries()

return data
    .map(item => {
        return {
            title: item.title && item.title.value,
            religion: item.religionLabel && item.religionLabel.value,
            country: item.countryLabel && item.countryLabel.value,
            coords: item.countryLabel && coords[item.countryLabel.value]
        }
    })
```

[Next: Rendering dots on a Mapbox map](https://github.com/kriskuiper/frontend-data/wiki/Rendering-dots-on-a-Mapbox-map)