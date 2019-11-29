Time to render and update the bar chart when a user clicks on a country dot.

## Check if the chart is rendered already
At first I thought that it would be good to check if the chart is rendered already (This was before I found out the update way Chazz learned me).

It simply looked a bit like this:

```js
export default function(data) {
	const isRendered = document.getElementById('bar-chart-container').dataset.rendered
	const barChartConfig = {
		width: 350,
		height: 350,
		padding: 20,
		scale: calculateXScale({ padding: 20, width: 350 }, data),
		ticks: 10,
	}

	return !isRendered
		? renderInitialBarChart(barChartConfig, data)
		: updateBarChart(barChartConfig, data)
}
```

In the `renderInitialBarChart` function we would set a `data-rendered` attribute on the container, like so:

```js
// Set data-rendered as attribute to filters
barChartContainer.setAttribute('data-rendered', true)

// Substitute the text with the bar chart by deleting the p
barChartContainer.removeChild(helperText)
```

## The update pattern for the bars
Chazz showed me a way that's way simpler than what's covered in class. Since D3 v5.x you have `nodes.join()` as a method where you can work seperately with each selection and decide what to do with it.

The join can take multiple callback functions which each can take the specific selection as an argument, like so:

```js
svg.selectAll('.node')
	.data(data)
	.join(
		enter => {
			// Do things with the enter selection
		},
		update => {
			// Do things with nodes that need updating
		},
		exit => {
			// Do things with the update selection,
			// usually you would just do:

			exit.remove()
		}
	)
```

The above code makes every update pattern a lot simpler to read and comprehend. At first I used the above pattern in bars like this:

```js
const updatedBarChart = select('.bar-chart').selectAll('rect')
		.data(data)
		.join(
			enter => {
				/*
				These rules apply to every newly created rectangle in the barchart. For every object in the enter selection a rectangle is created and all things get set.
				*/
				return enter.append('rect')
					.call(toolTip)
					.attr('x', margin.left)
					.attr('y', (d, i) => i * barSpacing)
					.attr('width', (d) => scaleX(d.amount))
					.attr('height', barHeight)
					.attr('class', 'bar-chart__bar')
					.style('fill', (d, i) => colors[i])
					.on('mouseover', toolTip.show)
					.on('mouseout', toolTip.hide)
			},
			update => {
				/*
				These rules only apply if a DOM element needs to be updated. If so, only the width of the rectangle gets updated and D3 does not mess with the earlier defined rules except for width.
				*/
				return update.select('rect')
					.attr('width', (d) => scaleX(d.amount))
			},
			exit => exit.remove()
		)
```

However, the above code doesn't give a unique key to every object in the data array. Therefore D3 had some issues with updating the barchart at first. 

What happened is that the scale for the bar charts was off at a certain point in time. This caused the layout to break... 

I then consulted Robbert and Wiebe for a solution, they said that it could be that my data objects don't have a key and therefore D3 did not know which DOM element to update or enter, so I added a very specific key for every object in the data array:

```js
.data(data, d => `${d.name} - ${d.amount}: ${Date.now()}`)
```

As you can see I use `Date.now()` to generate a unique suffix for every object since just using `d.name (i.e. islamitisch) - d.amount (i.e. 1)` wasn't enough. They could be the same at some point. Using `Date.now()` (thanks Robbert) solves this solution since `Date.now()` is unique every millisecond. Now D3 knows just how what to do with every DOM node.

[Next: Connecting the two datavisualizations](https://github.com/kriskuiper/frontend-data/wiki/Connecting-two-datavisualizations)