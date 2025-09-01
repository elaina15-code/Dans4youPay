# Dans4youPay
<!doctype html>

<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Payment — Dans4you</title>
  <style>
    :root{
      --red:#C71C1C; /* primary red */
      --red-strong:#a71414;
      --bg:#fff6f6;
      --card:#fff;
      --muted:#6b6b6b;
    }
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; margin:0; background:linear-gradient(180deg,var(--bg),#fff); color:#111}
    header{background:linear-gradient(90deg,var(--red),var(--red-strong)); color:white; padding:18px 20px; display:flex; gap:16px; align-items:center}
    .brand{display:flex;flex-direction:column}
    .brand h1{margin:0;font-size:20px;letter-spacing:0.4px}
    .brand p{margin:0;font-size:12px;opacity:0.95}
    main{padding:20px;max-width:920px;margin:20px auto}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
    .card{background:var(--card);border-radius:12px;padding:16px;box-shadow:0 6px 18px rgba(0,0,0,0.06);display:flex;flex-direction:column;gap:10px;min-height:140px}
    .card .row{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .service{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;border-radius:10px;overflow:hidden;display:flex;align-items:center;justify-content:center;background:#fff}
    .logo img{width:100%;height:100%;object-fit:contain}
    .logo-bisnis img {width:60px;height:60px;object-fit:contain;border-radius:12px;background:white;padding:4px}
    .service .meta{min-width:0}
    .service .meta b{display:block;font-size:16px}
    .meta small{display:block;color:var(--muted);font-size:12px}
    .number{font-family:monospace;font-size:18px;letter-spacing:1px}
    .buttons{display:flex;gap:8px}
    button{border:0;padding:8px 12px;border-radius:8px;cursor:pointer;font-weight:600}
    .btn-copy{background:linear-gradient(180deg,#fff,#ffecec);color:var(--red);border:1px solid rgba(199,28,28,0.12)}
    .btn-pay{background:var(--red);color:white}
    footer{max-width:920px;margin:8px auto 40px;padding:8px 20px;color:var(--muted);font-size:13px}
    @media (max-width:480px){header{padding:14px} .brand h1{font-size:16px}}
  </style>
</head>
<body>
  <header>
    <div class="logo-bisnis">
      <img src="dans4you-logo.png" alt="Logo Dans4you">
    </div>
    <div class="brand">
      <h1>Dans4you — Payment</h1>
      <p>Dominan warna merah • Salin nomor dengan sekali klik</p>
    </div>
  </header>  <main>
    <section class="grid" role="list">
      <!-- DANA -->
      <article class="card" role="listitem">
        <div class="row">
          <div class="service">
            <div class="logo dana"><img src="https://upload.wikimedia.org/wikipedia/commons/4/4a/Dana_logo.png" alt="Dana"></div>
            <div class="meta">
              <b>Dana</b>
              <small>e-wallet</small>
            </div>
          </div>
          <div class="number" id="num-dana">0881011892305</div>
        </div>
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div style="color:var(--muted);font-size:13px">Nama: <strong>Dans4you</strong></div>
          <div class="buttons">
            <button class="btn-copy" data-copy="0881011892305">Salin</button>
            <button class="btn-pay" onclick="openPay('0881011892305')">Bayar</button>
          </div>
        </div>
      </article><!-- GOPAY -->
  <article class="card">
    <div class="row">
      <div class="service">
        <div class="logo gopay"><img src="https://upload.wikimedia.org/wikipedia/commons/5/5e/GoPay_logo.png" alt="GoPay"></div>
        <div class="meta"><b>GoPay</b><small>e-wallet</small></div>
      </div>
      <div class="number" id="num-gopay">083872735426</div>
    </div>
    <div style="display:flex;justify-content:space-between;align-items:center">
      <div style="color:var(--muted);font-size:13px">Nama: <strong>Dans4you</strong></div>
      <div class="buttons">
        <button class="btn-copy" data-copy="083872735426">Salin</button>
        <button class="btn-pay" onclick="openPay('083872735426')">Bayar</button>
      </div>
    </div>
  </article>

  <!-- OVO -->
  <article class="card">
    <div class="row">
      <div class="service">
        <div class="logo ovo"><img src="https://upload.wikimedia.org/wikipedia/commons/c/c5/OVO_logo.png" alt="OVO"></div>
        <div class="meta"><b>OVO</b><small>e-wallet</small></div>
      </div>
      <div class="number" id="num-ovo">083872735426</div>
    </div>
    <div style="display:flex;justify-content:space-between;align-items:center">
      <div style="color:var(--muted);font-size:13px">Nama: <strong>Dans4you</strong></div>
      <div class="buttons">
        <button class="btn-copy" data-copy="083872735426">Salin</button>
        <button class="btn-pay" onclick="openPay('083872735426')">Bayar</button>
      </div>
    </div>
  </article>

  <!-- ShopeePay -->
  <article class="card">
    <div class="row">
      <div class="service">
        <div class="logo shopeepay"><img src="https://upload.wikimedia.org/wikipedia/commons/0/0e/Shopee_logo.png" alt="ShopeePay"></div>
        <div class="meta"><b>ShopeePay</b><small>e-wallet</small></div>
      </div>
      <div class="number" id="num-shopee">087735073038</div>
    </div>
    <div style="display:flex;justify-content:space-between;align-items:center">
      <div style="color:var(--muted);font-size:13px">Nama: <strong>Dans4you</strong></div>
      <div class="buttons">
        <button class="btn-copy" data-copy="087735073038">Salin</button>
        <button class="btn-pay" onclick="openPay('087735073038')">Bayar</button>
      </div>
    </div>
  </article>

</section>

<section style="margin-top:18px;display:flex;gap:12px;align-items:center;flex-wrap:wrap">
  <button style="padding:10px 14px;border-radius:10px;border:0;background:var(--red);color:white;font-weight:700" onclick="copyAll()">Salin Semua Nomor</button>
  <div style="font-size:13px;color:var(--muted)">Atau klik <strong>Salin</strong> di tiap layanan untuk menyalin nomor ke clipboard.</div>
</section>

  </main>  <footer>
    Jangan bagikan nomor ini sembarangan. Hubungi pemilik jika ada keraguan.
  </footer>  <script>
    document.querySelectorAll('.btn-copy').forEach(btn=>{
      btn.addEventListener('click',async ()=>{
        const txt = btn.getAttribute('data-copy') || '';
        try{
          await navigator.clipboard.writeText(txt);
          btn.textContent = 'Tersalin ✓';
          setTimeout(()=>btn.textContent='Salin',1400);
        }catch(e){
          alert('Gagal menyalin. Silakan salin manual: '+txt);
        }
      })
    })

    function copyAll(){
      const all = [
        document.getElementById('num-dana').textContent.trim(),
        document.getElementById('num-gopay').textContent.trim(),
        document.getElementById('num-ovo').textContent.trim(),
        document.getElementById('num-shopee').textContent.trim()
      ].join('\n');
      navigator.clipboard.writeText(all).then(()=>{
        alert('Semua nomor tersalin ke clipboard');
      }).catch(()=>{
        alert('Gagal menyalin semua. Coba salin satu per satu.');
      })
    }

    function openPay(number){
      const waText = encodeURIComponent('Halo, saya mau konfirmasi pembayaran ke nomor: '+number+' (Dans4you)');
      const waUrl = 'https://wa.me/62881011892305?text='+waText;
      window.open(waUrl,'_blank');
    }
  </script></body>
</html>
