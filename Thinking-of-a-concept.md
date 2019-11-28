## Coming up with a whole new concept
Since I thought that the concept of the Functional Programming course was a bit lame and would not allow for cool and challenging to build interactions I decided to come up with a whole new concept.

## The concept
The concept I came up with in the end was NMVW Mappd: an interactive visualization that makes it possible to see how the objects of the NMVW are divided among different countries and how objects in a specific country are divided among the different religions.

## Features
* Explore the collection by looking at the map
* See how many objects there are per country
* See how the objects in a specific country are divided between religions
* Be able to filter on object type
* Be able to filter on religion

## Why this concept?
I find this to be a very interesting concept because you can find all sorts of interesting patterns in the data. For example I found out that Morocco has just one object (based on the relations layed in the database) that was from Jewish religion!.

## Design journey
I started out with sketching some very simple and rough sketches of what the interface should look like:


After that I made a digital design (still based on the earlier idea that centuries would be used\*):


> \* I later discussed with Danny that it maybe would be more interesting to use object type (i.e. weapons) as a filter.

In the end I decided to go for more of a dark-ish design so it wouldn't be so sore on the eyes and it just looked a lot better:

![Current home page](assets/home.png])

## Shortcuts were taken to finish the project in time
In the end some shortcuts were taken to be able to finish the project in time. This made the UX lack a little in some areas, for example:
* [The barchart should have legends to show how many objects each religion has](link-to-ticket) *Right now I use a tooltip for this that gets shown on hover*
* [Some of the code definately needs refactoring]() *Some code is just hacked together to make it work, I'm very sorry to anyone who reads some of the code and to my future self already*
* [When filtering on religion, there's only checked if a country has a specific religion, not how many objects of that religion exist in a country]() *Ideally the objects in a country should be filtered on a selected religion and the chart should show how many objects are left per religion*