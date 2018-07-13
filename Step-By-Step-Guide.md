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

## Style Guide





Let's start by adding some global styles.


## Flexbox

I'll be using [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox) to make the layout [responsive](https://developer.mozilla.org/de/docs/Web_Development/Mobile/Responsive_design).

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