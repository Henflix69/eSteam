// eSteam Connect — Vanilla JavaScript (tanpa framework)
const products = [
  {id:1,name:'Daily Body Care',category:'Body Care',price:79000,image:'https://images.unsplash.com/photo-1608248597279-f99d160bfcbc?auto=format&fit=crop&w=900&q=85',featured:true},
  {id:2,name:'Fresh Deodorant',category:'Deodorant',price:49000,image:'https://images.unsplash.com/photo-1556229010-6c3f2c9ca5f8?auto=format&fit=crop&w=900&q=85',featured:true},
  {id:3,name:'Gentle Body Scrub',category:'Body Scrub',price:65000,image:'https://images.unsplash.com/photo-1620916566398-39f1143ab7be?auto=format&fit=crop&w=900&q=85',featured:false},
  {id:4,name:'Refreshing Body Spray',category:'Spray',price:55000,image:'https://images.unsplash.com/photo-1611930022073-b7a4ba5fcccd?auto=format&fit=crop&w=900&q=85',featured:false}
];
const $ = (s) => document.querySelector(s);
const rupiah = (n) => new Intl.NumberFormat('id-ID',{style:'currency',currency:'IDR',maximumFractionDigits:0}).format(n);
let activeCategory='Semua';
let cart=JSON.parse(localStorage.getItem('esteam-cart')||'[]');
let toastTimer;
function toast(message){const el=$('#toast');if(!el)return;el.textContent=message;el.classList.add('show');clearTimeout(toastTimer);toastTimer=setTimeout(()=>el.classList.remove('show'),2300)}
function renderProducts(){
 const grid=$('#productGrid');if(!grid)return;
 const query=($('#searchInput')?.value||'').trim().toLowerCase();const sort=$('#sortSelect')?.value||'featured';
 let list=products.filter(p=>(activeCategory==='Semua'||p.category===activeCategory)&&`${p.name} ${p.category}`.toLowerCase().includes(query));
 if(sort==='az')list.sort((a,b)=>a.name.localeCompare(b.name));
 if(sort==='za')list.sort((a,b)=>b.name.localeCompare(a.name));
 if(sort==='price-low')list.sort((a,b)=>a.price-b.price);
 if(sort==='price-high')list.sort((a,b)=>b.price-a.price);
 if(sort==='featured')list.sort((a,b)=>Number(b.featured)-Number(a.featured));
 $('#resultCount').textContent=`${list.length} produk ditemukan`;
 grid.innerHTML=list.length?list.map(p=>`<article class="product-card"><div class="product-image"><img src="${p.image}" alt="${p.name}" loading="lazy">${p.featured?'<span class="product-tag">PRODUK UNGGULAN</span>':''}</div><div class="product-info"><small>${p.category}</small><h3>${p.name}</h3><strong class="product-price">${rupiah(p.price)}</strong><div class="product-actions"><span class="stock-note">Pilihan eSteam</span><button data-add="${p.id}">＋ Tambah</button></div></div></article>`).join(''):'<div class="empty-products">Produk tidak ditemukan. Coba kata kunci atau kategori lain.</div>';
}
function renderCart(){const box=$('#cartItems');if(!box)return;if(!cart.length){box.innerHTML='<div class="cart-empty">Keranjangmu masih kosong.</div>';$('#cartTotal').textContent=rupiah(0);return}box.innerHTML=cart.map(i=>{const p=products.find(x=>x.id===i.id);return `<div class="cart-item"><img src="${p.image}" alt=""><div><h4>${p.name}</h4><small>${rupiah(p.price)} × ${i.qty}</small><br><button data-remove="${p.id}">Hapus</button></div><strong>${rupiah(p.price*i.qty)}</strong></div>`}).join('');$('#cartTotal').textContent=rupiah(cart.reduce((s,i)=>s+products.find(p=>p.id===i.id).price*i.qty,0))}
function saveCart(){localStorage.setItem('esteam-cart',JSON.stringify(cart));const count=$('#cartCount');if(count)count.textContent=cart.reduce((s,i)=>s+i.qty,0);renderCart()}
function addToCart(id){const found=cart.find(i=>i.id===id);if(found)found.qty++;else cart.push({id,qty:1});saveCart();toast('Produk ditambahkan ke keranjang.')}
function openCart(){$('#cartDrawer')?.classList.add('open');$('#cartDrawer')?.setAttribute('aria-hidden','false');$('#cartOverlay')?.classList.add('show')}
function closeCart(){$('#cartDrawer')?.classList.remove('open');$('#cartDrawer')?.setAttribute('aria-hidden','true');$('#cartOverlay')?.classList.remove('show')}
$('#menuToggle')?.addEventListener('click',()=>$('#mainNav')?.classList.toggle('open'));
document.querySelectorAll('#mainNav a').forEach(a=>a.addEventListener('click',()=>$('#mainNav')?.classList.remove('open')));
if($('#year'))$('#year').textContent=new Date().getFullYear();
$('#searchInput')?.addEventListener('input',renderProducts);$('#sortSelect')?.addEventListener('change',renderProducts);
$('#categoryFilters')?.addEventListener('click',e=>{const b=e.target.closest('[data-category]');if(!b)return;activeCategory=b.dataset.category;document.querySelectorAll('.chip').forEach(c=>c.classList.toggle('active',c===b));renderProducts()});
const params=new URLSearchParams(location.search);if(params.has('category'))activeCategory=params.get('category');
document.querySelectorAll('.chip').forEach(c=>c.classList.toggle('active',c.dataset.category===activeCategory));
$('#productGrid')?.addEventListener('click',e=>{const b=e.target.closest('[data-add]');if(b)addToCart(Number(b.dataset.add))});
$('#openCart')?.addEventListener('click',openCart);$('#closeCart')?.addEventListener('click',closeCart);$('#cartOverlay')?.addEventListener('click',closeCart);
$('#cartItems')?.addEventListener('click',e=>{const b=e.target.closest('[data-remove]');if(!b)return;cart=cart.filter(i=>i.id!==Number(b.dataset.remove));saveCart()});
$('#checkoutBtn')?.addEventListener('click',()=>{if(!cart.length){toast('Keranjang masih kosong.');return}closeCart();$('#checkoutModal')?.classList.add('show')});
$('#closeCheckout')?.addEventListener('click',()=>$('#checkoutModal')?.classList.remove('show'));
$('#checkoutModal')?.addEventListener('click',e=>{if(e.target.id==='checkoutModal')e.currentTarget.classList.remove('show')});
$('#checkoutForm')?.addEventListener('submit',e=>{e.preventDefault();const data=new FormData(e.currentTarget);const items=cart.map(i=>{const p=products.find(x=>x.id===i.id);return `${p.name} ${i.qty}x`}).join(', ');const subject=encodeURIComponent('Permintaan Pesanan eSteam Connect');const body=encodeURIComponent(`Nama: ${data.get('name')}\nKontak: ${data.get('contact')}\nCatatan: ${data.get('note')||'-'}\nProduk: ${items}\n\nMohon konfirmasi ketersediaan dan total harga.`);location.href=`mailto:?subject=${subject}&body=${body}`;toast('Membuka aplikasi email untuk permintaan pesanan.')});
renderProducts();saveCart();
