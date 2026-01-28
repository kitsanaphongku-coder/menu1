<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบขายอาหาร</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 500px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            color: white;
            padding: 30px 20px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 28px;
            margin-bottom: 5px;
        }

        .header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .btn-sales {
            position: absolute;
            top: 20px;
            right: 20px;
            padding: 10px 20px;
            background: rgba(255,255,255,0.2);
            border: 2px solid white;
            color: white;
            border-radius: 20px;
            cursor: pointer;
            font-size: 14px;
            font-weight: bold;
            transition: all 0.3s;
        }

        .btn-sales:hover {
            background: rgba(255,255,255,0.3);
            transform: scale(1.05);
        }

        .main-tabs {
            display: flex;
            background: #f8f9fa;
            border-bottom: 2px solid #dee2e6;
        }

        .main-tab {
            flex: 1;
            padding: 18px;
            text-align: center;
            cursor: pointer;
            font-weight: bold;
            font-size: 16px;
            color: #666;
            transition: all 0.3s;
            border-bottom: 4px solid transparent;
            position: relative;
        }

        .main-tab:hover {
            background: #e9ecef;
        }

        .main-tab.active {
            color: #11998e;
            border-bottom-color: #11998e;
            background: white;
        }

        .pending-badge {
            position: absolute;
            top: 8px;
            right: 8px;
            background: #dc3545;
            color: white;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            font-weight: bold;
        }

        .page-content {
            display: none;
        }

        .page-content.active {
            display: block;
        }

        /* Order Page Styles */
        .category-tabs {
            display: flex;
            background: #f8f9fa;
            border-bottom: 2px solid #dee2e6;
        }

        .tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            font-weight: bold;
            color: #666;
            transition: all 0.3s;
            border-bottom: 3px solid transparent;
        }

        .tab:hover {
            background: #e9ecef;
        }

        .tab.active {
            color: #11998e;
            border-bottom-color: #11998e;
            background: white;
        }

        .menu-section {
            padding: 20px;
            max-height: 400px;
            overflow-y: auto;
        }

        .category-content {
            display: none;
        }

        .category-content.active {
            display: block;
        }

        .category-title {
            font-size: 20px;
            font-weight: bold;
            color: #333;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid #11998e;
        }

        .menu-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            margin-bottom: 10px;
            background: #f8f9fa;
            border-radius: 10px;
            transition: all 0.3s;
        }

        .menu-item:hover {
            background: #e9ecef;
            transform: translateX(5px);
        }

        .item-info h3 {
            font-size: 18px;
            color: #333;
            margin-bottom: 5px;
        }

        .item-info p {
            font-size: 13px;
            color: #666;
        }

        .item-controls {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .quantity-control {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .btn-qty {
            width: 30px;
            height: 30px;
            border: none;
            background: #11998e;
            color: white;
            border-radius: 50%;
            font-size: 18px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-qty:hover {
            background: #0d7a6f;
            transform: scale(1.1);
        }

        .btn-qty:active {
            transform: scale(0.95);
        }

        .quantity {
            width: 40px;
            text-align: center;
            font-weight: bold;
            font-size: 16px;
        }

        .price {
            font-weight: bold;
            color: #11998e;
            font-size: 16px;
            min-width: 70px;
            text-align: right;
        }

        /* Payment Page Styles */
        .orders-section {
            padding: 20px;
            max-height: 400px;
            overflow-y: auto;
        }

        .order-card {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 15px;
            border: 2px solid transparent;
            transition: all 0.3s;
            cursor: pointer;
        }

        .order-card:hover {
            border-color: #11998e;
            transform: translateX(5px);
        }

        .order-card.selected {
            border-color: #11998e;
            background: #e8f5f3;
        }

        .order-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .order-time {
            font-size: 14px;
            color: #666;
        }

        .order-total {
            font-size: 18px;
            font-weight: bold;
            color: #11998e;
        }

        .order-items {
            font-size: 13px;
            color: #666;
            padding-left: 10px;
        }

        .order-item-line {
            padding: 3px 0;
        }

        .select-checkbox {
            width: 20px;
            height: 20px;
            cursor: pointer;
        }

        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: #999;
        }

        .empty-state-icon {
            font-size: 64px;
            margin-bottom: 20px;
        }

        /* Action Section */
        .action-section {
            padding: 20px;
            background: #f8f9fa;
            border-top: 2px dashed #ddd;
        }

        .total-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .total-label {
            font-size: 20px;
            font-weight: bold;
            color: #333;
        }

        .total-amount {
            font-size: 24px;
            font-weight: bold;
            color: #11998e;
        }

        .btn-group {
            display: flex;
            gap: 10px;
        }

        .btn {
            flex: 1;
            padding: 18px;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-add-order {
            width: 100%;
            padding: 18px;
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(17, 153, 142, 0.4);
        }

        .btn-add-order:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(17, 153, 142, 0.6);
        }

        .btn-add-order:disabled {
            background: #ccc;
            cursor: not-allowed;
            box-shadow: none;
        }

        .btn-pay {
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            color: white;
            box-shadow: 0 4px 15px rgba(17, 153, 142, 0.4);
        }

        .btn-pay:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(17, 153, 142, 0.6);
        }

        .btn-pay:disabled {
            background: #ccc;
            cursor: not-allowed;
            box-shadow: none;
        }

        .btn-delete {
            background: #dc3545;
            color: white;
            box-shadow: 0 4px 15px rgba(220, 53, 69, 0.4);
        }

        .btn-delete:hover {
            background: #c82333;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(220, 53, 69, 0.6);
        }

        .btn-delete:disabled {
            background: #ccc;
            cursor: not-allowed;
            box-shadow: none;
        }

        /* Modal Styles */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.8);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            max-width: 400px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            animation: slideUp 0.3s ease-out;
        }

        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .modal-content h2 {
            color: #333;
            margin-bottom: 10px;
            font-size: 24px;
        }

        .amount-display {
            font-size: 32px;
            font-weight: bold;
            color: #11998e;
            margin-bottom: 20px;
        }

        .qr-code-container {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            min-height: 270px;
        }

        #qrcode {
            display: inline-block;
        }

        .btn-close {
            width: 100%;
            padding: 15px;
            background: #6c757d;
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-close:hover {
            background: #5a6268;
        }

        .btn-confirm {
            width: 100%;
            padding: 15px;
            background: #28a745;
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 10px;
        }

        .btn-confirm:hover {
            background: #218838;
        }

        .instruction {
            font-size: 14px;
            color: #666;
            margin-bottom: 15px;
        }

        .confirmation-notice {
            background: #d4edda;
            border: 2px solid #28a745;
            color: #155724;
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            text-align: center;
            font-weight: bold;
        }

        .order-number {
            font-size: 24px;
            color: #11998e;
            margin: 10px 0;
        }

        .success-icon {
            font-size: 48px;
            margin: 10px 0;
        }

        .success-message {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
            text-align: center;
            z-index: 1000;
            display: none;
            animation: slideUp 0.3s ease-out;
        }

        .success-message.active {
            display: block;
        }

        .overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            z-index: 999;
            display: none;
        }

        .overlay.active {
            display: block;
        }

        /* Sales Report Styles */
        .sales-report {
            text-align: left;
        }

        .sales-summary {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
        }

        .sales-summary h3 {
            color: #11998e;
            margin-bottom: 15px;
            font-size: 18px;
        }

        .summary-row {
            display: flex;
            justify-content: space-between;
            padding: 10px 0;
            border-bottom: 1px solid #dee2e6;
        }

        .summary-row:last-child {
            border-bottom: none;
            font-weight: bold;
            font-size: 18px;
            color: #11998e;
            padding-top: 15px;
            margin-top: 10px;
            border-top: 2px solid #11998e;
        }

        .sales-history {
            margin-top: 20px;
        }

        .sales-history h3 {
            color: #333;
            margin-bottom: 15px;
            font-size: 18px;
        }

        .history-item {
            background: #f8f9fa;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 10px;
        }

        .history-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            font-weight: bold;
        }

        .history-time {
            color: #666;
            font-size: 14px;
        }

        .history-total {
            color: #11998e;
            font-size: 16px;
        }

        .history-items {
            font-size: 13px;
            color: #666;
            padding-left: 10px;
        }

        .btn-reset {
            width: 100%;
            padding: 15px;
            background: #dc3545;
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 20px;
        }

        .btn-reset:hover {
            background: #c82333;
        }

        .no-sales {
            text-align: center;
            padding: 40px 20px;
            color: #999;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🍜 ระบบขายอาหาร</h1>
            <p>สั่งออเดอร์และคิดเงิน</p>
            <button class="btn-sales" onclick="showSalesReport()">📊 ยอดขาย</button>
        </div>

        <!-- Main Navigation Tabs -->
        <div class="main-tabs">
            <div class="main-tab active" onclick="switchMainTab('order')">
                📝 สั่งออเดอร์
            </div>
            <div class="main-tab" onclick="switchMainTab('payment')">
                💳 คิดเงิน
                <span class="pending-badge" id="pendingBadge" style="display: none;">0</span>
            </div>
        </div>

        <!-- Order Page -->
        <div id="orderPage" class="page-content active">
            <div class="category-tabs">
                <div class="tab active" onclick="switchCategory('hot')">🔥 อาหารร้อน</div>
                <div class="tab" onclick="switchCategory('cold')">❄️ เครื่องดื่ม</div>
            </div>

            <div class="menu-section">
                <div id="hot-menu" class="category-content active">
                    <div class="category-title">🔥 อาหารร้อน</div>
                    <div id="hotMenuItems"></div>
                </div>

                <div id="cold-menu" class="category-content">
                    <div class="category-title">❄️ เครื่องดื่ม</div>
                    <div id="coldMenuItems"></div>
                </div>
            </div>

            <div class="action-section">
                <button class="btn-add-order" id="btnAddOrder" disabled>เพิ่มออเดอร์</button>
            </div>
        </div>

        <!-- Payment Page -->
        <div id="paymentPage" class="page-content">
            <div class="orders-section" id="ordersSection">
                <!-- Pending orders will be displayed here -->
            </div>

            <div class="action-section">
                <div class="total-row">
                    <span class="total-label">ยอดรวม</span>
                    <span class="total-amount" id="totalAmount">0.00 ฿</span>
                </div>
                <div class="btn-group">
                    <button class="btn btn-delete" id="btnDelete" disabled>🗑️ ลบ</button>
                    <button class="btn btn-pay" id="btnPay" disabled>สแกนจ่าย</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Success Message Overlay -->
    <div class="overlay" id="overlay"></div>
    <div class="success-message" id="successMessage">
        <div class="success-icon">✅</div>
        <h2>เพิ่มออเดอร์สำเร็จ!</h2>
        <p id="orderSummary" style="margin-top: 10px; color: #666;"></p>
    </div>

    <!-- QR Code Modal -->
    <div class="modal" id="qrModal">
        <div class="modal-content">
            <h2>สแกนเพื่อชำระเงิน</h2>
            <div class="amount-display" id="modalAmount">0.00 ฿</div>
            <p class="instruction">สแกน QR Code ด้วยแอพธนาคาร</p>
            <div class="qr-code-container">
                <div id="qrcode"></div>
            </div>
            <button class="btn-confirm" onclick="confirmPayment()">✅ ยืนยันว่าได้รับเงินแล้ว</button>
            <button class="btn-close" onclick="closeQRModal()">ยกเลิก</button>
        </div>
    </div>

    <!-- Confirmation Modal -->
    <div class="modal" id="confirmModal">
        <div class="modal-content">
            <div class="success-icon">✅</div>
            <h2>ได้รับเงินเรียบร้อย!</h2>
            <div class="order-number" id="orderNumber">#001</div>
            <p class="instruction">ออเดอร์ของคุณได้รับการยืนยันแล้ว</p>
            
            <div class="confirmation-notice">
                <div style="margin-bottom: 10px;">📋 รายละเอียดออเดอร์</div>
                <div id="confirmedItems" style="font-weight: normal; font-size: 14px;"></div>
                <div style="margin-top: 10px; font-size: 18px;">ยอดรวม: <span id="confirmedTotal">0.00 ฿</span></div>
            </div>

            <button class="btn-confirm" onclick="closeConfirmModal()">เสร็จสิ้น</button>
        </div>
    </div>

    <!-- Sales Report Modal -->
    <div class="modal" id="salesModal">
        <div class="modal-content sales-report">
            <h2>📊 รายงานยอดขายวันนี้</h2>
            <p class="instruction" id="reportDate"></p>
            
            <div class="sales-summary">
                <h3>สรุปยอดขาย</h3>
                <div class="summary-row">
                    <span>จำนวนออเดอร์:</span>
                    <span id="totalOrders">0 ออเดอร์</span>
                </div>
                <div class="summary-row">
                    <span>อาหารร้อน:</span>
                    <span id="hotFoodTotal">0.00 ฿</span>
                </div>
                <div class="summary-row">
                    <span>เครื่องดื่ม:</span>
                    <span id="coldDrinkTotal">0.00 ฿</span>
                </div>
                <div class="summary-row">
                    <span>ยอดรวมทั้งหมด:</span>
                    <span id="grandTotal">0.00 ฿</span>
                </div>
            </div>

            <div class="sales-history">
                <h3>ประวัติการขาย</h3>
                <div id="salesHistoryList"></div>
            </div>

            <button class="btn-reset" onclick="resetDailySales()">🗑️ ล้างข้อมูลวันนี้</button>
            <button class="btn-close" onclick="closeSalesModal()">ปิด</button>
        </div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <script>
        // Menu data with categories
        const menuItems = [
            // Hot food
            { id: 1, name: 'ข้าวผัด', description: 'ข้าวผัดไข่พิเศษ', price: 45, category: 'hot' },
            { id: 2, name: 'ผัดกะเพรา', description: 'ผัดกะเพราหมูสับ', price: 50, category: 'hot' },
            { id: 3, name: 'ต้มยำกุ้ง', description: 'น้ำใส รสจัดจ้าน', price: 80, category: 'hot' },
            { id: 4, name: 'ส้มตำ', description: 'ส้มตำไทยปูปลาร้า', price: 40, category: 'hot' },
            { id: 5, name: 'ข้าวมันไก่', description: 'พร้อมน้ำจิ้ม', price: 50, category: 'hot' },
            { id: 8, name: 'ผัดไทย', description: 'ใส่ไข่และถั่วงอก', price: 45, category: 'hot' },
            { id: 9, name: 'ข้าวขาหมู', description: 'ข้าวขาหมูพะโล้', price: 55, category: 'hot' },
            // Cold drinks
            { id: 6, name: 'น้ำเปล่า', description: 'ขนาดเล็ก', price: 10, category: 'cold' },
            { id: 7, name: 'น้ำอัดลม', description: 'เย็นๆ', price: 15, category: 'cold' },
            { id: 10, name: 'ชาเย็น', description: 'หวานน้อย', price: 20, category: 'cold' },
            { id: 11, name: 'กาแฟเย็น', description: 'หวานปานกลาง', price: 25, category: 'cold' },
            { id: 12, name: 'น้ำส้ม', description: 'คั้นสด', price: 30, category: 'cold' }
        ];

        let cart = {};
        let currentCategory = 'hot';
        let currentMainTab = 'order';
        let selectedOrders = new Set();
        let currentQRCode = null;
        let currentPaymentData = null;

        // ========== MAIN TAB SWITCHING ==========
        function switchMainTab(tab) {
            currentMainTab = tab;
            
            // Update main tabs
            document.querySelectorAll('.main-tab').forEach(t => t.classList.remove('active'));
            event.target.classList.add('active');
            
            // Update pages
            document.querySelectorAll('.page-content').forEach(page => {
                page.classList.remove('active');
            });
            
            if (tab === 'order') {
                document.getElementById('orderPage').classList.add('active');
            } else {
                document.getElementById('paymentPage').classList.add('active');
                displayOrders();
                updatePaymentTotal();
            }
        }

        // ========== LOCAL STORAGE FUNCTIONS ==========
        function loadPendingOrders() {
            const saved = localStorage.getItem('pendingOrders');
            return saved ? JSON.parse(saved) : [];
        }

        function savePendingOrders(orders) {
            localStorage.setItem('pendingOrders', JSON.stringify(orders));
            updatePendingBadge();
        }

        function updatePendingBadge() {
            const orders = loadPendingOrders();
            const badge = document.getElementById('pendingBadge');
            if (orders.length > 0) {
                badge.textContent = orders.length;
                badge.style.display = 'flex';
            } else {
                badge.style.display = 'none';
            }
        }

        function loadSalesData() {
            const today = new Date().toISOString().split('T')[0];
            const savedData = localStorage.getItem(`sales_${today}`);
            return savedData ? JSON.parse(savedData) : { orders: [], date: today };
        }

        function saveSalesData(data) {
            const today = new Date().toISOString().split('T')[0];
            localStorage.setItem(`sales_${today}`, JSON.stringify(data));
        }

        // ========== ORDER PAGE FUNCTIONS ==========
        function initMenu() {
            const hotItems = menuItems.filter(item => item.category === 'hot');
            const coldItems = menuItems.filter(item => item.category === 'cold');

            document.getElementById('hotMenuItems').innerHTML = hotItems.map(item => createMenuItem(item)).join('');
            document.getElementById('coldMenuItems').innerHTML = coldItems.map(item => createMenuItem(item)).join('');
        }

        function createMenuItem(item) {
            return `
                <div class="menu-item">
                    <div class="item-info">
                        <h3>${item.name}</h3>
                        <p>${item.description}</p>
                    </div>
                    <div class="item-controls">
                        <div class="quantity-control">
                            <button class="btn-qty" onclick="decreaseQty(${item.id})">−</button>
                            <span class="quantity" id="qty-${item.id}">0</span>
                            <button class="btn-qty" onclick="increaseQty(${item.id})">+</button>
                        </div>
                        <span class="price">${item.price} ฿</span>
                    </div>
                </div>
            `;
        }

        function switchCategory(category) {
            currentCategory = category;
            
            // Update tabs
            document.querySelectorAll('.tab').forEach(tab => tab.classList.remove('active'));
            event.target.classList.add('active');
            
            // Update content
            document.querySelectorAll('.category-content').forEach(content => {
                content.classList.remove('active');
            });
            document.getElementById(`${category}-menu`).classList.add('active');
        }

        function increaseQty(itemId) {
            if (!cart[itemId]) cart[itemId] = 0;
            cart[itemId]++;
            updateOrderDisplay();
        }

        function decreaseQty(itemId) {
            if (cart[itemId] && cart[itemId] > 0) {
                cart[itemId]--;
                if (cart[itemId] === 0) delete cart[itemId];
            }
            updateOrderDisplay();
        }

        function updateOrderDisplay() {
            // Update quantities
            menuItems.forEach(item => {
                const qtyElement = document.getElementById(`qty-${item.id}`);
                if (qtyElement) {
                    qtyElement.textContent = cart[item.id] || 0;
                }
            });

            // Check if cart has items
            const hasItems = Object.keys(cart).length > 0;
            document.getElementById('btnAddOrder').disabled = !hasItems;
        }

        function addOrder() {
            if (Object.keys(cart).length === 0) return;

            const orderItems = [];
            let total = 0;

            menuItems.forEach(item => {
                if (cart[item.id]) {
                    total += item.price * cart[item.id];
                    orderItems.push({
                        ...item,
                        quantity: cart[item.id],
                        subtotal: item.price * cart[item.id]
                    });
                }
            });

            // Create order object
            const order = {
                id: Date.now(),
                timestamp: new Date().toISOString(),
                items: orderItems,
                total: total,
                status: 'pending'
            };

            // Save to pending orders
            const pendingOrders = loadPendingOrders();
            pendingOrders.push(order);
            savePendingOrders(pendingOrders);

            // Show success message
            const itemCount = orderItems.reduce((sum, item) => sum + item.quantity, 0);
            document.getElementById('orderSummary').textContent = 
                `${itemCount} รายการ | ยอดรวม ${total.toFixed(2)} ฿`;
            
            document.getElementById('overlay').classList.add('active');
            document.getElementById('successMessage').classList.add('active');

            // Clear cart
            cart = {};
            updateOrderDisplay();

            // Auto hide after 2 seconds
            setTimeout(() => {
                document.getElementById('overlay').classList.remove('active');
                document.getElementById('successMessage').classList.remove('active');
            }, 2000);
        }

        // ========== PAYMENT PAGE FUNCTIONS ==========
        function displayOrders() {
            const orders = loadPendingOrders();
            const ordersSection = document.getElementById('ordersSection');

            if (orders.length === 0) {
                ordersSection.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">📋</div>
                        <h3>ยังไม่มีออเดอร์รอชำระเงิน</h3>
                        <p style="margin-top: 10px; color: #999;">กลับไปแท็บสั่งออเดอร์เพื่อเพิ่มรายการ</p>
                    </div>
                `;
                return;
            }

            ordersSection.innerHTML = orders.map(order => {
                const time = new Date(order.timestamp).toLocaleTimeString('th-TH', {
                    hour: '2-digit',
                    minute: '2-digit'
                });
                const itemsList = order.items.map(item => 
                    `<div class="order-item-line">${item.name} x${item.quantity} = ${item.subtotal.toFixed(2)} ฿</div>`
                ).join('');

                return `
                    <div class="order-card ${selectedOrders.has(order.id) ? 'selected' : ''}" data-order-id="${order.id}">
                        <div class="order-header">
                            <div>
                                <input type="checkbox" class="select-checkbox" ${selectedOrders.has(order.id) ? 'checked' : ''} data-order-id="${order.id}">
                                <span class="order-time">⏰ ${time}</span>
                            </div>
                            <span class="order-total">${order.total.toFixed(2)} ฿</span>
                        </div>
                        <div class="order-items">
                            ${itemsList}
                        </div>
                    </div>
                `;
            }).join('');

            // Add click event listeners to order cards
            document.querySelectorAll('.order-card').forEach(card => {
                card.addEventListener('click', function(e) {
                    const orderId = parseInt(this.dataset.orderId);
                    toggleOrderSelection(orderId);
                });
            });

            // Add click event listeners to checkboxes
            document.querySelectorAll('.select-checkbox').forEach(checkbox => {
                checkbox.addEventListener('click', function(e) {
                    e.stopPropagation();
                    const orderId = parseInt(this.dataset.orderId);
                    toggleOrderSelection(orderId);
                });
            });
        }

        function toggleOrderSelection(orderId) {
            console.log('Toggle selection for order:', orderId);
            if (selectedOrders.has(orderId)) {
                selectedOrders.delete(orderId);
            } else {
                selectedOrders.add(orderId);
            }
            console.log('Selected orders:', Array.from(selectedOrders));
            displayOrders();
            updatePaymentTotal();
        }

        function updatePaymentTotal() {
            const orders = loadPendingOrders();
            let total = 0;

            selectedOrders.forEach(orderId => {
                const order = orders.find(o => o.id === orderId);
                if (order) {
                    total += order.total;
                }
            });

            document.getElementById('totalAmount').textContent = total.toFixed(2) + ' ฿';
            
            const hasSelection = selectedOrders.size > 0;
            console.log('Update payment total - has selection:', hasSelection, 'size:', selectedOrders.size);
            document.getElementById('btnPay').disabled = !hasSelection;
            document.getElementById('btnDelete').disabled = !hasSelection;
        }

        function deleteSelectedOrders() {
            console.log('Delete button clicked, selected orders:', selectedOrders.size);
            console.log('Selected order IDs:', Array.from(selectedOrders));
            
            if (selectedOrders.size === 0) {
                alert('กรุณาเลือกออเดอร์ที่ต้องการลบ');
                return;
            }

            let orders = loadPendingOrders();
            console.log('Before delete:', orders.length, 'orders');
            console.log('Orders before:', orders.map(o => o.id));
            
            orders = orders.filter(order => !selectedOrders.has(order.id));
            
            console.log('After delete:', orders.length, 'orders');
            console.log('Orders after:', orders.map(o => o.id));
            
            savePendingOrders(orders);
            
            selectedOrders.clear();
            displayOrders();
            updatePaymentTotal();
            
            alert(`ลบออเดอร์เรียบร้อยแล้ว (เหลือ ${orders.length} ออเดอร์)`);
        }

        // ========== QR CODE & PAYMENT FUNCTIONS ==========
        function crc16(str) {
            let crc = 0xFFFF;
            const strlen = str.length;
            for (let i = 0; i < strlen; i++) {
                crc ^= str.charCodeAt(i) << 8;
                for (let j = 0; j < 8; j++) {
                    if (crc & 0x8000) {
                        crc = (crc << 1) ^ 0x1021;
                    } else {
                        crc = crc << 1;
                    }
                }
            }
            return crc & 0xFFFF;
        }

        function generatePromptPayPayload(phoneNumber, amount) {
            const formattedPhone = '0066' + phoneNumber.substring(1);
            let payload = '';
            payload += '000201';
            payload += '010211';
            
            const aid = 'A000000677010111';
            const tag29_00 = '00' + aid.length.toString().padStart(2, '0') + aid;
            const tag29_01 = '01' + formattedPhone.length.toString().padStart(2, '0') + formattedPhone;
            const tag29 = tag29_00 + tag29_01;
            payload += '29' + tag29.length.toString().padStart(2, '0') + tag29;
            
            payload += '5303764';
            
            if (amount && amount > 0) {
                const amountStr = amount.toFixed(2);
                payload += '54' + amountStr.length.toString().padStart(2, '0') + amountStr;
            }
            
            payload += '5802TH';
            payload += '6304';
            
            const crcValue = crc16(payload);
            const crcHex = crcValue.toString(16).toUpperCase().padStart(4, '0');
            payload += crcHex;
            
            return payload;
        }

        function showQRCode() {
            if (selectedOrders.size === 0) return;

            const orders = loadPendingOrders();
            const selectedOrdersList = Array.from(selectedOrders).map(id => 
                orders.find(o => o.id === id)
            ).filter(o => o);

            let total = 0;
            const allItems = [];

            selectedOrdersList.forEach(order => {
                total += order.total;
                order.items.forEach(item => {
                    const existing = allItems.find(i => i.id === item.id);
                    if (existing) {
                        existing.quantity += item.quantity;
                        existing.subtotal += item.subtotal;
                    } else {
                        allItems.push({...item});
                    }
                });
            });

            // Store current payment data
            currentPaymentData = {
                orderIds: Array.from(selectedOrders),
                items: allItems,
                total: total
            };

            document.getElementById('modalAmount').textContent = total.toFixed(2) + ' ฿';

            const qrcodeContainer = document.getElementById('qrcode');
            qrcodeContainer.innerHTML = '';

            const payload = generatePromptPayPayload('0644255591', total);

            try {
                currentQRCode = new QRCode(qrcodeContainer, {
                    text: payload,
                    width: 230,
                    height: 230,
                    colorDark: '#000000',
                    colorLight: '#ffffff',
                    correctLevel: QRCode.CorrectLevel.M
                });
            } catch (error) {
                console.error('Error generating QR Code:', error);
                qrcodeContainer.innerHTML = '<p style="color: #dc3545;">ไม่สามารถสร้าง QR Code ได้<br>กรุณาลองใหม่อีกครั้ง</p>';
            }

            document.getElementById('qrModal').classList.add('active');
        }

        function closeQRModal() {
            document.getElementById('qrModal').classList.remove('active');
            currentPaymentData = null;
        }

        function confirmPayment() {
            if (!currentPaymentData) return;

            // Save to sales data
            const salesData = loadSalesData();
            const saleOrder = {
                timestamp: new Date().toISOString(),
                items: currentPaymentData.items,
                total: currentPaymentData.total
            };
            salesData.orders.push(saleOrder);
            saveSalesData(salesData);

            // Get order number
            const orderNumber = salesData.orders.length;

            // Remove from pending orders
            let pendingOrders = loadPendingOrders();
            pendingOrders = pendingOrders.filter(order => 
                !currentPaymentData.orderIds.includes(order.id)
            );
            savePendingOrders(pendingOrders);

            // Prepare confirmation display
            const itemsList = currentPaymentData.items
                .map(item => `${item.name} x${item.quantity} = ${item.subtotal.toFixed(2)} ฿`)
                .join('<br>');

            document.getElementById('orderNumber').textContent = `#${String(orderNumber).padStart(3, '0')}`;
            document.getElementById('confirmedItems').innerHTML = itemsList;
            document.getElementById('confirmedTotal').textContent = currentPaymentData.total.toFixed(2) + ' ฿';

            // Clear selection and refresh
            selectedOrders.clear();
            displayOrders();
            updatePaymentTotal();

            // Close QR modal and show confirmation
            document.getElementById('qrModal').classList.remove('active');
            document.getElementById('confirmModal').classList.add('active');
        }

        function closeConfirmModal() {
            document.getElementById('confirmModal').classList.remove('active');
            currentPaymentData = null;
        }

        // ========== SALES REPORT FUNCTIONS ==========
        function showSalesReport() {
            const salesData = loadSalesData();
            const today = new Date();
            const dateStr = today.toLocaleDateString('th-TH', { 
                year: 'numeric', 
                month: 'long', 
                day: 'numeric' 
            });

            document.getElementById('reportDate').textContent = dateStr;

            // Calculate totals
            let totalOrders = salesData.orders.length;
            let hotFoodTotal = 0;
            let coldDrinkTotal = 0;
            let grandTotal = 0;

            salesData.orders.forEach(order => {
                grandTotal += order.total;
                order.items.forEach(item => {
                    if (item.category === 'hot') {
                        hotFoodTotal += item.subtotal;
                    } else {
                        coldDrinkTotal += item.subtotal;
                    }
                });
            });

            document.getElementById('totalOrders').textContent = `${totalOrders} ออเดอร์`;
            document.getElementById('hotFoodTotal').textContent = `${hotFoodTotal.toFixed(2)} ฿`;
            document.getElementById('coldDrinkTotal').textContent = `${coldDrinkTotal.toFixed(2)} ฿`;
            document.getElementById('grandTotal').textContent = `${grandTotal.toFixed(2)} ฿`;

            // Display history
            const historyList = document.getElementById('salesHistoryList');
            if (salesData.orders.length === 0) {
                historyList.innerHTML = '<div class="no-sales">ยังไม่มีรายการขาย</div>';
            } else {
                historyList.innerHTML = salesData.orders
                    .slice()
                    .reverse()
                    .map((order, index) => {
                        const time = new Date(order.timestamp).toLocaleTimeString('th-TH', {
                            hour: '2-digit',
                            minute: '2-digit'
                        });
                        const itemsList = order.items
                            .map(item => `${item.name} x${item.quantity}`)
                            .join(', ');
                        
                        return `
                            <div class="history-item">
                                <div class="history-header">
                                    <span class="history-time">⏰ ${time}</span>
                                    <span class="history-total">${order.total.toFixed(2)} ฿</span>
                                </div>
                                <div class="history-items">${itemsList}</div>
                            </div>
                        `;
                    })
                    .join('');
            }

            document.getElementById('salesModal').classList.add('active');
        }

        function closeSalesModal() {
            document.getElementById('salesModal').classList.remove('active');
        }

        function resetDailySales() {
            if (confirm('คุณต้องการล้างข้อมูลยอดขายวันนี้ใช่หรือไม่?')) {
                const today = new Date().toISOString().split('T')[0];
                localStorage.removeItem(`sales_${today}`);
                closeSalesModal();
                alert('ล้างข้อมูลเรียบร้อยแล้ว');
            }
        }

        // ========== EVENT LISTENERS ==========
        document.getElementById('btnAddOrder').addEventListener('click', addOrder);
        document.getElementById('btnPay').addEventListener('click', showQRCode);
        document.getElementById('btnDelete').addEventListener('click', deleteSelectedOrders);

        document.getElementById('overlay').addEventListener('click', function() {
            this.classList.remove('active');
            document.getElementById('successMessage').classList.remove('active');
        });

        document.getElementById('qrModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeQRModal();
            }
        });

        document.getElementById('confirmModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeConfirmModal();
            }
        });

        document.getElementById('salesModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeSalesModal();
            }
        });

        // ========== INITIALIZE ==========
        initMenu();
        updateOrderDisplay();
        updatePendingBadge();
    </script>
</body>
</html>
