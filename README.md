#hbd.html
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Wish For You 🤍</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

body{
  min-height:100vh;
  background:radial-gradient(ellipse at top,#253858,#090e1c 75%);
  color:white;
  font-family:Georgia,serif;
  overflow-x:hidden;
}

.stars{
  position:fixed;
  inset:0;
  pointer-events:none;
  background-image:
  radial-gradient(2px 2px at 20% 30%,white,transparent),
  radial-gradient(2px 2px at 70% 20%,white,transparent),
  radial-gradient(2px 2px at 80% 70%,white,transparent),
  radial-gradient(1px 1px at 40% 80%,white,transparent);
  background-size:180px 180px;
  animation:twinkle 4s infinite alternate;
}

@keyframes twinkle{
  from{opacity:.3}
  to{opacity:1}
}

.container{
  position:relative;
  z-index:2;
  width:100%;
  max-width:420px;
  margin:auto;
  min-height:100vh;
  padding:65px 20px 40px;
  text-align:center;
}

.small{
  color:#c7cce0;
  letter-spacing:4px;
  font-size:10px;
  margin-bottom:22px;
}

h1{
  font-size:38px;
  line-height:1.25;
  letter-spacing:3px;
  color:#f4e7cb;
  text-shadow:0 0 20px #c4a77b;
}

.subtitle{
  color:#c4c9d8;
  margin-top:18px;
  font-size:14px;
}

.envelope-area{
  position:relative;
  width:100%;
  height:210px;
  display:flex;
  justify-content:center;
  align-items:center;
  margin-top:45px;
}

.envelope{
  position:relative;
  width:260px;
  height:165px;
  background:#b89362;
  border-radius:5px;
  cursor:pointer;
  box-shadow:0 15px 45px #0009;
  transition:.5s;
}

.envelope:before{
  content:"";
  position:absolute;
  top:0;
  left:0;
  border-left:130px solid transparent;
  border-right:130px solid transparent;
  border-top:100px solid #e1c79e;
  transform-origin:top;
  transition:transform .8s;
  z-index:4;
}

.envelope:after{
  content:"";
  position:absolute;
  bottom:0;
  left:0;
  border-left:130px solid #b89362;
  border-right:130px solid #b89362;
  border-top:85px solid transparent;
  z-index:3;
}

.seal{
  position:absolute;
  z-index:5;
  top:65px;
  left:50%;
  transform:translateX(-50%);
  width:36px;
  height:36px;
  background:#783b4d;
  border-radius:50%;
  display:grid;
  place-items:center;
  color:white;
  transition:.4s;
}

.hint{
  color:#d0c6b6;
  font-size:11px;
  letter-spacing:2px;
  margin-top:20px;
}

.letter-screen{
  position:fixed;
  inset:0;
  z-index:20;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:18px;
  background:#080d1beF;
  opacity:0;
  visibility:hidden;
  transition:.7s;
  overflow-y:auto;
}

.letter-screen.show{
  opacity:1;
  visibility:visible;
}

.letter{
  width:100%;
  max-width:390px;
  background:#f6eddf;
  color:#433b35;
  border-radius:5px;
  padding:30px 24px;
  line-height:1.7;
  box-shadow:0 15px 60px #0008;
  transform:translateY(40px) scale(.95);
  transition:.7s;
  margin:auto;
}

.show .letter{
  transform:translateY(0) scale(1);
}

.letter h2{
  font-size:23px;
  color:#8a5963;
  margin-bottom:20px;
  text-align:center;
}

.letter p{
  font-size:14px;
  margin-bottom:14px;
}

.sign{
  margin-top:22px;
  color:#986875;
  font-style:italic;
  text-align:center;
}

.close{
  display:block;
  margin:24px auto 0;
  padding:10px 25px;
  background:#8a5963;
  border:0;
  border-radius:25px;
  color:white;
  font-size:13px;
  cursor:pointer;
}

.footer{
  margin-top:55px;
  font-size:10px;
  color:#8f98ad;
  letter-spacing:3px;
}

.heart{
  position:fixed;
  bottom:-30px;
  color:#d99ba9;
  animation:float 7s linear forwards;
  pointer-events:none;
  z-index:1;
}

@keyframes float{
  to{
    transform:translateY(-110vh) rotate(35deg);
    opacity:0;
  }
}

@media(max-height:650px){
  .container{padding-top:35px}
  .letter{padding:22px}
}
</style>
</head>

<body>

<div class="stars"></div>

<div class="container">

  <div class="small">
    A SPECIAL DAY FOR SOMEONE
  </div>

  <h1>
    HAPPY<br>
    BIRTHDAY ♡
  </h1>

  <p class="subtitle">
    Чамд зориулсан бяцхан зүйл бий...
  </p>

  <div class="envelope-area">
    <div class="envelope" onclick="openLetter()">
      <div class="seal">♡</div>
    </div>
  </div>

  <div class="hint">
    TAP THE ENVELOPE TO OPEN
  </div>

  <div class="footer">
    MADE WITH A LITTLE FEELING ♡
  </div>

</div>

<!-- LETTER -->

<div class="letter-screen" id="letterScreen">

  <div class="letter">

    <h2>Dear You 🤍</h2>

    <p>
      Төрсөн өдрийн мэнд хүргэе.
    </p>

    <p>
      Чамд энэ өдрийн хамгийн сайхан бүхнийг хүсье.
      Ирэх он жилүүд чинь инээд хөөр, аз жаргал,
      амжилт бүтээлээр дүүрэн байгаасай.
    </p>

    <p>
      Хүссэн бүхэн чинь биелж, зорьсон бүхэндээ хүрч,
      үргэлж өөрийнхөөрөө гэрэлтэж яваарай.
    </p>

    <p>
      Зарим хүмүүс амьдралд зүгээр нэг тохиолдлоор
      гарч ирдэггүй юм шиг санагддаг.
      Чи минь үргэлж инээмсэглэж,
      өөртөө итгэлтэй байгаарай.
    </p>

    <p>
      Өнөөдөр сайхан баярлаж,
      амарч аваарай.
      Чи минь хамгийн сайхан бүхнийг хүртэх эрхтэй шүү.
    </p>

    <div class="sign">
      Хэн гэдгийг нь хэлэхгүй ч<br>
      энэ захиа чамд зориулагдсан. 🤍
    </div>

    <button class="close" onclick="closeLetter()">
      Хаах ♡
    </button>

  </div>
</div>

<script>
function openLetter(){
  document.getElementById("letterScreen")
  .classList.add("show");
}

function closeLetter(){
  document.getElementById("letterScreen")
  .classList.remove("show");
}

function createHeart(){
  const h=document.createElement("div");
  h.className="heart";
  h.innerHTML="♡";
  h.style.left=Math.random()*100+"%";
  h.style.fontSize=(12+Math.random()*20)+"px";
  h.style.animationDuration=(5+Math.random()*5)+"s";

  document.body.appendChild(h);

  setTimeout(()=>h.remove(),10000);
}

setInterval(createHeart,900);
</script>

</body>
</html>
