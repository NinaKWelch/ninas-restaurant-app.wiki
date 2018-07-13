## Project Set-up

1. Download or Clone [Google Maps branch of the project files](https://github.com/udacity/mws-restaurant-stage-1/tree/google-maps)

2. Add document type declaration and the necessary head tags for `index.html` and `restaurant.html`

3. Fix the link to [Normalize.css](https://necolas.github.io/normalize.css/)

```
<!DOCTYPE html>
<!-- Laguage for the page content -->
<html lang="en">

<head>
  <!-- Character encoding
       https://en.wikipedia.org/wiki/UTF-8 -->
  <meta charset="utf-8">

  <title>Restaurant Reviews</title>

  <!-- Control layout on mobile browsers
       https://developer.mozilla.org/en-US/docs/Mozilla/Mobile/Viewport_meta_tag -->
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <!-- TODO: Add Google Fonts -->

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
<!-- Link to the Google Maps API
     https://developers.google.com/maps/documentation/javascript/tutorial -->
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

[Normalize.css](https://necolas.github.io/normalize.css/) makes browsers render all elements more consistently and in line with modern standards. Link to the `normalize.css` file has ben added to the head of the document.

### Google Fonts

I have chosen [Roboto](https://fonts.google.com/specimen/Roboto) and [Open Sans](https://fonts.google.com/specimen/Open+Sans) as my fonts. I chose to import them to `styles.css`.

```
@import url('https://fonts.googleapis.com/css?family=Open+Sans');
```

### Global styles

To start with, I will add some global resets as well as [box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing) to the box model. 

```
/* Global Styles */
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
  background-color: #f2f3f4;
  font-family: 'Open Sans', sans-serif; /* Google fonts Open Sans, 300, 400, 600, 700 */
  font-size: 16px;
  color: #666;
}

img {
  width: 100%;
}
```

## Flexbox

I'll be using [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox) to make the layout [responsive](https://developer.mozilla.org/de/docs/Web_Development/Mobile/Responsive_design). 

```
/* Flexbox styles
        https://css-tricks.com/snippets/css/a-guide-to-flexbox */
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

Starting with the `index.html` page, let's add some flex classes. I have also adjusted some of the elements.

```
    <!-- Beginning header -->
    <header>
      <!-- Beginning nav -->
      <nav>
        <h1><a href="/">Restaurant Reviews</a></h1>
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
          <h3>Filter Results:</h3>

          <div class="filter-options flex-container">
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
      </div>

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
      <p>Copyright (c) 2017 <a href="/"><strong>Restaurant Reviews</strong></a> All Rights Reserved.</p>
    </footer>
    <!-- End footer -->
```

### Restaurant.html

Then the same for `restaurant.html`.

```
    <!-- Beginning header -->
    <header>
      <!-- Beginning nav -->
      <nav>
        <h1><a href="/">Restaurant Reviews</a></h1>
      </nav>
      <!-- End nav -->

      <!-- Beginning breadcrumb -->
        <ul id="breadcrumb" class="flex-container">
            <li><a href="/">Home</a></li>
        </ul>
        <!-- End breadcrumb -->
    </header>
    <!-- End header -->

    <!-- Beginning main -->
    <main id="maincontent" class="flex-container">
      <!-- Beginning restaurant -->
        <div class="flex-item">
            <div class="flex-container">
              <!-- Beginning restaurant location -->
              <section id="map-container" class="flex-item">
                <div id="map"></div>
              </section>
              <!-- End restaurant location -->

              <!-- Beginning restaurant info -->
              <section id="restaurant-container" class="flex-item">
                  <div class="flex-container">
                    <h3 id="restaurant-name" class="flex-item"></h2>
                    <img id="restaurant-img" class="flex-item">
                    <h5 id="restaurant-cuisine" class="flex-item"></h5>
                    <p id="restaurant-address" class="flex-item"></p>
                    <div class="flex-item">
                        <h4>Opening times:</h4>

                        <table id="restaurant-hours" class="flex-container"></table>
                    </div><!-- /.flex-item-->
                  </div><!-- /.flex-container-->
              </section>
              <!-- End restaurant info -->

            </div><!-- /.flex-container-->
        </div><!-- /.flex-item-->
      <!-- End restaurant -->

        <!-- Beginning reviews -->
        <section id="reviews-container" class="flex-item">
          <ul id="reviews-list" class="flex-container"></ul>
        </section>
        <!-- End reviews -->
        
    </main>
    <!-- End main -->

    <!-- Beginning footer -->
    <footer id="footer">
      <p>Copyright (c) 2017 <a href="/"><strong>Restaurant Reviews</strong></a> All Rights Reserved.</p>
    </footer>
    <!-- End footer -->
```

***


## Links

- [Google Maps API Tutorial](https://developers.google.com/maps/documentation/javascript/tutorial)
- [Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Responsive Web Design Basics](https://developers.google.com/web/fundamentals/design-and-ux/responsive/)
- [The building blocks of responsive design](https://developer.mozilla.org/en-US/Apps/Progressive/Responsive/responsive_design_building_blocks)
- [Progressive Web Apps - MDN](https://developer.mozilla.org/en-US/Apps/Progressive)
- [Progressive Web Apps - Google](https://developers.google.com/web/progressive-web-apps/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse/)
- [Progressive App Builder](https://www.pwabuilder.com/)