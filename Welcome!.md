Welcome to this beginner's guide to the OpenStreetMap Overpass API!

# What is Overpass?

The Overpass API, or simply Overpass, is a way to get slices of OpenStreetMap data. It was created by Roland Olbricht. If you know Overpass, you can ask OSM questions like:

* Can you show me all the museums in Indonesia?
* Can you show me the roads in Croatia that do not yet have a speed limit?
* Which OSM features in Iran have been most recently edited by OSM user `geoaria`?

In fact, most questions you can think of asking of OSM data can be answered by Overpass in some way or other. And while this guide will not cover the complete power of Overpass, you will learn enough things to satisfy much of your OSM data curiosity.

# Why would I use Overpass?

There are many ways to inspect and query (ask questions of) OSM data. You can download all of OSM for a country or even the world, and use tools like PostGIS or osmium. And these are very powerful tools. But Overpass has some pretty big advantages for most people. First, you don't have to download any data or install any software to use it. Second, Overpass always works on the most current OSM data. And finally, as we will show you in this guide, Overpass is pretty easy to learn.

# Okay, show me an example!

Sure thing!

The easiest way to use Overpass is through a website called [Overpass Turbo](http://overpass-turbo.eu/), created by Martin Raifer.

![A screenshot of the Overpass Turbo web site](https://user-images.githubusercontent.com/120452/57870780-0ce35b00-77c5-11e9-9c84-662ca5241316.jpg)

On the left hand side is where you enter your question in Overpass language, which we will learn in this guide. The map on the right will show you 