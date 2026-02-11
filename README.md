<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Bikaner Sweets | बीकानेर मीठाई वाले</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{
  margin:0;
  font-family:Arial,Helvetica,sans-serif;
  background:#ffffff;
  color:#222;
  overflow-x:hidden;
  transition: background 0.5s, color 0.5s;
}
body.night{
  background:#1a1a1a;
  color:#fff;
}

/* Header */
header{
  background:#ffd400;
  padding:25px;
  text-align:center;
  transition: background 0.5s;
}
header.night{background:#333;}
header h1{
  margin:0;
  color:#0b3c5d;
  font-size:36px;
}
header.night h1{color:#ffd400;}
header p{
  margin:5px 0;
  font-weight:600;
}

/* Offer Banner */
.offer{
  background:#fff3b0;
  padding:14px;
  text-align:center;
  font-weight:700;
  animation:slide 1.5s infinite alternate;
}
@keyframes slide{
  from{letter-spacing:1px}
  to{letter-spacing:3px}
}

/* FRESH Badge */
.fresh-badge{
  display:inline-block;
  padding:18px 50px;
  font-size:38px;
  font-weight:800;
  color:#0b3c5d;
  background:linear-gradient(135deg,#ffd400,#fff);
  border-radius:60px;
  box-shadow:0 10px 35px rgba(255,212,0,.5);
  animation:pulse 1.6s infinite;
}
@keyframes pulse{
  0%{transform:scale(1)}
  50%{transform:scale(1.07)}
  100%{transform:scale(1)}
}

/* Sections */
.section{
  padding:40px 20px;
  text-align:center;
}

/* Status + Timer */
#status{
  font-size:22px;
  margin-top:15px;
  font-weight:700;
}
#countdown{
  font-size:26px;
  font-weight:800;
  margin-top:8px;
  animation:zoomPulse 1.2s infinite;
}
@keyframes zoomPulse{
  0%{transform:scale(1);color:#0b3c5d}
  50%{transform:scale(1.18);color:#ff9800}
  100%{transform:scale(1);color:#0b3c5d}
}

/* Gallery */
.gallery .emoji{
  font-size:60px;
  margin:12px;
  animation:float 3s ease-in-out infinite;
}
@keyframes float{
  0%{transform:translateY(0)}
  50%{transform:translateY(-12px)}
  100%{transform:translateY(0)}
}

/* Floating emojis */
.floating-emoji{
  position:fixed;
  font-size:50px;
  pointer-events:none;
  animation:floatEmoji linear infinite;
}
@keyframes floatEmoji{
  0%{transform:translateY(0) translateX(0) rotate(0deg);}
  50%{transform:translateY(-100px) translateX(20px) rotate(180deg);}
  100%{transform:translateY(0) translateX(0) rotate(360deg);}
}

/* Sparkle Confetti */
.confetti{
  position:fixed;
  top:0;
  font-size:24px;
  pointer-events:none;
  animation:fall 4s linear infinite;
  opacity:0.9;
}
@keyframes fall{
  0%{transform:translateY(-50px) rotate(0deg);}
  100%{transform:translateY(110vh) rotate(360deg);}
}

/* WhatsApp */
.whatsapp{
  position:fixed;
  bottom:20px;
  right:20px;
  background:#25D366;
  color:#fff;
  padding:16px 18px;
  border-radius:50%;
  font-size:22px;
  text-decoration:none;
  box-shadow:0 6px 20px rgba(0,0,0,.3);
  z-index:999;
}

/* Footer */
footer{
  background:#ffd400;
  padding:18px;
  text-align:center;
  font-weight:bold;
  transition: background 0.5s, color 0.5s;
}
footer.night{background:#333;color:#ffd400;}

/* Reviews Slider */
.review-slider{
  display:flex;
  overflow-x:auto;
  gap:20px;
  padding:20px 0;
}
.review-slider::-webkit-scrollbar{display:none}
.review-card{
  flex:0 0 250px;
  background:#fffbe6;
  padding:15px;
  border-radius:15px;
  box-shadow:0 5px 15px rgba(0,0,0,.1);
}

/* Price List */
.price-list{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  gap:20px;
}
.price-item{
  background:#fff3b0;
  padding:15px 25px;
  border-radius:12px;
  box-shadow:0 5px 15px rgba(0,0,0,.1);
  min-width:120px;
  font-weight:700;
}

/* Order Button */
.order-btn{
  display:inline-block;
  background:#0b3c5d;
  color:#fff;
  padding:14px 30px;
  border-radius:50px;
  font-size:18px;
  font-weight:700;
  text-decoration:none;
  margin-top:20px;
  transition:0.3s;
}
.order-btn:hover{background:#ff9800;}

/* Rating Stars */
.rating{
  font-size:36px;
  cursor:pointer;
  display:inline-block;
}
.star{
  color:#ccc;
  transition: color 0.3s;
}
.star.selected,
.star:hover,
.star:hover ~ .star{
  color:#ff9800;
}
</style>
</head>
<body>

<header>
  <h1>Bikaner Sweets</h1>
  <p>बीकानेर मीठाई वाले</p>
</header>

<div class="offer">
🎉 Festival Special Offer • Fresh Sweets Daily • Call/WhatsApp: 99904 12660
</div>

<section class="section">
  <div class="fresh-badge">✨ FRESH ✨</div>
  <p>Daily made sweets & snacks • Premium Quality</p>

  <div id="status"></div>
  <div id="countdown"></div>
</section>

<!-- Rating -->
<section class="section">
  <h2>Rate Our Sweets</h2>
  <div class="rating">
    <span class="star" data-value="1">&#9733;</span>
    <span class="star" data-value="2">&#9733;</span>
    <span class="star" data-value="3">&#9733;</span>
    <span class="star" data-value="4">&#9733;</span>
    <span class="star" data-value="5">&#9733;</span>
  </div>
  <p id="rating-value" style="margin-top:10px;font-weight:700;" data-rating="0">Your rating: 0</p>
</section>

<section class="section gallery">
  <h2>Our Specials</h2>
  <span class="emoji">🍬</span>
  <span class="emoji">🍩</span>
  <span class="emoji">🍪</span>
  <span class="emoji">🍫</span>
</section>

<section class="section">
  <h2>Shop Timings</h2>
  <p>Saturday – Friday<br><b>8:00 AM – 11:00 PM</b></p>
  <p>
📍 <a href="https://maps.app.goo.gl/q5jcwmQgK9p8N17z8" target="_blank">
Open in Google Maps
</a>
  </p>
</section>

<section class="section">
  <h2>Customer Reviews</h2>
  <div class="review-slider">
    <div class="review-card">⭐⭐⭐⭐⭐<br>Fresh sweets & best taste in area</div>
    <div class="review-card">⭐⭐⭐⭐⭐<br>Rasgulla soft and fresh daily</div>
    <div class="review-card">⭐⭐⭐⭐⭐<br>Clean shop, polite staff</div>
  </div>
</section>

<section class="section">
  <h2>Price List / Menu</h2>
  <div class="price-list">
    <div class="price-item">Rasgulla - ₹60/pcs</div>
    <div class="price-item">Samosa - ₹25/pcs</div>
    <div class="price-item">Jalebi - ₹50/100g</div>
    <div class="price-item">Kaju Katli - ₹150/100g</div>
  </div>
  <a class="order-btn" href="https://wa.me/919990412660" target="_blank">Order Now</a>
</section>

<!-- Floating Emojis -->
<span class="floating-emoji" style="top:10%;left:15%">🍬</span>
<span class="floating-emoji" style="top:50%;left:80%">🍩</span>
<span class="floating-emoji" style="top:30%;left:45%">🍪</span>

<!-- Confetti -->
<span class="confetti" style="left:10%">✨</span>
<span class="confetti" style="left:30%">🍭</span>
<span class="confetti" style="left:50%">🎉</span>
<span class="confetti" style="left:70%">🍬</span>
<span class="confetti" style="left:90%">🍫</span>

<a class="whatsapp" href="https://wa.me/919990412660" target="_blank">💬</a>

<footer>
© Bikaner Sweets
</footer>

<!-- SOUND + JS -->
<audio id="openSound" src="https://www.soundjay.com/buttons/sounds/button-3.mp3"></audio>
<audio id="closeSound" src="https://www.soundjay.com/buttons/sounds/button-10.mp3"></audio>

<script>
// OPEN/CLOSE + NIGHT MODE
const openSound=document.getElementById("openSound");
const closeSound=document.getElementById("closeSound");
openSound.volume=0.2; closeSound.volume=0.2;

let lastStatus="";
function updateStatus(){
  const now=new Date();
  const open=new Date(); open.setHours(8,0,0);
  const close=new Date(); close.setHours(23,0,0);

  const status=document.getElementById("status");
  const cd=document.getElementById("countdown");

  // NIGHT MODE
  if(now.getHours()>=20 || now.getHours()<8){
    document.body.classList.add("night");
    document.querySelector("header").classList.add("night");
    document.querySelector("footer").classList.add("night");
  }else{
    document.body.classList.remove("night");
    document.querySelector("header").classList.remove("night");
    document.querySelector("footer").classList.remove("night");
  }

  // OPEN/CLOSE
  if(now>=open && now<=close){
    status.innerHTML="🟢 Shop Open";
    let diff=close-now;
    cd.innerHTML="Closes in: "+Math.floor(diff/3600000)+"h "+Math.floor((diff%3600000)/60000)+"m";
    if(lastStatus!=="open"){ openSound.play(); lastStatus="open"; }

    if(diff<=600000){ cd.style.color="#ff0000"; cd.style.fontWeight="900"; } 
    else{ cd.style.color="#0b3c5d"; cd.style.fontWeight="800"; }
  }else{
    status.innerHTML="🔴 Shop Closed";
    let next=open;if(now>close){next.setDate(next.getDate()+1);}
    let diff=next-now;
    cd.innerHTML="Opens in: "+Math.floor(diff/3600000)+"h "+Math.floor((diff%3600000)/60000)+"m";
    if(lastStatus!=="closed"){ closeSound.play(); lastStatus="closed"; }
  }
}
setInterval(updateStatus,1000);
updateStatus();

// Rating Stars
const stars=document.querySelectorAll(".star");
const ratingValue=document.getElementById("rating-value");
stars.forEach(star=>{
  star.addEventListener("mouseover",()=>{ highlightStars(star.dataset.value); });
  star.addEventListener("mouseout",()=>{ resetStars(); });
  star.addEventListener("click",()=>{
    ratingValue.dataset.rating=star.dataset.value;
    ratingValue.innerHTML="Your rating: "+star.dataset.value+" / 5";
  });
});
function highlightStars(rating){
  stars.forEach(star=>{
    if(star.dataset.value<=rating){ star.style.color="#ff9800"; }
    else{ star.style.color="#ccc"; }
  });
}
function resetStars(){
  const currentRating=ratingValue.dataset.rating || 0;
  stars.forEach(star=>{
    if(star.dataset.value<=currentRating){ star.style.color="#ff9800"; }
    else{ star.style.color="#ccc"; }
  });
}

// Confetti animation randomize
const confettiElems=document.querySelectorAll(".confetti");
confettiElems.forEach(c=>{
  c.style.animationDuration=(3+Math.random()*2)+"s";
  c.style.fontSize=(20+Math.random()*20)+"px";
});
</script>
</body>
</html>
