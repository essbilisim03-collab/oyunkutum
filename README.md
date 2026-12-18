
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OyunKutum</title>

<style>
body {
  margin: 0;
  background: #17152e;
  color: white;
  font-family: Arial;
  text-align: center;
}

header {
  background: #241d49;
  padding: 25px;
}

header h1 {
  color: #c084fc;
  font-size: 35px;
}

nav {
  padding: 15px;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 12px;
}

.ana {
  padding: 45px 15px;
}

.oyunlar {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 20px;
  padding: 20px;
}

.kart {
  background: #29234d;
  padding: 25px;
  border-radius: 18px;
  width: 220px;
}

button {
  background: #9333ea;
  color: white;
  border: none;
  padding: 13px 22px;
  border-radius: 10px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background: #7e22ce;
}

#oyunAlani {
  padding: 30px;
  margin: 20px auto;
  max-width: 500px;
  background: #29234d;
  border-radius: 20px;
}

input {
  padding: 10px;
  width: 90px;
  border-radius: 8px;
}

footer {
  padding: 25px;
  color: #aaa;
}
</style>
</head>

<body>

<header>
  <h1>🎮 OyunKutum</h1>
  <p>Oyun eğlencesinin adresi!</p>
</header>

<nav>
  <a href="#ana">Ana Sayfa</a>
  <a href="#oyunlar">Oyunlar</a>
</nav>

<section class="ana" id="ana">
  <h1>Oyun Dünyana Hoş Geldin!</h1>
  <p>Bir oyun seç ve eğlenceye başla!</p>
  <a href="#oyunlar">
    <button>Oyunları Keşfet</button>
  </a>
</section>

<h1 id="oyunlar">🕹️ Oyunlarımız</h1>

<div class="oyunlar">

  <div class="kart">
    <h2>🖱️ Tıklama Oyunu</h2>
    <p>En yüksek puana ulaş!</p>
    <button onclick="oyunAc('tiklama')">Oyna</button>
  </div>

  <div class="kart">
    <h2>🔢 Sayı Tahmin</h2>
    <p>Gizli sayıyı bul!</p>
    <button onclick="oyunAc('tahmin')">Oyna</button>
  </div>

  <div class="kart">
    <h2>✊ Taş Kağıt Makas</h2>
    <p>Bilgisayara karşı oyna!</p>
    <button onclick="oyunAc('tas')">Oyna</button>
  </div>

</div>

<div id="oyunAlani">
  <h2>🎮 Bir oyun seç!</h2>
  <p>Oyununu seçtiğinde burada açılacak.</p>
</div>

<footer>
  © 2026 OyunKutum | Eğlence burada!
</footer>

<script>
let puan = 0;
let gizliSayi = Math.floor(Math.random() * 10) + 1;

function oyunAc(oyun) {
  let alan = document.getElementById("oyunAlani");

  if (oyun === "tiklama") {
    puan = 0;
    alan.innerHTML = `
      <h2>🖱️ Tıklama Oyunu</h2>
      <h3 id="puan">Puan: 0</h3>
      <button onclick="puan++; document.getElementById('puan').innerText='Puan: '+puan">TIKLA!</button>
    `;
  }

  if (oyun === "tahmin") {
    gizliSayi = Math.floor(Math.random() * 10) + 1;
    alan.innerHTML = `
      <h2>🔢 Sayı Tahmin</h2>
      <p>1 ile 10 arasında bir sayı tuttum!</p>
      <input type="number" id="tahmin" min="1" max="10">
      <button onclick="kontrol()">Tahmin Et</button>
      <p id="sonuc"></p>
    `;
  }

  if (oyun === "tas") {
    alan.innerHTML = `
      <h2>✊ Taş Kağıt Makas</h2>
      <button onclick="tasOyna('Taş')">Taş</button>
      <button onclick="tasOyna('Kağıt')">Kağıt</button>
      <button onclick="tasOyna('Makas')">Makas</button>
      <p id="sonuc"></p>
    `;
  }
}

