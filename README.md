
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Marvel Store</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f1f3f6;
}

/* HEADER */
header {
    background: #131921;
    color: white;
    padding: 18px 5%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #ed1d24;
}

.search {
    padding: 12px;
    width: 40%;
    border: none;
    border-radius: 5px;
}

.cart {
    font-size: 18px;
    cursor: pointer;
}

/* NAVIGATION */
nav {
    background: #232f3e;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 18px;
    font-weight: bold;
}

/* HERO */
.hero {
    background: linear-gradient(
        120deg, #111, #7b0000, #ed1d24
    );
    color: white;
    text-align: center;
    padding: 75px 20px;
}

.hero h1 {
    font-size: 45px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 19px;
    margin-bottom: 25px;
}

.hero button {
    background: #ffcc00;
    border: none;
    padding: 13px 30px;
    font-weight: bold;
    cursor: pointer;
    border-radius: 5px;
}

/* CATEGORY */
.categories {
    display: flex;
    justify-content: center;
    gap: 20px;
    padding: 25px;
    flex-wrap: wrap;
}

.categories button {
    padding: 12px 25px;
    border: none;
    background: #232f3e;
    color: white;
    border-radius: 20px;
    cursor: pointer;
}

/* PRODUCTS */
.heading {
    padding: 25px 5%;
    font-size: 27px;
}

.products {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 22px;
    padding: 10px 5% 40px;
}

.product {
    background: white;
    padding: 15px;
    text-align: center;
    border-radius: 8px;
    box-shadow: 0 2px 8px #ccc;
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-5px);
}

.product img {
    width: 100%;
    height: 220px;
    object-fit: contain;
}

.product h3 {
    margin: 12px 0;
}

.price {
    color: #087b28;
    font-size: 20px;
    font-weight: bold;
    margin: 10px;
}

.product button {
    padding: 11px;
    border: none;
    width: 100%;
    margin-top: 7px;
    cursor: pointer;
    border-radius: 5px;
    font-weight: bold;
}

.add {
    background: #ffcc00;
}

.buy {
    background: #ed1d24;
    color: white;
}

/* FOOTER */
footer {
    background: #131921;
    color: white;
    padding: 30px;
    text-align: center;
}

