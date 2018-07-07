## `index.html`

Lets, create the basic structure for the index page.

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

## `premiumpro.js`

1. Create a **model** object with `cats` array method, that has five objects, one for each cat.

2. Add a key property named `currentCat` with an initial value of `null` (this value will change, depending on which cat is clicked.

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

3. Create two **view** objects, one for the `cat-list`, the other for the `cats` (see index.html). 

4. add an `init` and `render` methods for both.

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

5. Create a **octopus** object that mediates between the model and view.

6. add an `init` method that tells what to show when the page loads.

7. Run it by calling the `octopus.init()` method.


```
var octopus = {
	init: function() {
	// set our current cat to the first one in the list
        model.currentCat = model.cats[0];

        // tell our views to initialize
        catListView.init();
        catsView.init();
	}

};

// make it go!
octopus.init();

```


## `premiumpro.css`