function kontrol() {
  let sayi = Number(document.getElementById("tahmin").value);
  let sonuc = document.getElementById("sonuc");

  if (sayi < 1 || sayi > 10 || !Number.isInteger(sayi)) {
    sonuc.innerText = "1 ile 10 arasında sayı gir!";
  } else if (sayi === gizliSayi) {
    sonuc.innerText = "🎉 Bildin! Tebrikler!";
  } else {
    sonuc.innerText = sayi < gizliSayi ? "Daha büyük bir sayı dene!" : "Daha küçük bir sayı dene!";
  }
}

function tasOyna(secim) {
  let secenekler = ["Taş", "Kağıt", "Makas"];
  let bilgisayar = secenekler[Math.floor(Math.random() * 3)];
  let sonuc = "Berabere!";

  if (
    (secim === "Taş" && bilgisayar === "Makas") ||
    (secim === "Kağıt" && bilgisayar === "Taş") ||
    (secim === "Makas" && bilgisayar === "Kağıt")
  ) {
    sonuc = "Kazandın! 🎉";
  } else if (secim !== bilgisayar) {
    sonuc = "Bilgisayar kazandı!";
  }

  document.getElementById("sonuc").innerText =
    "Sen: " + secim + " | Bilgisayar: " + bilgisayar + " — " + sonuc;
}
</script>

</body>
</html>




<div class="kart">
  <h2>🏎️ Araba Yarışı</h2>
  <p>Engellerden kaç!</p>
  <button onclick="oyunAc('araba')">Oyna</button>
</div>




let arabaAralik;
let arabaX = 130;
let engelY = -50;
let arabaPuan = 0;

function arabaBaslat() {
  clearInterval(arabaAralik);
  arabaX = 130;
  engelY = -50;
  arabaPuan = 0;

  document.getElementById("oyunAlani").innerHTML = `
    <h2>🏎️ Araba Yarışı</h2>
    <p>Sağ ve sol ok tuşlarıyla hareket et!</p>
    <h3 id="arabaPuan">Puan: 0</h3>
    <div id="yol" style="
      width:280px;height:350px;background:#444;
      margin:auto;position:relative;overflow:hidden;
      border:5px solid white;border-radius:12px;">
      <div id="araba" style="
        position:absolute;bottom:15px;left:130px;
        font-size:35px;">🏎️</div>
      <div id="engel" style="
        position:absolute;top:-50px;left:100px;
        font-size:35px;">🚙</div>
    </div>
    <button onclick="arabaBaslat()">Yeniden Başlat</button>
    <p id="arabaMesaj"></p>
  `;

  arabaAralik = setInterval(() => {
    engelY += 5;

    let engel = document.getElementById("engel");
    let araba = document.getElementById("araba");

    if (!engel || !araba) {
      clearInterval(arabaAralik);
      return;
    }

    engel.style.top = engelY + "px";

    if (engelY > 350) {
      engelY = -50;
      engel.style.left = Math.floor(Math.random()*220) + "px";
      arabaPuan++;
      document.getElementById("arabaPuan").innerText =
        "Puan: " + arabaPuan;
    }

    if (
      engelY > 270 &&
      engelY < 335 &&
      Math.abs(parseInt(engel.style.left) - arabaX) < 40
    ) {
      clearInterval(arabaAralik);
      document.getElementById("arabaMesaj").innerText =
        "💥 Oyun bitti! Puanın: " + arabaPuan;
    }
  }, 40);
}

document.addEventListener("keydown", function(e) {
  if (!document.getElementById("araba")) return;

  if (e.key === "ArrowLeft") arabaX = Math.max(0, arabaX - 20);
  if (e.key === "ArrowRight") arabaX = Math.min(230, arabaX + 20);

  document.getElementById("araba").style.left = arabaX + "px";
});


if (oyun === "araba") {
  arabaBaslat();
}
