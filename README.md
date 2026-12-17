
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
    padding: 18px 6%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    font-size: 28px;
    font-weight: bold;
    color: #ff3030;
}

.search {
    display: flex;
    flex: 1;
    max-width: 450px;
}

.search input {
    width: 100%;
    padding: 12px;
    border: none;
    outline: none;
}

.search button {
    padding: 12px 18px;
    background: #ffcc00;
    border: none;
    cursor: pointer;
}

.cart {
    font-size: 18px;
    font-weight: bold;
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
    font-size: 15px;
}

nav a:hover {
    color: #ffcc00;
}

/* HERO SECTION */

.hero {
    background: linear-gradient(120deg, #160000, #740000, #111);
    color: white;
    text-align: center;
    padding: 75px 20px;
}

.hero h1 {
    font-size: 48px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
    margin-bottom: 25px;
}

.hero button {
    padding: 14px 30px;
    background: #ff3030;
    border: none;
    color: white;
    font-size: 17px;
    cursor: pointer;
    border-radius: 5px;
}

/* PRODUCTS */

.section-title {
    text-align: center;
    margin: 35px 0 25px;
    font-size: 30px;
    color: #222;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 25px;
    padding: 20px 6%;
}

.product {
    background: white;
    text-align: center;
    padding: 18px;
    border-radius: 10px;
    box-shadow: 0 3px 12px rgba(0,0,0,0.1);
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-6px);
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
    color: #087c35;
    font-size: 21px;
    font-weight: bold;
    margin: 12px;
}

.product button {
    padding: 11px 16px;
    border: none;
    background: #ffcc00;
    cursor: pointer;
    border-radius: 5px;
    font-weight: bold;
    margin: 4px;
}

.product button:hover {
    background: #ff9900;
}

/* FOOTER */

footer {
    background: #131921;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 40px;
}

/* MOBILE */

@media(max-width:600px) {
    header {
        justify-content: center;
    }

    .hero h1 {
        font-size: 32px;
    }

    nav a {
        display: inline-block;
        margin: 8px;
    }
}
</style>
</head>

<body>

<!-- HEADER -->

<header>

    <div class="logo">MARVEL STORE</div>

    <div class="search">
        <input type="text" id="searchInput"
        placeholder="Search Marvel products...">
        <button onclick="searchProducts()">Search</button>
    </div>

    <div class="cart">
        🛒 Cart: <span id="cartCount">0</span>
    </div>

</header>

<!-- NAVIGATION -->

<nav>
    <a href="#">Home</a>
    <a href="#products">Products</a>
    <a href="#products">Avengers</a>
    <a href="#products">Figures</a>
    <a href="#footer">Contact</a>
</nav>

<!-- HERO -->

<section class="hero">

    <h1>WELCOME TO MARVEL STORE</h1>

    <p>Your Favourite Marvel Heroes, All in One Place!</p>

    <button onclick="document.getElementById('products').scrollIntoView()">
        Shop Now
    </button>

</section>

<!-- PRODUCTS -->

<h2 class="section-title" id="products">
    🔥 Marvel Best Sellers
</h2>

<div class="products">

    <div class="product">
        <img src="https://placehold.co/300x220/eeeeee/222222?text=Iron+Man"
        alt="Iron Man">
        <h3>Iron Man Figure</h3>
        <p class="price">₹1,499</p>
        <button onclick="addToCart('Iron Man Figure')">
            Add to Cart
        </button>
        <button onclick="orderNow('Iron Man Figure')">
            Order Now
        </button>
    </div>

    <div class="product">
        <img src="https://placehold.co/300x220/eeeeee/222222?text=Spider-Man"
        alt="Spider Man">
        <h3>Spider-Man Figure</h3>
        <p class="price">₹999</p>
        <button onclick="addToCart('Spider-Man Figure')">
            Add to Cart
        </button>
        <button onclick="orderNow('Spider-Man Figure')">
            Order Now
        </button>
    </div>

    <div class="product">
        <img src="https://placehold.co/300x220/eeeeee/222222?text=Thor"
        alt="Thor">
        <h3>Thor Hammer</h3>
        <p class="price">₹1,299</p>
        <button onclick="addToCart('Thor Hammer')">
            Add to Cart
        </button>
        <button onclick="orderNow('Thor Hammer')">
            Order Now
        </button>
    </div>

    <div class="product">
        <img src="https://placehold.co/300x220/eeeeee/222222?text=Captain+America"
        alt="Captain America">
        <h3>Captain America Shield</h3>
        <p class="price">₹1,799</p>
        <button onclick="addToCart('Captain America Shield')">
            Add to Cart
        </button>
        <button onclick="orderNow('Captain America Shield')">
            Order Now
        </button>
    </div>

    <div class="product">
        <img src="https://placehold.co/300x220/eeeeee/222222?text=Hulk"
        alt="Hulk">
        <h3>Hulk Figure</h3>
        <p class="price">₹1,099</p>
        <button onclick="addToCart('Hulk Figure')">
            Add to Cart
        </button>
        <button onclick="orderNow('Hulk Figure')">
            Order Now
        </button>
    </div>

    <div class="product">
        <img src="https://placehold.co/300x220/eeeeee/222222?text=Thanos"
        alt="Thanos">
        <h3>Thanos Figure</h3>
        <p class="price">₹1,599</p>
        <button onclick="addToCart('Thanos Figure')">
            Add to Cart
        </button>
        <button onclick="orderNow('Thanos Figure')">
            Order Now
        </button>
    </div>

</div>

<!-- FOOTER -->

<footer id="footer">
    <h2>MARVEL STORE</h2>
    <p>Marvel Collectibles | Figures | Accessories</p>
    <p>© 2026 Marvel Store. Demo Shopping Website.</p>
</footer>

<!-- JAVASCRIPT -->

<script>

let cart = 0;

function addToCart(product) {
    cart++;
    document.getElementById("cartCount").innerText = cart;
    alert(product + " added to your cart!");
}

function orderNow(product) {
    alert("You selected " + product +
    ". This is a demo website. No real order has been placed.");
}

function searchProducts() {

    let input = document.getElementById("searchInput")
    .value.toLowerCase();

    let products = document.querySelectorAll(".product");

    products.forEach(function(item) {

        let name = item.querySelector("h3")
        .innerText.toLowerCase();

        item.style.display =
        name.includes(input) ? "block" : "none";

    });

}

</script>

</body>
</html>
