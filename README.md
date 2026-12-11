<!DOCTYPE html>
<html lang="ur" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Javid Tarcoal Dealer | Pure Bitumen & Tarcoal Drums - Khudian Khas, Kasur</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Nastaliq+Urdu:wght@500;700&family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      scroll-behavior: smooth;
    }
    .urdu-font {
      font-family: 'Noto Nastaliq Urdu', serif;
      line-height: 2;
    }
    .hero-bg {
      background: linear-gradient(135deg, rgba(15, 23, 42, 0.95), rgba(30, 41, 59, 0.90)),
                  url('https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 pb-24 md:pb-0">

  <!-- Top Bar -->
  <div class="bg-amber-500 text-slate-950 text-xs sm:text-sm font-bold py-2 px-4">
    <div class="max-w-7xl mx-auto flex flex-wrap justify-between items-center gap-2">
      <span>📍 Makka Town, Khudian Khas, Kasur</span>
      <div class="flex items-center gap-4">
        <a href="tel:03235589426" class="underline hover:text-slate-800">📞 Call: 0323-5589426</a>
        <a href="https://wa.me/923235589426" target="_blank" class="bg-slate-950 text-white px-2.5 py-0.5 rounded-full text-xs">WhatsApp Order</a>
      </div>
    </div>
  </div>

  <!-- Navbar -->
  <header class="sticky top-0 z-40 bg-slate-900/95 backdrop-blur border-b border-slate-800 text-white">
    <div class="max-w-7xl mx-auto px-4 py-3.5 flex items-center justify-between gap-3">
      <div>
        <div class="flex items-center gap-2">
          <span class="bg-amber-500 text-slate-950 font-extrabold px-2.5 py-0.5 rounded text-sm">JT</span>
          <h1 class="font-extrabold text-base sm:text-xl tracking-tight leading-tight">
            Javid <span class="text-amber-400">Tarcoal Dealer</span>
          </h1>
        </div>
        <p class="urdu-font text-amber-300 text-xs sm:text-sm mt-0.5">جاوید تارکول ڈیلر — کھڈیاں خاص، قصور</p>
      </div>

      <div class="flex items-center gap-2.5">
        <button onclick="toggleCart()" class="relative bg-slate-800 hover:bg-slate-700 border border-slate-700 px-3.5 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition">
          <span>🛢️ Drum List</span>
          <span id="cartCount" class="bg-amber-500 text-slate-950 text-xs font-extrabold px-2 py-0.5 rounded-full">0</span>
        </button>
        <a href="https://wa.me/923235589426" target="_blank" class="hidden sm:inline-flex items-center gap-1.5 bg-emerald-600 hover:bg-emerald-500 text-white font-bold px-4 py-2 rounded-xl text-sm transition">
          WhatsApp
        </a>
      </div>
    </div>
  </header>

  <!-- Hero Section + Quick Tarcoal Order Form -->
  <section class="hero-bg text-white py-12 sm:py-16 px-4">
    <div class="max-w-7xl mx-auto grid lg:grid-cols-12 gap-8 items-center">
      <div class="lg:col-span-7 space-y-5">
        <span class="inline-block bg-amber-500/20 border border-amber-400/40 text-amber-300 text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full">
          Wholesale &amp; Retail Bitumen / Tarcoal Supplier
        </span>
        <h2 class="text-3xl sm:text-5xl font-extrabold leading-tight">
          Pure <span class="text-amber-400">Tarcoal &amp; Bitumen Drums</span> Direct Supply
        </h2>
        <p class="urdu-font text-lg sm:text-xl text-slate-200">
          خالص اور معیاری تارکول ڈرم (60/70 اور 80/100 گریڈ) تھوک اور پرچون ریٹ پر دستیاب ہیں۔ گھر بیٹھے ڈرم کی تعداد منتخب کریں اور واٹس ایپ پر آرڈر بک کریں۔
        </p>
        <div class="flex flex-wrap gap-3 pt-2">
          <a href="#tarcoal-catalog" class="bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold px-6 py-3.5 rounded-xl shadow-lg transition">
            Tarcoal Drums Dekhein ↓
          </a>
          <a href="tel:03235589426" class="bg-white/10 hover:bg-white/20 border border-white/20 text-white font-bold px-6 py-3.5 rounded-xl transition">
            📞 0323-5589426
          </a>
        </div>
        <div class="grid grid-cols-3 gap-4 pt-4 border-t border-slate-700/80 text-center sm:text-left">
          <div>
            <div class="text-amber-400 font-extrabold text-xl">100% Pure</div>
            <div class="text-xs text-slate-300">Sealed Bitumen Drums</div>
          </div>
          <div>
            <div class="text-amber-400 font-extrabold text-xl">1 Drum to 100+</div>
            <div class="text-xs text-slate-300">Retail &amp; Bulk Supply</div>
          </div>
          <div>
            <div class="text-amber-400 font-extrabold text-xl">Fast Delivery</div>
            <div class="text-xs text-slate-300">Khudian Khas &amp; Kasur</div>
          </div>
        </div>
      </div>

      <!-- Quick Direct Tarcoal Order Box -->
      <div class="lg:col-span-5 bg-white text-slate-900 rounded-2xl p-6 shadow-2xl border-t-4 border-amber-500">
        <h3 class="text-xl font-extrabold text-slate-900">Tarcoal Drum Order / Rate</h3>
        <p class="text-xs text-slate-500 mt-1">Drums ki tadad likhein, aap ka order seedha WhatsApp par chala jaye ga.</p>

        <form id="quickForm" class="mt-4 space-y-3.5">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Aap ka Naam (Name) *</label>
            <input type="text" id="qName" required placeholder="Maslan: Muhammad Akram" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-amber-500" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Mobile / WhatsApp Number *</label>
            <input type="tel" id="qPhone" required placeholder="03XX-XXXXXXX" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-amber-500" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Tarcoal Grade Select Karein *</label>
            <select id="qGrade" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm bg-white focus:outline-none focus:border-amber-500">
              <option value="Bitumen / Tarcoal Drum (60/70 Grade)">Bitumen / Tarcoal Drum (60/70 Grade)</option>
              <option value="Bitumen / Tarcoal Drum (80/100 Grade)">Bitumen / Tarcoal Drum (80/100 Grade)</option>
              <option value="Cutback Bitumen / Road Primer Drum">Cutback Bitumen / Road Primer Drum</option>
              <option value="Roof Waterproofing Tarcoal Drum">Roof Waterproofing Tarcoal Drum</option>
              <option value="Loose / Half Drum Tarcoal (Khula Tarcoal)">Loose / Half Drum Tarcoal (Khula Tarcoal)</option>
            </select>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Kitne Drums? (Qty) *</label>
              <input type="text" id="qQty" required placeholder="Maslan: 5 Drums" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-amber-500" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Delivery Shehar / Area *</label>
              <input type="text" id="qCity" required placeholder="Khudian Khas / Kasur" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-amber-500" />
            </div>
          </div>
          <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2">
            <span>📲 WhatsApp Par Order Bhejein</span>
          </button>
        </form>
      </div>
    </div>
  </section>

  <!-- Tarcoal Products Catalog -->
  <section id="tarcoal-catalog" class="max-w-7xl mx-auto px-4 py-12">
    <div class="mb-8">
      <span class="text-amber-600 font-bold text-xs uppercase tracking-wider">Bitumen &amp; Tarcoal Stock</span>
      <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">Available Tarcoal Drums</h2>
      <p class="text-sm text-slate-600 mt-1">Apni zaroorat ke mutabiq tarcoal drum select karein aur seedha WhatsApp par order bhejein.</p>
    </div>

    <!-- Product Grid -->
    <div id="productGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
  </section>

  <!-- Dealer Info & Direct Contact -->
  <section class="bg-slate-900 text-white py-12 px-4">
    <div class="max-w-7xl mx-auto grid md:grid-cols-2 gap-8 items-center">
      <div>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-amber-400">Javid Tarcoal Dealer</h2>
        <p class="urdu-font text-lg text-slate-300 mt-2">
          مکہ ٹاؤن کھڈیاں خاص قصور — ہر قسم کے معیاری تارکول ڈرم (60/70 اور 80/100 گریڈ) مناسب اور ہول سیل ریٹ پر دستیاب ہیں۔
        </p>
        <ul class="mt-5 space-y-2.5 text-sm text-slate-300">
          <li>📍 <strong>Godown / Office:</strong> Makka Town, Khudian Khas, Kasur</li>
          <li>📞 <strong>Call &amp; WhatsApp:</strong> 0323-5589426</li>
          <li>🚚 <strong>Delivery Areas:</strong> Khudian Khas, Kasur, Pattoki, Chunian, Depalpur &amp; Nearby Cities</li>
          <li>💰 <strong>Payment:</strong> Cash on Delivery / Bank Transfer</li>
        </ul>
      </div>
      <div class="bg-slate-800 border border-slate-700 rounded-2xl p-6">
        <h3 class="text-lg font-extrabold text-white mb-2">Aaj Ka Tarcoal Rate Maloom Karein</h3>
        <p class="text-sm text-slate-300 mb-5">Rozana ke taza rate aur bulk discount ke liye abhi call ya WhatsApp message karein.</p>
        <div class="flex flex-col sm:flex-row gap-3">
          <a href="tel:03235589426" class="flex-1 text-center bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold py-3.5 rounded-xl transition">
            📞 Call: 0323-5589426
          </a>
          <a href="https://wa.me/923235589426?text=Assalam-o-Alaikum%20Javid%20Tarcoal%20Dealer%2C%20mujhe%20aaj%20ka%20tarcoal%20drum%20rate%20maloom%20karna%20hai." target="_blank" class="flex-1 text-center bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold py-3.5 rounded-xl transition">
            💬 WhatsApp Rate List
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- Drum List Modal -->
  <div id="cartModal" class="fixed inset-0 z-50 hidden bg-slate-950/70 backdrop-blur-sm flex justify-end">
    <div class="bg-white w-full max-w-md h-full flex flex-col justify-between shadow-2xl overflow-y-auto">
      <div class="p-5 border-b border-slate-200 flex items-center justify-between sticky top-0 bg-white z-10">
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">Selected Tarcoal Drums</h3>
          <p class="text-xs text-slate-500">Drums ki tadad set kar ke WhatsApp par order bhejein</p>
        </div>
        <button onclick="toggleCart()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 font-bold text-slate-700">✕</button>
      </div>

      <div id="cartItemsContainer" class="p-5 space-y-3 flex-1"></div>

      <div class="p-5 border-t border-slate-200 bg-slate-50 space-y-3">
        <input type="text" id="cName" placeholder="Aap ka Naam *" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm bg-white" />
        <input type="tel" id="cPhone" placeholder="Mobile Number (03XX-XXXXXXX) *" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm bg-white" />
        <input type="text" id="cAddress" placeholder="Delivery Address / City *" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm bg-white" />
        <button onclick="checkoutWhatsApp()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold py-3.5 rounded-xl shadow-lg transition">
          📲 Confirm &amp; Send on WhatsApp
        </button>
      </div>
    </div>
  </div>

  <!-- Fixed Bottom Mobile Bar -->
  <div class="fixed bottom-0 inset-x-0 z-40 md:hidden bg-slate-900 border-t border-slate-800 p-2.5 grid grid-cols-2 gap-2.5">
    <a href="tel:03235589426" class="bg-amber-500 text-slate-950 font-extrabold py-2.5 rounded-xl text-center text-sm">
      📞 Call: 0323-5589426
    </a>
    <button onclick="toggleCart()" class="bg-emerald-600 text-white font-extrabold py-2.5 rounded-xl text-center text-sm">
      🛢️ Drum List (<span id="mobileCartCount">0</span>)
    </button>
  </div>

  <script>
    const WHATSAPP_NUMBER = "923235589426";

    const products = [
      {
        id: 1,
        title: "Bitumen / Tarcoal Drum (60/70 Grade)",
        urdu: "خالص تارکول ڈرم (60/70 گریڈ)",
        unit: "Full Sealed Drum (180–200 Kg)",
        badge: "Most Popular",
        desc: "Heavy-duty road carpeting aur mazboot pakki sarak ke liye high-grade 60/70 bitumen drum.",
        img: "https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 2,
        title: "Bitumen / Tarcoal Drum (80/100 Grade)",
        urdu: "تارکول ڈرم (80/100 گریڈ)",
        unit: "Full Sealed Drum (180–200 Kg)",
        badge: "In Stock",
        desc: "Galiyon, surface dressing, aur local repair work ke liye behtareen 80/100 grade tarcoal drum.",
        img: "https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 3,
        title: "Cutback Bitumen / Road Primer Drum",
        urdu: "روڈ پرائمر / کٹ بیک تارکول ڈرم",
        unit: "Per Drum",
        badge: "Primer Grade",
        desc: "Road base par chipkao aur mazboot grip ke liye prime coat / cutback bitumen drum.",
        img: "https://images.unsplash.com/photo-1589939705384-5185137a7f0f?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 4,
        title: "Roof Waterproofing Tarcoal Drum",
        urdu: "چھت کی واٹر پروفنگ والا تارکول",
        unit: "Full Drum / Half Drum",
        badge: "Leakage Protection",
        desc: "Chhaton ko seelan aur barish ke pani se mehfooz rakhne ke liye khaas waterproofing tarcoal.",
        img: "https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 5,
        title: "Wholesale Bulk Order (10+ Drums)",
        urdu: "ہول سیل بلک آرڈر (10 یا زائد ڈرم)",
        unit: "Special Contractor Rate",
        badge: "Wholesale Discount",
        desc: "Contractors aur societies ke liye 10 ya us se zyada drums par khaas discount aur direct transport.",
        img: "https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 6,
        title: "Loose / Half Drum Tarcoal (Khula)",
        urdu: "کھلا تارکول / آدھا ڈرم",
        unit: "Per Kg / Half Drum",
        badge: "Retail Available",
        desc: "Chhotay kaam aur ghar ki chhat ki marammat ke liye kam miqdar mein khula tarcoal bhi dastiyab hai.",
        img: "https://images.unsplash.com/photo-1590496793929-36417d3117de?auto=format&fit=crop&w=800&q=80"
      }
    ];

    let cart = [];

    function renderProducts() {
      const grid = document.getElementById("productGrid");
      grid.innerHTML = products.map(item => `
        <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-lg transition flex flex-col justify-between">
          <div>
            <div class="relative h-48 bg-slate-200">
              <img src="${item.img}" alt="${item.title}" class="w-full h-full object-cover" />
              <span class="absolute top-3 left-3 bg-slate-950/85 text-amber-400 text-xs font-bold px-3 py-1 rounded-full">
                ${item.badge}
              </span>
            </div>
            <div class="p-5">
              <div class="text-xs font-bold text-amber-600">${item.unit}</div>
              <h3 class="text-lg font-extrabold text-slate-900 mt-1">${item.title}</h3>
              <p class="urdu-font text-sm text-slate-700">${item.urdu}</p>
              <p class="text-xs text-slate-500 mt-2 leading-relaxed">${item.desc}</p>
            </div>
          </div>

          <div class="p-5 pt-0 flex gap-2">
            <button onclick="addToCart(${item.id})" class="flex-1 bg-slate-900 hover:bg-slate-800 text-white font-bold py-2.5 px-3 rounded-xl text-xs transition">
              + Add Drum
            </button>
            <button onclick="directSingleOrder(${item.id})" class="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-2.5 px-3 rounded-xl text-xs transition">
              📲 Direct Order
            </button>
          </div>
        </div>
      `).join("");
    }

    function addToCart(id) {
      const existing = cart.find(i => i.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        const prod = products.find(p => p.id === id);
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      toggleCart(true);
    }

    function updateQty(id, delta) {
      const idx = cart.findIndex(i => i.id === id);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalItems = cart.reduce((sum, i) => sum + i.qty, 0);
      document.getElementById("cartCount").innerText = totalItems;
      document.getElementById("mobileCartCount").innerText = totalItems;

      const container = document.getElementById("cartItemsContainer");
      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12 text-slate-400">
            <p class="font-bold text-slate-600">Abhi koi drum select nahi kiya gaya</p>
            <p class="text-xs mt-1">List se "+ Add Drum" dabayein.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 flex items-center justify-between gap-3">
          <div>
            <h4 class="text-sm font-bold text-slate-900">${item.title}</h4>
            <span class="text-xs text-slate-500">${item.unit}</span>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="updateQty(${item.id}, -1)" class="w-7 h-7 rounded-lg bg-white border border-slate-300 font-bold">-</button>
            <span class="text-sm font-extrabold w-6 text-center">${item.qty}</span>
            <button onclick="updateQty(${item.id}, 1)" class="w-7 h-7 rounded-lg bg-slate-900 text-white font-bold">+</button>
          </div>
        </div>
      `).join("");
    }

    function toggleCart(forceOpen = null) {
      const modal = document.getElementById("cartModal");
      if (forceOpen === true) {
        modal.classList.remove("hidden");
      } else if (forceOpen === false) {
        modal.classList.add("hidden");
      } else {
        modal.classList.toggle("hidden");
      }
    }

    function directSingleOrder(id) {
      const prod = products.find(p => p.id === id);
      const msg = `*Assalam-o-Alaikum Javid Tarcoal Dealer!*\n\nMujhe is tarcoal drum ka rate aur order chahiye:\n🛢️ *Item:* ${prod.title}\n📦 *Packing:* ${prod.unit}\n\nBaraye meharbani rate aur delivery detail bhej dein.`;
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, "_blank");
    }

    function checkoutWhatsApp() {
      if (cart.length === 0) {
        alert("Pehle kam az kam ek tarcoal drum select karein.");
        return;
      }
      const name = document.getElementById("cName").value.trim();
      const phone = document.getElementById("cPhone").value.trim();
      const address = document.getElementById("cAddress").value.trim();

      if (!name || !phone || !address) {
        alert("Baraye meharbani apna Naam, Mobile Number aur Address zaroor likhein.");
        return;
      }

      const orderId = "JT-" + Math.floor(1000 + Math.random() * 9000);
      const itemsList = cart.map((i, index) => `${index + 1}. *${i.title}* — Qty: *${i.qty}*`).join("\n");

      const message = `*NEW TARCOAL ORDER - JAVID TARCOAL DEALER*\n` +
                      `🆔 *Order ID:* ${orderId}\n\n` +
                      `👤 *Customer Name:* ${name}\n` +
                      `📞 *Mobile:* ${phone}\n` +
                      `📍 *Delivery Address:* ${address}\n\n` +
                      `🛢️ *Tarcoal Drums:*\n${itemsList}\n\n` +
                      `Baraye meharbani total bill aur delivery time confirm kar dein.`;

      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`, "_blank");
    }

    document.getElementById("quickForm").addEventListener("submit", function(e) {
      e.preventDefault();
      const name = document.getElementById("qName").value.trim();
      const phone = document.getElementById("qPhone").value.trim();
      const grade = document.getElementById("qGrade").value;
      const qty = document.getElementById("qQty").value.trim();
      const city = document.getElementById("qCity").value.trim();

      const msg = `*QUICK TARCOAL DRUM ORDER*\n` +
                  `*Javid Tarcoal Dealer (Khudian Khas, Kasur)*\n\n` +
                  `👤 *Name:* ${name}\n` +
                  `📞 *Phone:* ${phone}\n` +
                  `🛢️ *Grade:* ${grade}\n` +
                  `📦 *Quantity:* ${qty}\n` +
                  `📍 *Location:* ${city}\n\n` +
                  `Baraye meharbani aaj ka rate aur delivery confirm kar dein.`;

      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, "_blank");
    });

    renderProducts();
    updateCartUI();
  </script>
</body>
</html>
