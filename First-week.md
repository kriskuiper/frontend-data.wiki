## Monday (November 18th)
Today we started the Frontend Data course. I focussed on getting a concept together for the coming two weeks. I decided that the concept should be about exploring the data through a map visualization: [*NMVW Mappd*](). I made some rough sketches so I can visualize it later in Sketch and build it from there.

## Tuesday (November 19th)
Today I started cleaning the data again. I had to write a new query to get the properties needed in my new concept. After that I had to alter the `clean-data` function to clean the data that now comes back from the API. Also, since using new data, I had to transform it in a different way since the countries should be leading. Every country should have results and religions. 

At the end of the day I sat with Danny who told me that it would be a cooler concept if the user could filter down on object type (i.e. weapons, clothing) etc. so I had to alter the query and cleaning pattern again which I did not finish when the working day was finished.

## Wednesday (November 20th)
This day I started with making the query dynamic to give the user the option to filter down on object type. I then again had to alter the cleaning pattern, decided that I could remove all the transformers and formatters except the `format-encoded-endpoint` file. When I got all the data cleaned again I started with [implementing Mapbox into the project]().

## Thursday (November 21st)
No work was done today because I was working.

## Friday (November 22nd)
This day I needed to finish the plotting of countries into the Mapbox map. Since I wanted the precise lat and long for every country instead of what the database gave me I had to find some kind of dataset that has the lat and long for every country. Fortunately I found a .csv file from Google that just has that. I copied the contents of the file into a geo-countries.csv file and had to convert the contents into json so I can use it in my project.

After that was done I could try to plot the static datapoints onto a Mapbox map. Since the map was already implemented all I had to do was to find a way that I could overlay the map with a d3 layer where all dots were plotted in.