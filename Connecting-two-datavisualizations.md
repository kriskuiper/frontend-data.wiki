To let the total visualization work I had to combine two vizzes together. When the user clicks a dot on the map, the barchart had to update. You can read all about the seperate update patterns here:
* [Barchart update pattern](https://github.com/kriskuiper/frontend-data/wiki/Rendering-the-bar-chart)
* [Circles update pattern](https://github.com/kriskuiper/frontend-data/wiki/Rendering-dots-on-a-Mapbox-map)

## Adding a click handler to the circles
You can easily add event listeners and handlers to a dom node using the d3 `.on` method:

```js
.join(
    enter => {
        enter.append('circle')
            .on('click', showCountryInfo)
```

Here we add a click listener with `showCountryInfo` as the handler. The `showCountryInfo` function looks like the following:

```js
function showCountryInfo({ name, long, lat, religions }) {
		alterContainerTitle(name)
		renderBarChart(transformReligionsForCountry(religions))

		return map.flyTo({
			center: [long, lat],
			zoom: 4,
			speed: 0.8
		})
	}
```

Using object destructuring I can just put in the whole data object into the `showCountryInfo` function like you can see in the update pattern. The destructuring takes only the needed properties out and uses them.

## What does showCountryInfo do?
First `showCountryInfo` alters the title of the container to something like "De objecten in Indonesia, verdeeld per religie" to keep the title informative with the bar chart.

After that it re-renders the barchart with the updated religions from that specific datapoint which first have to be transformed to an array that looks like this:

```json
[
    { "name": "Christelijk", "amount": 4 },
    { "name": "islamitisch", "amount": 38 }
]
```