## Overlay Mapbox with a d3 layer
The first thing I had to do was overlaying the Mapbox area with a huge svg layer because we should map vector dots onto the mapbox background.

To render an svg, you need a container where you can append an svg to. In this case Mapbox helped us out since it had the `getCanvasContainer` method on a map:

```js
const container = map.getCanvasContainer()
```

Now we can render an svg into that container:

```js
const svg = select(container)
    .append('svg')
    .attr('class', 'map-container')
    .append('g')

    /*
    We append an extra group element to the svg to render the circles in to make sure we don't run into css weirdness.
    */
```

Also, every circle needs a tooltip so the user can not only see the difference between countries but also see the specific amount of objects in a country. We do that using the d3-tip library from npm:

```js
import tip from 'd3-tip'

// Magic

// Initialize tooltip
const toolTip = tip()
    .attr('class', 'circle__tooltip')
    .offset([-8, 0])
    .html(d => `${d.name}: ${d.results.length} objects`)
```

There's one more thing left to do, that's setting the `cy (center-y)` and `cx (center-x)` attributes of the circles to the right value so the circles do really get mapped onto the Mapbox map, we do that using some Mapbox magic to calculate the positions for the dots and then some D3 sauce to render out the circle:

```js
// Getting the right cy and cx values
function coords({ long, lat }) {
    return map.project(new mapboxgl.LngLat(long, lat))
}

// Update the map with the initial values
function update() {
    svg.selectAll('circle')
        .attr('cx', d => coords(d).x)
        .attr('cy', d => coords(d).y)
        .attr('r', d => {
            const radius = Math.sqrt(d.results.length)

            return radius * Math.PI
        })
}
```

Also, we have to take into account that the map can move, zoom, pitch and zoom automatically. 

We do not want our dots to be static, so we have to hook onto some Mapbox events and run update again to re-update the cy, cx and radius of each dot:

```js
map
    .on('viewreset', () => update())
    .on('move', () => update())
    .on('moveend', () => update())
    .on('zoom', () => update())
```

## Update the dots based on the amount of results that get out of the filters
Now that we've got static dots plotted on the map, we can make them interactive and react to data changes by implementing some kind of update pattern into the project.

I learned this 'new' way of updating data from Chazz. The new way basically has 'methods' for each selection when an update methods. In each method you can decide what to do with the selection:

```js
function updateDots(data) {
    // Data here is new data
    const circles = svg.selectAll('circle')
        .data(data, d => d.name)
        .join(
            enter => {
                /*
                This applies to every single circle. 
                
                Every new circle will certainly have bounded these properties
                */
                enter.append('circle')
                    .on('click', showCountryInfo)
                    .on('mouseover', toolTip.show)
                    .on('mouseout', toolTip.hide)
                    .on('focus', toolTip.show)
                    .on('blur', toolTip.hide)
                    .attr('data-key', (d, i) => `${d.name} - ${d.amount} ${Date.now()}`)
                    .attr('cx', d => coords(d).x)
                    .attr('cy', d => coords(d).y)
            },
            /*
            Here you tell d3 what to update when an update happens
            */
            update => {
                update.select('circle')
                    .attr('r', d => {
                        const radius = Math.sqrt(d.results.length)

                        return radius * Math.PI
                    })
            }
            /*
            You can also do something with the exit selection.

            Usually you would do something like exit.remove()
            */
        )

    return circles
}
```

[Next: Rendering the bar chart](https://github.com/kriskuiper/frontend-data/wiki/Rendering-the-bar-chart)