<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>bintang.topup - Top Up Game Murah & Cepat</title>
    <style>
        /* --- CSS VARIABLES & THEME --- */
        :root {
            --primary-red: #dc2626;
            --secondary-yellow: #facc15;
            --gold-star: #fbbf24;
            --bg-dark: #0f172a;
            --bg-card: #1e293b;
            --text-light: #f8fafc;
            --text-muted: #94a3b8;
        }

        /* --- GLOBAL STYLES & SPACE BG --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            background-image: 
                radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 40px),
                radial-gradient(white, rgba(255,255,255,.15) 1px, transparent 30px),
                radial-gradient(white, rgba(255,255,255,.1) 2px, transparent 40px);
            background-size: 550px 550px, 350px 350px, 250px 250px;
            background-position: 0 0, 40px 60px, 130px 270px;
            color: var(--text-light);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* --- HEADER & LOGO --- */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
            border-bottom: 2px solid var(--primary-red);
            margin-bottom: 40px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 24px;
            font-weight: bold;
            color: var(--text-light);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--secondary-yellow);
        }

        /* Emas Visual Bintang (SVG) */
        .star-icon {
            width: 32px;
            height: 32px;
            fill: var(--gold-star);
            filter: drop-shadow(0 0 8px var(--secondary-yellow));
        }

        /* --- MAIN LAYOUT --- */
        .grid-layout {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 30px;
        }

        @media (max-width: 768px) {
            .grid-layout {
                grid-template-columns: 1fr;
            }
        }

        .section-title {
            font-size: 20px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .section-title::before {
            content: '';
            display: inline-block;
            width: 4px;
            height: 24px;
            background: var(--primary-red);
            border-radius: 2px;
        }

        /* --- CARD STYLE --- */
        .card {
            background: var(--bg-card);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            padding: 25px;
            margin-bottom: 25px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.3);
        }

        /* Input ID Section */
        .input-group input {
            width: 100%;
            padding: 12px;
            background: rgba(15, 23, 42, 0.6);
            border: 2px solid #334155;
            border-radius: 8px;
            color: white;
            font-size: 16px;
            transition: 0.3s;
        }

        .input-group input:focus {
            outline: none;
            border-color: var(--secondary-yellow);
        }

        /* --- DIAMOND SHOWCASE (ETALASE) --- */
        .diamond-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            gap: 15px;
        }

        .diamond-item {
            background: rgba(15, 23, 42, 0.5);
            border: 2px solid #334155;
            border-radius: 10px;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .diamond-item:hover {
            transform: translateY(-3px);
            border-color: var(--primary-red);
        }

        .diamond-item.selected {
            border-color: var(--secondary-yellow);
            background: rgba(250, 204, 21, 0.1);
            box-shadow: 0 0 15px rgba(250, 204, 21, 0.2);
        }

        .dm-amount {
            font-weight: bold;
            font-size: 18px;
            color: var(--secondary-yellow);
            margin-bottom: 5px;
        }

        .dm-price {
            font-size: 14px;
            color: var(--text-light);
        }

        /* --- PAYMENT METHOD --- */
        .payment-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
        }

        .payment-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(15, 23, 42, 0.5);
            border: 2px solid #334155;
            border-radius: 10px;
            padding: 15px;
            cursor: pointer;
            transition: 0.2s;
        }

        .payment-item:hover {
            border-color: var(--primary-red);
        }

        .payment-item.selected {
            border-color: var(--secondary-yellow);
            background: rgba(250, 204, 21, 0.1);
        }

        .payment-logo {
            font-weight: 800;
            font-style: italic;
            font-size: 18px;
            letter-spacing: -0.5px;
        }

        /* Placeholder Logo dengan warna khas Brand */
        .logo-dana { color: #008cee; }
        .logo-ovo { color: #4c2a86; }
        .logo-gopay { color: #00aee5; }
        .logo-qris { color: #ffffff; background: #dc2626; padding: 2px 6px; border-radius: 4px; font-size: 12px; }

        /* --- CHECKOUT SIDEBAR --- */
        .sticky-sidebar {
            position: sticky;
            top: 20px;
        }

        .summary-line {
            display: flex;
            justify-content: space-between;
            margin-bottom: 12px;
            font-size: 14px;
        }

        .summary-total {
            border-top: 1px solid #334155;
            padding-top: 15px;
            margin-top: 15px;
            font-size: 18px;
            font-weight: bold;
        }

        .btn-checkout {
            width: 100%;
            background: var(--primary-red);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 4px 15px rgba(220, 38, 38, 0.4);
        }

        .btn-checkout:hover {
            background: #b91c1c;
            box-shadow: 0 4px 20px rgba(220, 38, 38, 0.6);
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- HEADER -->
        <header>
            <div class="logo">
                <!-- SVG Emas Bintang Visual -->
                <svg class="star-icon" viewBox="0 0 24 24">
                    <path d="M12 .587l3.668 7.431 8.2 1.192-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.857 1.4-8.168L.132 9.21l8.2-1.192L12 .587z"/>
                </svg>
                bintang<span>.topup</span>
            </div>
        </header>

        <!-- MAIN LAYOUT -->
        <div class="grid-layout">
            
            <!-- LEFT COLUMN: SELECTION -->
            <main>
                <!-- 1. Data Akun -->
                <div class="card">
                    <h2 class="section-title">1. Masukkan Game ID</h2>
                    <div class="input-group">
                        <input type="text" placeholder="Masukkan ID (Contoh: 12345678)" id="gameId">
                    </div>
                </div>

                <!-- 2. Etalase Diamond -->
                <div class="card">
                    <h2 class="section-title">2. Pilih Nominal Diamond</h2>
                    <div class="diamond-grid">
                        <div class="diamond-item" onclick="selectDiamond(this, '5 Diamond', 1000)">
                            <div class="dm-amount">5 DM</div>
                            <div class="dm-price">Rp1.000</div>
                        </div>
                        <div class="diamond-item" onclick="selectDiamond(this, '50 Diamond', 10000)">
                            <div class="dm-amount">50 DM</div>
                            <div class="dm-price">Rp10.000</div>
                        </div>
                        <div class="diamond-item" onclick="selectDiamond(this, '100 Diamond', 20000)">
                            <div class="dm-amount">100 DM</div>
                            <div class="dm-price">Rp20.000</div>
                        </div>
                        <div class="diamond-item" onclick="selectDiamond(this, '250 Diamond', 50000)">
                            <div class="dm-amount">250 DM</div>
                            <div class="dm-price">Rp50.000</div>
                        </div>
                        <div class="diamond-item" onclick="selectDiamond(this, '500 Diamond', 100000)">
                            <div class="dm-amount">500 DM</div>
                            <div class="dm-price">Rp100.000</div>
                        </div>
                        <div class="diamond-item" onclick="selectDiamond(this, '1250 Diamond', 250000)">
                            <div class="dm-amount">1250 DM</div>
                            <div class="dm-price">Rp250.000</div>
                        </div>
                        <div class="diamond-item" onclick="selectDiamond(this, '2500 Diamond', 500000)">
                            <div class="dm-amount">2500 DM</div>
                            <div class="dm-price">Rp500.000</div>
                        </div>
                    </div>
                </div>

                <!-- 3. Metode Pembayaran -->
                <div class="card">
                    <h2 class="section-title">3. Pilih Metode Pembayaran</h2>
                    <div class="payment-grid">
                        <div class="payment-item" onclick="selectPayment(this, 'DANA')">
                            <span class="payment-logo logo-dana">DANA</span>
                            <span class="pay-check">Pilih</span>
                        </div>
                        <div class="payment-item" onclick="selectPayment(this, 'OVO')">
                            <span class="payment-logo logo-ovo">OVO</span>
                            <span class="pay-check">Pilih</span>
                        </div>
                        <div class="payment-item" onclick="selectPayment(this, 'GoPay')">
                            <span class="payment-logo logo-gopay">go<sub>pay</sub></span>
                            <span class="pay-check">Pilih</span>
                        </div>
                        <div class="payment-item" onclick="selectPayment(this, 'QRIS')">
                            <span class="payment-logo logo-qris">QRIS</span>
                            <span class="pay-check">Pilih</span>
                        </div>
                    </div>
                </div>
            </main>

            <!-- RIGHT COLUMN: SIDEBAR CHECKOUT -->
            <aside class="sticky-sidebar">
                <div class="card">
                    <h2 class="section-title">Ringkasan Pembelian</h2>
                    
                    <div class="summary-line">
                        <span style="color: var(--text-muted);">Game ID:</span>
                        <span id="summary-id">-</span>
                    </div>
                    <div class="summary-line">
                        <span style="color: var(--text-muted);">Item:</span>
                        <span id="summary-item">-</span>
                    </div>
                    <div class="summary-line">
                        <span style="color: var(--text-muted);">Metode:</span>
                        <span id="summary-method">-</span>
                    </div>
                    
                    <div class="summary-line summary-total">
                        <span>Total Bayar:</span>
                        <span id="summary-total" style="color: var(--secondary-yellow);">Rp0</span>
                    </div>
                    
                    <button class="btn-checkout" onclick="processCheckout()">Bayar Sekarang</button>
                </div>
            </aside>

        </div>
    </div>

    <!-- --- JAVASCRIPT LOGIC --- -->
    <script>
        let selectedItem = null;
        let selectedPrice = 0;
        let selectedMethod = null;

        // Monitor input Game ID secara realtime
        document.getElementById('gameId').addEventListener('input', function(e) {
            document.getElementById('summary-id').innerText = e.target.value || '-';
        });

        function selectDiamond(element, itemName, price) {
            // Hapus status terpilih sebelumnya
            document.querySelectorAll('.diamond-item').forEach(item => item.classList.remove('selected'));
            
            // Set status baru
            element.classList.add('selected');
            selectedItem = itemName;
            selectedPrice = price;
            
            // Update Ringkasan
            document.getElementById('summary-item').innerText = itemName;
            document.getElementById('summary-total').innerText = 'Rp' + price.toLocaleString('id-ID');
        }

        function selectPayment(element, methodName) {
            // Hapus status terpilih sebelumnya
            document.querySelectorAll('.payment-item').forEach(item => item.classList.remove('selected'));
            
            // Set status baru
            element.classList.add('selected');
            selectedMethod = methodName;
            
            // Update Ringkasan
            document.getElementById('summary-method').innerText = methodName;
        }

        function processCheckout() {
            const gameId = document.getElementById('gameId').value;
            
            if (!gameId) {
                alert('Tolong masukkan Game ID Anda terlebih dahulu!');
                return;
            }
            if (!selectedItem) {
                alert('Silakan pilih nominal Diamond yang ingin Anda beli!');
                return;
            }
            if (!selectedMethod) {
                alert('Silakan tentukan metode pembayaran Anda!');
                return;
            }

            alert(`Transaksi Berhasil!\n\nID: ${gameId}\nItem: ${selectedItem}\nMetode: ${selectedMethod}\nTotal: Rp${selectedPrice.toLocaleString('id-ID')}\n\nTerima kasih telah melakukan top up di bintang.topup!`);
        }
    </script>
</body>
</html>
