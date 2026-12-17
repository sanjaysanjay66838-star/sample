
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Marvel Store | Online Shopping</title>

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
    background: #2874f0;
    color: white;
    padding: 15px 6%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    flex-wrap: wrap;
}

.logo {
    font-size: 28px;
    font-weight: bold;
}

.logo span {
    color: #ffe500;
}

.search {
    flex: 1;
    max-width: 500px;
    padding: 12px;
    border: none;
    border-radius: 5px;
    outline: none;
}

.cart {
    background: #ffdf00;
    color: black;
    padding: 11px 20px;
    border-radius: 5px;
    font-weight: bold;
}

/* NAVIGATION */
nav {
    background: white;
    padding: 15px;
    display: flex;
    justify-content: center;
    gap: 35px;
    flex-wrap: wrap;
    box-shadow: 0 2px 5px #ccc;
}

nav a {
    color: #222;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    color: #2874f0;
}

/* HERO BANNER */
.hero {
    margin: 18px;
    min-height: 280px;
    background:
    linear-gradient(90deg, #080b16, #192c55, #080b16);
    color: white;
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 35px;
    border-radius: 8px;
    overflow: hidden;
}

.hero h1 {
    font-size: 45px;
    color: #ff3131;
}

.hero p {
    margin: 15px 0;
    font-size: 18px;
}

.hero button {
    padding: 13px 25px;
    background: #ffdf00;
    border: none;
    font-weight: bold;
    cursor: pointer;
    border-radius: 5px;
}

.hero img {
    width: 270px;
    max-width: 40%;
    object-fit: contain;
}

/* SECTION */
.section {
    padding: 20px;
}

.section h2 {
    margin-bottom: 20px;
    color: #222;
}

/* PRODUCTS */
.products {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 18px;
}

.product {
    background: white;
    padding: 15px;
    text-align: center;
    border-radius: 7px;
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-7px);
    box-shadow: 0 5px 18px #bbb;
}

.product img {
    width: 100%;
    height: 190px;
    object-fit: contain;
    margin-bottom: 12px;
}

.product h3 {
    font-size: 17px;
    margin-bottom: 10px;
}

.price {
    color: green;
    font-size: 20px;
    font-weight: bold;
}

.old-price {
    color: gray;
    text-decoration: line-through;
    font-size: 14px;
}

.discount {
    color: green;
    font-size: 14px;
    margin: 7px;
}

.product button {
    background: #ff9f00;
    border: none;
    padding: 11px 20px;
    color: white;
    font-weight: bold;
    border-radius: 5px;
    cursor: pointer;
    margin-top: 10px;
}

.product button:hover {
    background: #fb641b;
}

/* FOOTER */
footer {
    background: #172337;
    color: white;
    text-align: center;
    padding: 30px;
    margin-top: 30px;
}

footer p {
    margin: 8px;
}

