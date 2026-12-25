
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AutoLegends | The Art of Motoring</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#f3efe6;color:#24221e;font-family:Georgia,serif}
header{background:#171916;color:#eee7d8;padding:22px 7%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:15px}
.logo{font-size:27px;letter-spacing:3px;color:#c5a46d}
.logo small{display:block;font-size:10px;letter-spacing:5px;color:#ddd}
nav a{color:#eee7d8;text-decoration:none;margin-left:20px;font-size:14px}
.hero{min-height:470px;background:linear-gradient(90deg,rgba(0,0,0,.8),rgba(0,0,0,.15)),url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=1800') center/cover;display:flex;align-items:center;padding:65px 9%;color:white}
.hero h1{font-size:clamp(38px,6vw,72px);max-width:650px;font-weight:normal}
.hero p{margin:22px 0;color:#e5ddcd;font-size:18px}
.btn{background:#b18b52;color:#fff;padding:14px 24px;border:0;cursor:pointer;font-family:inherit;font-size:15px;text-decoration:none;display:inline-block}
section{padding:65px 7%}
.heading{text-align:center;margin-bottom:35px}
.heading small{color:#a27c48;letter-spacing:4px}
.heading h2{font-size:36px;font-weight:normal;margin-top:10px}
.filters{display:flex;justify-content:center;flex-wrap:wrap;gap:12px;margin-bottom:30px}
input,select,textarea{padding:13px;border:1px solid #d5cbb9;background:#fff;font-family:inherit;min-width:150px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(245px,1fr));gap:25px}
.car{background:white;border:1px solid #e3dccf}
.car img{width:100%;height:195px;object-fit:cover}
.car-info{padding:20px}
.car-info small{color:#a17c49;letter-spacing:2px}
.car-info h3{font-size:22px;font-weight:normal;margin:9px 0}
.details{color:#777;font:13px Arial;margin:12px 0}
.price{font-size:21px;color:#98703e}
footer{background:#171916;color:#eee7d8;padding:45px 7%;text-align:center}
footer p{margin-top:12px;color:#b9b2a5}
#publish{background:#e8e0d1}
form{max-width:650px;margin:auto;display:grid;grid-template-columns:1fr 1fr;gap:13px}
form input,form select,form textarea{width:100%;min-width:0}
form textarea{grid-column:span 2}
form button{grid-column:span 2}
#message{text-align:center;margin-top:15px;color:#527044}
@media(max-width:600px){
 header{justify-content:center;text-align:center}
 nav a{margin:7px}
 form{grid-template-columns:1fr}
 form textarea,form button{grid-column:span 1}
}
</style>
</head>
<body>

<header>
<div class="logo">AUTOLEGENDS<small>THE ART OF MOTORING</small></div>
<nav>
<a href="#home">Home</a>
<a href="#cars">Cars</a>
<a href="#publish">Sell your car</a>
</nav>
</header>

<div class="hero" id="home">
<div>
<small style="letter-spacing:5px;color:#d4b27c">A WORLD OF AUTOMOTIVE EXCELLENCE</small>
<h1>Every Car Has a Story.</h1>
<p>Discover timeless classics and extraordinary modern cars.</p>
<a class="btn" href="#cars">Explore Collection</a>
</div>
</div>

<section id="cars">
<div class="heading">
<small>THE COLLECTION</small>
<h2>Discover Exceptional Cars</h2>
</div>

<div class="filters">
<input id="search" placeholder="Search make or model..." oninput="renderCars()">
<select id="type" onchange="renderCars()">
<option value="all">All automobiles</option>
<option value="Classic">Classic cars</option>
<option value="Modern">Modern cars</option>
</select>
<select id="sort" onchange="renderCars()">
<option value="default">Sort by</option>
<option value="low">Price: Low to High</option>
<option value="high">Price: High to Low</option>
</select>
</div>
<div class="grid" id="carGrid"></div>
</section>

<section id="publish">
<div class="heading">
<small>JOIN OUR COMMUNITY</small>
<h2>Sell Your Automobile</h2>
<p style="margin-top:12px">Give your automobile the showcase it deserves.</p>
</div>

<form id="carForm">
<input id="make" placeholder="Make (e.g. Mercedes-Benz)" required>
<input id="model" placeholder="Model (e.g. 280 SL)" required>
<input id="year" type="number" placeholder="Year" required>
<input id="price" type="number" placeholder="Price (EUR)" required>
<select id="category">
<option>Classic</option>
<option>Modern</option>
</select>
<input id="country" placeholder="Country" required>
<input id="photo" type="url" placeholder="Photo URL" style="grid-column:span 2">
<textarea id="description" placeholder="Tell us the story of your car..." rows="4"></textarea>
<button class="btn" type="submit">Publish Listing</button>
</form>
<p id="message"></p>
</section>

<footer>
<div class="logo">AUTOLEGENDS</div>
<p>The world is full of cars. We celebrate the exceptional ones.</p>
<p>© 2026 AutoLegends. All rights reserved.</p>
</footer>

<script>
const cars=[
{make:"Mercedes-Benz",model:"280 SL Pagoda",year:1968,price:85000,type:"Classic",country:"Germany",photo:"https://images.unsplash.com/photo-1563720223185-11003d516935?w=900"},
{make:"Ford",model:"Mustang Fastback",year:1967,price:72000,type:"Classic",country:"USA",photo:"https://images.unsplash.com/photo-1584345604476-8ec5e12e42dd?w=900"},
{make:"Porsche",model:"911 Carrera",year:2023,price:125000,type:"Modern",country:"Germany",photo:"https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=900"},
{make:"Jaguar",model:"E-Type",year:1965,price:110000,type:"Classic",country:"United Kingdom",photo:"https://images.unsplash.com/photo-1533473359331-0135ef1b58bf?w=900"},
{make:"Ferrari",model:"F8 Tributo",year:2022,price:265000,type:"Modern",country:"Italy",photo:"https://images.unsplash.com/photo-1592198084033-aade902d1aae?w=900"},
{make:"BMW",model:"M4 Competition",year:2024,price:98000,type:"Modern",country:"Germany",photo:"https://images.unsplash.com/photo-1555215695-3004980ad54e?w=900"}
];

function renderCars(){
let q=document.getElementById("search").value.toLowerCase();
let t=document.getElementById("type").value;
let s=document.getElementById("sort").value;
let list=cars.filter(c=>(c.make+" "+c.model).toLowerCase().includes(q)&&(t==="all"||c.type===t));
if(s==="low")list.sort((a,b)=>a.price-b.price);
if(s==="high")list.sort((a,b)=>b.price-a.price);
document.getElementById("carGrid").innerHTML=list.map(c=>`
<div class="car">
<img src="${safe(c.photo)}" alt="${safe(c.make)} ${safe(c.model)}">
<div class="car-info">
<small>${safe(c.type)} • ${c.year}</small>
<h3>${safe(c.make)} ${safe(c.model)}</h3>
<div class="details">${safe(c.country)} · ${c.year}</div>
<div class="price">€${c.price.toLocaleString("en-US")}</div>
</div></div>`).join("")||"<p>No cars found.</p>";
}
function safe(s){
return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
document.getElementById("carForm").addEventListener("submit",e=>{
e.preventDefault();
let c={
make:make.value,model:model.value,year:Number(year.value),
price:Number(price.value),type:category.value,
country:country.value,
photo:photo.value||"https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?w=900"
};
cars.unshift(c);
renderCars();
e.target.reset();
document.getElementById("message").textContent="Your demo listing has been added!";
document.getElementById("cars").scrollIntoView({behavior:"smooth"});
});
renderCars();
</script>
</body>
</html>