@media(max-width: 900px) {
    .products {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 500px) {
    .products {
        grid-template-columns: 1fr;
    }

    .search {
        width: 100%;
    }

    .hero h1 {
        font-size: 30px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">MARVEL STORE</div>

    <input class="search" id="search"
    type="text" placeholder="Search Marvel products..."
    oninput="searchProducts()">

    <div class="cart">
        🛒 Cart: <span id="count">0</span>
    </div>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#products">Products</a>
    <a href="#categories">Categories</a>
    <a href="#footer">Contact</a>
</nav>

<section class="hero">
    <h1>WELCOME TO MARVEL STORE</h1>
    <p>Discover Your Favourite Superheroes!</p>
    <button onclick="document.getElementById('products').scrollIntoView()">
        SHOP NOW
    </button>
</section>

<h2 class="heading" id="categories">Shop By Category</h2>

<div class="categories">
    <button onclick="filterProducts('all')">All</button>
    <button onclick="filterProducts('T-Shirt')">T-Shirts</button>
    <button onclick="filterProducts('Toy')">Toys</button>
    <button onclick="filterProducts('Action Figure')">Action Figures</button>
    <button onclick="filterProducts('Accessories')">Accessories</button>
</div>

<h2 class="heading" id="products">🔥 Trending Marvel Products</h2>

<div class="products" id="productList">

<div class="product" data-category="T-Shirt">
<img src="https://placehold.co/300x250/222/fff?text=Iron+Man+Tshirt">
<h3>Iron Man T-Shirt</h3>
<p>Premium Cotton T-Shirt</p>
<div class="price">₹499</div>
<button class="add" onclick="addCart('Iron Man T-Shirt')">Add to Cart</button>
<button class="buy" onclick="buyNow('Iron Man T-Shirt')">Buy Now</button>
</div>

<div class="product" data-category="T-Shirt">
<img src="https://placehold.co/300x250/222/fff?text=Spider-Man+Tshirt">
<h3>Spider-Man T-Shirt</h3>
<p>Marvel Printed T-Shirt</p>
<div class="price">₹599</div>
<button class="add" onclick="addCart('Spider-Man T-Shirt')">Add to Cart</button>
<button class="buy" onclick="buyNow('Spider-Man T-Shirt')">Buy Now</button>
</div>

<div class="product" data-category="Toy">
<img src="https://placehold.co/300x250/222/fff?text=Thor+Hammer">
<h3>Thor Hammer Toy</h3>
<p>Marvel Hammer Collection</p>
<div class="price">₹799</div>
<button class="add" onclick="addCart('Thor Hammer Toy')">Add to Cart</button>
<button class="buy" onclick="buyNow('Thor Hammer Toy')">Buy Now</button>
</div>

<div class="product" data-category="Action Figure">
<img src="https://placehold.co/300x250/222/fff?text=Captain+America">
<h3>Captain America Figure</h3>
<p>Collectible Action Figure</p>
<div class="price">₹999</div>
<button class="add" onclick="addCart('Captain America Figure')">Add to Cart</button>
<button class="buy" onclick="buyNow('Captain America Figure')">Buy Now</button>
</div>

<div class="product" data-category="Action Figure">
<img src="https://placehold.co/300x250/222/fff?text=Iron+Man+Figure">
<h3>Iron Man Figure</h3>
<p>Superhero Collectible</p>
<div class="price">₹899</div>
<button class="add" onclick="addCart('Iron Man Figure')">Add to Cart</button>
<button class="buy" onclick="buyNow('Iron Man Figure')">Buy Now</button>
</div>

<div class="product" data-category="Toy">
<img src="https://placehold.co/300x250/222/fff?text=Hulk+Toy">
<h3>Hulk Toy</h3>
<p>Marvel Hulk Collection</p>
<div class="price">₹699</div>
<button class="add" onclick="addCart('Hulk Toy')">Add to Cart</button>
<button class="buy" onclick="buyNow('Hulk Toy')">Buy Now</button>
</div>

<div class="product" data-category="Accessories">
<img src="https://placehold.co/300x250/222/fff?text=Avengers+Bag">
<h3>Avengers Backpack</h3>
<p>Marvel School Bag</p>
<div class="price">₹1,199</div>
<button class="add" onclick="addCart('Avengers Backpack')">Add to Cart</button>
<button class="buy" onclick="buyNow('Avengers Backpack')">Buy Now</button>
</div>

<div class="product" data-category="Accessories">
<img src="https://placehold.co/300x250/222/fff?text=Marvel+Watch">
<h3>Marvel Watch</h3>
<p>Superhero Design Watch</p>
<div class="price">₹899</div>
<button class="add" onclick="addCart('Marvel Watch')">Add to Cart</button>
<button class="buy" onclick="buyNow('Marvel Watch')">Buy Now</button>
</div>

</div>

<footer id="footer">
    <h2>MARVEL STORE</h2>
    <p>Your Favourite Superheroes, Your Favourite Collection!</p>
    <p>© 2026 Marvel Store | Demo Shopping Website</p>
</footer>

<script>
let cartCount = 0;

function addCart(product) {
    cartCount++;
    document.getElementById("count").innerText = cartCount;
    alert(product + " added to cart!");
}

function buyNow(product) {
    alert("You selected " + product +
    ". This is a demo website. No real payment is processed.");
}

function filterProducts(category) {
    document.querySelectorAll(".product").forEach(item => {
        item.style.display =
        category === "all" ||
        item.dataset.category === category
        ? "block" : "none";
    });
}

function searchProducts() {
    let search = document.getElementById("search").value.toLowerCase();

    document.querySelectorAll(".product").forEach(item => {
        item.style.display =
        item.innerText.toLowerCase().includes(search)
        ? "block" : "none";
    });
}
</script>

</body>
</html>
