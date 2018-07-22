## Project Set-up

1. Download or Clone Google Maps branch of the [project files](https://github.com/udacity/mws-restaurant-stage-1/tree/google-maps)

2. Add document type declaration and the necessary head tags for `index.html` and `restaurant.html`

3. Fix the link to [Normalize.css](https://necolas.github.io/normalize.css/)

```
<!DOCTYPE html>
<!-- Laguage for the page content -->
<html lang="en">

<head>
  <meta charset="utf-8">
  <title>Restaurant Reviews</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <!-- Fix issues with default styles on different browsers -->
  <link href="https://necolas.github.io/normalize.css/latest/normalize.css" rel="stylesheet">

  <link href="css/styles.css" rel="stylesheet">
</head>
```

4. Move the `footer` element under the `main` element's closing tag

5. Clean up the script tags

```
  <script src="js/dbhelper.js"></script>
  <script src="js/main.js"></script>
```

6. Get a [Google Maps API key](https://developers.google.com/maps/documentation/javascript/get-api-key) and insert it into the [script tag for Google Maps](https://developers.google.com/maps/documentation/javascript/tutorial)

```
<!-- Google Maps API -->
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_GOOGLE_MAPS_API_KEY&libraries=places&callback=initMap" async defer></script>
```

7. Open command line terminal launch `SimpleHTTPServer` (for Python 3) from your local restaurant app root directory 

```
$ python3 -m http.server 8000
```

8. Visit the site in your browser at `http://localhost:8000`

***

![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_450/v1531326468/restaurant_reviews_1_b1thsl.png)

![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_450/v1531326464/restaurant_reviews_2_mgxbri.png)     ![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_450/v1531326468/restaurant_reviews_3_nrmxtr.png)

***

## Style Resets

### Normalize.css

[Normalize.css](https://necolas.github.io/normalize.css/) makes browsers render all elements more consistently and in line with modern standards.

### Google Fonts

I have chosen [Roboto](https://fonts.google.com/specimen/Roboto) and [Open Sans](https://fonts.google.com/specimen/Open+Sans) as my fonts. I chose to import them to `styles.css`.

```
@import url('https://fonts.googleapis.com/css?family=Open+Sans');
```

### Font Awesome Icones

I'll be using some [Font Awesome](https://fontawesome.com/) icons for the app. To use the font icons, just add this link to the head of the document:

```
<head>
    ...
        <!-- Font Awesome -->
        <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.1.0/css/all.css" integrity="sha384-lKuwvrZot6UHsBSfcMvOkWwlCMgc0TaWr+30HWe3a4ltaBwTZhyTEggF5tJv8tbt" crossorigin="anonymous">

    ...
</head>
```

### Global styles

I have added some global resets as well as [box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing) to keep element width from expanding, when borders and padding are added. 

To see the map on top, it needs a height property.

```
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box; /* sizing will include any border or padding */
  list-style: none;
  text-decoration: none;
  text-align: center;
  line-height: 1.2em;
}

body {
  background-color: #ebebeb;
  font-family: 'Open Sans', sans-serif; /* Google fonts Open Sans, 300, 400, 600, 700 */
  font-size: 16px;
  color: #666;
}

img {
  width: 100%;
  height: 100%; /* For Chrome */
}

h1,
h2,
h3 {
  text-transform: uppercase;
}

a {
  color: #9cc;
}

a: hover {
  color: #366;
}

select {
  font-family: inherit;
}

#map {
  height: 300px; /* needs to have a height to be seen */
}
```

## Flexbox

I'll be using [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox) to make the layout [responsive](https://developer.mozilla.org/de/docs/Web_Development/Mobile/Responsive_design). 

```
.flex-container {
	display: flex; /* inline-flex container for all its direct children */
	flex-flow: row wrap; /* flex-items will wrap onto multiple lines */
	justify-content: flex-start; /* items align left */
}

.flex-item {
	width: 100%; /* default width */
}
```

### Index.html

Starting with the `index.html` page, let's rearrange the layout, make tags more semantic and add some flex classes. 

```
    <!-- Beginning header -->
    <header>
      <!-- Beginning nav -->
      <nav class="flex-container">
        <h1><a href="/">Restaurant</span> Reviews</a></h1>
      </nav>
      <!-- End nav -->

      <div class="flex-container">
        <!-- Beginning map -->
        <section id="map-container" class="flex-item">
          <div id="map"></div>
        </section>
        <!-- Ending map -->

        <!-- Beginning search filters -->
        <aside class="flex-item">
          <h2>Restaurant Filter</h2>

          <div class="flex-container">
           <!-- Beginning location filter -->
              <select id="neighborhoods-select" class="flex-item" name="neighborhoods" onchange="updateRestaurants()">
                <option value="all">All Neighborhoods</option>
              </select>
            <!-- End location filter -->

            <!-- Beginning cuisine filter -->
              <select id="cuisines-select" class="flex-item" name="cuisines" onchange="updateRestaurants()">
                <option value="all">All Cuisines</option>
              </select>
            <!-- End cuisine filter -->
          </div><!-- /.flex-container -->
        </aside>
        <!-- End search filters -->
      </div><!-- /.flex-container -->
    </header>
    <!-- End header -->

    <!-- Beginning main -->
    <main id="maincontent">
      <!-- Beginning restaurant list -->
      <article>
        <ul id="restaurants-list" class="flex-container"></ul>
      </article>
      <!-- End restaurant list -->
    </main>
    <!-- End main -->

    <!-- Beginning footer -->
    <footer id="footer">
      <p>Copyright (c) 2017 <a href="/"><strong>Restaurant Reviews</strong></a><br> All Rights Reserved.</p>
    </footer>
    <!-- End footer -->
```

### Restaurant.html

Then the same for `restaurant.html`. 

I have also added couple of new tags:

* A new `aside` tag for reviews, that shows the average rating
* Second `img` tag for the `restaurant-container` section, that will show on large screen layout (where the first image will be hidden)
* `<br>` tag for the `footer` text

```
    <!-- Beginning header -->
    <header>
      <!-- Beginning nav -->
      <nav class="flex-container">
        <h1><a href="/">Restaurant Reviews</a></h1>
      </nav>
      <!-- End nav -->

      <!-- Beginning breadcrumb -->
      <ul id="breadcrumb" class="flex-container">
          <li><a href="/">Home</a></li>
      </ul>
      <!-- End breadcrumb -->

      <!-- Beginning restaurant image -->
      <img id="restaurant-img" class="flex-item">
      <!-- End restaurant image -->

      <!-- Beginning restaurant overview -->
      <aside class="flex-item">
         <!-- TODO: Show average rating -->
      </aside>
     <!-- End restaurant overview -->
    </header>
    <!-- End header -->

    <!-- Beginning main -->
    <main id="maincontent" class="flex-container">
      <!-- Beginning reviews -->
      <article id="reviews-container" class="flex-item">
        <ul id="reviews-list" class="flex-container"></ul>
      </article>
      <!-- End reviews -->

      <!-- Beginning restaurant info -->
      <section id="restaurant-container" class="flex-item">
          <div class="flex-container">
            <img id="restaurant-img-2" class="flex-item">
            <h3 id="restaurant-name" class="flex-item"></h3>
            <h4 id="restaurant-cuisine" class="flex-item"></h4>
            <address id="restaurant-address" class="flex-item"></address>
            <div class="flex-item">
                <h4>Opening times</h4>

                <div id="restaurant-hours"></div>
            </div><!-- /.flex-item-->
          </div><!-- /.flex-container-->

          <!-- Beginning restaurant location -->
          <aside id="map-container" class="flex-item">
             <div id="map"></div>
          </aside>
          <!-- End restaurant location -->
      </section>
      <!-- End restaurant info -->


    </main>
    <!-- End main -->

    <!-- Beginning footer -->
    <footer id="footer">
      <p>Copyright (c) 2017 <a href="/"><strong>Restaurant Reviews<br></strong></a> All Rights Reserved.</p>
    </footer>
    <!-- End footer -->
```

## Header

On `index.html`, the `<header>` tag includes the app name, map and the filter section. In the `restaurant.html` it will include the app name restaurant image and average rating. I have just styled the `header` with some `box-shadow`.

```
header {
     -webkit-box-shadow: 0 4px 6px 0 rgba(0, 0, 0, 0.3);
  box-shadow: 0 4px 6px 0 rgba(0, 0, 0, 0.3);
}

``` 

### Main Nav

For start, I will use one to the font Awesome icons (utensils) in the `h1` tag and add some classes for styling (including a new `flex-container-center` class).

```
      <nav class="main-nav flex-container-center">
        <h1 class="brand"><a href="/">
          <i class="fas fa-utensils"></i>
          <span>Restaurant</span> Reviews</a>
        </h1>
      </nav>
``` 

Now we can add the styles:

```
.flex-container,
.flex-container-center {
  display: flex; /* inline-flex container for all its direct children */
    flex-flow: row wrap; /* flex-items will wrap onto multiple lines */
}

.flex-container {
    justify-content: flex-start; /* items are evenly distributed in the line */
}

.flex-container-center {
    justify-content: center; /* items are centered */
}

/* Navigantion */
.main-nav {
  height: 53px;
  background-color: #699;
  border-bottom: 4px solid  #fdfdfd;
}

.brand {
  margin-top: 10px;
  /* Google fonts Roboto, 100, 300, 400, 500 */
  font-family: 'Roboto', sans-serif;
  font-size: 1.1em;
}

.brand a,
.brand a:hover {
  font-weight: 500;
  color: #fdfdfd;
}

.brand a span {
  font-weight: 300;
  margin-left: 7px;
}
```

### Map

The map in `index.html` is show at the top of the page and styled with `main-map` and `area-map` classes.

```
        <!-- Beginning map -->
        <section id="map-container" class="main-map flex-item">
          <div id="map" class="area-map"></div>
        </section>
        <!-- Ending map -->
```

The map in the `restaurant.html` is placed at the bottom of the `restaurant-container` section and styled with `restaurant-map` class.

```
          <!-- Beginning restaurant location -->
          <aside id="map-container" class="flex-item">
             <div id="map" class="restaurant-map"></div>
          </aside>
          <!-- End restaurant location -->
```

These are the basic styles:

```
/* Map (homepage) */
#map {
  height: 300px; /* needs to have a height to be seen */
}

.area-map,
.restaurant-map {
  border-left: 4px solid  #fdfdfd;
  border-rirestaurant-mapght: 4px solid  #fdfdfd;
}
```

## Footer

I have just added a `<br>` tag to footer text and some basic styling.

```
footer {
  padding: 2em 0;
  background-color: #366;
  border-top: 1px solid  #fdfdfd;
  font-size: 0.85em;
  color: #fdfdfd;
}
```

## Homepage

### Filters

Next, let's add couple of classes for the filter section.

```
        <aside class="filter-options flex-item">
          <h2 class="filter-title">Restaurant Filter</h2>

          <div class="flex-container-center">
           <!-- Beginning location filter -->
              <select id="neighborhoods-select" class="filter-area flex-item" name="neighborhoods" onchange="updateRestaurants()">
                <option value="all">All Neighborhoods</option>
              </select>
            <!-- End location filter -->

            <!-- Beginning cuisine filter -->
              <select id="cuisines-select" class="filter-cuisine flex-item" name="cuisines" onchange="updateRestaurants()">
                <option value="all">All Cuisines</option>
              </select>
            <!-- End cuisine filter -->
          </div><!-- /.flex-container-center -->
        </aside>
```

And then some mobile styles.

```
/* Filters */
.filter-options {
  background-color: #fdfdfd;
  padding: 1.5em 3em;

}

.filter-title {
  display: none;
}

.filter-area,
.filter-cuisine {
  background-color:  #f2f2f2;
  border: 1px solid #dcdcdc;
  padding: 0.3em;
  text-align: left;
}

.filter-area {
  margin-bottom: 1em;
}
```

### List of Restaurants 

The list of restaurants in `index.html` is rendered dynamically via javaScript and for the first restaurant it looks like this:

```
<!-- Beginning restaurant list -->
<article>
        <ul id="restaurants-list" class="flex-container">
                <li>
                        <img class="restaurant-img" src="/img/1.jpg">
                        <h1>Restaurant name</h1>
                        <p>Borough</p>
                        <p>Address</p>
                        <pa href="./restaurant.html?id=1">View Details</a>
                </li>
        </ul>
</article>
<!-- End restaurant list -->
```

For a responsive site, we want to make the code more flexible and semantic. To mimic a mobile app, the the whole `li` tag is now a link, and there are 4 new `flex-item` classes, so we can change the order in which the items display on different screen sizes. I have also added other classes that will be used for styling.

I've also changed some of the `html` to better reflect restaurant reviews site.

This is how the `html` will look after the changes:

```
<!-- Beginning restaurant list -->
<article class="restaurant-selection">
        <ul id="restaurants-list" class="flex-container">
                <li class="restaurants-listing flex-item">
                        <a href="./restaurant.html?id=1" class="flex-container">
                                <img src="/img/1.jpg" class="listing-img flex-item-3">
                                <h3 class="listing-name flex-item-1">Restaurant name</h3>
                                <h4 class="listing-cuisine flex-item-2">Cuisine</h4>
                                <div class="flex-item-4">
                                        <h5 class="listing-area">Neigborhood</5>
                                        <p class="listing-address">Address</5>
                                        <p class="listing-rating">Star raiting</p>
                                        <p class="listing-listing-reviews">Number of reviews</p>
                                        <button class="listing-info">View Details</button>
                                </div>
                        </a>                    
                </li>
        </ul>
</article>
<!-- End restaurant list -->
```

These layout changes have to be made in the `createRestaurantHTML` function in `main.js`.

```
createRestaurantHTML = (restaurant) => {
  const li = document.createElement('li');
  li.className = 'restaurant-listing flex-item'; // add a flex-item class to list item

  const restaurantLink = document.createElement('a'); // wrap the contents of the list item in a link
  restaurantLink.href = DBHelper.urlForRestaurant(restaurant);
  restaurantLink.className = 'flex-container'; // add a flex-container class to list item
  li.append(restaurantLink);

  const image = document.createElement('img');
  image.className = 'listing-img flex-item-3'; // add a flex-item-3 class to image
  image.src = DBHelper.imageUrlForRestaurant(restaurant);
  restaurantLink.append(image);

  const name = document.createElement('h3');
  name.className = 'listing-name flex-item-1'; // add a flex-item-1 class to name
  name.innerHTML = restaurant.name;
  restaurantLink.append(name);

  const cuisineType = document.createElement('h4');
  cuisineType.className = 'listing-cuisine flex-item-2'; // add a flex-item-2 class to cuisine
  cuisineType.innerHTML = restaurant.cuisine_type;
  restaurantLink.append(cuisineType);

  const more = document.createElement('div');
  more.className = 'more-info flex-item-4'; // add a flex-item-4 class to rest of the info
  restaurantLink.append(more);

  const neighborhood = document.createElement('h5');
  neighborhood.className = 'listing-area';
  neighborhood.innerHTML = restaurant.neighborhood;
  more.append(neighborhood);

  const address = document.createElement('p');
  address.className = 'listing-address';
  address.innerHTML = restaurant.address;
  more.append(address); // append to flex-item2

  const ratingAvarage = document.createElement('p');
  ratingAvarage.className = 'listing-rating';
  ratingAvarage.innerHTML = 'TODO: Show average rating in stars';
  more.append(ratingAvarage);

  const reviewLength = document.createElement('p');
  reviewLength.className = 'listing-reviews';
  reviewLength.innerHTML = 'Reviews: ' + restaurant.reviews.length;
  more.append(reviewLength);

  const info = document.createElement('button');
  info.className = 'listing-info';
  info.innerHTML = 'View Details';
  more.append(info);

  return li
}
```

Next, let's add some styling for basic mobile layout.

```
.flex-item-1 {
  order: 1; /* first in line */
}

.flex-item-2 {
  order: 2; /* second in line */
}

.flex-item-3 {
  order: 3; /* third in line */
}

.flex-item-4 {
  order: 3; /* third in line */
}


/**
* Restaurant listings (homepage)
*/

.restaurant-selection {
  margin: 1.5em 0.4em 0.4em;
}

.restaurant-listing a {
  margin-bottom: 1em;
  border: 1px solid #dcdcdc;
  background-color: #fdfdfd;
  color: #666;
}

.restaurant-listing a:hover {
  -webkit-box-shadow: 0 4px 6px 0 rgba(0, 0, 0, 0.3);
          box-shadow: 0 4px 6px 0 rgba(0, 0, 0, 0.3);
}

.listing-name,
.listing-cuisine {
  background-color: #f2f2f2;
  padding: 0.5em;
  font-size: 0.9em;
}

.listing-name {
  width: 70%;
  text-align: left;
  font-weight: 500;
  color: #366;
}

.listing-cuisine {
  width: 30%;
  text-align: right;
  font-weight: 400;
}

.listing-img {
  width: 40%;
}

.more-info {
  width: 60%;
  font-size: 0.85em;
}

.listing-area {
  color: #699;
  font-size: 1em;
  padding-top: 0.85em;
}

.listing-address {
  display: none; /* Don't show the address on small screens */
}

.listing-rating {
  padding: 0.85em 0;
  color: #f96;
}

.listing-reviews {
  padding-bottom: 0.75em;
  color: #999;
}

.listing-info {
  display: none; /* Don't show the info button on small screens */
}
```

### Calculating star rating

Star rating will reflect the average rating for each restaurant. First, we need a function to calculate the average value. There is a [formula](https://codeburst.io/javascript-arrays-finding-the-minimum-maximum-sum-average-values-f02f1b0ce332) to do this.

```
var ratings = [];
var sum = 0;
var averageRating = 0;

function calcAvarageRating() {

        for (var i = 0; i < restaurants.length; i++) {
               var reviews = restaurants[i].reviews;
        
               for (var j = 0; j < reviews.length; j++) {
                       var rating = reviews[j].rating;
                       ratings.push(rating);
               };
        sum = ratings.reduce(add, 0);
        averageRating = sum / reviews.length;        
        }
}
```

TBC

This is all for the **home page** on mobile.

*** 

![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_350/v1531745971/restaurant_reviews_4_ml6pv1.png) ![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_350/v1531745963/restaurant_reviews_5_perl9s.png) ![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_350/v1531745970/restaurant_reviews_6_o2pvxq.png)

***


## Restaurant Page

### Breadcrumbs

Let's add a class for breadcrumbs: 

```
      <ul id="breadcrumb" class="breadcrumbs flex-container">
          <li><a href="/">Home</a></li>
      </ul>
```

And then the styling: 

```
.breadcrumbs {
  padding: 0.4em 1em 0.5em;
  color: #999;
  border-bottom: 1px solid #dcdcdc;
}

.breadcrumbs li+li:before {
    padding: 5px;
    content: "/\00a0";
}
```

### Average Ratings

The average rating is shown at the top of the page under the image and will show the rating in Font Awesome star icons. It needs some basic styling:

```
.ratings-overview {
  background-color: #fdfdfd;
  padding: 1em 0;
  color: #f96;
}

.total-reviews {
  color: #999;
}
```

### Reviews

Let's make the reviews section HTML more semantic. This is how it should look:

```
<article id="reviews-container" class="reviews flex-item">
         <h2 class="reviews-title">Reviews</h2>

         <ul id="reviews-list" class="flex-container">
                 <li class="reviews-listings flex-item">
                         <section class="flex-container">
                                 <h4 class="reviews-name flex-item">Name</h4>
                                 <time class="reviews-date flex-item">Date</time>
                                 <p class="reviews-rating flex-item">Rating</p>
                                 <p class="reviews-text flex-item">Text</p>
                         </section>
                 </li>
         </ul>
</article>
```

To make this render dynamically, we need to change the code in `restaurant_info.js`. 

```
fillReviewsHTML = (reviews = self.restaurant.reviews) => {
  const container = document.getElementById('reviews-container');
  const title = document.createElement('h2');
  title.className = 'reviews-title';
  ...
}

createReviewHTML = (review) => {
  const li = document.createElement('li');
  li.className = 'reviews-listings flex-item';

  const section = document.createElement('section');
  section.className = 'flex-container';
  li.append(section);

  const name = document.createElement('h4');
  name.className = 'reviews-name flex-item';
  name.innerHTML = review.name;
  section.appendChild(name);

  const date = document.createElement('time');
  date.className = 'reviews-date flex-item';
  date.innerHTML = review.date;
  section.appendChild(date);

  const rating = document.createElement('p');
  rating.className = 'reviews-rating flex-item';
  rating.innerHTML = `Rating: ${review.rating}`;
  section.appendChild(rating);

  const comments = document.createElement('p');
  comments.className = 'reviews-text flex-item';
  comments.innerHTML = review.comments;
  section.appendChild(comments);

  return li;
}
```

Lastly, let's add the styling.

```
.reviews {
  padding: 2em 1em 1em;
  border-top: 1px solid #dcdcdc;
}

.reviews-title {
  display: none;
}

.reviews-listings {
  margin-bottom: 1em;
  background-color: #fdfdfd;
  border: 1px solid #dcdcdc;
  color: #666;
}

.reviews-name,
.reviews-text {
  text-align: left;
}

.reviews-name,
.reviews-date {
  background-color: #f2f2f2;
  padding: 0.75em;
  font-size: 0.9em;
}

.reviews-name {
  width: 40%;
  font-weight: 600;
  color: #366;
}

.reviews-date {
  width: 60%;
  text-align: right;
  font-weight: 400;
}

.reviews-rating {
  color: #f96;
  padding: 1em 0;
}

.reviews-text {
  padding: 0 2em 2.5em;
}
```

### Restaurant Info

I've moved the restaurant info section and the map to the bottom of the page as this is a reviews site, so the reviews should be first. To make the layout more flexible, I had to add another image that will be shown on the large screen (where the first image will be hidden).

To render the image dynamically, I had to add it to `fillRestaurantHTML1` function in `restaurant_info.js`.

```
fillRestaurantHTML = (restaurant = self.restaurant) => {
  ...
  const secondImage = document.getElementById('restaurant-img-2');
  secondImage.src = DBHelper.imageUrlForRestaurant(restaurant);
  ...
}
```

This is how I'd like the `html` for `restaurant-container` section to look:

```
<!-- Beginning restaurant info -->
<section id="restaurant-container" class="restaurant-info flex-item">
        <div class="flex-container">
                <img id="restaurant-img-2" class="flex-item">
                <h3 id="restaurant-name" class="name flex-item"></h3>
                <h4 id="restaurant-cuisine" class="cuisine flex-item"></h4>
                <address id="restaurant-address" class="address flex-item"></address>
                <div class="opening-times flex-item">
                        <h4>Opening times:</h4>

                        <div id="restaurant-hours"></div>
                </div><!-- /.flex-item-->
        </div><!-- /.flex-container-->

        <!-- Beginning restaurant location -->
        <aside id="map-container" class="flex-item">
          <div id="map" class="restaurant-map"></div>
        </aside>
        <!-- End restaurant location -->
      </section>
      <!-- End restaurant info -->
```

I have removed the `table` tag to make it easier to style the opening times. Because of this, I have changed the `td` and `tr` tags to `div` tags with flex classes in `restaurant_info.js`.

```
fillRestaurantHoursHTML = (operatingHours = self.restaurant.operating_hours) => {
  const hours = document.getElementById('restaurant-hours');
  for (let key in operatingHours) {
    const row = document.createElement('div');
    row.className = 'flex-container';

    const day = document.createElement('div');
    day.innerHTML = key;
    day.className = 'weekdays flex-item-1';
    row.appendChild(day);

    const time = document.createElement('div');
    time.innerHTML = operatingHours[key];
    time.className = 'opening-hours flex-item-2';
    row.appendChild(time);

    hours.appendChild(row);
  }
}
```

Finally, let's add the styling.

```
#restaurant-img-2 {
  display: none; /* this image is needed for large screens */
}

.restaurant-info {
  background-color: #fdfdfd;
  border-top: 1px solid #dcdcdc;

}

.name {
  padding: 0.85em 0;
}

.opening-times {
  padding: 1em 1.5em;
}

.cuisine {
  color: #699;
  line-height: 1.5em;
  padding-bottom: 0.5em;
}

.address {
  border-bottom: 1px solid #dcdcdc;
  font-size: 0.85em;
  padding-bottom: 1em;
}

.opening-times {
  color: #999;
}

.opening-times h4,
.weekdays,
.opening-hours {
  font-size: 0.75em;
  padding: 0.5em;
}

.weekdays {
  width: 45%;
  text-align: right;
}

.opening-hours {
  width: 55%;
  text-align: left;
}
```

Here we have it, the restaurant page is ready to roll!

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_300/v1531822280/restaurant_reviews_7_wmxewv.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_300/v1531822280/restaurant_reviews_8_av6fmm.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_300/v1531822280/restaurant_reviews_9_ws4vvi.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,h_300/v1531822280/restaurant_reviews_10_wpyvf3.png)
***

## Responsive layout

The layout needs to adjust to different screen sizes.

### Extra small mobile screens

I have made one small `font-size` adjustment to screens whose width is smaller than 310px.

```
@media screen and (max-width: 310px) {
  body {
    font-size: 14px;
  }
}
```

### Small mobile screens

The basic styling is made for small mobile screens, so it's ready to go!

### Medium mobile screens

Mobile screen widths larger than 374px (but smaller than 440px) have some style changes.

```
@media screen and (min-width: 374px) {
  /* Restaurant listings (homepage) */
  .listing-area {
    font-size: 1.1em;
    padding-bottom: 0.3em;
  }

  .listing-address {
    font-size: 0.8em;
    display: initial; /* Show the address on larger mobile screens */
  }

  .listing-rating {
    padding: 0.5em 0;
  }

  .listing-reviews {
    padding-bottom: 0.75em;
  }

  /* Restaurant info (reviews page) */
  .opening-hours {
    width: 38%;
  }
}
```

### Large mobile screens and small tablets

Mobile screen and tablet widths larger than 440px have a larger font size, bigger header text and some other style changes.

```
@media screen and (min-width: 440px) {
  /* Global styles */
    body {
    font-size: 18px;
  }

  /* Header */
  .main-nav {
     height: 62px;
  }

  .brand {
    font-size: 1.2em;
     margin-top: 12px;
  }

  .filter-options {
    padding: 1.5em 4em;
  }

  /* Restaurant listing (homepage) */
   .listing-rating {
    padding: 0.8em 0 0.5em;
  }

  .listing-reviews {
    font-size: 0.9em;
  }
}
```

### Medium tablets

Tablet widths larger than 500px have some small style adjustments.

```
@media screen and (min-width: 500px) {
  /* Header */
  .filter-options {
    padding: 2em 6em;
  }

  /* Restaurant reviews (reviews page) */
  .reviews-name,
  .reviews-date {
    padding: 0.75em 1.25em;
    font-size: 0.9em;
  }

  /* Restaurant info (reviews page) */
   .opening-hours {
      width: 33%;
   }
}
```

In widths larger than 600px there are changes in layout. The listings are displayed side by side and styled similar to small mobile screens.

```
@media screen and (min-width: 600px) {
  /* Restaurant listings (homepage) */
  .restaurant-selection {
    margin: 1.5em 0.4em 0.4em;
  }

  .restaurant-listing {
    width: calc((100% - 10px) / 2);
    margin-right: 10px;
  }

  .restaurant-listing:nth-of-type(2n) {
    margin-right: 0;
  }

  .listing-name,
  .listing-cuisine {
    font-size: 0.75em;
  }

  .listing-area {
    color: #699;
    font-size: 0.9em;
    padding-top: 0.85em;
  }

  .listing-address {
    display: none;
  }

  .listing-rating {
    padding: 0 0 0.5em;
    color: #f96;
  }

  /* Restaurant info (reviews page) */
  .opening-hours {
    width: 26%;
  }
}
```

### Large tablets and smaller computer screens

For widths larger than 680px the map and filter options are displayed side by side.

```
@media screen and (min-width: 680px) {

  .main-map {
    width: calc((100% / 5) * 3);
    border-bottom: 3px solid  #fdfdfd;
  }

  .filter-options {
   width: calc((100% / 5) * 2);
   padding: 1em 1em;
  }

   /* Restaurant listings (homepage) */
  .listing-name,
  .listing-cuisine {
    font-size: 0.85em;
  }

  .listing-area {
    font-size: 1em;
    padding-bottom: 0;
  }

  .listing-rating {
    padding: 0.5em 0;
  }

  .listing-reviews {
    padding-bottom: 0.75em;
  }

  /* Restaurant info (reviews page) */
  .opening-hours {
    width: 23%;
  }
}
```

For widths larger than 780px the restaurant page layout changes to two columns.

```
@media screen and (min-width: 780px) {
  /* Restaurant reviews (reviews page) */
  #restaurant-img {
    display: none;
  }

  #restaurant-img-2 {
     display: initial;
  }

  .reviews {
    order: 2; /* Change the order of sections */
    width: calc((100% / 5) * 3);
    background-color:  #fdfdfd;
    padding: 0 1.5em 1em;
  }

  .reviews-title {
    display: initial;
    line-height: 3em;
    color: #f96;
  }

  /* Restaurant info (reviews page) */
  .restaurant-info {
    order: 1; /* Change the order of sections */
    width: calc((100% / 5) * 2);
    background-color: #ebebeb;
    border-top: none;
  }

  .name {
    color: #f96;
  }

  .opening-hours {
    width: 55%;
  }

  .restaurant-map {
    margin: 7%;
    border: 2px solid  #fdfdfd;
    -webkit-box-shadow: 0 4px 6px 0 rgba(0, 0, 0, 0.3);
        box-shadow: 0 4px 6px 0 rgba(0, 0, 0, 0.3);
  }
}
```

There is also a small adjustment for `opening-hours` on screens larger than 880px. 
!NOTE: maybe these are better with fixed widths.

```
@media screen and (min-width: 880px) {
  /* Restaurant info (reviews page) */
  .opening-hours {
    width: 50%;
  }
}
```

### Medium to large computer screens
TODO

***

## Images

The image size changes depending on the screen size and loading large images for small screen will slow down loading time. We can serve different size images with the [srcset attribute](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images).

For this website, we need three sizes of the same image: 400px, 800px and 1600px. The app will serve the images based on viewport width and pixel density.

To speed up the process, you can use javaScript task runners to do this very quickly. 

I will use Grunt to optimise the images. To do this [Grunt](https://gruntjs.com/getting-started) must be installed globally. [imageMagic](https://www.imagemagick.org/script/index.php) or [graphicsMagic](http://www.graphicsmagick.org/) should also be installed.

### A) Preparing a new grunt project

* Add a new folder to the project root directory called `img_src` and move the images there
* Add a new file to the project root directory called `gruntfile.js`
* Open the project root folder on the command line terminal, run `npm init` and follow the instructions to set up a `package.json` file
* Run `npm install grunt --save-dev` to install Grunt

### B) Processing images

* Run `npm install grunt-responsive-images --save-dev` to install [grunt-responsive-images](https://www.npmjs.com/package/grunt-responsive-images)
* Open the `gruntfile.js` and add this code:

```
module.exports = function (grunt) {

  grunt.initConfig({
    responsive_images: {
      dev: {
        options: {
          engine: 'im',
          sizes: [{
            /* Change these */
            width: 1600,
            suffix: '_xlg',
            quality: 100
          },{
            width: 800,
            suffix: '_lg',
            quality: 100
          },{
            width: 400,
            suffix: '_md',
            quality: 85
          }]
        },
        files: [{
          expand: true,
          src: ['*.{gif,jpg,png}'],
          cwd: 'img_src/',
          dest: 'img/'
        }]
      }
    },

  });

  grunt.loadNpmTasks('grunt-responsive-images');

};
```

* Run `grunt responsive_images` to process the images

Now you should have three sizes of each image in your `img` folder ie. 1-400_md.jpg, 1-800_lg.jpg and 1-1600_xlg.jpg.

### C) Adding `srcset` to HTML

The image size requirements are very different on the home page than the restaurant page. To use the appropriate image size, we should add two image properties to restaurant objects in `restaurants.json`. 

Let's replace the `photograph` property with `listing-img` and `reviews-img`. We also need to add two `srcset` properties respectively. 

**Images on homepage**

* On screens smaller than 500px, the listing image covers about 40% of the screen width 
* For screens up to 810px, the image covers bit less than 50%
* For screen between 810px and 1100px, the image covers around 30%

For normal pixel ratio, the 400px image is appropriate, but for higher ratios, we can serve the 800px image.

**Images on restaurant page**

* On screens smaller than 800px, the restaurant image covers 100% of the screen width 
* For screen between 810px and 1100px, the image covers around 40%

For normal pixel ratio, the 800px image is appropriate, but for higher ratios, we can serve the 1600px image.

Based on these calculations, let's add the properties to all the restaurant objects.

```
"restaurants": [{
    ...
    "listing_img": "1-400_md.jpg",
    "reviews_img": "1-800_lg.jpg",
    "listing_img_srcset": "1-800_lg.jpg x2",
    "reviews_img_srcset": "1-1600_xlg.jpg x2",
    ...
},
```
Once these have been changed, we need to change the `imageUrlForRestaurant` function in `dbhelper.js`.

```
  static imageUrlForListing(restaurant) {
    return (`/img/${restaurant.listing_img}`);
  }

  static imageUrlForReviews(restaurant) {
    return (`/img/${restaurant.reviews_img}`);
  }

  static imageUrlForListingSrcset(restaurant) {
    return (`/img/${restaurant.listing_img_srcset}`);
  }

  static imageUrlForReviewsSrcset(restaurant) {
    return (`/img/${restaurant.reviews_img_srcset}`);
  }
```

Finally, we need to adjust `createRestaurantHTML` function in `main.js`...

```
  const image = document.createElement('img');
  image.className = 'listing-img flex-item-3';
  image.srcset = DBHelper.imageUrlForListingSrcset(restaurant);
  image.src = DBHelper.imageUrlForListing(restaurant);
  image.alt = restaurant.alt;
  restaurantLink.append(image);
```

...and `fillRestaurantHTML` function in `restaurant_info.js`. 

Here we can use the Listing image size for the second image as it will never be larger than 400px.

```
  const image = document.getElementById('restaurant-img');
  image.srcset = DBHelper.imageUrlForReviewsSrcset(restaurant);
  image.src = DBHelper.imageUrlForReviews(restaurant);
  image.alt = restaurant.alt;

  const secondImage = document.getElementById('restaurant-img-2');
  secondImage.srcset = DBHelper.imageUrlForListingSrcset(restaurant);
  secondImage.src = DBHelper.imageUrlForListing(restaurant);
  secondImage.alt = restaurant.alt;
```

Now the right size images will be served based on the image size on the page and devise pixel density.

## Accessibility features

To check what accessibility features are required, open to Chrome Developer tools and go to Audits.

Choose Accessibility and see what suggestions you will get. My audit highlighted these accessibility issues:

A) Image elements do not have `[alt]` attributes
B) `<frame>` or `<iframe>` elements do not have a title
C) Form elements do not have associated titles
D) Background and foreground colors do not have sufficient contrast

### A) Alt attributes

Go to `restaurant.json` and add a new `alt` property to each restaurant object and describe the image.

```
"restaurants": [{
    ...
    "alt": "People dining at Mission Chinese Food restaurant",
    ...
```
Now that all the restaurant objects have a descriptive `alt` attribute, it needs to be added to the HTML.

Go to `main.js` and add the alt property to the image in `createRestaurantHTML` function.

```
  const image = document.createElement('img');
  image.className = 'listing-img flex-item-3';
  image.alt = restaurant.alt;
  image.src = DBHelper.imageUrlForRestaurant(restaurant);
  restaurantLink.append(image);
```

Next, go to `restaurant_info.js` and do the same for the two images in `fillRestaurantHTML` function 

```
  const image = document.getElementById('restaurant-img');
  image.src = DBHelper.imageUrlForRestaurant(restaurant);
  image.alt = restaurant.alt;

  const secondImage = document.getElementById('restaurant-img-2');
  secondImage.src = DBHelper.imageUrlForRestaurant(restaurant);
  secondImage.alt = restaurant.alt;
```

### B) iFrame Title

For both of the the maps, I have added an `area-role` to clarify the purpose of the element.

```
<aside id="map-container" class="flex-item" area-role="local map">
```

### C) Form element titles

`Select` elements already have a `name` property and `option` has a `value` property. Not sure if a title is needed?

### D) Background and foreground colors

I'm leaving this as it is. I don't see the need to use more contrast in the colour scheme.

After these changes, my Audit results for both pages are 89%. Which is good.

***


***

## Tabindex

The [https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex](Tabindex) global attribute indicates if its element can be focused, and if/where it participates in sequential keyboard navigation.

Let's add `tabindex` to three elements in the `index.html`.

```
<header tabindex="0"></header>
<aside tabindex="1"></aside>
<main id="maincontent" tabindex="2"></main>
```

And also three in `restaurant.html`.

```
<header tabindex="0"></header>
<ul id="breadcrumbs" tabindex="1"></aside>
<main id="maincontent"  tabindex="2"></main>
```

## Service Worker

A [service worker](https://developers.google.com/web/fundamentals/primers/service-workers/) is a script that your browser runs in the background, separate from a web page, opening the door to features that don't need a web page or user interaction. The service worker allows you to support offline experiences, giving developers complete control over the experience.

Service workers make extensive use of [promises](https://developers.google.com/web/fundamentals/primers/promises).

Currently, service workers are supported by Chrome, Firefox and Opera. Microsoft Edge.

During development you'll be able to use service worker through localhost, but to deploy it on a site you'll need to have HTTPS setup on your server (GitHub Pages are served over HTTPS). 

If you want to add HTTPS to your server then you'll need to get a TLS certificate and set it up for your server. This varies depending on your setup, so check your server's documentation and be sure to check out [Mozilla's SSL config generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/) for best practices.

### A) Register A service worker

Making sure that your users have the best first-visit experience should be a top priority. [Delaying service worker registration](https://developers.google.com/web/fundamentals/primers/service-workers/registration) until after the page has loaded during the initial visit can help ensure that. You'll still get all the benefits of having a service worker for your repeat visits.

First, let's create the `sw.js` file and place it in our root folder.

To register the file, add this code to `dbhelper.js`.

```
if ('serviceWorker' in navigator) {
  window.addEventListener('load', function() {
    navigator.serviceWorker.register('/sw.js').then(function(registration) {
      // Registration was successful
      console.log('ServiceWorker registration successful with scope: ', registration.scope);
    }, function(err) {
      // registration failed :(
      console.log('ServiceWorker registration failed: ', err);
    });
  });
}
```

Next, check that a service worker is enabled by going to [chrome://inspect/#service-workers](chrome://inspect/#service-workers) and looking for your site.

### B) Install a Service Worker

Now that the service worker is registered we can install it.

Go to `sw.js` and define which resources should be cached and add a callback for the install event.

For the images, I have decided to cache all the images, but this probably isn't the best practice as it takes a lot of memory. 

```
let rrCache = 'restaurant-reviews-cache';

let urlsToCache = [
        '/',
	'/restaurant.html',
	'/css/styles.css',
	'/data/restaurants.json',
	'/img/1-400_md.jpg',
	'/img/2-400_md.jpg',
	'/img/3-400_md.jpg',
	'/img/4-400_md.jpg',
	'/img/5-400_md.jpg',
	'/img/6-400_md.jpg',
	'/img/7-400_md.jpg',
	'/img/8-400_md.jpg',
	'/img/9-400_md.jpg',
	'/img/10-400_md.jpg',
	'/img/1-800_lg.jpg',
	'/img/2-800_lg.jpg',
	'/img/3-800_lg.jpg',
	'/img/4-800_lg.jpg',
	'/img/5-800_lg.jpg',
	'/img/6-800_lg.jpg',
	'/img/7-800_lg.jpg',
	'/img/8-800_lg.jpg',
	'/img/9-800_lg.jpg',
	'/img/10-800_lg.jpg',
	'/img/1-1600_xlg.jpg',
	'/img/2-1600_xlg.jpg',
	'/img/3-1600_xlg.jpg',
	'/img/4-1600_xlg.jpg',
	'/img/5-1600_xlg.jpg',
	'/img/6-1600_xlg.jpg',
	'/img/7-1600_xlg.jpg',
	'/img/8-1600_xlg.jpg',
	'/img/9-1600_xlg.jpg',
	'/img/10-1600_xlg.jpg',
	'/js/main.js',
	'/js/restaurant_info.js',
	'/js/dbhelper.js'
];

self.addEventListener('install', function(event) {
  // Perform install steps
  event.waitUntil(
    caches.open(rrCache)
      .then(function(cache) {
        console.log('Opened cache');
        return cache.addAll(urlsToCache);
      })
  );
});
```

The `event.waitUntil()` method takes a promise and uses it to know how long installation takes, and whether it succeeded or not.

### C) Cache and return requests

After a service worker is installed and the user navigates to a different page or refreshes, we need to tell the service worker to begin receiving fetch events.

```
self.addEventListener('fetch', function(event) {
  event.respondWith(
    caches.match(event.request)
      .then(function(response) {
        // Cache hit - return response
        if (response) {
          return response;
        }
        return fetch(event.request);
      }
    )
  );
});
```

This method looks at the request and finds any cached results from any of the caches your service worker created.

### D) Update a service worker

There will be a point in time where your service worker will need updating. You can do this with the `activate` callback.

```
self.addEventListener('activate', function (event) {
  event.waitUntil (
    cache.keys().then(function (cacheNames) {
      return Promise.all(
	 cacheNames.filter(function (cacheName) {
	   return cacheName.startsWith('restaurant-') && cacheName != rrCache;
	   }).map(function(cacheName) {
	     return cache.delete(cacheName);
	   })
	 );
      })
   );
});
```

Now, go back to developer tools, refresh the page and check no errors are shown in **Console**.

To see the cached files, go to **Network** tab and open **Cache storage*.

## Remove Unused Node Modules

Now that I've done everything I wanted to do with NPM and Grunt, I can remove the node modules via the command line terminal with `rm -rf node_modules/`. If I want to reinstall them later, I can run `npm install` from the project root folder.

## Code Validation

### HTLM

* Use [Markup Validator](https://validator.w3.org/#validate_by_input) to check HTML
* Use [Doiuse...?](http://doiuse.herokuapp.com/) to check HTML compatibility with older browsers
* Use [HTML Beautifier](https://www.cleancss.com/html-beautify/) for layout consistency

### CSS

* Use [CSS Validator](http://jigsaw.w3.org/css-validator/validator) to parse through the code and spot any errors
* Use [Doiuse...?](http://doiuse.herokuapp.com/) to check CSS compatibility with older browsers
* Use [Autoprefixer](https://autoprefixer.github.io/) to add the necessary browser prefixes

### JavaScript

* Use [JavaScript Beautifier](https://www.danstools.com/javascript-beautify/?_ga=2.180247841.443258346.1522261839-152738041.1521654803) to check javaScript



*****
## Links

- [Google Maps API Tutorial](https://developers.google.com/maps/documentation/javascript/tutorial)
- [Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Responsive Web Design Basics](https://developers.google.com/web/fundamentals/design-and-ux/responsive/)
- [The building blocks of responsive design](https://developer.mozilla.org/en-US/Apps/Progressive/Responsive/responsive_design_building_blocks)
- [Progressive Web Apps - MDN](https://developer.mozilla.org/en-US/Apps/Progressive)
- [Progressive Web Apps - Google](https://developers.google.com/web/progressive-web-apps/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse/)
- [Progressive App Builder](https://www.pwabuilder.com/)
- [Firefox Developer Tools](https://developer.mozilla.org/en-US/docs/Tools/Responsive_Design_Mode)
- [Responsive Images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [The Service Worker Life Cycle](https://developers.google.com/web/fundamentals/primers/service-workers/lifecycle)