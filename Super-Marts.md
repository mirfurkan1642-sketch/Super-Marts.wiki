
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SUPER MARTS | Online Shopping</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f5f7fb;color:#17233b}
header{background:#102b55;color:white;padding:18px;text-align:center}
header h1{margin:0;color:#ffd43b;font-size:27px}
header p{margin:7px 0 0;font-size:13px}
.search{padding:15px}
.search input{width:100%;padding:13px;border:1px solid #ddd;border-radius:9px;font-size:16px}
.hero{margin:0 15px;background:#153b72;color:white;padding:25px 18px;border-radius:14px}
.hero h2{margin:0 0 8px;color:#ffd43b}
.hero p{margin:0}
h2.section{margin:22px 15px 12px;font-size:20px}
.categories{display:flex;gap:9px;overflow-x:auto;padding:0 15px}
.categories button{border:0;background:#e4ebf7;padding:11px 15px;border-radius:20px;white-space:nowrap;color:#153b72;font-weight:bold}
.categories button.active{background:#153b72;color:white}
.products{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;padding:0 15px}
.product{background:white;border-radius:12px;padding:12px;box-shadow:0 2px 9px #0000000d}
.product .emoji{font-size:42px;text-align:center;background:#f1f4fa;padding:15px;border-radius:9px}
.product h3{font-size:15px;margin:10px 0 5px}
.price{font-weight:bold;color:#153b72}
.product button,.checkout{width:100%;border:0;background:#153b72;color:white;padding:11px;border-radius:8px;margin-top:9px;font-weight:bold}
.cart{margin:20px 15px;background:white;padding:15px;border-radius:12px}
.cart p{font-size:14px}
footer{background:#102b55;color:white;text-align:center;padding:22px;margin-top:25px;font-size:13px}
footer strong{color:#ffd43b}
</style>
</head>
<body>

<header>
  <h1>SUPER MARTS</h1>
  <p>Everything You Need, Delivered to Your Door!</p>
</header>

<div class="search">
  <input id="search" placeholder="Search products..." oninput="showProducts()">
</div>

<section class="hero">
  <h2>Welcome to SUPER MARTS!</h2>
  <p>Shop your favourite products from the comfort of your home.</p>
  <p>🚚 All India Delivery</p>
</section>

<h2 class="section">Shop Categories</h2>
<div class="categories" id="categories"></div>

<h2 class="section">Our Products</h2>
<div class="products" id="products"></div>

<section class="cart">
  <h2>🛒 Your Cart (<span id="count">0</span>)</h2>
  <div id="cartItems">Your cart is empty.</div>
  <h3>Total: ₹<span id="total">0</span></h3>
  <button class="checkout" onclick="orderNow()">Order on WhatsApp</button>
</section>

<footer>
  <strong>SUPER MARTS</strong>
  <p>Founder: Furqan Mir</p>
  <p>All India Delivery</p>
  <p>Contact us for product and delivery details.</p>
</footer>

<script>
const productsList = [
 {id:1,name:"Wireless Headphones",price:499,cat:"Electronics",emoji:"🎧"},
 {id:2,name:"Smart Watch",price:799,cat:"Electronics",emoji:"⌚"},
 {id:3,name:"Baseball Cap",price:199,cat:"Fashion",emoji:"🧢"},
 {id:4,name:"Casual T-Shirt",price:399,cat:"Fashion",emoji:"👕"},
 {id:5,name:"Shopping Bag",price:99,cat:"Daily Essentials",emoji:"🛍️"},
 {id:6,name:"Kitchen Bottle",price:149,cat:"Daily Essentials",emoji:"🧴"},
 {id:7,name:"Rice Pack",price:120,cat:"Grocery",emoji:"🍚"},
 {id:8,name:"Tea Pack",price:110,cat:"Grocery",emoji:"🍵"}
];

let selectedCategory = "All";
let cart = [];

function showCategories(){
 const cats=["All",...new Set(productsList.map(p=>p.cat))];
 document.getElementById("categories").innerHTML=cats.map(c=>
 `<button class="${selectedCategory===c?'active':''}" onclick="chooseCategory('${c}')">${c}</button>`
 ).join("");
}

function chooseCategory(c){
 selectedCategory=c;
 showCategories();
 showProducts();
}

function showProducts(){
 const term=document.getElementById("search").value.toLowerCase();
 const filtered=productsList.filter(p=>
 (selectedCategory==="All"||p.cat===selectedCategory)&&
 p.name.toLowerCase().includes(term)
 );
 document.getElementById("products").innerHTML=filtered.map(p=>`
 <div class="product">
   <div class="emoji">${p.emoji}</div>
   <h3>${p.name}</h3>
   <div class="price">₹${p.price}</div>
   <button onclick="addToCart(${p.id})">Add to Cart</button>
 </div>`).join("")||"No products found.";
}

function addToCart(id){
 const item=cart.find(p=>p.id===id);
 if(item)item.qty++;
 else cart.push({...productsList.find(p=>p.id===id),qty:1});
 showCart();
}

function showCart(){
 document.getElementById("count").textContent=
 cart.reduce((s,p)=>s+p.qty,0);
 document.getElementById("cartItems").innerHTML=
 cart.length?cart.map(p=>`
 <p>${p.name} × ${p.qty} — ₹${p.price*p.qty}
 <button onclick="removeItem(${p.id})">Remove</button></p>
 `).join(""):"Your cart is empty.";
 document.getElementById("total").textContent=
 cart.reduce((s,p)=>s+p.price*p.qty,0);
}

function removeItem(id){
 cart=cart.filter(p=>p.id!==id);
 showCart();
}

function orderNow(){
 if(!cart.length){alert("Your cart is empty!");return;}
 const phone="91XXXXXXXXXX";
 const lines=cart.map(p=>`${p.name} x ${p.qty} = Rs ${p.price*p.qty}`).join("\n");
 const total=cart.reduce((s,p)=>s+p.price*p.qty,0);
 const msg=`Hello SUPER MARTS! I want to place an order:\n${lines}\nTotal: Rs ${total}\nPlease share delivery details.`;
 if(phone.includes("X")){
   alert("Add your official WhatsApp business number in the website code first.");
   return;
 }
 window.open("https://wa.me/"+phone+"?text="+encodeURIComponent(msg),"_blank");
}

showCategories();
showProducts();
showCart();
</script>
</body>
</html>

