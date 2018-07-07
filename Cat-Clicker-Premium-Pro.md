## `index.html`

Create the basic structure for the index page.

```
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>Cat Clicker Premium Pro</title>
	<link rel="stylesheet" href="css/premium-pro.css">
</head>

<body>
    <ul class="cat-list"></ul>
	<div class="cats">
		<img id="cat-img"  src="" alt="image of a cat">
		<h5 class="cat-name"></h5>
		<span class="click-count"></span>
	</div>

	<script src="js/premium-pro.js"></script>
</body>
</html>
```

***

## `premium-pro.js`

### Model, Views and Octopus

1. Create a **model** object

2. Add an array method for `cats` that has five objects, one for each cat.

3. Add a `currentCat` property with an initial value of `null` (this value will change, depending on which cat is clicked).

```
var model = {
        // property for the clicked cat
        currentCat = null,
	// array method for cats
	cats: [
	// cat objects with properties
		{
			name: 'cat1',
			imgSrc: 'img/cat1.jpg',
			clickCount: 0		
		},
		{
			name: 'cat2',
			imgSrc: 'img/cat2.jpg',
			clickCount: 0		
		},
		{
			name: 'cat3',
			imgSrc: 'img/cat3.jpg',
			clickCount: 0		
		},
		{
			name: 'cat4',
			imgSrc: 'img/cat4.jpg',
			clickCount: 0		
		},
		{
			name: 'cat5',
			imgSrc: 'img/cat5.jpg',
			clickCount: 0		
		},
	]
};
```

4. Create two **view** objects, one for the `cat-list`, the other for the `cats` (see index.html). 

5. Add an `init` and `render` methods for both.

```
var catsView = {
	init: function() {
	},
	render: function() {
	}
};


var catListView = {
	init: function() {
	},
	render: function() {
	}
};
```

6. Create a **octopus** object that mediates between the model and the views.

7. Add an `init` method that tells what to show when the page loads.

8. Run it by calling the `octopus.init()` method.


```
var octopus = {
	init: function() {
	}
};

// make it go!
octopus.init();
```

At the moment nothing is showing, as nothing has been added to the methods. 

***

### Cat List View

Let's start with rendering the list of cat names onto the page. 

1. Tell the `octopus` to initialize the `catListView.init` function.

2. Fetch the `cats` array form the model object.

```
var octopus = {
	init: function() {
            // initialize the view
            catListView.init();
	},

    getCats: function() {
        return model.cats;
    }
};

```

3. Store the `cat-list` element in `catListView.catListItem`.

4. Tell the `catListView.init` method to initialize the `catListView.render` function.

```
var catListView = {
	init: function() {
	    // store the DOM element for easy access later
            this.catListItem = document.querySelector('.cat-list');

            // render this view (update the DOM elements with the right values)
            this.render();
	},
```

5. Tell the `catListView.render` method to get the `cats` array.

6. Loop over the `cats` array, get the cats names and show them as a list

```
var catListView = {
    	render: function() {
	    // get the cats array from the octopus
	    var cats = octopus.getCats();

            // loop over the cats
            for (var i = 0; i < cats.length; i++) {
                // variable for the current cat
                var cat = cats[i];

                // make a new cat list item and set its text
                var item = document.createElement('li');
                item.textContent = cat.name;

                // add the item to the list
                this.catListItem.appendChild(item);
        };
}
```





 

***

## `premium-pro.css`

### basic styles

```
body {
	margin: 0;
	padding: 0;
	text-align: center;
	font-family: verdana, sans-serif;
	font-size: 18px;
	color: olive;
}
```

### Cat List View

```
.cat-list {
	margin: 0;
	padding: 0;
	list-style: none;
	margin-bottom: 10px;
	text-transform: uppercase;
}

.cat-list li {
	display: inline-block;
	padding: 1em;
}
```

Let's style the `cat-list` class