/* RESPONSIVE */
@media(max-width: 900px) {
    .products {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 550px) {
    header {
        justify-content: center;
    }

    .search {
        min-width: 100%;
    }

    .hero {
        flex-direction: column;
        text-align: center;
    }

    .hero h1 {
        font-size: 32px;
    }

    .products {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<!-- HEADER -->
<header>
    <div class="logo">MARVEL<span> STORE</span></div>

    <input class="search" type="text"
    placeholder="Search Marvel T-shirts, Toys, Accessories...">

    <div class="cart">🛒 Cart</div>
</header>

<!-- NAVIGATION -->
<nav>
    <a href="#all">All Products</a>
    <a href="#shirts">T-Shirts</a>
    <a href="#toys">Action Figures</a>
    <a href="#accessories">Accessories</a>
    <a href="#collectibles">Collectibles</a>
</nav>

<!-- HERO BANNER -->
<section class="hero">
    <div>
        <h1>MARVEL UNIVERSE</h1>
        <p>Enter the world of superheroes!</p>
        <p>Discover your favourite Marvel collection.</p>
        <button onclick="document.getElementById('all').scrollIntoView()">
            SHOP NOW
        </button>
    </div>

    <img src="https://images.unsplash.com/photo-1608889175123-8ee362201f81?w=500"
    alt="Superhero collectible">
</section>

<!-- T-SHIRTS -->
<section class="section" id="shirts">
    <h2>🔥 Marvel Superhero T-Shirts</h2>

    <div class="products">

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=IRON+MAN+TEE"
            alt="Iron Man T-shirt">
            <h3>Iron Man T-Shirt</h3>
            <p class="price">₹599</p>
            <p class="old-price">₹999</p>
            <p class="discount">40% OFF</p>
            <button onclick="addCart('Iron Man T-Shirt',599)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=THOR+TEE"
            alt="Thor T-shirt">
            <h3>Thor T-Shirt</h3>
            <p class="price">₹499</p>
            <p class="old-price">₹899</p>
            <p class="discount">44% OFF</p>
            <button onclick="addCart('Thor T-Shirt',499)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=SPIDERMAN+TEE"
            alt="Spider-Man T-shirt">
            <h3>Spider-Man T-Shirt</h3>
            <p class="price">₹549</p>
            <p class="old-price">₹899</p>
            <p class="discount">39% OFF</p>
            <button onclick="addCart('Spider-Man T-Shirt',549)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=HULK+TEE"
            alt="Hulk T-shirt">
            <h3>Hulk T-Shirt</h3>
            <p class="price">₹499</p>
            <p class="old-price">₹799</p>
            <p class="discount">37% OFF</p>
            <button onclick="addCart('Hulk T-Shirt',499)">Add to Cart</button>
        </div>

    </div>
</section>

<!-- TOYS -->
<section class="section" id="toys">
    <h2>⚡ Marvel Action Figures & Toys</h2>

    <div class="products">

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=IRON+MAN+FIGURE"
            alt="Iron Man action figure">
            <h3>Iron Man Action Figure</h3>
            <p class="price">₹1,299</p>
            <p class="old-price">₹1,799</p>
            <p class="discount">28% OFF</p>
            <button onclick="addCart('Iron Man Figure',1299)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=THOR+FIGURE"
            alt="Thor action figure">
            <h3>Thor Action Figure</h3>
            <p class="price">₹999</p>
            <p class="old-price">₹1,499</p>
            <p class="discount">33% OFF</p>
            <button onclick="addCart('Thor Figure',999)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=HULK+FIGURE"
            alt="Hulk action figure">
            <h3>Hulk Action Figure</h3>
            <p class="price">₹899</p>
            <p class="old-price">₹1,299</p>
            <p class="discount">30% OFF</p>
            <button onclick="addCart('Hulk Figure',899)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=CAPTAIN+AMERICA"
            alt="Captain America figure">
            <h3>Captain America Figure</h3>
            <p class="price">₹1,099</p>
            <p class="old-price">₹1,599</p>
            <p class="discount">31% OFF</p>
            <button onclick="addCart('Captain America Figure',1099)">Add to Cart</button>
        </div>

    </div>
</section>

<!-- ACCESSORIES -->
<section class="section" id="accessories">
    <h2>🛡️ Marvel Accessories & Toy Props</h2>

    <div class="products">

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=THOR+HAMMER"
            alt="Thor toy hammer">
            <h3>Thor Mjolnir Toy Hammer</h3>
            <p class="price">₹799</p>
            <p class="old-price">₹1,199</p>
            <p class="discount">33% OFF</p>
            <button onclick="addCart('Thor Toy Hammer',799)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=CAPTAIN+SHIELD"
            alt="Captain America toy shield">
            <h3>Captain America Toy Shield</h3>
            <p class="price">₹899</p>
            <p class="old-price">₹1,299</p>
            <p class="discount">30% OFF</p>
            <button onclick="addCart('Captain America Toy Shield',899)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=IRON+MAN+MASK"
            alt="Iron Man toy mask">
            <h3>Iron Man Toy Mask</h3>
            <p class="price">₹699</p>
            <p class="old-price">₹999</p>
            <p class="discount">30% OFF</p>
            <button onclick="addCart('Iron Man Toy Mask',699)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=SPIDERMAN+MASK"
            alt="Spider-Man toy mask">
            <h3>Spider-Man Toy Mask</h3>
            <p class="price">₹399</p>
            <p class="old-price">₹699</p>
            <p class="discount">42% OFF</p>
            <button onclick="addCart('Spider-Man Toy Mask',399)">Add to Cart</button>
        </div>

    </div>
</section>

<!-- COLLECTIBLES -->
<section class="section" id="collectibles">
    <h2>⭐ Marvel Collectibles</h2>

    <div class="products">

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=INFINITY+GAUNTLET"
            alt="Infinity Gauntlet collectible">
            <h3>Infinity Gauntlet Collectible</h3>
            <p class="price">₹1,499</p>
            <button onclick="addCart('Infinity Gauntlet',1499)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=AVENGERS+SET"
            alt="Avengers collectible set">
            <h3>Avengers Mini Figure Set</h3>
            <p class="price">₹1,899</p>
            <button onclick="addCart('Avengers Mini Figure Set',1899)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=SPIDERMAN+TOY"
            alt="Spider-Man collectible">
            <h3>Spider-Man Collectible</h3>
            <p class="price">₹799</p>
            <button onclick="addCart('Spider-Man Collectible',799)">Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://placehold.co/400x400/222/fff?text=AVENGERS+KEYCHAIN"
            alt="Avengers keychain">
            <h3>Avengers Keychain</h3>
            <p class="price">₹199</p>
            <button onclick="addCart('Avengers Keychain',199)">Add to Cart</button>
        </div>

    </div>
</section>

<!-- FOOTER -->
<footer>
    <h2>MARVEL STORE</h2>
    <p>Your Favourite Superheroes. Your Favourite Collection.</p>
    <p>© 2026 Marvel Store - Demo Shopping Website</p>
    <p>Made with HTML, CSS & JavaScript</p>
</footer>

<script>
let cart = [];

function addCart(name, price) {
    cart.push({name, price});

    document.querySelector(".cart").innerHTML =
    "🛒 Cart (" + cart.length + ")";

    alert(name + " added to cart!");
}
</script>

</body>
</html>
