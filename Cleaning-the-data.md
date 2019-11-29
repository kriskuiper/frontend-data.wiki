Since I started out with a whole new concept, I also had to clean the data again. This time into something different.

## The raw data
The raw data looks like the following:

![image of raw data]()

Yeah.. not something we can work with very well, so let's change that by cleaning the data!

## Cleaning the raw data to something more usefull
The first thing we need to do is to clean the data to something more useful so we don't have to nest like `data.bindings[0].countryLabel.value`. We do that implementing an array.map function:

```js
return data
    .map(item => {
        return {
            title: item.title && item.title.value,
            religion: item.religionLabel && item.religionLabel.value,
            country: item.countryLabel && item.countryLabel.value,
            lat: item.lat && item.lat.value,
            long: item.long && item.long.value
        }
    })

/*
Here we use the ampersand (&&) operator to code a bit more defensive.

Using this pattern prevents getting the following error:

'Cannot read property value of undefined'

If an item.countryLabel does not exist it will just return undefined
*/
```

## Perfect the data by adding more specific coordinates
When running this I found that the lat and long from the database were not so specific. 

To be sure that the coordinates were perfect and in the middle of each country I decided to search for a dataset with all those lat and long values per country. I found one at [Google](https://developers.google.com/public-data/docs/canonical/countries_csv) (yeah, really). I had to parse that csv file to json using d3 so I could use it in the project:

```js
export default function() {
	return new Promise((resolve, reject) => {
		const csvPath = '../data/geo-countries.csv'

		return csv(csvPath)
			.then(json => {
				return resolve(formatObjectForCountries(json))
			})
			.catch(error => {
				console.error(error)
				reject(`Could not parse ${csvPath} to json`)
			})
	})
}
```

This only gets the countries like an object:

```json
{
    "China": {
        "lat": 55.432443,
        "long": 475.423423
    },
    "Iran": {
        "lat": -3.444,
        "long": 9.323
    }
}
```

We now have to map set the lat and long of a country in the database to the more specific lat and long from the dataset:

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

Notice how lat and long are changed to coords which is either undefined or the more specific coords from the new dataset by searching for a key in the dataset that's the same as the current items' country.

## Add religions to each country
Since we need the religions in my concept, we still have to set an amount for every religion in each country. We do this like so:

```js
// Cleaned data gets inserted
.reduce((countries, currentItem) => {
    // Get the country and religion of the currentItem
    const countryName = currentItem.country
    const religion = currentItem.religion
    const defaultCountry = generateDefaultCountry(currentItem)
    const foundCountry = find(countries, countryName)
    const foundReligion = foundCountry && foundCountry.religions[currentItem.religion]

    defaultCountry.religions[currentItem.religion] = 1

    // Check if a country in countries has the same name as the currentItem's country,
    // if not, add defaultCountry to countries
    if (!foundCountry) {
        countries.push(defaultCountry)
    } else {

        if (foundReligion) {
            foundCountry.religions[religion] = foundCountry.religions[religion] + 1
        } else {
            foundCountry.religions[religion] = 1
        }

        foundCountry.results.push(currentItem)
    }

    return countries
}, [])
```

> Since our bar chart needs an array of items with value and amount pairs, we later transform the religions before we insert it into the barchart like so:

```js
export default function(religions) {
	return Object.entries(religions)
		.map(([key, value]) => {
			return { name: key, amount: value }
		})
}
```

[Next: Implementing Mapbox](https://github.com/kriskuiper/frontend-data/wiki/Implementing-mapbox)