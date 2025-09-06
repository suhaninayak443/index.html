<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Marriage Event Management — Vendor Contacts</title>
  <style>
    :root{ --bg:#f7f7fb; --card:#ffffff; --muted:#6b7280; --accent:#8b5cf6; --glass: rgba(255,255,255,0.7)}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;background:linear-gradient(180deg,#fbfdff 0%, #f7f7fb 100%);color:#111}
    .wrap{max-width:1100px;margin:36px auto;padding:20px}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,#f0abfc,#60a5fa);display:flex;align-items:center;justify-content:center;color:white;font-weight:700;font-size:18px}
    h1{margin:0;font-size:20px}
    p.lead{margin:0;color:var(--muted);font-size:14px}

    .controls{display:flex;gap:12px;align-items:center}
    .search{padding:8px 12px;border-radius:10px;border:1px solid #e6e9ef;background:var(--card);min-width:240px}
    .filters{display:flex;gap:8px;flex-wrap:wrap}
    .chip{padding:8px 12px;border-radius:999px;border:1px solid transparent;background:transparent;cursor:pointer;font-size:13px}
    .chip.active{background:var(--accent);color:white;border-color:rgba(0,0,0,0.04)}

    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:16px;margin-top:18px}
    .card{background:var(--card);border-radius:14px;padding:14px;box-shadow:0 6px 18px rgba(13,38,59,0.06);display:flex;flex-direction:column;gap:10px}
    .card .head{display:flex;gap:12px;align-items:center}
    .avatar{width:56px;height:56px;border-radius:10px;background:linear-gradient(135deg,#fbcfe8,#c7d2fe);display:flex;align-items:center;justify-content:center;font-weight:700;color:#111}
    .title{font-weight:700}
    .meta{color:var(--muted);font-size:13px}
    .actions{display:flex;gap:8px}
    .btn{padding:8px 10px;border-radius:8px;border:1px solid transparent;background:var(--glass);cursor:pointer;font-size:13px}
    .btn.call{background:linear-gradient(90deg,#10b981,#06b6d4);color:white;border:0}
    .btn.mail{background:transparent;border:1px solid #eceff6}

    .tag{display:inline-block;padding:6px 8px;border-radius:8px;font-size:12px;background:#f1f5f9;color:#0f172a}
    footer{margin-top:22px;color:var(--muted);font-size:13px;text-align:center}

    /* responsive tweaks */
    @media (max-width:520px){.controls{flex-direction:column;align-items:stretch}.search{width:100%}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo">ME</div>
        <div>
          <h1>Marriage Event Management</h1>
          <p class="lead">Quick access to decorators, caterers, florists, DJs, hosts & other vendors</p>
        </div>
      </div>
      <div class="controls">
        <input id="searchInput" class="search" placeholder="Search vendor name, city or service..." />
        <div class="filters" id="filters">
          <button class="chip active" data-filter="all">All</button>
          <button class="chip" data-filter="decor">Decor</button>
          <button class="chip" data-filter="catering">Catering</button>
          <button class="chip" data-filter="flowers">Flowers</button>
          <button class="chip" data-filter="dj">DJ</button>
          <button class="chip" data-filter="host">Host</button>
          <button class="chip" data-filter="photography">Photography</button>
          <button class="chip" data-filter="makeup">Makeup</button>
        </div>
      </div>
    </header>

    <main>
      <section class="grid" id="cardsGrid">
        <!-- cards inserted by JS -->
      </section>
    </main>

    <footer>
      Tip: Click "Call" to dial (tel: links work on phones). Use search or chips to filter categories.
    </footer>
  </div>

  <script>
    const vendors = [
      {id:1,name:'Royal Décor Studio',category:'decor',city:'Puttur',phone:'+91-8088968919',email:'royaldecor@example.com',address:'MG Road, Puttur',rating:4.6,price:'₹25k-1L',notes:'Stage design, lighting, floral arches'},
      {id:2,name:'Shanthi Caterers',category:'catering',city:'Mangalore',phone:'+91-9449662218',email:'shanthi.cater@example.com',address:'Near Bus Stand, Mangalore',rating:4.4,price:'₹120/plate',notes:'South Indian & North Indian menu, live counters'},
      {id:3,name:'Petal & Bloom',category:'flowers',city:'Puttur',phone:'+91-8088001122',email:'petalbloom@example.com',address:'Market Road, Puttur',rating:4.7,price:'Custom',notes:'Bouquets, stage florals, garlands'},
      {id:4,name:'BeatWave DJs',category:'dj',city:'Mangalore',phone:'+91-9000003344',email:'beatwave@example.com',address:'Bunder Area, Mangalore',rating:4.5,price:'₹8k-30k',notes:'Sound, lighting, emcee services'},
      {id:5,name:'HostPro Events',category:'host',city:'Puttur',phone:'+91-8123456789',email:'hostpro@example.com',address:'Town Hall, Puttur',rating:4.3,price:'₹5k-20k',notes:'Bilingual anchors, emcees'},
      {id:6,name:'LensCraft Photography',category:'photography',city:'Mangalore',phone:'+91-9988776655',email:'lenscraft@example.com',address:'Photo Lane, Mangalore',rating:4.8,price:'₹30k-90k',notes:'Pre-wedding, candid, album printing'},
      {id:7,name:'GlamAura Makeup',category:'makeup',city:'Puttur',phone:'+91-7012345678',email:'glamaura@example.com',address:'Beauty Street, Puttur',rating:4.2,price:'₹3k-12k',notes:'Bridal makeup, trial sessions'},
      {id:8,name:'Budget Caterers',category:'catering',city:'Puttur',phone:'+91-7000001111',email:'budgetcater@example.com',address:'Ring Road, Puttur',rating:4.0,price:'₹80/plate',notes:'Economical packages'},
    ];

    const grid = document.getElementById('cardsGrid');
    const search = document.getElementById('searchInput');
    const chips = Array.from(document.querySelectorAll('.chip'));

    function createCard(v){
      const div = document.createElement('div'); div.className='card';
      div.dataset.category = v.category;
      div.innerHTML = `
        <div class="head">
          <div class="avatar">${v.name.split(' ').slice(0,2).map(a=>a[0]).join('')}</div>
          <div>
            <div class="title">${v.name}</div>
            <div class="meta">${v.category.toUpperCase()} • ${v.city} • <span class="tag">${v.price}</span></div>
          </div>
        </div>
        <div class="meta">${v.address} • Rating: ${v.rating} ⭐</div>
        <div class="meta">${v.notes}</div>
        <div class="actions">
          <a class="btn call" href="tel:${v.phone.replace(/[^+0-9]/g,'')}">Call</a>
          <a class="btn mail" href="mailto:${v.email}">Email</a>
          <button class="btn" onclick='copyPhone("${v.phone}")'>Copy</button>
        </div>
      `;
      return div;
    }

    function render(list){
      grid.innerHTML='';
      if(list.length===0){grid.innerHTML='<div style="grid-column:1/-1;padding:40px;text-align:center;color:var(--muted)">No vendors found.</div>';return}
      list.forEach(v=>grid.appendChild(createCard(v)));
    }

    function copyPhone(num){navigator.clipboard?.writeText(num).then(()=>alert('Phone copied: '+num)).catch(()=>prompt('Copy manually', num));}

    function applyFilter(){
      const active = document.querySelector('.chip.active')?.dataset.filter || 'all';
      const q = search.value.trim().toLowerCase();
      let filtered = vendors.filter(v=>{
        const matchQ = q==='' || [v.name, v.city, v.address, v.notes, v.category, v.email, v.phone].some(x=>String(x).toLowerCase().includes(q));
        const matchCat = (active==='all') || v.category===active;
        return matchQ && matchCat;
      });
      render(filtered);
    }

    // init
    render(vendors);

    // events
    search.addEventListener('input', ()=>applyFilter());
    chips.forEach(c=>c.addEventListener('click', ()=>{
      chips.forEach(x=>x.classList.remove('active'));
      c.classList.add('active');
      applyFilter();
    }));

    // quick add: if user wants to add vendor quickly (demo)
    // utility to add vendor from console: addVendor({name:'New',category:'decor',city:'X',phone:'+91-...'});
    window.addVendor = function(obj){obj.id = vendors.length+1; vendors.push(obj); applyFilter();}
  </script>
</body>
</html>
