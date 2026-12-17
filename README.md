
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Marvel Mart | Online Shopping</title>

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

header {
    background: #131921;
    color: white;
    padding: 16px 5%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    color: #ff3333;
    font-size: 27px;
    font-weight: bold;
}

.search {
    padding: 11px;
    width: 40%;
    border: none;
    border-radius: 5px;
    outline: none;
}

.cart-btn {
    background: #ffcc00;
    border: none;
    padding: 11px 18px;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
}

nav {
    background: #232f3e;
    padding: 14px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 18px;
}

.hero {
    background: linear-gradient(120deg,#150000,#8b0000,#171717);
    color: white;
    text-align: center;
    padding: 65px 15px;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
}

.section-title {
    padding: 25px 5% 10px;
}

.products {
    padding: 20px 5%;
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
    gap: 22px;
}

.card {
    background: white;
    border-radius: 10px;
    text-align: center;
    padding: 15px;
    box-shadow: 0 2px 8px #0002;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: contain;
}

.card h3 {
    margin: 12px;
}

.price {
    color: #138000;
    font-size: 20px;
    font-weight: bold;
    margin: 10px;
}

.card button {
    background: #2874f0;
    color: white;
    border: none;
    padding: 11px;
    width: 100%;
    border-radius: 5px;
    cursor: pointer;
    margin-top: 7px;
}

.card button:hover {
    background: #174ea6;
}

.cart {
    background: white;
    margin: 25px 5%;
    padding: 20px;
    border-radius: 10px;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    padding: 12px 0;
    border-bottom: 1px solid #ddd;
    gap: 10px;
}

.remove {
    color: red;
    cursor: pointer;
    border: none;
    background: none;
}

.checkout {
    background: #fb641b;
    color: white;
    border: none;
    padding: 13px 25px;
    margin-top: 15px;
    border-radius: 5px;
    cursor: pointer;
}

footer {
    background: #131921;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 30px;
}

@media(max-width:600px) {
    header {
        justify-content: center;
    }
    .search {
        width: 100%;
    }
    .hero h1 {
        font-size: 30px;
    }
    nav a {
        margin: 0 7px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">MARVEL MART</div>

    <input class="search" type="text"
    id="search" placeholder="Search Marvel characters..."
    oninput="searchProducts()">

    <button class="cart-btn" onclick="showCart()">
        🛒 Cart (<span id="count">0</span>)
    </button>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#products">Characters</a>
    <a href="#cart">My Cart</a>
    <a href="#about">About</a>
</nav>

<section class="hero">
    <h1>WELCOME TO MARVEL MART</h1>
    <p>Explore Your Favourite Superheroes!</p>
    <p>Marvel Figures | Action Toys | Collectibles</p>
</section>

<h2 class="section-title" id="products">
    🔥 Featured Marvel Characters
</h2>

<div class="products" id="productList"></div>

<section class="cart" id="cart">
    <h2>🛒 Your Shopping Cart</h2>
    <div id="cartItems">Your cart is empty.</div>
    <h3 id="total">Total: ₹0</h3>
    <button class="checkout" onclick="placeOrder()">
        Place Order
    </button>
</section>

<section class="cart" id="about">
    <h2>About Marvel Mart</h2>
    <p>Your destination for Marvel-inspired collectibles,
    superhero figures and merchandise.</p>
</section>

<footer>
    <p>© 2026 Marvel Mart | Shopping Made Super!</p>
    <p>Fan-made demo shopping website</p>
</footer>

<script>

const products = [
    {
        id: 1,
        name: "Iron Man",
        price: 1499,
        image: "https://placehold.co/300x220/222/ff3333?text=IRON+MAN"
    },
    {
        id: 2,
        name: "Spider-Man",
        price: 999,
        image: "https://placehold.co/300x220/222/ff3333?text=SPIDER-MAN"
    },
    {
        id: 3,
        name: "Thor",
        price: 1299,
        image: "https://placehold.co/300x220/222/ffffff?text=THOR"
    },
    {
        id: 4,
        name: "Hulk",
        price: 1199,
        image: "https://placehold.co/300x220/222/00ff00?text=HULK"
    },
    {
        id: 5,
        name: "Captain America",
        price: 1099,
        image: "https://placehold.co/300x220/222/ffffff?text=CAPTAIN+AMERICA"
    },
    {
        id: 6,
        name: "Thanos",
        price: 1599,
        image: "https://placehold.co/300x220/222/aa66ff?text=THANOS"
    }
];

let cart = [];

function displayProducts(items) {
    const list = document.getElementById("productList");

    list.innerHTML = items.map(p => `
        <div class="card">
            <img src="${p.image}" alt="${p.name}">
            <h3>${p.name}</h3>
            <p class="price">₹${p.price}</p>
            <button onclick="addToCart(${p.id})">
                Add to Cart
            </button>
            <button onclick="buyNow(${p.id})">
                Buy Now
            </button>
        </div>
    `).join("");
}

function addToCart(id) {
    const product = products.find(p => p.id === id);
    const existing = cart.find(p => p.id === id);

    if(existing) {
        existing.quantity++;
    } else {
        cart.push({...product, quantity: 1});
    }

    updateCart();
}

function updateCart() {
    document.getElementById("count").innerText =
        cart.reduce((sum,p) => sum + p.quantity, 0);

    const items = document.getElementById("cartItems");

    if(cart.length === 0) {
        items.innerHTML = "Your cart is empty.";
    } else {
        items.innerHTML = cart.map(p => `
            <div class="cart-item">
                <span>${p.name} × ${p.quantity}</span>
                <span>₹${p.price * p.quantity}</span>
                <button class="remove"
                onclick="removeItem(${p.id})">Remove</button>
            </div>
        `).join("");
    }

    const total = cart.reduce(
        (sum,p) => sum + p.price*p.quantity,0
    );

    document.getElementById("total").innerText =
        "Total: ₹" + total;
}

function removeItem(id) {
    cart = cart.filter(p => p.id !== id);
    updateCart();
}

function showCart() {
    document.getElementById("cart").scrollIntoView({
        behavior: "smooth"
    });
}

function searchProducts() {
    const value = document.getElementById("search")
        .value.toLowerCase();

    const filtered = products.filter(p =>
        p.name.toLowerCase().includes(value)
    );

    displayProducts(filtered);
}

function buyNow(id) {
    cart = [];
    addToCart(id);
    showCart();
}

function placeOrder() {
    if(cart.length === 0) {
        alert("Please add products to your cart!");
        return;
    }

    const total = cart.reduce(
        (sum,p) => sum + p.price*p.quantity,0
    );

    alert("Order placed successfully! 🎉\nTotal: ₹" + total +
    "\nThis is a demo order confirmation.");

    cart = [];
    updateCart();
}

displayProducts(products);

</script>

</body>
</html>
