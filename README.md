!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aurelia Watches: Kedai Jam Tangan Mewah</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" />
    <style>
        /* Tetapan Font & Warna Utama */
        body {
            font-family: 'Inter', sans-serif;
            color: #d1d5db; /* Teks kelabu muda */
            
            /* === LATAR BELAKANG ANIMASI BARU (MENIRU PRISM GLOW) === */
            /* Warna asas: #0d1117 (sangat gelap) */
            /* Dua gradient radial yang bergerak perlahan untuk efek abstrak/gelap */
            background: radial-gradient(circle at 15% 15%, rgba(44, 44, 44, 0.8) 0%, #0d1117 35%),
                        radial-gradient(circle at 85% 85%, rgba(217, 119, 6, 0.1) 0%, #0d1117 50%); /* Sentuhan cahaya Primary (Emas) */
            background-size: 300% 300%; /* Saiz yang besar untuk pergerakan perlahan */
            animation: moveBackground 180s linear infinite; /* Animasi super perlahan */
        }

        @keyframes moveBackground {
            0% { background-position: 0% 0%; }
            25% { background-position: 100% 0%; }
            50% { background-position: 100% 100%; }
            75% { background-position: 0% 100%; }
            100% { background-position: 0% 0%; }
        }

        :root {
            --color-primary: #D97706; /* Amber-600/700 (Aksen Emas) */
            --color-background-dark: #0d1117;
        }
        .text-primary { color: var(--color-primary); }
        .bg-primary { background-color: var(--color-primary); }
        .border-primary { border-color: var(--color-primary); }
        
        /* Gaya untuk Ikon Google Symbols */
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }

        /* Hapus panah gulir (scrollbar) untuk Chrome, Safari, dan Opera */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }

        /* Hapus panah gulir (scrollbar) untuk IE, Edge, dan Firefox */
        .no-scrollbar {
            -ms-overflow-style: none;  /* IE and Edge */
            scrollbar-width: none;  /* Firefox */
        }
        
        /* Style untuk menyembunyikan panah drop-down pada elemen select */
        select {
            -webkit-appearance: none;
            -moz-appearance: none;
            /* FIX: Tambahkan properti standar 'appearance' untuk kompatibilitas silang-browser */
            appearance: none; 
            background-image: url('data:image/svg+xml;utf8,<svg fill="%23d1d5db" height="24" viewBox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M7 10l5 5 5-5z"/></svg>');
            background-repeat: no-repeat;
            background-position: right 8px center;
            padding-right: 30px;
        }
        
        /* Kustomisasi gaya radio button saat checked agar sesuai dengan tema */
        input[type="radio"].checked\:text-primary:checked {
            color: var(--color-primary);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased">

    <div id="app-container" class="flex-grow flex flex-col">
        <header id="top-nav" class="p-4 flex justify-between items-center border-b border-gray-800 sticky top-0 z-10 bg-gray-900/[0.9] backdrop-blur-sm shadow-lg">
            <div class="flex items-center space-x-2">
                <span class="material-symbols-outlined text-primary" style="font-variation-settings: 'FILL' 1;">
                    watch
                </span>
                <h1 class="text-xl font-bold text-white tracking-widest">AURELIA</h1>
            </div>
            <div class="flex items-center space-x-4">
                <!-- BUTANG PENCARIAN DI ATAS HANYA MENGARAHKAN KE KATALOG -->
                <button onclick="window.location.hash = '#catalogue-page';" class="p-2 rounded-full text-gray-400 hover:text-primary transition">
                    <span class="material-symbols-outlined">
                        search
                    </span>
                </button>
            </div>
        </header>

        <div id="message-box" class="fixed top-0 left-1/2 transform -translate-x-1/2 mt-4 p-3 rounded-lg shadow-xl text-sm z-50 transition-opacity duration-300 hidden" role="alert"></div>

        <main id="content" class="flex-grow p-4 overflow-y-auto no-scrollbar pb-20">
            </main>

        <footer id="bottom-nav" class="fixed bottom-0 left-0 right-0 bg-gray-900/[0.9] backdrop-blur-sm border-t border-gray-800 shadow-xl z-20">
            <nav class="flex justify-around items-center h-16 max-w-lg mx-auto">
                <a href="#landing-page" id="landing-nav" class="flex flex-col items-center justify-center p-2 text-sm text-primary transition duration-200">
                    <span class="material-symbols-outlined" style="font-variation-settings: 'FILL' 1;">
                        home
                    </span>
                    <span class="text-xs mt-0.5">Laman Utama</span>
                </a>
                <a href="#catalogue-page" id="catalogue-nav" class="flex flex-col items-center justify-center p-2 text-sm text-gray-500 hover:text-primary transition duration-200">
                    <span class="material-symbols-outlined">
                        watch
                    </span>
                    <span class="text-xs mt-0.5">Katalog</span>
                </a>
                <a href="#cart-page" id="cart-nav" class="relative flex flex-col items-center justify-center p-2 text-sm text-gray-500 hover:text-primary transition duration-200">
                    <span class="material-symbols-outlined">
                        shopping_cart
                    </span>
                    <span id="cart-count" class="absolute top-1 right-1 bg-red-600 text-white text-xs font-bold rounded-full h-4 w-4 flex items-center justify-center opacity-0 transition-opacity duration-300">
                        0
                    </span>
                    <span class="text-xs mt-0.5">Keranjang</span>
                </a>
                <a href="#track-page" id="track-nav" class="flex flex-col items-center justify-center p-2 text-sm text-gray-500 hover:text-primary transition duration-200">
                    <span class="material-symbols-outlined">
                        pin_drop
                    </span>
                    <span class="text-xs mt-0.5">Jejak Pesanan</span>
                </a>
            </nav>
        </footer>
    </div>

    <div id="modal-container" class="fixed inset-0 bg-black bg-opacity-75 z-30 hidden items-center justify-center p-4">
        <div id="detail-modal" class="bg-gray-800/[0.9] backdrop-blur-sm p-6 rounded-xl shadow-2xl w-full max-w-md transform transition-all duration-300 scale-95 opacity-0">
            </div>
    </div>


<script>
    // --- Data Model Simulasi ---
    let cart = []; // Struktur: { productId: 'R001', quantity: 1 }
    const products = [
        // 4 Produk Sedia Ada
        { id: 'R001', name: 'Rolex Submariner Date', price: 55000, desc: 'Jam tangan penyelam klasik dengan bezel seramik hitam dan pergerakan automatik.', img: 'https://placehold.co/400x400/18181b/D97706?text=Rolex+Submariner', serialNumber: 'SN-R001-A23X', storageLocation: 'Gudang Utama, Rak A-01' },
        { id: 'O002', name: 'Omega Speedmaster Moonwatch', price: 32000, desc: 'Jam tangan kronograf legenda yang dipakai di bulan. Kaca hesalit dan tali NATO.', img: 'https://placehold.co/400x400/18181b/D97706?text=Omega+Speedmaster', serialNumber: 'SN-O002-B45Y', storageLocation: 'Pameran Butik, Kabinet 3' },
        { id: 'T003', name: 'Tag Heuer Carrera Calibre 5', price: 15000, desc: 'Jam tangan yang elegan dan sporty, sesuai untuk pemakaian harian. Dail biru metalik.', img: 'https://placehold.co/400x400/18181b/D97706?text=Tag+Heuer+Carrera', serialNumber: 'SN-T003-C67Z', storageLocation: 'Gudang Utama, Rak B-05' },
        { id: 'H004', name: 'Hublot Big Bang Unico', price: 120000, desc: 'Jam tangan pernyataan besar dengan reka bentuk kerangka yang terbuka dan tali getah.', img: 'https://placehold.co/400x400/18181b/D97706?text=Hublot+Big+Bang', serialNumber: 'SN-H004-D89W', storageLocation: 'Peti Keselamatan Butik' },
        
        // 16 Produk Baharu (Menjadikan Jumlah 20)
        { id: 'B005', name: 'Breguet Classique 7147', price: 95000, desc: 'Jam tangan klasik yang sangat tipis dengan dail berukir "grand feu" enamel.', img: 'https://placehold.co/400x400/18181b/D97706?text=Breguet+Classique', serialNumber: 'SN-B005-E10R', storageLocation: 'Peti Besi Vault, Bilik 2' },
        { id: 'J006', name: 'JLC Reverso Tribute Duoface', price: 78000, desc: 'Jam tangan ikonik dengan kerangka boleh balik yang menampilkan dua zon masa.', img: 'https://placehold.co/400x400/18181b/D97706?text=JLC+Reverso', serialNumber: 'SN-J006-F11S', storageLocation: 'Gudang Utama, Rak C-02' },
        { id: 'A007', name: 'AP Royal Oak Selfwinding', price: 180000, desc: 'Jam tangan sukan mewah yang terkenal dengan bezel oktagon dan tali tangan bersepadu.', img: 'https://placehold.co/400x400/18181b/D97706?text=AP+Royal+Oak', serialNumber: 'SN-A007-G12T', storageLocation: 'Peti Keselamatan Butik' },
        { id: 'P008', name: 'Patek Philippe Calatrava', price: 150000, desc: 'Lambang keanggunan, jam tangan pakaian yang ringkas dan abadi dengan pergerakan mekanikal.', img: 'https://placehold.co/400x400/18181b/D97706?text=Patek+Calatrava', serialNumber: 'SN-P008-H13U', storageLocation: 'Peti Besi Vault, Bilik 1' },
        { id: 'C009', name: 'Cartier Tank Must', price: 21000, desc: 'Jam tangan segi empat yang ikonik, reka bentuk yang diilhamkan oleh kereta kebal Perancis.', img: 'https://placehold.co/400x400/18181b/D97706?text=Cartier+Tank', serialNumber: 'SN-C009-I14V', storageLocation: 'Pameran Butik, Kabinet 4' },
        { id: 'I010', name: 'IWC Portugieser Chronograph', price: 48000, desc: 'Kronograf dengan dail bersih dan elegan, angka Arab yang timbul, dan dua sub-dail.', img: 'https://placehold.co/400x400/18181b/D97706?text=IWC+Portugieser', serialNumber: 'SN-I010-J15W', storageLocation: 'Gudang Utama, Rak D-08' },
        { id: 'G011', name: 'Grand Seiko Spring Drive "Snowflake"', price: 35000, desc: 'Terkenal dengan dail putih bertekstur yang menyerupai salji di Jepun, menggunakan pergerakan Spring Drive.', img: 'https://placehold.co/400x400/18181b/D97706?text=GS+Snowflake', serialNumber: 'SN-G011-K16X', storageLocation: 'Pameran Butik, Kabinet 5' },
        { id: 'L012', name: 'Longines Master Collection Day-Date', price: 12500, desc: 'Jam tangan automatik yang mempamerkan hari dan tarikh, dengan dail barli yang halus.', img: 'https://placehold.co/400x400/18181b/D97706?text=Longines+Master', serialNumber: 'SN-L012-L17Y', storageLocation: 'Gudang Utama, Rak E-11' },
        { id: 'Z013', name: 'Zenith Chronomaster El Primero', price: 45000, desc: 'Kronograf berkelajuan tinggi dengan pergerakan legendaris El Primero yang beroperasi pada 36,000 vph.', img: 'https://placehold.co/400x400/18181b/D97706?text=Zenith+El+Primero', serialNumber: 'SN-Z013-M18Z', storageLocation: 'Peti Besi Vault, Bilik 3' },
        { id: 'P014', name: 'Panerai Luminor Base Logo', price: 28000, desc: 'Jam tangan bersaiz besar dengan pengawal mahkota yang ikonik dan mudah dibaca.', img: 'https://placehold.co/400x400/18181b/D97706?text=Panerai+Luminor', serialNumber: 'SN-P014-N19A', storageLocation: 'Pameran Butik, Kabinet 6' },
        { id: 'B015', name: 'Breitling Navitimer B01 Chronograph', price: 38000, desc: 'Kronograf penerbangan dengan peraturan slaid pilot untuk pengiraan penerbangan.', img: 'https://placehold.co/400x400/18181b/D97706?text=Breitling+Navitimer', serialNumber: 'SN-B015-O20B', storageLocation: 'Gudang Utama, Rak F-03' },
        { id: 'V016', name: 'Vacheron Constantin Overseas', price: 165000, desc: 'Jam tangan sukan yang elegan dengan bezel berbentuk Maltese dan ketahanan air yang unggul.', img: 'https://placehold.co/400x400/18181b/D97706?text=VC+Overseas', serialNumber: 'SN-V016-P21C', storageLocation: 'Peti Keselamatan Butik' },
        { id: 'M017', name: 'Montblanc Heritage Automatic', price: 11000, desc: 'Reka bentuk yang diilhamkan oleh jam tangan Minerva dari tahun 40-an dan 50-an, dengan dail perak melengkung.', img: 'https://placehold.co/400x400/18181b/D97706?text=Montblanc+Heritage', serialNumber: 'SN-M017-Q22D', storageLocation: 'Gudang Utama, Rak G-10' },
        { id: 'U018', name: 'Ulysse Nardin Marine Torpilleur', price: 60000, desc: 'Jam tangan yang terinspirasi oleh kronometer marin, terkenal dengan ketepatan dan dail yang mudah dibaca.', img: 'https://placehold.co/400x400/18181b/D97706?text=UN+Marine', serialNumber: 'SN-U018-R23E', storageLocation: 'Pameran Butik, Kabinet 7' },
        { id: 'G019', name: 'Girard-Perregaux Laureato', price: 72000, desc: 'Jam tangan sukan mewah yang bergaya tahun 70-an dengan bezel segi lapan dan dail "Clous de Paris".', img: 'https://placehold.co/400x400/18181b/D97706?text=GP+Laureato', serialNumber: 'SN-G019-S24F', storageLocation: 'Peti Besi Vault, Bilik 4' },
        { id: 'C020', name: 'Chopard Mille Miglia Classic', price: 25000, desc: 'Kronograf yang diilhamkan oleh perlumbaan kereta klasik, dengan reka bentuk vintaj yang sporty.', img: 'https://placehold.co/400x400/18181b/D97706?text=Chopard+Mille+Miglia', serialNumber: 'SN-C020-T25G', storageLocation: 'Gudang Utama, Rak H-09' }
    ];

    // Riwayat pesanan sekarang bermula sebagai array KOSONG
    const orderHistory = []; 

    // --- Utility Functions ---

    // Fungsi untuk mendapatkan jenama (kata pertama dari nama produk)
    const getBrand = (productName) => productName.split(' ')[0];

    // Fungsi untuk menampilkan pesan kustom
    function showMessage(message, isError = false) {
        const msgBox = document.getElementById('message-box');
        msgBox.textContent = message;
        
        // Hapus kelas warna sebelumnya
        msgBox.classList.remove('hidden', 'bg-red-900', 'text-red-300', 'bg-green-900', 'text-green-300', 'opacity-0');
        
        // Terapkan kelas warna berdasarkan status
        if (isError) {
            msgBox.classList.add('bg-red-900', 'text-red-300');
        } else {
            msgBox.classList.add('bg-green-900', 'text-green-300');
        }
        
        msgBox.classList.remove('hidden');
        setTimeout(() => {
            msgBox.classList.add('opacity-100', 'scale-100');
        }, 10); // Mulakan animasi

        // Sembunyikan pesan setelah 4 detik
        setTimeout(() => {
            msgBox.classList.remove('opacity-100', 'scale-95');
            msgBox.classList.add('opacity-0', 'scale-95');
            setTimeout(() => {
                msgBox.classList.add('hidden');
            }, 300); // Tunggu transisi selesai
        }, 4000);
    }

    // Fungsi format mata wang
    const formatCurrency = (amount) => {
        return new Intl.NumberFormat('ms-MY', { 
            style: 'currency', 
            currency: 'MYR', 
            minimumFractionDigits: 2 
        }).format(amount);
    };

    // --- Cart Management ---

    const updateCartCount = () => {
        const cartCountElement = document.getElementById('cart-count');
        const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
        
        cartCountElement.textContent = totalItems;
        if (totalItems > 0) {
            cartCountElement.classList.remove('opacity-0');
        } else {
            cartCountElement.classList.add('opacity-0');
        }
    };

    const addToCart = (productId) => {
        const existingItem = cart.find(item => item.productId === productId);
        
        if (existingItem) {
            existingItem.quantity += 1;
        } else {
            cart.push({ productId, quantity: 1 });
        }
        updateCartCount();
        showMessage('Produk ditambahkan ke keranjang!', false);
    };

    const removeFromCart = (productId) => {
        const index = cart.findIndex(item => item.productId === productId);
        if (index !== -1) {
            cart.splice(index, 1);
            updateCartCount();
            renderCartPage();
            showMessage('Produk dihapus dari keranjang.', false);
        }
    };

    const updateCartQuantity = (productId, quantity) => {
        const item = cart.find(item => item.productId === productId);
        if (item) {
            item.quantity = quantity;
            if (item.quantity <= 0) {
                removeFromCart(productId);
            }
            updateCartCount();
            renderCartPage();
        }
    };
    
    // --- FUNGSI CHECKOUT ---
    const processCheckout = () => {
        // Mendapatkan kaedah pembayaran yang dipilih
        const selectedPaymentMethod = document.querySelector('input[name="payment"]:checked')?.value || 'credit_card';
        
        if (cart.length === 0) {
            showMessage('Keranjang Anda kosong! Sila tambah item sebelum membuat pembayaran.', true);
            return;
        }

        let totalAmount = 0;
        const purchasedItems = [];

        // 1. Kumpulkan semua detail item dari keranjang
        cart.forEach(cartItem => {
            const product = products.find(p => p.id === cartItem.productId);
            if (!product) return;
            
            const subtotal = product.price * cartItem.quantity;
            totalAmount += subtotal;

            purchasedItems.push({ 
                name: product.name, 
                quantity: cartItem.quantity,
                serialNumber: product.serialNumber, 
                purchaseLocation: product.storageLocation
            });
        });

        // 2. Hitung jumlah total
        const salesTax = totalAmount * 0.06; // Contoh 6% Cukai Jualan
        const shippingFee = 10.00; // Kos Penghantaran Tetap (Simulasi)
        const grandTotal = totalAmount + salesTax + shippingFee; // TAMBAH KOS PENGHANTARAN
        
        // 3. Simulasikan pembuatan Pesanan Baru
        const newOrderId = 'ORD' + (orderHistory.length + 1).toString().padStart(3, '0');
        const today = new Date().toISOString().slice(0, 10);

        // 4. Tambahkan pesanan baru ke sejarah pesanan
        orderHistory.unshift({ 
            id: newOrderId, 
            date: today, 
            total: grandTotal, 
            status: 'Dalam Proses', 
            paymentMethod: selectedPaymentMethod,
            items: purchasedItems 
        });

        // 5. Kosongkan keranjang dan perbarui tampilan
        cart = []; 
        updateCartCount(); 
        renderCartPage();

        showMessage(`Pembelian Berjaya! Menggunakan ${selectedPaymentMethod.toUpperCase().replace('_', ' ')}. Pesanan anda kini Dalam Proses.`, false);
    };


    // --- Modal Management (Product Details & Order Details) ---

    const openModal = (htmlContent) => {
        const modalContainer = document.getElementById('modal-container');
        const detailModal = document.getElementById('detail-modal');

        detailModal.innerHTML = htmlContent;
        modalContainer.classList.remove('hidden');
        modalContainer.classList.add('flex');
        
        // Mulakan transisi
        setTimeout(() => {
            detailModal.classList.remove('opacity-0', 'scale-95');
            detailModal.classList.add('opacity-100', 'scale-100');
        }, 10);
    };

    const closeModal = () => {
        const modalContainer = document.getElementById('modal-container');
        const detailModal = document.getElementById('detail-modal');

        // Mulakan transisi keluar
        detailModal.classList.remove('opacity-100', 'scale-100');
        detailModal.classList.add('opacity-0', 'scale-95');

        setTimeout(() => {
            modalContainer.classList.remove('flex');
            modalContainer.classList.add('hidden');
        }, 300); // Tunggu transisi selesai
    };

    const showProductDetails = (productId) => {
        const product = products.find(p => p.id === productId);
        if (!product) return;

        const html = `
            <div class="flex justify-between items-center mb-4 border-b border-gray-700 pb-3">
                <h3 class="text-xl font-bold text-primary">${product.name}</h3>
                <button onclick="closeModal()" class="text-gray-400 hover:text-white transition">
                    <span class="material-symbols-outlined">close</span>
                </button>
            </div>
            <img src="${product.img}" alt="${product.name}" class="w-full h-auto object-cover rounded-lg mb-4">
            <p class="text-lg font-semibold text-white mb-2">${formatCurrency(product.price)}</p>
            <p class="text-sm text-gray-400 mb-6">${product.desc}</p>
            
            <button onclick="addToCart('${product.id}'); closeModal();" class="luxury-button w-full py-2 rounded-md bg-primary text-gray-900 hover:bg-opacity-90 transition flex items-center justify-center space-x-2">
                <span class="material-symbols-outlined text-base">add_shopping_cart</span>
                <span>Tambah ke Keranjang</span>
            </button>
        `;
        openModal(html);
    };

    const showOrderDetailsModal = (orderId) => {
        const order = orderHistory.find(o => o.id === orderId);
        if (!order) return;

        let itemsHtml = order.items.map(item => `
            <div class="mb-3 p-3 bg-gray-700/[0.7] rounded-md"> <p class="text-white font-semibold">${item.name} (x${item.quantity})</p>
                <p class="text-sm text-gray-400 mt-1">Nombor Siri: <span class="text-primary font-medium">${item.serialNumber || 'N/A'}</span></p>
                <p class="text-sm text-gray-400">Lokasi Pembelian Awal: ${item.purchaseLocation || 'N/A'}</p>
            </div>
        `).join('');

        const html = `
            <div class="flex justify-between items-center mb-4 border-b border-gray-700 pb-3">
                <h3 class="text-xl font-bold text-primary">Butiran Pesanan #${order.id}</h3>
                <button onclick="closeModal()" class="text-gray-400 hover:text-white transition">
                    <span class="material-symbols-outlined">close</span>
                </button>
            </div>
            <div class="space-y-4 max-h-96 overflow-y-auto pr-2">
                <p class="text-sm text-gray-400">Tarikh: ${order.date}</p>
                <p class="text-2xl font-bold text-white">Jumlah: <span class="text-primary">${formatCurrency(order.total)}</span></p>
                <p class="text-sm text-gray-400">Kaedah Pembayaran: ${order.paymentMethod ? order.paymentMethod.toUpperCase().replace('_', ' ') : 'N/A'}</p>
                <div class="flex items-center space-x-2 text-sm">
                    <span class="material-symbols-outlined text-green-500 text-lg">track_changes</span>
                    <span class="font-semibold text-green-400">Status: ${order.status}</span>
                </div>

                <h4 class="font-bold text-white pt-2 border-t border-gray-700">Item yang Dibeli:</h4>
                ${itemsHtml}
            </div>
        `;
        openModal(html);
    };

    // 1. Laman Utama (Landing Page)
    const renderLandingPage = () => {
        const content = document.getElementById('content');
        content.innerHTML = `
            <div class="space-y-6">
                <div class="relative bg-gray-800/[0.8] rounded-xl overflow-hidden shadow-xl h-64 md:h-96"  style="background-image: url('https://placehold.co/800x400/18181b/D97706?text=Aurelia+Collection'); background-size: cover; background-position: center;">
                    <div class="absolute inset-0 bg-black bg-opacity-50 flex flex-col justify-end p-6">
                        <h2 class="text-3xl md:text-5xl font-extrabold text-white tracking-wider">
                            <span class="text-primary">Mewah</span> dan Abadi
                        </h2>
                        <p class="text-gray-300 mt-2 text-sm md:text-base">
                            Koleksi terbaik jam tangan mewah dari jenama terkemuka dunia.
                        </p>
                        <a href="#catalogue-page" class="mt-4 w-fit px-4 py-2 bg-primary text-gray-900 font-semibold rounded-lg text-sm hover:bg-opacity-80 transition">
                            LIHAT KOLEKSI
                        </a>
                    </div>
                </div>

                <h3 class="text-xl font-bold text-white border-b border-gray-700 pb-2 pt-4">Kategori Pilihan</h3>
                <div class="grid grid-cols-2 gap-4">
                    <div class="bg-gray-800/[0.8] p-4 rounded-lg shadow-md hover:bg-gray-700/[0.8] transition cursor-pointer" onclick="showMessage('Fungsi Filter belum diimplementasi.');"> <span class="material-symbols-outlined text-primary text-3xl mb-1">
                            timer
                        </span>
                        <p class="text-sm font-semibold">Jam Otomatik</p>
                    </div>
                    <div class="bg-gray-800/[0.8] p-4 rounded-lg shadow-md hover:bg-gray-700/[0.8] transition cursor-pointer" onclick="showMessage('Fungsi Filter belum diimplementasi.');"> <span class="material-symbols-outlined text-primary text-3xl mb-1">
                            watch_screentime
                        </span>
                        <p class="text-sm font-semibold">Kronograf</p>
                    </div>
                    <div class="bg-gray-800/[0.8] p-4 rounded-lg shadow-md hover:bg-gray-700/[0.8] transition cursor-pointer" onclick="showMessage('Fungsi Filter belum diimplementasi.');"> <span class="material-symbols-outlined text-primary text-3xl mb-1">
                            water_drop
                        </span>
                        <p class="text-sm font-semibold">Jam Penyelam</p>
                    </div>
                    <div class="bg-gray-800/[0.8] p-4 rounded-lg shadow-md hover:bg-gray-700/[0.8] transition cursor-pointer" onclick="showMessage('Fungsi Filter belum diimplementasi.');"> <span class="material-symbols-outlined text-primary text-3xl mb-1">
                            grade
                        </span>
                        <p class="text-sm font-semibold">Edisi Terhad</p>
                    </div>
                </div>
            </div>
        `;
    };

    // Fungsi untuk memaparkan grid produk yang telah ditapis/disusun
    const renderProductGrid = (productsToDisplay) => {
        const gridContainer = document.getElementById('product-grid');
        if (!gridContainer) return;

        let html = '';

        if (productsToDisplay.length === 0) {
            html = `<p class="text-center col-span-full text-gray-500 py-10">Tiada produk ditemui dengan kriteria yang dipilih.</p>`;
        } else {
            productsToDisplay.forEach(product => {
                html += `
                    <div class="bg-gray-800/[0.8] rounded-xl overflow-hidden shadow-lg transform hover:scale-[1.02] transition duration-300"> 
                        <img src="${product.img}" alt="${product.name}" class="w-full h-48 object-cover cursor-pointer" onclick="showProductDetails('${product.id}')">
                        <div class="p-4">
                            <h4 class="text-lg font-semibold text-white truncate">${product.name}</h4>
                            <p class="text-primary font-bold mt-1">${formatCurrency(product.price)}</p>
                            <button onclick="addToCart('${product.id}')" class="mt-3 w-full py-2 bg-primary text-gray-900 font-medium rounded-md text-sm hover:bg-opacity-90 transition">
                                Tambah
                            </button>
                            <button onclick="showProductDetails('${product.id}')" class="mt-2 w-full py-2 text-xs text-gray-400 border border-gray-700 rounded-md hover:bg-gray-700/[0.8] transition">
                                Lihat Butiran
                            </button>
                        </div>
                    </div>
                `;
            });
        }
        gridContainer.innerHTML = html;
        document.getElementById('product-count').textContent = `(${productsToDisplay.length} Produk)`;
    };


    // Fungsi sebenar untuk menapis dan menyusun produk
    const filterAndSortProducts = () => {
        const sortBy = document.getElementById('sort-by')?.value || 'default';
        const filterBrand = document.getElementById('filter-brand')?.value || 'all';

        let filtered = products;

        // 1. Logik Penapisan (Filtering) berdasarkan Jenama
        if (filterBrand !== 'all') {
            filtered = products.filter(p => getBrand(p.name) === filterBrand);
        }

        // 2. Logik Penyusunan (Sorting)
        // Gunakan .slice() untuk membuat salinan array sebelum menyusun
        const sorted = filtered.slice().sort((a, b) => {
            if (sortBy === 'price-asc') {
                return a.price - b.price;
            } else if (sortBy === 'price-desc') {
                return b.price - a.price;
            } else if (sortBy === 'name-asc') {
                return a.name.localeCompare(b.name);
            }
            return 0; // Susunan lalai
        });

        // 3. Paparkan grid produk yang baru
        renderProductGrid(sorted);
    };

    // 2. Laman Katalog (Catalogue Page)
    const renderCataloguePage = () => {
        const content = document.getElementById('content');
        
        // Dapatkan senarai jenama unik untuk dropdown penapis
        const uniqueBrands = [...new Set(products.map(p => getBrand(p.name)))].sort();
        let brandOptions = uniqueBrands.map(brand => 
            `<option value="${brand}">${brand}</option>`
        ).join('');

        let html = `
            <h2 class="text-2xl font-bold text-white mb-4 border-b border-gray-700 pb-2">
                Katalog Jam Tangan <span id="product-count"></span>
            </h2>
            
            <div class="flex space-x-4 mb-6">
                <select id="sort-by" class="bg-gray-700 text-gray-200 p-2 rounded-lg text-sm appearance-none flex-grow">
                    <option value="default">Susun mengikut...</option>
                    <option value="price-asc">Harga: Rendah ke Tinggi</option>
                    <option value="price-desc">Harga: Tinggi ke Rendah</option>
                    <option value="name-asc">Nama: A-Z</option>
                </select>
                <select id="filter-brand" class="bg-gray-700 text-gray-200 p-2 rounded-lg text-sm appearance-none flex-grow">
                    <option value="all">Semua Jenama</option>
                    ${brandOptions}
                </select>
            </div>

            <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-6">
                <!-- Grid Produk Akan Dimuatkan Di Sini Oleh renderProductGrid -->
            </div>
        `;

        content.innerHTML = html;
        
        // Lampirkan Event Listener sebenar
        document.getElementById('sort-by').addEventListener('change', filterAndSortProducts);
        document.getElementById('filter-brand').addEventListener('change', filterAndSortProducts);

        // Muatkan grid produk pada mulanya
        filterAndSortProducts();
    };

    // 3. Laman Keranjang (Cart Page)
    const renderCartPage = () => {
        const content = document.getElementById('content');
        
        if (cart.length === 0) {
            content.innerHTML = `
                <div class="text-center p-10 bg-gray-800/[0.8] rounded-xl mt-10 shadow-lg"> <span class="material-symbols-outlined text-primary text-6xl mx-auto mb-4">
                        production_quantity_limits
                    </span>
                    <h2 class="text-2xl font-bold text-white mb-2">Keranjang Anda Kosong</h2>
                    <p class="text-gray-400 mb-6">Tambahkan beberapa jam tangan mewah untuk membuat pembelian pertama Anda.</p>
                    <a href="#catalogue-page" class="px-6 py-3 bg-primary text-gray-900 font-semibold rounded-lg hover:bg-opacity-80 transition">
                        Lihat Katalog
                    </a>
                </div>
            `;
            return; 
        }

        let totalAmount = 0;
        let cartItemsHtml = '';

        cart.forEach(cartItem => {
            const product = products.find(p => p.id === cartItem.productId);
            if (!product) return;
            
            const subtotal = product.price * cartItem.quantity;
            totalAmount += subtotal;

            cartItemsHtml += `
                <div class="flex items-center space-x-4 p-4 border-b border-gray-700 last:border-b-0">
                    <img src="${product.img}" alt="${product.name}" class="w-16 h-16 object-cover rounded-md">
                    <div class="flex-grow">
                        <h4 class="text-white font-semibold">${product.name}</h4>
                        <p class="text-primary text-sm">${formatCurrency(product.price)} setiap satu</p>
                        <p class="text-gray-400 text-xs">Subtotal: ${formatCurrency(subtotal)}</p>
                    </div>
                    <div class="flex items-center space-x-2">
                        <input type="number" value="${cartItem.quantity}" min="1" 
                               onchange="updateCartQuantity('${product.id}', parseInt(this.value))"
                               class="bg-gray-700 w-16 text-center rounded-md p-1 text-sm border border-gray-600 focus:border-primary focus:ring focus:ring-primary focus:ring-opacity-50">
                        <button onclick="removeFromCart('${product.id}')" class="text-red-500 hover:text-red-400 transition p-1">
                            <span class="material-symbols-outlined text-lg">delete</span>
                        </button>
                    </div>
                </div>
            `;
        });

        const salesTax = totalAmount * 0.06; 
        const shippingFee = 10.00; // Kos Penghantaran Tetap (RM 10)
        const grandTotal = totalAmount + salesTax + shippingFee;

        content.innerHTML = `
            <h2 class="text-2xl font-bold text-white mb-6 border-b border-gray-700 pb-2">Keranjang Belanja Anda</h2>
            
            <div class="bg-gray-800/[0.8] rounded-xl shadow-lg divide-y divide-gray-700 mb-6"> ${cartItemsHtml}
            </div>

            <div class="bg-gray-800/[0.8] p-6 rounded-xl shadow-lg space-y-4"> <h3 class="text-xl font-bold text-white border-b border-gray-700 pb-2">Ringkasan & Checkout</h3>

                <div class="space-y-1 pt-2">
                    <p class="font-semibold text-primary text-sm uppercase">Alamat Penghantaran</p>
                    <p class="text-white text-sm">221B Jalan Baker, 50480</p>
                    <p class="text-white text-sm">Kuala Lumpur, Malaysia</p>
                    <a href="#" onclick="showMessage('Fungsi kemaskini alamat (Simulasi)');" class="text-xs text-gray-500 hover:text-primary underline">Ubah</a>
                </div>
                
                <hr class="border-gray-700">

                <div class="space-y-3">
                    <p class="capitalize font-semibold text-primary text-sm uppercase">Pilih Kaedah Pembayaran</p>
                    <p class="text-[10px] text-gray-500 pb-1">Sila pilih kaedah pembayaran anda di bawah.</p>
                    
                    <label class="inline-flex justify-between w-full items-center z-10 rounded-lg p-3 border border-gray-700 has-[:checked]:border-primary has-[:checked]:text-primary has-[:checked]:bg-primary/20 hover:bg-gray-700 transition-all cursor-pointer relative overflow-hidden">
                        <div class="inline-flex items-center justify-center gap-2 relative z-10">
                            <span class="material-symbols-outlined text-2xl">account_balance_wallet</span>
                            <p class="font-semibold text-white">Kad Kredit/Debit</p>
                        </div>
                        <input type="radio" name="payment" value="credit_card" class="checked:text-primary checked:ring-0 focus:ring-0 focus:ring-current" checked>
                    </label>
                    
                    <label class="inline-flex justify-between w-full items-center rounded-lg p-3 border border-gray-700 has-[:checked]:border-primary has-[:checked]:text-primary has-[:checked]:bg-primary/20 hover:bg-gray-700 transition-all cursor-pointer relative overflow-hidden">
                        <div class="inline-flex items-center justify-center gap-2 relative">
                            <span class="material-symbols-outlined text-2xl">payments</span>
                            <p class="font-semibold text-white">Google Pay</p>
                        </div>
                        <input type="radio" name="payment" value="google_pay" class="checked:text-primary checked:ring-0 focus:ring-0 focus:ring-current">
                    </label>

                    <label class="inline-flex justify-between w-full items-center rounded-lg p-3 border border-gray-700 has-[:checked]:border-primary has-[:checked]:text-primary has-[:checked]:bg-primary/20 hover:bg-gray-700 transition-all cursor-pointer relative overflow-hidden">
                        <div class="inline-flex items-center justify-center gap-2 relative">
                            <span class="material-symbols-outlined text-2xl">credit_card</span>
                            <p class="font-semibold text-white">Apple Pay</p>
                        </div>
                        <input type="radio" name="payment" value="apple_pay" class="checked:text-primary checked:ring-0 focus:ring-0 focus:ring-current">
                    </label>
                </div>
                
                <hr class="border-gray-700">

                <div class="space-y-2">
                    <p class="font-semibold text-primary text-sm uppercase">Kod Promosi?</p>
                    <form class="flex space-x-2">
                        <input type="text" placeholder="Masukkan Kod Promo" 
                               class="input_field bg-gray-700 text-white p-2 rounded-lg flex-grow border border-gray-600 focus:border-primary focus:outline-none" />
                        <button type="button" onclick="showMessage('Kod promo diterapkan! (Simulasi)');" 
                                class="px-4 py-2 bg-primary text-gray-900 font-semibold rounded-lg hover:bg-opacity-90 transition text-sm">
                            Guna
                        </button>
                    </form>
                </div>
                
                <hr class="border-gray-700">

                <div class="space-y-2 pt-2">
                    <p class="font-semibold text-primary text-sm uppercase">Detail Pembayaran</p>
                    <div class="flex justify-between text-gray-400 text-sm">
                        <span>Subtotal Item:</span>
                        <span>${formatCurrency(totalAmount)}</span>
                    </div>
                    <div class="flex justify-between text-gray-400 text-sm">
                        <span>Kos Penghantaran:</span>
                        <span>${formatCurrency(shippingFee)}</span>
                    </div>
                    <div class="flex justify-between text-gray-400 text-sm">
                        <span>Cukai Jualan (6%):</span>
                        <span>${formatCurrency(salesTax)}</span>
                    </div>
                    
                    <div class="flex justify-between font-bold text-white text-xl border-t border-gray-700 pt-4 mt-4">
                        <span>Jumlah Keseluruhan:</span>
                        <span class="text-primary">${formatCurrency(grandTotal)}</span>
                    </div>
                </div>

                <button onclick="processCheckout()" 
                        class="w-full py-3 rounded-md mt-4 bg-primary text-gray-900 hover:bg-opacity-90 transition font-bold text-lg">
                    TERUSKAN KE PEMBAYARAN
                </button>
            </div>
        `;
    };

    // 4. Laman Jejaki Pesanan (Track Page)
    const renderTrackPage = () => {
        const content = document.getElementById('content');
        
        let orderHtml = `
            <h2 class="text-2xl font-bold text-white mb-6 border-b border-gray-700 pb-2">Jejak Pesanan</h2>
            
            <div class="space-y-4">
        `;

        if (orderHistory.length === 0) {
            orderHtml += `
                <div class="text-center p-10 bg-gray-800/[0.8] rounded-xl mt-10 shadow-lg"> <span class="material-symbols-outlined text-gray-500 text-6xl mx-auto mb-4">
                        box
                    </span>
                    <p class="text-gray-400 mb-6">Anda belum membuat sebarang pesanan.</p>
                </div>
            `;
        } else {
            orderHistory.forEach(order => {
                let statusColor = 'text-yellow-500';
                let statusIcon = 'schedule';
                if (order.status === 'Dihantar') {
                    statusColor = 'text-green-500';
                    statusIcon = 'check_circle';
                } else if (order.status === 'Dibatalkan') {
                    statusColor = 'text-red-500';
                    statusIcon = 'cancel';
                }

                orderHtml += `
                    <div class="bg-gray-800/[0.8] p-4 rounded-xl shadow-lg"> <div class="flex justify-between items-start mb-2">
                            <h4 class="font-semibold text-lg text-white">Pesanan ID: ${order.id}</h4>
                            <div class="flex items-center space-x-1 ${statusColor}">
                                <span class="material-symbols-outlined text-base">${statusIcon}</span>
                                <span class="text-sm font-medium">${order.status}</span>
                            </div>
                        </div>
                        <p class="text-sm text-gray-400 mb-1">Kaedah Bayaran: ${order.paymentMethod ? order.paymentMethod.toUpperCase().replace('_', ' ') : 'N/A'}</p>
                        <p class="text-sm text-gray-400 mb-3">Tarikh Pesanan: ${order.date}</p>
                        <p class="text-primary font-bold text-xl">${formatCurrency(order.total)}</p>
                        <button onclick="showOrderDetailsModal('${order.id}')" class="mt-3 text-sm text-primary hover:underline">
                            Lihat Butiran dan Jejaki Barangan
                        </button>
                    </div>
                `;
            });
        }
        
        orderHtml += '</div>';
        content.innerHTML = orderHtml;
    };


    // --- Navigation Logic ---

    const navigate = () => {
        const hash = window.location.hash || '#landing-page';
        const targetId = hash.substring(1); 

        if (targetId === 'landing-page') {
            renderLandingPage();
        } else if (targetId === 'catalogue-page') {
            renderCataloguePage();
        } else if (targetId === 'cart-page') {
            renderCartPage();
        } else if (targetId === 'track-page') {
            renderTrackPage();
        }
        
        updateNavIcons(hash);
    };

    const updateNavIcons = (currentHash) => {
        const navLinks = document.querySelectorAll('#bottom-nav a');
        
        navLinks.forEach(link => {
            const linkHash = link.getAttribute('href');
            const icon = link.querySelector('.material-symbols-outlined');
            
            if (icon) {
                if (linkHash === currentHash) {
                    // Active state
                    link.classList.remove('text-gray-500', 'dark:text-gray-400');
                    link.classList.add('text-primary');
                    icon.style.fontVariationSettings = "'FILL' 1";
                } else {
                    // Inactive state
                    link.classList.remove('text-primary');
                    link.classList.add('text-gray-500', 'dark:text-gray-400');
                    icon.style.fontVariationSettings = "'FILL' 0";
                }
            }
        });
    };


    // Event listeners
    window.addEventListener('hashchange', navigate);

    // Initial load
    window.addEventListener('load', () => {
        if (!window.location.hash || window.location.hash === '#') {
            window.location.hash = '#landing-page';
        }
        // Tambah satu produk ke keranjang untuk demo awal
        addToCart('R001'); 
        navigate();
    });
</script>
</body>
</html>
