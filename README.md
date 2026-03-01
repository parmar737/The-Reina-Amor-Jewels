# The-Reina-Amor-Jewels
This is the new Branded Bracelet Shop.
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Reina Amor Jewels</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Poppins:wght@300;400;500&display=swap" rel="stylesheet">

<style>
body{
margin:0;
font-family:'Poppins',sans-serif;
background:#f8f5f0;
overflow-x:hidden;
}

header{
background:#000;
color:#C6A75E;
text-align:center;
padding:20px;
font-family:'Playfair Display',serif;
font-size:26px;
letter-spacing:2px;
}

.tagline{
color:#fff;
font-size:14px;
}

.hero{
background:#000;
color:#fff;
text-align:center;
padding:120px 20px;
animation:fadeIn 2s ease-in-out;
}

.hero h1{
color:#C6A75E;
font-size:50px;
margin:0;
}

.btn{
background:#C6A75E;
color:#000;
padding:12px 30px;
border-radius:30px;
text-decoration:none;
cursor:pointer;
display:inline-block;
margin-top:20px;
transition:0.3s;
}

.btn:hover{
transform:scale(1.1);
}

.section{
padding:60px 20px;
max-width:1200px;
margin:auto;
}

.product{
display:flex;
flex-wrap:wrap;
gap:40px;
align-items:center;
}

.product img{
width:100%;
max-width:400px;
border-radius:15px;
animation:slideUp 1.5s ease;
}

.details{
flex:1;
min-width:300px;
}

.price{
font-size:28px;
color:#C6A75E;
margin:15px 0;
}

.cart-box{
background:#fff;
padding:20px;
border-radius:15px;
box-shadow:0 5px 20px rgba(0,0,0,0.1);
margin-top:30px;
}

.footer{
background:#000;
color:#fff;
text-align:center;
padding:30px;
margin-top:50px;
}

@keyframes fadeIn{
from{opacity:0;}
to{opacity:1;}
}

@keyframes slideUp{
from{transform:translateY(50px);opacity:0;}
to{transform:translateY(0);opacity:1;}
}
</style>
</head>

<body>

<header>
The Reina Amor Jewels
<div class="tagline">Wear Your Royal Love</div>
</header>

<section class="hero">
<h1>Luxury Wooden Bracelet</h1>
<p>Feel Royal. Stay Elegant.</p>
<a href="#shop" class="btn">Shop Now</a>
</section>

<section class="section" id="shop">

<div class="product">

<div>
<img src="product1.png">
<img src="product2.png">
<img src="product3.png">
</div>

<div class="details">
<h2>Black Wooden Pearl Bracelet – Unisex</h2>
<div class="price">₹109</div>
<p>Premium handmade black wooden beads with Feng Shui lucky coin. Stretchable elastic fit. Free Size.</p>

<button class="btn" onclick="addToCart()">Add to Cart</button>

<div class="cart-box">
<h3>🛒 Your Cart</h3>
<p id="cart-item">No items added</p>
<p id="cart-total"></p>
<button class="btn" onclick="checkout()">Proceed to Payment</button>
</div>

</div>
</div>

</section>

<section class="section">
<h2>Contact</h2>
<p>Email: suresh7983p@gmail.com</p>
<p>WhatsApp: 7572962833</p>
<p>Halol, India</p>
</section>

<div class="footer">
© 2026 The Reina Amor Jewels | Designed by Nimesh Parmar
</div>

<script>
let quantity = 0;
let price = 109;

function addToCart(){
quantity++;
document.getElementById("cart-item").innerHTML =
"Black Wooden Bracelet × " + quantity;

document.getElementById("cart-total").innerHTML =
"Total: ₹" + (quantity * price);
}

function checkout(){
if(quantity == 0){
alert("Your cart is empty!");
}
else{
window.location.href = "https://rzp.io/l/YOUR_PAYMENT_LINK";
}
}
</script>

</body>
</html>
