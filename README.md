<!DOCTYPE html>
<html lang="kn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KundaFresh - Super Master Admin Panel</title>
  <style>
    :root { --primary: #1e1b4b; --accent: #f97316; --bg: #f1f5f9; --card: #ffffff; --text: #0f172a; --muted: #64748b; --border: #cbd5e1; --success: #16a34a; --danger: #dc2626; --blue: #0284c7; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 60px; }
    header { background: linear-gradient(135deg, #1e1b4b 0%, #0f172a 100%); color: white; padding: 14px 16px; position: sticky; top: 0; z-index: 120; box-shadow: 0 4px 14px rgba(15,23,42,0.25); }
    .header-inner { max-width: 860px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .brand h1 { font-size: 1.2rem; font-weight: 800; }
    .brand small { font-size: 0.72rem; color: #c7d2fe; display: block; }
    .container { max-width: 860px; margin: 0 auto; padding: 14px; }

    .alert-ring-banner { padding: 11px 14px; border-radius: 12px; background: #fef08a; color: #713f12; border: 2px solid #eab308; font-size: 0.86rem; font-weight: 900; margin-bottom: 12px; display: none; cursor: pointer; animation: pulseAlert 1s infinite alternate; }
    @keyframes pulseAlert { from { transform: scale(1); } to { transform: scale(1.015); } }

    .date-bar { background: #ffffff; border: 1px solid #cbd5e1; border-radius: 14px; padding: 10px 12px; margin-bottom: 12px; display: flex; align-items: center; justify-content: space-between; gap: 8px; flex-wrap: wrap; }
    .date-controls { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
    .date-controls input[type="date"] { width: auto; padding: 6px 10px; font-size: 0.82rem; border-radius: 9px; border: 1.5px solid var(--border); }

    .stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; margin-bottom: 12px; }
    @media(min-width:640px){ .stats-grid { grid-template-columns: repeat(4, 1fr); } }
    .stat-box { background: white; padding: 11px 10px; border-radius: 13px; text-align: center; border: 1px solid #e2e8f0; }
    .stat-box small { font-size: 0.68rem; color: var(--muted); display: block; font-weight: 700; }
    .stat-box b { font-size: 1.1rem; display: block; margin-top: 3px; color: var(--primary); }

    .day-table-wrap { overflow-x: auto; margin-top: 8px; }
    table.day-table { width: 100%; border-collapse: collapse; font-size: 0.8rem; }
    table.day-table th, table.day-table td { padding: 8px 10px; border-bottom: 1px solid #e2e8f0; text-align: left; white-space: nowrap; }
    table.day-table th { background: #f8fafc; color: var(--primary); font-weight: 800; }
    table.day-table tr.clickable-day { cursor: pointer; }
    table.day-table tr.clickable-day:hover { background: #f1f5f9; }
    table.day-table tr.selected-day { background: #eef2ff; font-weight: 700; }

    .nav-pills { display: flex; gap: 6px; overflow-x: auto; padding-bottom: 4px; margin-bottom: 12px; }
    .nav-btn { padding: 8px 12px; border-radius: 10px; border: 1px solid #cbd5e1; background: white; font-weight: 800; font-size: 0.78rem; cursor: pointer; white-space: nowrap; }
    .nav-btn.active { background: var(--primary); color: white; border-color: var(--primary); }

    .card { background: var(--card); border-radius: 15px; padding: 14px; margin-bottom: 12px; border: 1px solid #e2e8f0; box-shadow: 0 2px 6px rgba(0,0,0,0.04); }
    label { font-size: 0.75rem; font-weight: 700; color: var(--primary); display: block; margin-top: 8px; margin-bottom: 4px; }
    label:first-child { margin-top: 0; }
    select, input, textarea { width: 100%; padding: 9px 11px; border: 1.5px solid var(--border); border-radius: 10px; font-size: 0.88rem; background: #fff; outline: none; }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .inline-add { display: flex; gap: 8px; margin-top: 8px; }

    .quick-tpl-wrap { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 6px; }
    .tpl-chip { padding: 5px 10px; border-radius: 8px; border: 1px solid #93c5fd; background: #eff6ff; color: #1e3a8a; font-size: 0.75rem; font-weight: 700; cursor: pointer; }
    .tpl-chip:hover { background: #dbeafe; }
    .bulk-box { margin-top: 12px; padding: 10px; border-radius: 12px; background: #f8fafc; border: 1px dashed #94a3b8; }

    .mode-switch { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; margin-bottom: 6px; }
    .mode-btn { padding: 10px; border-radius: 10px; border: 1.5px solid #cbd5e1; background: #f8fafc; font-weight: 800; font-size: 0.82rem; cursor: pointer; }
    .mode-btn.active { background: var(--primary); color: white; border-color: var(--primary); }

    .btn { background: var(--primary); color: white; border: none; padding: 9px 13px; border-radius: 10px; font-weight: 700; cursor: pointer; font-size: 0.82rem; text-decoration: none; display: inline-flex; align-items: center; justify-content: center; gap: 5px; }
    .btn-accent { background: var(--accent); }
    .btn-success { background: var(--success); }
    .btn-danger { background: var(--danger); }
    .btn-blue { background: var(--blue); }
    .btn-sm { padding: 5px 9px; font-size: 0.74rem; }

    .pill { padding: 3px 9px; border-radius: 14px; font-size: 0.7rem; font-weight: 800; background: #fef3c7; color: #92400e; }
    .pill.live, .pill.verified, .pill.done { background: #dcfce7; color: #166534; }
    .pill.soon { background: #ffedd5; color: #9a3412; }
    .pill.blocked { background: #fee2e2; color: #991b1b; }
    .pill.offline { background: #e2e8f0; color: #334155; }
    .pill.delivery { background: #e0f2fe; color: #075985; }

    .list-row { border: 1px solid #e2e8f0; border-radius: 12px; padding: 10px 12px; margin-top: 8px; background: #f8fafc; font-size: 0.84rem; }
    .row-flex { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
    .cash-highlight { font-size: 0.9rem; font-weight: 900; color: #065f46; background: #d1fae5; padding: 4px 10px; border-radius: 8px; display: inline-block; margin-top: 6px; }
    .manual-box { margin-top: 10px; padding: 10px; border: 1px dashed #94a3b8; border-radius: 10px; background: #ffffff; }
    .toast { position: fixed; top: 72px; left: 50%; transform: translateX(-50%); background: #0f172a; color: white; padding: 9px 16px; border-radius: 22px; font-size: 0.84rem; font-weight: 700; z-index: 500; display: none; }
  </style>
</head>
<body>

<div id="toast" class="toast"></div>

<header>
  <div class="header-inner">
    <div class="brand">
      <h1>🛡️ KundaFresh Master Admin</h1>
      <small>Firebase RTDB Connected • Shop ID & PIN • Withdrawals • Zone Shop Items & Services • Coupon Manager</small>
    </div>
    <div style="display:flex; gap:6px; align-items:center;">
      <button type="button" id="adminSoundToggleBtn" class="btn btn-sm btn-success" onclick="toggleAdminAlertSound()">🔔 Sound ON</button>
      <button type="button" class="btn btn-sm btn-accent" onclick="pullAdminCloud(true)">🔄 Sync</button>
    </div>
  </div>
</header>

<div class="container">
  <div id="adminAlertBanner" class="alert-ring-banner" onclick="stopAdminVisualAlert()">
    🚨 ಹೊಸ ಆರ್ಡರ್ / Ready for Pickup / Withdraw / Ad Inquiry ಅಲರ್ಟ್! ತಕ್ಷಣ ಗಮನಿಸಿ. (Stop Alert)
  </div>

  <div class="date-bar">
    <div>
      <b style="font-size:0.86rem; color:var(--primary);">📅 ದಿನಾಂಕವಾರು ವರದಿ (Date Filter):</b>
      <span id="activeDateLabel" class="pill live" style="margin-left:6px;">ಎಲ್ಲಾ ದಿನಗಳು (All Dates)</span>
    </div>
    <div class="date-controls">
      <button type="button" class="btn btn-sm btn-blue" onclick="setFilterToday()">ಇವತ್ತು (Today)</button>
      <input type="date" id="adminDatePicker" onchange="onDatePickerChange(this.value)">
      <button type="button" class="btn btn-sm" onclick="clearDateFilter()">ಎಲ್ಲಾ ದಿನಗಳು</button>
    </div>
  </div>

  <div class="stats-grid">
    <div class="stat-box"><small>Total Orders</small><b id="mOrders">0</b></div>
    <div class="stat-box"><small>Gross Sale (Order Value)</small><b id="mGmv" style="color:var(--success);">₹0</b></div>
    <div class="stat-box"><small id="mProfitLabel">Item Profit</small><b id="mProfitVal" style="color:var(--accent);">₹0</b></div>
    <div class="stat-box"><small>Active Ad Income</small><b id="mAdIncome" style="color:var(--blue);">₹0</b></div>
    <div class="stat-box"><small>Delivery Payout</small><b id="mDeliveryPayout" style="color:var(--danger);">₹0</b></div>
    <div class="stat-box"><small>Net Profit (Est.)</small><b id="mNetProfit" style="color:#065f46;">₹0</b></div>
    <div class="stat-box"><small>Riders On Duty</small><b id="mRidersDuty" style="color:#0f766e;">0</b></div>
    <div class="stat-box"><small>Selected Period</small><b id="mPeriodMode" style="font-size:0.86rem; color:#334155;">All Dates</b></div>
  </div>

  <div class="card">
    <div class="row-flex">
      <div>
        <h3 style="font-size:0.98rem;">📆 Day-wise Sale & Profit Summary</h3>
        <small style="color:var(--muted);">ಯಾವ ದಿನ ಎಷ್ಟು Sale, Profit ಮತ್ತು Payout ಆಗಿದೆ ಎಂಬ ವಿವರ</small>
      </div>
    </div>
    <div class="day-table-wrap">
      <table class="day-table">
        <thead>
          <tr>
            <th>ದಿನಾಂಕ (Date)</th>
            <th>Orders</th>
            <th>Gross Sale</th>
            <th>Item Profit</th>
            <th>Delivery Payout</th>
            <th>Net Profit</th>
          </tr>
        </thead>
        <tbody id="dayWiseTableBody"></tbody>
      </table>
    </div>
  </div>

  <div class="nav-pills">
    <button type="button" class="nav-btn active" onclick="openSection('sec-orders', this)">📦 Orders & Riders</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-withdraws', this)">💸 Withdrawals <span id="wdPendingBadge" class="pill" style="margin-left:3px;">0</span></button>
    <button type="button" class="nav-btn" onclick="openSection('sec-shop-pins', this)">🔐 Shop ID & PIN</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-rider-live', this)">🛵 Rider Live Duty, Cash & Manual Assign</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-join', this)">🤝 Join Us Apps <span id="joinPendingBadge" class="pill" style="margin-left:3px;">0</span></button>
    <button type="button" class="nav-btn" onclick="openSection('sec-coupons', this)">🎟️ Coupon Manager</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-ads', this)">📺 Ads & Duration</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-items', this)">🐟 Add & Manage Items / Services</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-pricing', this)">💰 Header Time, Profit & Charges</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-zones', this)">📍 Zones</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-riders', this)">🛡️ Rider Verify & Block</button>
    <button type="button" class="nav-btn" onclick="openSection('sec-cats', this)">🗂️ Categories</button>
  </div>

  <div id="sec-orders">
    <div class="card">
      <div class="row-flex">
        <h3 style="font-size:0.98rem;">📦 Live Orders & Rider Assign</h3>
        <select id="ordZoneFilter" onchange="renderOrdersList()" style="max-width:250px;"></select>
      </div>
      <div id="ordersListBox"></div>
    </div>
  </div>

  <!-- NEW: User & Owner Withdrawals -->
  <div id="sec-withdraws" style="display:none;">
    <div class="card">
      <div class="row-flex">
        <div>
          <h3 style="font-size:1rem;">🏪 Shop Owner Withdrawals</h3>
          <small style="color:var(--muted);">Shop Owners ಕಡೆಯಿಂದ ಬಂದ UPI / Bank Withdrawal ವಿನಂತಿಗಳು</small>
        </div>
        <select id="ownerWdStatusFilter" onchange="renderWithdrawalsSection()" style="max-width:170px;">
          <option value="ALL">ಎಲ್ಲಾ (All)</option>
          <option value="Pending">Pending</option>
          <option value="Paid">Paid</option>
          <option value="Rejected">Rejected</option>
        </select>
      </div>
      <div id="adminOwnerWithdrawBox" style="margin-top:8px;"></div>
    </div>

    <div class="card">
      <div class="row-flex">
        <div>
          <h3 style="font-size:1rem;">👤 User Withdrawals</h3>
          <small style="color:var(--muted);">Users ಕಡೆಯಿಂದ ಬಂದ UPI / Bank Withdrawal / Cashback ವಿನಂತಿಗಳು</small>
        </div>
        <select id="userWdStatusFilter" onchange="renderWithdrawalsSection()" style="max-width:170px;">
          <option value="ALL">ಎಲ್ಲಾ (All)</option>
          <option value="Pending">Pending</option>
          <option value="Paid">Paid</option>
          <option value="Rejected">Rejected</option>
        </select>
      </div>
      <div id="adminUserWithdrawBox" style="margin-top:8px;"></div>
    </div>
  </div>

  <!-- Shop Owner ID & PIN Management -->
  <div id="sec-shop-pins" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">🔐 Assign / Update Shop ID & Access PIN</h3>
      <small style="color:var(--muted);">ಪ್ರತಿಯೊಂದು ಶಾಪ್‌ಗೆ Shop ID ಮತ್ತು Owner ಲಾಗಿನ್ ಆಗಲು Access PIN ಕೊಡಿ. ಈಗಾಗಲೇ ಇರುವ Shop ID ಹಾಕಿದರೆ ಅದರ PIN ಅಪ್‌ಡೇಟ್ ಆಗುತ್ತದೆ.</small>

      <div class="grid-2" style="margin-top:8px;">
        <div>
          <label>Shop ID *</label>
          <input type="text" id="admShopIdInput" placeholder="ಉದಾ: SHOP_FISH_Z1 / JAYA09">
        </div>
        <div>
          <label>Access PIN (4–6 ಅಂಕಿ / Key) *</label>
          <input type="text" id="admShopPinInput" placeholder="ಉದಾ: 7841">
        </div>
      </div>

      <div class="grid-2">
        <div>
          <label>Shop ಹೆಸರು *</label>
          <input type="text" id="admShopNameInput" placeholder="ಉದಾ: Fresh Fish - Zone 1">
        </div>
        <div>
          <label>Category</label>
          <select id="admShopCatInput"></select>
        </div>
      </div>

      <label>Zone</label>
      <select id="admShopZoneInput"></select>

      <button type="button" class="btn btn-success" style="margin-top:12px; width:100%;" onclick="saveShopIdAndPin()">💾 Save Shop ID & PIN</button>
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">📋 Registered Shops & Access PINs</h3>
      <div id="shopPinsListBox"></div>
    </div>
  </div>

  <div id="sec-rider-live" style="display:none;">
    <div class="card">
      <div class="row-flex">
        <div>
          <h3 style="font-size:1rem;">🛵 Rider Live Duty Status, Cash & Manual Order Assign</h3>
          <small style="color:var(--muted);">ಯಾರು Duty / Offline / Out for Delivery / Waiting / Blocked ಇದ್ದಾರೆ ಎಂಬ ವಿವರ</small>
        </div>
        <select id="riderStatusFilter" onchange="renderRiderLiveMonitor()" style="max-width:210px;">
          <option value="ALL">ಎಲ್ಲಾ Riders (All)</option>
          <option value="ON_DUTY">🟢 On Duty (All Active)</option>
          <option value="OUT_FOR_DELIVERY">🚚 Delivery ಗೆ ಹೋಗಿದ್ದಾರೆ</option>
          <option value="WAITING">⏳ Duty Waiting / Free</option>
          <option value="OFFLINE">⚫ Offline</option>
          <option value="BLOCKED">🔴 Block List</option>
        </select>
      </div>
      <div id="riderLiveListBox" style="margin-top:8px;"></div>
    </div>
  </div>

  <div id="sec-join" style="display:none;">
    <div class="card">
      <div class="row-flex">
        <div>
          <h3 style="font-size:1rem;">🤝 Join Us Applications (Shop Owner & Delivery Boy)</h3>
          <small style="color:var(--muted);">WhatsApp ನಲ್ಲಿ ಬಂದ ಡಾಕ್ಯುಮೆಂಟ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಿ Manual Verify ಮಾಡಿ</small>
        </div>
        <select id="joinRoleFilter" onchange="renderJoinApplications()" style="max-width:190px;">
          <option value="ALL">ಎಲ್ಲಾ ಅರ್ಜಿಗಳು (All)</option>
          <option value="shop_owner">🏪 Shop Owner</option>
          <option value="delivery_boy">🛵 Delivery Boy</option>
        </select>
      </div>
      <div id="joinAppsListBox" style="margin-top:8px;"></div>
    </div>
  </div>

  <div id="sec-coupons" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">🎟️ Add New Coupon Code</h3>
      <small style="color:var(--muted);">ಗ್ರಾಹಕರಿಗೆ Flat ₹ ಅಥವಾ Percentage (%) ರಿಯಾಯಿತಿ ಕೂಪನ್ ರಚಿಸಿ</small>
      <div class="grid-2" style="margin-top:8px;">
        <div>
          <label>Coupon Code *</label>
          <input type="text" id="cpnCode" placeholder="ಉದಾ: FRESH25 / FIRST50">
        </div>
        <div>
          <label>Discount Type</label>
          <select id="cpnType">
            <option value="flat">💵 Flat ₹ OFF</option>
            <option value="percent">📊 Percentage (% OFF)</option>
          </select>
        </div>
      </div>
      <div class="grid-2">
        <div>
          <label>Discount Value (₹ ಅಥವಾ %) *</label>
          <input type="number" id="cpnValue" min="1" placeholder="ಉದಾ: 25 ಅಥವಾ 10">
        </div>
        <div>
          <label>Min Order Value (₹ — ಐಚ್ಛಿಕ)</label>
          <input type="number" id="cpnMinOrder" min="0" value="0" placeholder="ಉದಾ: 199">
        </div>
      </div>
      <button type="button" class="btn btn-success" style="margin-top:12px; width:100%;" onclick="addCoupon()">+ Save & Publish Coupon</button>
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">📋 Active & Paused Coupons</h3>
      <div id="couponsListBox"></div>
    </div>
  </div>

  <div id="sec-ads" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">➕ Add Image / Video Ad (Price & Duration)</h3>
      <div class="grid-3" style="margin-top:8px;">
        <div>
          <label>Media Type</label>
          <select id="admAdType">
            <option value="image">🖼️ Image Ad</option>
            <option value="video">🎬 Video Ad</option>
          </select>
        </div>
        <div>
          <label>Ad Price / Fee (₹)</label>
          <input type="number" id="admAdFee" min="0" value="1000">
        </div>
        <div>
          <label>Duration (Seconds)</label>
          <input type="number" id="admAdDuration" min="2" max="60" value="4">
        </div>
      </div>
      <label>Image ಅಥವಾ Video URL *</label>
      <input type="text" id="admAdSrc" placeholder="https://.../banner.jpg ಅಥವಾ https://.../ad.mp4">
      <button type="button" class="btn btn-success" style="margin-top:12px; width:100%;" onclick="addMediaAd()">+ Publish Ad to Slider</button>
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">📺 Active & Paused Ads</h3>
      <div id="adsListBox"></div>
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">📩 User Ad Inquiries ("Ad ತಂದುಕೊಡಿ")</h3>
      <div id="adInqListBox"></div>
    </div>
  </div>

  <div id="sec-items" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">➕ Admin Add New Item / Service to Zone Shop</h3>
      <small style="color:var(--muted);">Grocery/Fruits/Masala ಗೆ kg/gram; Dairy & Home Products ಗೆ Packet; Electric Work & Plumbing Work ಪ್ರತ್ಯೇಕ ಕ್ಯಾಟಗರಿಗಳು</small>
      <div class="grid-2" style="margin-top:8px;">
        <div>
          <label>📍 ಝೋನ್ (Zone)</label>
          <select id="admItemZone" onchange="refreshZoneShopOptions()"></select>
        </div>
        <div>
          <label>🗂️ ಕ್ಯಾಟಗರಿ (Category)</label>
          <select id="admItemCat" onchange="onAdminCatChange()"></select>
        </div>
      </div>

      <div id="quickTemplatesArea" style="margin-top:8px; display:none;">
        <label>⚡ Quick Templates (ಒತ್ತಿದರೆ ಹೆಸರು ಮತ್ತು ದರ ಬರುತ್ತದೆ — ಬದಲಾಯಿಸಬಹುದು)</label>
        <div class="quick-tpl-wrap" id="quickTplChips"></div>
      </div>

      <div class="grid-2">
        <div>
          <label>🏪 ಅಂಗಡಿ / Shop ಆಯ್ಕೆ ಮಾಡಿ</label>
          <select id="admItemShop"></select>
        </div>
        <div>
          <label>➕ ಅಥವಾ ಹೊಸ Shop ಹೆಸರು (ಐಚ್ಛಿಕ)</label>
          <input type="text" id="admNewShopName" placeholder="ಉದಾ: ಶ್ರೀ ದುರ್ಗಾ ಫ್ರೆಶ್ ಸ್ಟೋರ್">
        </div>
      </div>

      <label>ಐಟಂ / ಸೇವೆ ಹೆಸರು *</label>
      <input type="text" id="admItemName" placeholder="ಉದಾ: Fan Fitting / Tap Fitting / ತೆಂಗಿನ ಮರ / ಮಾವಿನ ಉಪ್ಪಿನಕಾಯಿ">
      <div class="grid-2">
        <div>
          <label id="admPriceLabel">500g ಬೆಲೆ (₹) *</label>
          <input type="number" id="admItemPrice" min="1" placeholder="ಉದಾ: 150">
        </div>
        <div>
          <label>ಫೋಟೋ ಲಿಂಕ್ (Image URL — ಐಚ್ಛಿಕ)</label>
          <input type="text" id="admItemImg" placeholder="https://...">
        </div>
      </div>
      <button type="button" class="btn btn-success" style="margin-top:12px; width:100%;" onclick="adminAddItem()">+ Add to Zone Shop</button>

      <div class="bulk-box">
        <label>⚡ Bulk Add (ಒಂದೇ ಸಲ ಹಲವು ಸೇವೆ / ಐಟಂ ಸೇರಿಸಿ — Comma ಅಥವಾ New Line ಮೂಲಕ)</label>
        <textarea id="admBulkInput" rows="2" placeholder="ಉದಾ: Fan Fitting:150, Holder Fitting:50, Tube Light Fitting:80"></textarea>
        <button type="button" class="btn btn-sm btn-blue" style="margin-top:8px;" onclick="adminBulkAddItems()">+ Add All to Selected Zone & Category</button>
      </div>
    </div>

    <div class="card">
      <div class="row-flex">
        <h3 style="font-size:1rem;">📋 All Catalog Items & Services (Zone & Shop wise)</h3>
        <select id="admCatalogZoneFilter" onchange="renderCatalogAdminList()" style="max-width:220px;"></select>
      </div>
      <div id="admCatalogListBox"></div>
    </div>
  </div>

  <div id="sec-pricing" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">🕒 User App Header Time / Tagline Line</h3>
      <label>User App ಹೆಡರ್‌ನಲ್ಲಿ ತೋರಿಸಬೇಕಾದ ಸಮಯ / ಸಾಲನ್ನು ಇಲ್ಲಿ ನಮೂದಿಸಿ</label>
      <input type="text" id="cfgHeaderTagline" placeholder="ಉದಾ: Morning 06:30 – 10:30 | Evening 04:30 – 08:00">
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">💰 Item Profit Mode (Fixed ಅಥವಾ Commission %)</h3>
      <div class="mode-switch">
        <button type="button" class="mode-btn active" id="modeBtn-fixed" onclick="setProfitMode('fixed')">💵 Fixed Profit (₹ / Item)</button>
        <button type="button" class="mode-btn" id="modeBtn-commission" onclick="setProfitMode('commission')">📊 Commission Base (%)</button>
      </div>
      <div id="box-fixed-profit">
        <label>Fixed Profit per Item (₹)</label>
        <input type="number" id="cfgFixedProfit" min="0" value="25">
      </div>
      <div id="box-commission-profit" style="display:none;">
        <label>Commission Rate (%)</label>
        <input type="number" id="cfgCommissionPct" min="0" max="100" step="0.5" value="15">
      </div>
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">🚚 Delivery & Service Visit Charges</h3>
      <div class="grid-2">
        <div>
          <label>Delivery Charge (₹) [Items]</label>
          <input type="number" id="cfgDelCharge" min="0" value="25">
        </div>
        <div>
          <label>Service Visit Charge (₹) [Services]</label>
          <input type="number" id="cfgServiceVisitCharge" min="0" value="50">
        </div>
      </div>
      <div class="grid-2">
        <div>
          <label>Free Delivery Above (₹)</label>
          <input type="number" id="cfgFreeAbove" min="0" value="499">
        </div>
        <div>
          <label>Packing Charge (₹)</label>
          <input type="number" id="cfgPackCharge" min="0" value="15">
        </div>
      </div>
      <div class="grid-2">
        <div>
          <label>Extra Add-on Charge (₹)</label>
          <input type="number" id="cfgExtraAddon" min="0" value="10">
        </div>
        <div>
          <label>Extra Add-on Label</label>
          <input type="text" id="cfgExtraLabel" value="Ice Box & Hygienic Add-on">
        </div>
      </div>
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">🛵 Rider Distance Payout Rates</h3>
      <div class="grid-2">
        <div>
          <label>Rider Base Rate (₹)</label>
          <input type="number" id="cfgRiderBase" min="0" value="20">
        </div>
        <div>
          <label>Rider Per KM Rate (₹/km)</label>
          <input type="number" id="cfgRiderKm" min="1" value="6">
        </div>
      </div>
      <button type="button" class="btn btn-success" style="margin-top:12px; width:100%;" onclick="saveMasterConfig()">💾 Save Header Time, Profit & Charges</button>
    </div>
  </div>

  <div id="sec-zones" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">📍 Add New Delivery Zone</h3>
      <div class="inline-add">
        <input type="text" id="newZoneName" placeholder="ಉದಾ: Vandse - Kollur - Shankaranarayana">
        <button type="button" class="btn btn-success" onclick="addNewZone()">+ Add Zone</button>
      </div>
      <div id="zonesListBox" style="margin-top:10px;"></div>
    </div>
  </div>

  <div id="sec-riders" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">🛡️ Delivery Boy Verification & Block Control</h3>
      <div id="ridersListBox"></div>
    </div>
  </div>

  <div id="sec-cats" style="display:none;">
    <div class="card">
      <h3 style="font-size:1rem;">➕ Add New Category / Service</h3>
      <div class="grid-3" style="margin-top:8px;">
        <div>
          <label>Key (English)</label>
          <input type="text" id="newCatKey" placeholder="plumbing">
        </div>
        <div>
          <label>Icon Emoji</label>
          <input type="text" id="newCatIcon" value="🚿" maxlength="4">
        </div>
        <div>
          <label>Label</label>
          <input type="text" id="newCatLabel" placeholder="Plumbing Work">
        </div>
      </div>
      <button type="button" class="btn btn-success" style="margin-top:10px; width:100%;" onclick="addNewCategory()">+ Add Category</button>
    </div>

    <div class="card">
      <h3 style="font-size:1rem;">🗂️ Go Live / Soon Toggle (All Categories)</h3>
      <div id="catsListBox"></div>
    </div>
  </div>
</div>

<script>
  const RTDB_BASE = "https://hudkoreels-22c3d-default-rtdb.firebaseio.com/kundafresh_rtdb";
  const ORDERS_KEY = "kundafresh_pro_orders_v1";
  const CATALOG_KEY = "kundafresh_pro_catalog_v2";
  const SHOPS_KEY = "kundafresh_master_shops_v1";
  const ADS_KEY = "kundafresh_media_ads_v1";
  const AD_INQ_KEY = "kundafresh_ad_inquiries_v1";
  const JOIN_REQ_KEY = "kundafresh_join_requests_v1";
  const COUPONS_KEY = "kundafresh_master_coupons_v1";
  const ZONES_KEY = "kundafresh_master_zones_v1";
  const RIDERS_KEY = "kundafresh_master_riders_v1";
  const CATS_KEY = "kundafresh_master_cats_v1";
  const CONFIG_KEY = "kundafresh_master_config_v1";
  const RATE_KEY = "kundafresh_rider_rates_v1";
  const ADMIN_SOUND_KEY = "kundafresh_admin_sound_enabled";
  const OWNER_WITHDRAW_KEY = "kundafresh_owner_withdraws_v1";
  const USER_WITHDRAW_KEY = "kundafresh_user_withdraws_v1";

  const WEIGHT_CATS = ["fish", "chicken", "grocery", "fruits", "masala"];
  const PACKET_CATS = ["dairy", "home_products"];
  const SERVICE_CATS = ["electric", "plumbing", "climber", "grass_cutting"];
  const CUT_CATS = ["fish", "chicken"];

  const QUICK_TEMPLATES = {
    electric: [
      { name: "Fan Fitting", price: 150 },
      { name: "Holder Fitting", price: 50 },
      { name: "Tube Light Fitting", price: 80 },
      { name: "Switch / Socket Repair", price: 60 },
      { name: "MCB / Fuse Checkup", price: 120 },
      { name: "Motor / Starter Check", price: 200 }
    ],
    plumbing: [
      { name: "Tap Fitting", price: 70 },
      { name: "Wash Basin Fitting", price: 200 },
      { name: "Sink Fitting", price: 220 },
      { name: "Flush Tank Repair", price: 180 },
      { name: "Water Tank Cleaning", price: 350 }
    ],
    climber: [
      { name: "ತೆಂಗಿನ ಮರ (Coconut Tree)", price: 60 },
      { name: "ಅಡಿಕೆ ಮರ (Arecanut Tree)", price: 35 },
      { name: "ಮರದ ಗೆಲ್ಲು ಕತ್ತರಿಸುವುದು", price: 250 }
    ],
    grass_cutting: [
      { name: "Grass Cutting (Brush Cutter)", price: 250 },
      { name: "Half Day Grass Cutting (4 Hrs)", price: 900 },
      { name: "Full Day Grass Cutting (8 Hrs)", price: 1600 }
    ],
    dairy: [
      { name: "ಹಾಲು ಪ್ಯಾಕೆಟ್ (Milk)", price: 24 },
      { name: "ಮೊಸರು ಪ್ಯಾಕೆಟ್ (Curd)", price: 30 },
      { name: "ಬೆಣ್ಣೆ / ತುಪ್ಪ ಪ್ಯಾಕ್", price: 120 }
    ],
    home_products: [
      { name: "ಮಾವಿನ ಉಪ್ಪಿನಕಾಯಿ (Mango Pickle)", price: 120 },
      { name: "ಅಕ್ಕಿ ಹಪ್ಪಳ (Rice Happala)", price: 70 },
      { name: "ರಾಗಿ ಹಪ್ಪಳ (Ragi Happala)", price: 75 }
    ]
  };

  const DEFAULT_COUPONS = [
    { id: "cpn_fresh25", code: "FRESH25", type: "flat", value: 25, minOrder: 0, active: true },
    { id: "cpn_first50", code: "FIRST50", type: "flat", value: 50, minOrder: 0, active: true }
  ];

  const DEFAULT_MEDIA_ADS = [
    { id: "m_ad_1", type: "image", src: "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=900&q=80", fee: 1000, durationSec: 4, active: true },
    { id: "m_ad_2", type: "video", src: "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4", fee: 2000, durationSec: 6, active: true }
  ];
  const DEFAULT_ZONES = ["Bagvadi - Hemmadi - Noojadi - Haklady", "Kundapura - Koteshwara - Tekkatte"];
  const DEFAULT_SHOPS = [
    { id: "JAYA09", shopId: "JAYA09", name: "Jayalakshmi Fresh Fish", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", cat: "fish", pin: "1111" },
    { id: "JAYAELEC01", shopId: "JAYAELEC01", name: "Jayalakshmi Electric", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", cat: "electric", pin: "2222" },
    { id: "JAYAPLUMB01", shopId: "JAYAPLUMB01", name: "Jayalakshmi Plumbing", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", cat: "plumbing", pin: "3333" },
    { id: "SHOP_CHICKEN_Z1", shopId: "SHOP_CHICKEN_Z1", name: "ಬಗ್ವಾಡಿ ಫ್ರೆಶ್ ಚಿಕನ್ ಸೆಂಟರ್", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", cat: "chicken", pin: "5294" },
    { id: "SHOP_FISH_Z2", shopId: "SHOP_FISH_Z2", name: "ಕುಂದಾಪುರ ತಾಜಾ ಮೀನು ಮಳಿಗೆ", zone: "Kundapura - Koteshwara - Tekkatte", cat: "fish", pin: "8319" }
  ];
  const DEFAULT_RIDERS = [
    { id: "RIDER_1", code: "KF-R01", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", verified: true, blocked: false, dutyStatus: "ON_DUTY", cashSettledOffset: 0 },
    { id: "RIDER_2", code: "KF-R02", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", verified: true, blocked: false, dutyStatus: "ON_DUTY", cashSettledOffset: 0 },
    { id: "RIDER_3", code: "KF-R03", zone: "Kundapura - Koteshwara - Tekkatte", verified: false, blocked: false, dutyStatus: "OFFLINE", cashSettledOffset: 0 }
  ];
  const DEFAULT_CATS = [
    { key: "fish", icon: "🐟", label: "Fresh Fish", live: true },
    { key: "chicken", icon: "🍗", label: "Chicken", live: true },
    { key: "grocery", icon: "🛒", label: "Grocery", live: true },
    { key: "fruits", icon: "🍎", label: "Fruits", live: true },
    { key: "masala", icon: "🌶️", label: "Masala", live: true },
    { key: "dairy", icon: "🥛", label: "Dairy Products", live: true },
    { key: "home_products", icon: "🫙", label: "Home Products", live: true },
    { key: "electric", icon: "⚡", label: "Electric Work", live: true },
    { key: "plumbing", icon: "🚰", label: "Plumbing Work", live: true },
    { key: "climber", icon: "🌴", label: "Tree Climber", live: true },
    { key: "grass_cutting", icon: "🌿", label: "Grass Cutting", live: true },
    { key: "bus", icon: "🚌", label: "Bus Info", live: true }
  ];
  const DEFAULT_CONFIG = {
    headerTagline: "",
    profitMode: "fixed", fixedProfitPerItem: 25, commissionPct: 15,
    deliveryCharge: 25, serviceVisitCharge: 50, freeDeliveryAbove: 499, packingCharge: 15, extraAddonCharge: 10, extraAddonLabel: "Ice Box & Hygienic Add-on"
  };

  let currentProfitMode = "fixed";
  let selectedDateFilter = "";
  let openManualAssignRiderId = null;
  let seenAdminAlertKeys = null;
  let audioCtx = null;

  function normalizeCatsList(rawCats) {
    const arr = Array.isArray(rawCats) ? rawCats.filter(Boolean) : [];
    const expanded = [];
    arr.forEach(c => {
      if (c.key === "electric_plumb" || /electric\s*\/\s*plumb/i.test(c.label || "")) {
        if (!expanded.some(x => x.key === "electric")) {
          expanded.push({ key: "electric", icon: "⚡", label: "Electric Work", live: c.live !== false });
        }
        if (!expanded.some(x => x.key === "plumbing")) {
          expanded.push({ key: "plumbing", icon: "🚰", label: "Plumbing Work", live: c.live !== false });
        }
      } else {
        expanded.push({ ...c });
      }
    });
    DEFAULT_CATS.forEach(dc => {
      if (!expanded.some(x => x.key === dc.key)) {
        expanded.push({ ...dc });
      }
    });
    return expanded;
  }

  function inferItemCategory(item) {
    const rawCat = String(item?.cat || "").toLowerCase();
    const nm = String(item?.name || "").toLowerCase();
    if (rawCat === "electric" || rawCat === "plumbing" || rawCat === "climber" || rawCat === "grass_cutting") {
      if (rawCat === "electric" && /(tap|basin|sink|flush|pipe|plumb|tank\s*clean)/i.test(nm)) {
        return "plumbing";
      }
      return rawCat;
    }
    if (rawCat === "electric_plumb") {
      return /(tap|basin|sink|flush|pipe|plumb|tank\s*clean)/i.test(nm) ? "plumbing" : "electric";
    }
    return rawCat || "fish";
  }

  function safeNum(v, fallback = 0) {
    const n = Number(v);
    return Number.isFinite(n) ? n : fallback;
  }

  function isWeightBasedCat(catKey) { return WEIGHT_CATS.includes(catKey); }
  function isPacketCat(catKey) { return PACKET_CATS.includes(catKey); }
  function isServiceCat(catKey) { return SERVICE_CATS.includes(catKey); }
  function isCutPieceCat(catKey) { return CUT_CATS.includes(catKey); }

  function getAdminUnitLabel(catKey) {
    if (isWeightBasedCat(catKey)) return "/ 500g";
    if (isPacketCat(catKey)) return "/ Packet";
    if (catKey === "climber") return "/ ಮರ";
    if (catKey === "grass_cutting") return "/ Hr";
    return "/ Service";
  }

  function formatWeightLabel(packs) {
    const p = Math.max(1, safeNum(packs, 1));
    const grams = p * 500;
    if (grams >= 1000) {
      const kg = grams / 1000;
      return `${Number.isInteger(kg) ? kg : kg.toFixed(1)} kg (${p})`;
    }
    return `${grams}g (${p})`;
  }

  function applyQuickTemplate(name, price) {
    unlockAudioContext();
    document.getElementById("admItemName").value = name;
    document.getElementById("admItemPrice").value = String(price);
    toast(`${name} (₹${price}) ತುಂಬಲಾಗಿದೆ!`);
  }

  function onAdminCatChange() {
    const cat = document.getElementById("admItemCat")?.value || "fish";
    const lbl = document.getElementById("admPriceLabel");
    if (lbl) {
      if (isWeightBasedCat(cat)) lbl.textContent = "500g ಬೆಲೆ (₹) *";
      else if (isPacketCat(cat)) lbl.textContent = "1 Packet ಬೆಲೆ (₹) *";
      else if (cat === "climber") lbl.textContent = "1 ಮರಕ್ಕೆ ದರ (₹) *";
      else if (cat === "grass_cutting") lbl.textContent = "1 ಗಂಟೆಗೆ (Per Hr) ದರ (₹) *";
      else lbl.textContent = "Service / Rate ಬೆಲೆ (₹) *";
    }

    const tplArea = document.getElementById("quickTemplatesArea");
    const tplChips = document.getElementById("quickTplChips");
    const tpls = QUICK_TEMPLATES[cat] || [];
    if (tplArea && tplChips) {
      if (tpls.length) {
        tplArea.style.display = "block";
        tplChips.innerHTML = tpls.map(t => `<button type="button" class="tpl-chip" onclick="applyQuickTemplate('${esc(t.name)}', ${Number(t.price)})">+ ${esc(t.name)} (₹${Number(t.price)})</button>`).join("");
      } else {
        tplArea.style.display = "none";
        tplChips.innerHTML = "";
      }
    }

    refreshZoneShopOptions();
  }

  function isAdminSoundEnabled() {
    const raw = localStorage.getItem(ADMIN_SOUND_KEY);
    return raw === null ? true : raw === "true";
  }

  function updateAdminSoundBtnUI() {
    const btn = document.getElementById("adminSoundToggleBtn");
    if (!btn) return;
    const on = isAdminSoundEnabled();
    btn.className = `btn btn-sm ${on ? "btn-success" : "btn-danger"}`;
    btn.textContent = on ? "🔔 Sound ON" : "🔕 Sound OFF";
  }

  function unlockAudioContext() {
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === "suspended") audioCtx.resume().catch(() => {});
    } catch (e) {}
  }

  function playBigSirenAlert(repeats = 3) {
    if (!isAdminSoundEnabled()) return;
    unlockAudioContext();
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === "suspended") audioCtx.resume().catch(() => {});

      const now = audioCtx.currentTime;
      for (let r = 0; r < repeats; r++) {
        const start = now + r * 0.48;
        const osc1 = audioCtx.createOscillator();
        const osc2 = audioCtx.createOscillator();
        const gain = audioCtx.createGain();

        osc1.type = "sawtooth";
        osc2.type = "square";
        osc1.frequency.setValueAtTime(760, start);
        osc1.frequency.linearRampToValueAtTime(1160, start + 0.18);
        osc1.frequency.linearRampToValueAtTime(760, start + 0.36);

        osc2.frequency.setValueAtTime(500, start);
        osc2.frequency.linearRampToValueAtTime(860, start + 0.18);
        osc2.frequency.linearRampToValueAtTime(500, start + 0.36);

        gain.gain.setValueAtTime(0.001, start);
        gain.gain.exponentialRampToValueAtTime(0.42, start + 0.04);
        gain.gain.exponentialRampToValueAtTime(0.001, start + 0.4);

        osc1.connect(gain);
        osc2.connect(gain);
        gain.connect(audioCtx.destination);

        osc1.start(start);
        osc2.start(start);
        osc1.stop(start + 0.42);
        osc2.stop(start + 0.42);
      }

      if (navigator.vibrate) navigator.vibrate([300, 140, 300, 140, 400]);
    } catch (e) {}
  }

  function toggleAdminAlertSound() {
    unlockAudioContext();
    const next = !isAdminSoundEnabled();
    localStorage.setItem(ADMIN_SOUND_KEY, String(next));
    updateAdminSoundBtnUI();
    if (next) {
      playBigSirenAlert(2);
      toast("🔔 Admin Big Alert Sound ON ಆಗಿದೆ!");
    } else {
      toast("🔕 Admin Alert Sound OFF ಆಗಿದೆ.");
    }
  }

  function stopAdminVisualAlert() {
    const b = document.getElementById("adminAlertBanner");
    if (b) b.style.display = "none";
  }

  function isUserTypingOrEditing() {
    const active = document.activeElement;
    if (!active) return false;
    const tag = active.tagName;
    if (tag === "INPUT" || tag === "TEXTAREA") return true;
    if (tag === "SELECT") {
      return !["ordZoneFilter", "riderStatusFilter", "joinRoleFilter", "admCatalogZoneFilter", "ownerWdStatusFilter", "userWdStatusFilter"].includes(active.id);
    }
    return false;
  }

  function getTodayISO() {
    const now = new Date();
    const y = now.getFullYear();
    const m = String(now.getMonth() + 1).padStart(2, "0");
    const d = String(now.getDate()).padStart(2, "0");
    return `${y}-${m}-${d}`;
  }

  function extractOrderDateISO(order) {
    const raw = order?.createdAt || order?.date || order?.timestamp || order?.time || "";
    if (!raw) return getTodayISO();
    const parsed = new Date(raw);
    if (!Number.isNaN(parsed.getTime())) {
      const y = parsed.getFullYear();
      const m = String(parsed.getMonth() + 1).padStart(2, "0");
      const d = String(parsed.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    }
    const isoMatch = String(raw).match(/(\d{4}-\d{2}-\d{2})/);
    if (isoMatch) return isoMatch[1];
    return getTodayISO();
  }

  function setFilterToday() {
    const today = getTodayISO();
    selectedDateFilter = today;
    document.getElementById("adminDatePicker").value = today;
    renderAllAdmin();
  }

  function onDatePickerChange(val) {
    selectedDateFilter = val || "";
    renderAllAdmin();
  }

  function clearDateFilter() {
    selectedDateFilter = "";
    document.getElementById("adminDatePicker").value = "";
    renderAllAdmin();
  }

  async function rtdbPut(path, val) {
    try {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 5000);
      await fetch(`${RTDB_BASE}/${path}.json`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(val),
        signal: controller.signal
      });
      clearTimeout(timer);
    } catch (e) {}
  }

  async function rtdbGet(path) {
    try {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 5000);
      const res = await fetch(`${RTDB_BASE}/${path}.json`, { signal: controller.signal });
      clearTimeout(timer);
      if (!res.ok) return null;
      return await res.json();
    } catch (e) { return null; }
  }

  function getOwnerWithdraws() {
    try {
      const a = JSON.parse(localStorage.getItem(OWNER_WITHDRAW_KEY) || "[]");
      return Array.isArray(a) ? a.filter(Boolean) : [];
    } catch (e) { return []; }
  }

  function getUserWithdraws() {
    try {
      const a = JSON.parse(localStorage.getItem(USER_WITHDRAW_KEY) || "[]");
      return Array.isArray(a) ? a.filter(Boolean) : [];
    } catch (e) { return []; }
  }

  async function updateOwnerWithdrawStatus(wdId, nextStatus) {
    unlockAudioContext();
    const list = getOwnerWithdraws();
    const item = list.find(w => w && w.id === wdId);
    if (!item) return;
    item.status = nextStatus;
    item.updatedAt = new Date().toLocaleString();
    localStorage.setItem(OWNER_WITHDRAW_KEY, JSON.stringify(list));
    await rtdbPut("owner_withdraws", list);
    renderAllAdmin();
    toast(`${item.shopName || item.shopId} Owner Withdraw — ${nextStatus}!`);
  }

  async function updateUserWithdrawStatus(wdId, nextStatus) {
    unlockAudioContext();
    const list = getUserWithdraws();
    const item = list.find(w => w && w.id === wdId);
    if (!item) return;
    item.status = nextStatus;
    item.updatedAt = new Date().toLocaleString();
    localStorage.setItem(USER_WITHDRAW_KEY, JSON.stringify(list));
    await rtdbPut("user_withdraws", list);
    renderAllAdmin();
    toast(`${item.userName || item.name || item.phone || "User"} Withdraw — ${nextStatus}!`);
  }

  function renderWithdrawalsSection() {
    const ownerFilter = document.getElementById("ownerWdStatusFilter")?.value || "ALL";
    const userFilter = document.getElementById("userWdStatusFilter")?.value || "ALL";

    const allOwnerWd = getOwnerWithdraws();
    const allUserWd = getUserWithdraws();

    const pendingTotal =
      allOwnerWd.filter(w => !w.status || w.status === "Pending").length +
      allUserWd.filter(w => !w.status || w.status === "Pending").length;

    const badge = document.getElementById("wdPendingBadge");
    if (badge) badge.textContent = String(pendingTotal);

    const oBox = document.getElementById("adminOwnerWithdrawBox");
    if (oBox) {
      const filteredO = ownerFilter === "ALL" ? allOwnerWd : allOwnerWd.filter(w => (w.status || "Pending") === ownerFilter);
      if (!filteredO.length) {
        oBox.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ Shop Owner Withdraw ರಿಕ್ವೆಸ್ಟ್‌ಗಳಿಲ್ಲ.</p>";
      } else {
        oBox.innerHTML = filteredO.map(w => {
          const st = w.status || "Pending";
          const cls = st === "Paid" ? "pill live" : st === "Rejected" ? "pill blocked" : "pill";
          return `
            <div class="list-row">
              <div class="row-flex">
                <b>🏪 ${esc(w.shopName || w.shopId || "Shop")} (${esc(w.shopId || "")}) • ₹${safeNum(w.amount, 0)}</b>
                <span class="${cls}">${esc(st)}</span>
              </div>
              <div style="margin-top:4px; font-size:0.82rem;">
                <b>Owner:</b> ${esc(w.ownerName || "-")} ${w.ownerPhone ? `• 📞 ${esc(w.ownerPhone)}` : ""}
              </div>
              <small style="color:var(--muted); display:block; margin-top:2px;">
                ${esc(w.destSummary || w.upiId || w.bankDetails || "")} • ${esc(w.createdAt || "")}
              </small>
              ${st === "Pending" ? `
                <div style="display:flex; gap:8px; margin-top:9px; flex-wrap:wrap;">
                  <button type="button" class="btn btn-sm btn-success" onclick="updateOwnerWithdrawStatus('${esc(w.id)}', 'Paid')">✓ Mark Paid</button>
                  <button type="button" class="btn btn-sm btn-danger" onclick="updateOwnerWithdrawStatus('${esc(w.id)}', 'Rejected')">✕ Reject</button>
                </div>
              ` : ""}
            </div>
          `;
        }).join("");
      }
    }

    const uBox = document.getElementById("adminUserWithdrawBox");
    if (uBox) {
      const filteredU = userFilter === "ALL" ? allUserWd : allUserWd.filter(w => (w.status || "Pending") === userFilter);
      if (!filteredU.length) {
        uBox.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ User Withdraw ರಿಕ್ವೆಸ್ಟ್‌ಗಳಿಲ್ಲ.</p>";
      } else {
        uBox.innerHTML = filteredU.map(w => {
          const st = w.status || "Pending";
          const cls = st === "Paid" ? "pill live" : st === "Rejected" ? "pill blocked" : "pill";
          const uName = w.userName || w.name || "Customer";
          const uPhone = w.userPhone || w.phone || "";
          const dest = w.destSummary || w.upiId || w.accountNo || "";
          return `
            <div class="list-row">
              <div class="row-flex">
                <b>👤 ${esc(uName)} ${uPhone ? `(${esc(uPhone)})` : ""} • ₹${safeNum(w.amount, 0)}</b>
                <span class="${cls}">${esc(st)}</span>
              </div>
              <small style="color:var(--muted); display:block; margin-top:3px;">
                ${esc(w.method || "UPI")} ${dest ? `• ${esc(dest)}` : ""} • ${esc(w.createdAt || "")}
              </small>
              ${st === "Pending" ? `
                <div style="display:flex; gap:8px; margin-top:9px; flex-wrap:wrap;">
                  <button type="button" class="btn btn-sm btn-success" onclick="updateUserWithdrawStatus('${esc(w.id)}', 'Paid')">✓ Mark Paid</button>
                  <button type="button" class="btn btn-sm btn-danger" onclick="updateUserWithdrawStatus('${esc(w.id)}', 'Rejected')">✕ Reject</button>
                </div>
              ` : ""}
            </div>
          `;
        }).join("");
      }
    }
  }

  function checkAndTriggerAdminAlerts(ordersList, inqList, ownerWdList, userWdList) {
    const keys = [];
    const labels = {};

    if (Array.isArray(ordersList)) {
      ordersList.forEach(o => {
        if (!o || !o.id) return;
        if (o.status === "Pending") {
          const k = `PENDING_ORD_${o.id}`;
          keys.push(k);
          labels[k] = `🚨 ಹೊಸ ಆರ್ಡರ್ #${o.id} ಬಂದಿದೆ!`;
        }
        if (o.status === "Ready for Pickup") {
          const k = `READY_ORD_${o.id}`;
          keys.push(k);
          labels[k] = `📦 ಆರ್ಡರ್ #${o.id} Ready for Pickup ಆಗಿದೆ!`;
        }
      });
    }

    if (Array.isArray(inqList)) {
      inqList.forEach((q, idx) => {
        const k = `AD_INQ_${q.id || q.phone || idx}`;
        keys.push(k);
        labels[k] = `📩 ಹೊಸ Ad Inquiry (${q.biz || "Business"}) ಬಂದಿದೆ!`;
      });
    }

    if (Array.isArray(ownerWdList)) {
      ownerWdList.forEach((w, idx) => {
        if (w && (!w.status || w.status === "Pending")) {
          const k = `OWN_WD_${w.id || idx}`;
          keys.push(k);
          labels[k] = `💸 ಹೊಸ Shop Owner Withdraw (₹${safeNum(w.amount, 0)}) ಬಂದಿದೆ!`;
        }
      });
    }

    if (Array.isArray(userWdList)) {
      userWdList.forEach((w, idx) => {
        if (w && (!w.status || w.status === "Pending")) {
          const k = `USR_WD_${w.id || idx}`;
          keys.push(k);
          labels[k] = `👤 ಹೊಸ User Withdraw (₹${safeNum(w.amount, 0)}) ಬಂದಿದೆ!`;
        }
      });
    }

    if (seenAdminAlertKeys === null) {
      seenAdminAlertKeys = new Set(keys);
      return;
    }

    const newlyTriggered = keys.filter(k => !seenAdminAlertKeys.has(k));
    seenAdminAlertKeys = new Set(keys);

    if (newlyTriggered.length > 0) {
      const msg = labels[newlyTriggered[0]] || "🚨 Admin Alert!";
      const banner = document.getElementById("adminAlertBanner");
      if (banner) {
        banner.textContent = `${msg} (Stop Alert)`;
        banner.style.display = "block";
      }
      playBigSirenAlert(3);
      toast(msg);
    }
  }

  async function pullAdminCloud(forceRender = false) {
    if (!forceRender && isUserTypingOrEditing()) return;
    const [orders, catalog, shops, ads, inq, joinReqs, coupons, zones, riders, cats, config, rates, ownerWd, userWd, altUserWd] = await Promise.all([
      rtdbGet("orders"), rtdbGet("catalog"), rtdbGet("shops"), rtdbGet("ads"), rtdbGet("ad_inquiries"), rtdbGet("join_requests"),
      rtdbGet("coupons"), rtdbGet("zones"), rtdbGet("riders"), rtdbGet("cats"), rtdbGet("config"), rtdbGet("rates"),
      rtdbGet("owner_withdraws"), rtdbGet("user_withdraws"), rtdbGet("withdraws")
    ]);
    if (Array.isArray(orders)) localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));
    if (Array.isArray(catalog)) {
      const normCat = catalog.map(it => it ? ({ ...it, cat: inferItemCategory(it) }) : it);
      localStorage.setItem(CATALOG_KEY, JSON.stringify(normCat));
    }
    if (Array.isArray(shops) && shops.length) localStorage.setItem(SHOPS_KEY, JSON.stringify(shops));
    if (Array.isArray(ads)) localStorage.setItem(ADS_KEY, JSON.stringify(ads));
    if (Array.isArray(inq)) localStorage.setItem(AD_INQ_KEY, JSON.stringify(inq));
    if (Array.isArray(joinReqs)) localStorage.setItem(JOIN_REQ_KEY, JSON.stringify(joinReqs));
    if (Array.isArray(coupons)) localStorage.setItem(COUPONS_KEY, JSON.stringify(coupons));
    if (Array.isArray(zones)) localStorage.setItem(ZONES_KEY, JSON.stringify(zones));
    if (Array.isArray(riders)) localStorage.setItem(RIDERS_KEY, JSON.stringify(riders));
    if (Array.isArray(ownerWd)) localStorage.setItem(OWNER_WITHDRAW_KEY, JSON.stringify(ownerWd));

    const resolvedUserWd = Array.isArray(userWd) ? userWd : (Array.isArray(altUserWd) ? altUserWd : null);
    if (Array.isArray(resolvedUserWd)) localStorage.setItem(USER_WITHDRAW_KEY, JSON.stringify(resolvedUserWd));

    if (Array.isArray(cats) && cats.length) {
      const normCats = normalizeCatsList(cats);
      localStorage.setItem(CATS_KEY, JSON.stringify(normCats));
      rtdbPut("cats", normCats);
    }
    if (config && typeof config === "object") localStorage.setItem(CONFIG_KEY, JSON.stringify(config));
    if (rates && typeof rates === "object") localStorage.setItem(RATE_KEY, JSON.stringify(rates));

    checkAndTriggerAdminAlerts(
      Array.isArray(orders) ? orders : null,
      Array.isArray(inq) ? inq : null,
      Array.isArray(ownerWd) ? ownerWd : null,
      Array.isArray(resolvedUserWd) ? resolvedUserWd : null
    );

    loadFormInputs();
    renderAllAdmin();
  }

  function toast(msg) {
    const el = document.getElementById("toast");
    if (!el) return;
    el.textContent = msg;
    el.style.display = "block";
    clearTimeout(window._mt);
    window._mt = setTimeout(() => { el.style.display = "none"; }, 2200);
  }

  function openSection(secId, btn) {
    unlockAudioContext();
    ["sec-orders", "sec-withdraws", "sec-shop-pins", "sec-rider-live", "sec-join", "sec-coupons", "sec-ads", "sec-items", "sec-pricing", "sec-zones", "sec-riders", "sec-cats"].forEach(id => {
      const el = document.getElementById(id);
      if (el) el.style.display = id === secId ? "block" : "none";
    });
    document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
    if (btn) btn.classList.add("active");
  }

  function readList(key, fallback) {
    const raw = localStorage.getItem(key);
    if (!raw) { localStorage.setItem(key, JSON.stringify(fallback)); return [...fallback]; }
    try { const a = JSON.parse(raw); return Array.isArray(a) ? a : [...fallback]; } catch (e) { return [...fallback]; }
  }
  function writeList(key, arr, cloudPath) {
    localStorage.setItem(key, JSON.stringify(arr));
    if (cloudPath) rtdbPut(cloudPath, arr);
  }

  /* Shop ID & PIN Management */
  function getStoredShopsWithPins() {
    const raw = localStorage.getItem(SHOPS_KEY);
    if (!raw) {
      localStorage.setItem(SHOPS_KEY, JSON.stringify(DEFAULT_SHOPS));
      return [...DEFAULT_SHOPS];
    }
    try {
      const a = JSON.parse(raw);
      return Array.isArray(a) && a.length ? a : [...DEFAULT_SHOPS];
    } catch (e) {
      return [...DEFAULT_SHOPS];
    }
  }

  function saveShopIdAndPin() {
    unlockAudioContext();
    const shopId = (document.getElementById("admShopIdInput")?.value || "").trim().toUpperCase().replace(/\s+/g, "_");
    const pin = (document.getElementById("admShopPinInput")?.value || "").trim();
    const name = (document.getElementById("admShopNameInput")?.value || "").trim();
    const cat = document.getElementById("admShopCatInput")?.value || "fish";
    const zone = document.getElementById("admShopZoneInput")?.value || DEFAULT_ZONES[0];

    if (!shopId || !pin) {
      toast("Shop ID ಮತ್ತು Access PIN ನಮೂದಿಸಿ.");
      return;
    }

    const list = getStoredShopsWithPins();
    const idx = list.findIndex(s => s && String(s.shopId || s.id || "").trim().toUpperCase() === shopId);
    const existing = idx >= 0 ? list[idx] : {};
    const finalName = name || existing.name || shopId;

    const updated = {
      ...existing,
      id: existing.id || shopId,
      shopId,
      name: finalName,
      cat,
      zone,
      pin
    };

    if (idx >= 0) list[idx] = updated;
    else list.unshift(updated);

    writeList(SHOPS_KEY, list, "shops");
    document.getElementById("admShopPinInput").value = "";
    renderShopPinsList();
    refreshZoneShopOptions();
    toast(`${shopId} — PIN '${pin}' ಸೇವ್ ಆಗಿದೆ!`);
  }

  function quickUpdateShopPin(shopId, newPin) {
    unlockAudioContext();
    const cleanPin = String(newPin || "").trim();
    if (!cleanPin) {
      toast("ಖಾಲಿ PIN ಇಡಲು ಸಾಧ್ಯವಿಲ್ಲ.");
      renderShopPinsList();
      return;
    }
    const list = getStoredShopsWithPins();
    const item = list.find(s => s && String(s.shopId || s.id || "").trim().toUpperCase() === String(shopId).toUpperCase());
    if (!item) return;
    item.shopId = item.shopId || item.id;
    item.pin = cleanPin;
    writeList(SHOPS_KEY, list, "shops");
    renderShopPinsList();
    toast(`${item.shopId} ಹೊಸ PIN '${cleanPin}' ಅಪ್‌ಡೇಟ್ ಆಗಿದೆ!`);
  }

  function prefillShopPinForm(shopId) {
    unlockAudioContext();
    const list = getStoredShopsWithPins();
    const item = list.find(s => s && String(s.shopId || s.id || "").trim().toUpperCase() === String(shopId).toUpperCase());
    if (!item) return;
    document.getElementById("admShopIdInput").value = item.shopId || item.id || "";
    document.getElementById("admShopPinInput").value = item.pin || "";
    document.getElementById("admShopNameInput").value = item.name || "";
    if (item.cat && document.getElementById("admShopCatInput")) document.getElementById("admShopCatInput").value = item.cat;
    if (item.zone && document.getElementById("admShopZoneInput")) document.getElementById("admShopZoneInput").value = item.zone;
    toast(`${item.shopId} ಫಾರ್ಮ್‌ಗೆ ಲೋಡ್ ಆಗಿದೆ.`);
  }

  function deleteShopEntry(shopId) {
    unlockAudioContext();
    if (!confirm(`'${shopId}' ಶಾಪ್ ತೆಗೆದುಹಾಕಬೇಕೇ?`)) return;
    const list = getStoredShopsWithPins().filter(s => s && String(s.shopId || s.id || "").trim().toUpperCase() !== String(shopId).toUpperCase());
    writeList(SHOPS_KEY, list, "shops");
    renderShopPinsList();
    refreshZoneShopOptions();
    toast("ಶಾಪ್ ತೆಗೆದುಹಾಕಲಾಗಿದೆ.");
  }

  function renderShopPinsList() {
    const box = document.getElementById("shopPinsListBox");
    if (!box) return;
    const list = getStoredShopsWithPins().filter(Boolean);
    if (!list.length) {
      box.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ Shops ಇಲ್ಲ.</p>";
      return;
    }
    box.innerHTML = list.map(s => {
      const sid = s.shopId || s.id || "";
      const pinVal = s.pin || "";
      return `
        <div class="list-row row-flex">
          <div>
            <b>🏪 ${esc(s.name || sid)}</b> <span class="pill live">${esc(sid)}</span><br>
            <small style="color:var(--muted);">📍 ${esc(s.zone || "")} • 🗂️ ${esc(s.cat || "fish")}</small>
          </div>
          <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
            <label style="margin:0; font-size:0.74rem;">PIN:</label>
            <input type="text" value="${esc(pinVal)}" placeholder="PIN" style="width:92px; padding:5px 8px; font-weight:800;" onchange="quickUpdateShopPin('${esc(sid)}', this.value)">
            <button type="button" class="btn btn-sm btn-blue" onclick="prefillShopPinForm('${esc(sid)}')">Edit</button>
            <button type="button" class="btn btn-sm btn-danger" onclick="deleteShopEntry('${esc(sid)}')">🗑️</button>
          </div>
        </div>
      `;
    }).join("");
  }

  /* Coupon Manager */
  function getCoupons() { return readList(COUPONS_KEY, DEFAULT_COUPONS).filter(Boolean); }

  function addCoupon() {
    unlockAudioContext();
    const code = (document.getElementById("cpnCode")?.value || "").trim().toUpperCase().replace(/\s+/g, "");
    const type = document.getElementById("cpnType")?.value || "flat";
    const value = Math.max(0, safeNum(document.getElementById("cpnValue")?.value, 0));
    const minOrder = Math.max(0, safeNum(document.getElementById("cpnMinOrder")?.value, 0));

    if (!code || value <= 0) { toast("ಸರಿಯಾದ Coupon Code ಮತ್ತು Discount Value ನಮೂದಿಸಿ."); return; }
    if (type === "percent" && value > 90) { toast("Percentage discount 90% ಕ್ಕಿಂತ ಕಡಿಮೆ ಇರಬೇಕು."); return; }

    const list = getCoupons();
    const existingIdx = list.findIndex(c => String(c.code || "").toUpperCase() === code);
    const couponObj = { id: existingIdx >= 0 ? list[existingIdx].id : ("cpn_" + Date.now()), code, type, value, minOrder, active: true };

    if (existingIdx >= 0) list[existingIdx] = couponObj;
    else list.unshift(couponObj);

    writeList(COUPONS_KEY, list, "coupons");
    document.getElementById("cpnCode").value = "";
    document.getElementById("cpnValue").value = "";
    document.getElementById("cpnMinOrder").value = "0";
    renderCouponsList();
    toast(`Coupon '${code}' ಸೇವ್ ಆಗಿದೆ!`);
  }

  function toggleCouponActive(id) {
    unlockAudioContext();
    const list = getCoupons();
    const c = list.find(x => x && x.id === id);
    if (!c) return;
    c.active = c.active === false ? true : false;
    writeList(COUPONS_KEY, list, "coupons");
    renderCouponsList();
    toast(`${c.code} — ${c.active ? "ACTIVE" : "PAUSED"}`);
  }

  function deleteCoupon(id) {
    unlockAudioContext();
    if (!confirm("ಈ Coupon ತೆಗೆದುಹಾಕಬೇಕೇ?")) return;
    const list = getCoupons().filter(x => x && x.id !== id);
    writeList(COUPONS_KEY, list, "coupons");
    renderCouponsList();
    toast("Coupon ತೆಗೆದುಹಾಕಲಾಗಿದೆ.");
  }

  function renderCouponsList() {
    const box = document.getElementById("couponsListBox");
    if (!box) return;
    const list = getCoupons();
    if (!list.length) { box.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ Coupons ಇಲ್ಲ.</p>"; return; }
    box.innerHTML = list.map(c => {
      const isActive = c.active !== false;
      const discText = c.type === "percent" ? `${safeNum(c.value, 0)}% OFF` : `₹${safeNum(c.value, 0)} OFF`;
      const minText = safeNum(c.minOrder, 0) > 0 ? ` • Min Order: ₹${safeNum(c.minOrder, 0)}` : "";
      return `
        <div class="list-row row-flex">
          <div>
            <b>🎟️ ${esc(c.code)}</b>
            <span class="pill live" style="margin-left:4px;">${esc(discText)}</span>
            <span class="pill ${isActive ? "live" : "soon"}" style="margin-left:4px;">${isActive ? "ACTIVE" : "PAUSED"}</span><br>
            <small style="color:var(--muted);">Type: ${c.type === "percent" ? "Percentage (%)" : "Flat (₹)"}${esc(minText)}</small>
          </div>
          <div style="display:flex; gap:6px;">
            <button type="button" class="btn btn-sm ${isActive ? "btn-accent" : "btn-success"}" onclick="toggleCouponActive('${esc(c.id)}')">${isActive ? "Pause" : "Activate"}</button>
            <button type="button" class="btn btn-sm btn-danger" onclick="deleteCoupon('${esc(c.id)}')">🗑️</button>
          </div>
        </div>
      `;
    }).join("");
  }

  function getCats() {
    const raw = localStorage.getItem(CATS_KEY);
    if (!raw) {
      const norm = normalizeCatsList(DEFAULT_CATS);
      localStorage.setItem(CATS_KEY, JSON.stringify(norm));
      return norm;
    }
    try {
      const norm = normalizeCatsList(JSON.parse(raw));
      return norm.length ? norm : normalizeCatsList(DEFAULT_CATS);
    } catch (e) { return normalizeCatsList(DEFAULT_CATS); }
  }

  function getCatalog() {
    try {
      const a = JSON.parse(localStorage.getItem(CATALOG_KEY) || "[]");
      if (!Array.isArray(a)) return [];
      return a.map(it => it ? ({ ...it, cat: inferItemCategory(it) }) : it);
    } catch (e) { return []; }
  }
  function saveCatalog(a) {
    localStorage.setItem(CATALOG_KEY, JSON.stringify(a));
    rtdbPut("catalog", a);
  }

  function getShops() {
    const list = getStoredShopsWithPins();
    const joinList = getJoinRequests().filter(j => j && j.role === "shop_owner" && j.shopName);
    const merged = [...list];
    joinList.forEach(j => {
      const sid = "JOIN_SHOP_" + String(j.id || j.phone || Math.random()).replace(/[^a-zA-Z0-9]/g, "");
      if (!merged.some(s => s && s.name === j.shopName && s.zone === j.zone)) {
        merged.push({ id: sid, shopId: sid, name: j.shopName, zone: j.zone || DEFAULT_ZONES[0], cat: (j.serviceType || "fish").toLowerCase(), pin: "" });
      }
    });
    return merged;
  }

  function refreshZoneShopOptions() {
    const zone = document.getElementById("admItemZone")?.value || "";
    const cat = document.getElementById("admItemCat")?.value || "";
    const shopSel = document.getElementById("admItemShop");
    if (!shopSel) return;

    const allShops = getShops();
    let matching = allShops.filter(s => s && s.zone === zone && (!cat || s.cat === cat));
    if (!matching.length) matching = allShops.filter(s => s && s.zone === zone);

    if (!matching.length) {
      shopSel.innerHTML = `<option value="">-- ಈ Zone ಗೆ Shop ಇಲ್ಲ (ಹೊಸ Shop ಹೆಸರು ಬರೆಯಿರಿ) --</option>`;
    } else {
      shopSel.innerHTML = matching.map(s => `<option value="${esc(s.shopId || s.id)}" data-name="${esc(s.name)}">${esc(s.name)}</option>`).join("");
    }
  }

  function getConfig() {
    try { return { ...DEFAULT_CONFIG, ...JSON.parse(localStorage.getItem(CONFIG_KEY) || "{}") }; } catch (e) { return { ...DEFAULT_CONFIG }; }
  }

  function getOrders() {
    try { const a = JSON.parse(localStorage.getItem(ORDERS_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  function getJoinRequests() {
    try { const a = JSON.parse(localStorage.getItem(JOIN_REQ_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  function getRiderRates() {
    try {
      const r = JSON.parse(localStorage.getItem(RATE_KEY) || "{}");
      return { base: Math.max(0, safeNum(r.base, 20)), perKm: Math.max(0, safeNum(r.perKm, 6)) };
    } catch (e) { return { base: 20, perKm: 6 }; }
  }

  function calcOrdersMetrics(orderList, cfg, rates) {
    const gmv = orderList.reduce((s, o) => s + Math.max(0, safeNum(o?.total || o?.totalAmount, 0)), 0);
    const totalItemQty = orderList.reduce((s, o) => s + (Array.isArray(o?.items) ? o.items : []).reduce((qs, it) => qs + Math.max(0, safeNum(it?.qty, 1)), 0), 0);
    const itemProfit = cfg.profitMode === "commission"
      ? Math.round(gmv * (Math.max(0, safeNum(cfg.commissionPct, 0)) / 100))
      : totalItemQty * Math.max(0, safeNum(cfg.fixedProfitPerItem, 0));
    const deliveryPayout = Math.round(
      orderList.filter(o => o && Boolean(o.assignedRider)).reduce((sum, o) => sum + rates.base + (Math.max(0, safeNum(o.distanceKm, 3.5)) * rates.perKm), 0)
    );
    return { count: orderList.length, gmv, itemProfit, deliveryPayout, orderNetProfit: itemProfit - deliveryPayout };
  }

  function renderDayWiseTable(allOrders, cfg, rates) {
    const tbody = document.getElementById("dayWiseTableBody");
    if (!tbody) return;
    const grouped = {};
    allOrders.forEach(o => {
      if (!o) return;
      const d = extractOrderDateISO(o);
      if (!grouped[d]) grouped[d] = [];
      grouped[d].push(o);
    });
    const dates = Object.keys(grouped).sort((a, b) => b.localeCompare(a));
    if (!dates.length) {
      tbody.innerHTML = `<tr><td colspan="6" style="color:var(--muted); text-align:center;">ಯಾವುದೇ ದಿನಾಂಕದ ಆರ್ಡರ್ ಡೇಟಾ ಇಲ್ಲ.</td></tr>`;
      return;
    }
    tbody.innerHTML = dates.map(d => {
      const m = calcOrdersMetrics(grouped[d], cfg, rates);
      const isSelected = selectedDateFilter === d;
      const isToday = d === getTodayISO();
      return `
        <tr class="clickable-day ${isSelected ? "selected-day" : ""}" onclick="onDatePickerChange('${d}'); document.getElementById('adminDatePicker').value='${d}';">
          <td><b>${esc(d)}</b> ${isToday ? '<span class="pill live">ಇವತ್ತು</span>' : ''}</td>
          <td>${m.count}</td>
          <td style="color:var(--success); font-weight:700;">₹${m.gmv}</td>
          <td style="color:var(--accent); font-weight:700;">₹${m.itemProfit}</td>
          <td style="color:var(--danger); font-weight:700;">₹${m.deliveryPayout}</td>
          <td style="color:#065f46; font-weight:800;">₹${m.orderNetProfit}</td>
        </tr>
      `;
    }).join("");
  }

  function getRiderLiveState(rider, orders) {
    if (rider.blocked) return { stateKey: "BLOCKED", label: "🔴 Block List", pillClass: "pill blocked", isOnDuty: false };
    const hasOutDelivery = orders.some(o => o && o.assignedRider === rider.id && o.status === "Out for Delivery");
    if (hasOutDelivery) return { stateKey: "OUT_FOR_DELIVERY", label: "🚚 Delivery ಗೆ ಹೋಗಿದ್ದಾರೆ", pillClass: "pill delivery", isOnDuty: true };
    if (rider.dutyStatus === "OFFLINE") return { stateKey: "OFFLINE", label: "⚫ Offline", pillClass: "pill offline", isOnDuty: false };
    return { stateKey: "WAITING", label: "🟢 Duty Waiting / Free", pillClass: "pill live", isOnDuty: true };
  }

  function getRiderCashInHand(rider, orders) {
    const rawCash = orders
      .filter(o => o && o.assignedRider === rider.id && (o.status === "Delivered" || o.status === "Out for Delivery"))
      .reduce((sum, o) => sum + Math.max(0, safeNum(o.total || o.totalAmount, 0)), 0);
    const settled = Math.max(0, safeNum(rider.cashSettledOffset, 0));
    return Math.max(0, rawCash - settled);
  }

  function setRiderDutyManual(riderId, statusVal) {
    unlockAudioContext();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const r = riders.find(x => x && x.id === riderId);
    if (!r) return;
    r.dutyStatus = statusVal;
    writeList(RIDERS_KEY, riders, "riders");
    renderAllAdmin();
    toast(`${r.code} Duty Status ಅಪ್‌ಡೇಟ್ ಆಗಿದೆ.`);
  }

  function settleRiderCash(riderId) {
    unlockAudioContext();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const r = riders.find(x => x && x.id === riderId);
    if (!r) return;
    const orders = getOrders();
    const rawCash = orders
      .filter(o => o && o.assignedRider === riderId && (o.status === "Delivered" || o.status === "Out for Delivery"))
      .reduce((sum, o) => sum + Math.max(0, safeNum(o.total || o.totalAmount, 0)), 0);
    r.cashSettledOffset = rawCash;
    writeList(RIDERS_KEY, riders, "riders");
    renderAllAdmin();
    toast(`${r.code} ಅವರಿಂದ Cash ಪಡೆದು Settled ಮಾಡಲಾಗಿದೆ!`);
  }

  function toggleManualAssignForm(riderId) {
    unlockAudioContext();
    openManualAssignRiderId = openManualAssignRiderId === riderId ? null : riderId;
    renderRiderLiveMonitor();
  }

  function createManualOrderForRider(riderId) {
    unlockAudioContext();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const rider = riders.find(x => x && x.id === riderId);
    if (!rider) return;
    if (rider.blocked) { toast("ಈ Rider Block ಆಗಿದ್ದಾರೆ!"); return; }

    const custName = (document.getElementById(`manCustName_${riderId}`)?.value || "").trim();
    const itemDesc = (document.getElementById(`manItemDesc_${riderId}`)?.value || "").trim();
    const amount = safeNum(document.getElementById(`manAmount_${riderId}`)?.value, 0);
    const km = Math.max(0.5, safeNum(document.getElementById(`manKm_${riderId}`)?.value, 3.5));

    if (!itemDesc || amount <= 0) { toast("ಐಟಂ ವಿವರ ಮತ್ತು ಮೊತ್ತ (₹) ನಮೂದಿಸಿ."); return; }

    const orders = getOrders();
    const newOrder = {
      id: "KF" + String(Date.now()).slice(-4),
      name: custName || "Manual Customer",
      zone: rider.zone || DEFAULT_ZONES[0],
      distanceKm: km,
      total: Math.round(amount),
      status: "Accepted",
      assignedRider: rider.id,
      manualAssigned: true,
      createdAt: new Date().toISOString(),
      items: [{ name: itemDesc, cut: "Manual", qty: 1 }]
    };

    orders.unshift(newOrder);
    localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));
    rtdbPut("orders", orders);

    openManualAssignRiderId = null;
    renderAllAdmin();
    toast(`#${newOrder.id} Manual Order ${rider.code} ಗೆ Assign ಆಗಿದೆ!`);
  }

  function renderRiderLiveMonitor() {
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS).filter(Boolean);
    const orders = getOrders().filter(Boolean);
    const filterVal = document.getElementById("riderStatusFilter")?.value || "ALL";

    const enriched = riders.map(r => ({
      rider: r,
      state: getRiderLiveState(r, orders),
      cashInHand: getRiderCashInHand(r, orders)
    }));

    const filtered = enriched.filter(({ state }) => {
      if (filterVal === "ALL") return true;
      if (filterVal === "ON_DUTY") return state.isOnDuty;
      return state.stateKey === filterVal;
    });

    const box = document.getElementById("riderLiveListBox");
    if (!box) return;
    if (!filtered.length) { box.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಈ ವಿಭಾಗದಲ್ಲಿ ಯಾವುದೇ Riders ಇಲ್ಲ.</p>"; return; }

    box.innerHTML = filtered.map(({ rider, state, cashInHand }) => {
      const activeOrders = orders.filter(o => o.assignedRider === rider.id && o.status !== "Delivered");
      const isFormOpen = openManualAssignRiderId === rider.id;
      return `
        <div class="list-row">
          <div class="row-flex">
            <div>
              <b>🛵 ${esc(rider.code)} (${esc(rider.id)})</b>
              <span class="${state.pillClass}" style="margin-left:4px;">${esc(state.label)}</span>
            </div>
            <select onchange="setRiderDutyManual('${esc(rider.id)}', this.value)" style="max-width:160px; padding:5px 8px; font-size:0.78rem;">
              <option value="ON_DUTY" ${rider.dutyStatus !== "OFFLINE" ? "selected" : ""}>Duty On (Online)</option>
              <option value="OFFLINE" ${rider.dutyStatus === "OFFLINE" ? "selected" : ""}>Offline</option>
            </select>
          </div>
          <small style="color:var(--muted); display:block; margin-top:4px;">
            📍 Zone: ${esc(rider.zone || "")} • Active/Pending Orders: <b>${activeOrders.length}</b>
          </small>
          <div class="row-flex" style="margin-top:6px;">
            <span class="cash-highlight">💵 ಕೈಯಲ್ಲಿರುವ Cash: ₹${cashInHand}</span>
            <div style="display:flex; gap:6px; flex-wrap:wrap;">
              <button type="button" class="btn btn-sm btn-blue" onclick="toggleManualAssignForm('${esc(rider.id)}')">➕ Manual Order Assign</button>
              ${cashInHand > 0 ? `<button type="button" class="btn btn-sm btn-success" onclick="settleRiderCash('${esc(rider.id)}')">✓ Cash Collected (Settle)</button>` : ""}
            </div>
          </div>

          ${isFormOpen ? `
            <div class="manual-box">
              <b style="font-size:0.82rem; color:var(--primary);">📦 ${esc(rider.code)} ಗೆ Manual Order Assign ಮಾಡಿ</b>
              <div class="grid-2" style="margin-top:6px;">
                <div>
                  <label>ಗ್ರಾಹಕರ ಹೆಸರು (Customer)</label>
                  <input type="text" id="manCustName_${esc(rider.id)}" placeholder="ಉದಾ: ರಮೇಶ್">
                </div>
                <div>
                  <label>ಐಟಂ / ಆರ್ಡರ್ ವಿವರ *</label>
                  <input type="text" id="manItemDesc_${esc(rider.id)}" placeholder="ಉದಾ: ಬಂಗುಡೆ 1kg">
                </div>
              </div>
              <div class="grid-2">
                <div>
                  <label>ಒಟ್ಟು ಮೊತ್ತ (₹) *</label>
                  <input type="number" id="manAmount_${esc(rider.id)}" min="1" placeholder="ಉದಾ: 280">
                </div>
                <div>
                  <label>ದೂರ (KM — Payout ಗಾಗಿ)</label>
                  <input type="number" id="manKm_${esc(rider.id)}" min="0.5" step="0.5" value="3.5">
                </div>
              </div>
              <div style="display:flex; gap:8px; margin-top:10px;">
                <button type="button" class="btn btn-sm btn-success" onclick="createManualOrderForRider('${esc(rider.id)}')">✓ Assign Order Now</button>
                <button type="button" class="btn btn-sm" onclick="toggleManualAssignForm('${esc(rider.id)}')">Cancel</button>
              </div>
            </div>
          ` : ""}
        </div>
      `;
    }).join("");
  }

  function decideJoinApplication(id, decision) {
    unlockAudioContext();
    const list = getJoinRequests();
    const app = list.find(x => x && x.id === id);
    if (!app) return;
    app.status = decision;
    writeList(JOIN_REQ_KEY, list, "join_requests");

    if (decision === "Verified & Approved" && app.role === "delivery_boy") {
      const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
      const riderId = "R_" + String(app.phone || Date.now()).slice(-4);
      if (!riders.some(r => r && r.id === riderId)) {
        riders.push({
          id: riderId,
          code: `${app.name} (${String(app.phone || "").slice(-4)})`,
          zone: app.zone || DEFAULT_ZONES[0],
          verified: true,
          blocked: false,
          dutyStatus: "ON_DUTY",
          cashSettledOffset: 0
        });
        writeList(RIDERS_KEY, riders, "riders");
      }
    }

    renderAllAdmin();
    toast(`ಅರ್ಜಿ #${id} — ${decision}`);
  }

  function renderJoinApplications() {
    const list = getJoinRequests().filter(Boolean);
    const roleFilter = document.getElementById("joinRoleFilter")?.value || "ALL";
    const pendingCount = list.filter(x => !x.status || x.status === "Pending Verification").length;
    const badge = document.getElementById("joinPendingBadge");
    if (badge) badge.textContent = String(pendingCount);

    const filtered = roleFilter === "ALL" ? list : list.filter(x => x.role === roleFilter);
    const box = document.getElementById("joinAppsListBox");
    if (!box) return;

    if (!filtered.length) {
      box.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ Join Us ಅರ್ಜಿಗಳು ಬಂದಿಲ್ಲ.</p>";
      return;
    }

    box.innerHTML = filtered.map(item => {
      const st = item.status || "Pending Verification";
      const pillClass = st.includes("Verified") ? "pill verified" : st === "Rejected" ? "pill blocked" : "pill";
      const cleanPhone = String(item.phone || "").replace(/\D/g, "");
      const waHref = cleanPhone ? `https://wa.me/91${cleanPhone}` : "#";

      return `
        <div class="list-row">
          <div class="row-flex">
            <b>#${esc(item.id || "")} • ${esc(item.name || "")} (${esc(item.roleLabel || item.role || "")})</b>
            <span class="${pillClass}">${esc(st)}</span>
          </div>
          <div style="margin-top:4px;">
            📞 <b>ಫೋನ್:</b> ${esc(item.phone || "")} • 📍 <b>Zone:</b> ${esc(item.zone || "")} (${esc(item.town || "")})
          </div>
          ${item.shopName ? `<div style="margin-top:3px;">🏪 <b>ಅಂಗಡಿ:</b> ${esc(item.shopName)} • <b>ವಿಭಾಗ:</b> ${esc(item.serviceType || "")} • <b>ವಿಳಾಸ:</b> ${esc(item.shopAddr || "")}</div>` : ""}
          ${item.vehicle ? `<div style="margin-top:3px;">🛵 <b>ವಾಹನ:</b> ${esc(item.vehicle)} • <b>DL / No:</b> ${esc(item.licenseNo || "")}</div>` : ""}
          <div style="margin-top:4px; font-size:0.76rem; color:#15803d; font-weight:700;">
            📎 ${esc(item.docInstruction || "WhatsApp ಮೂಲಕ ದಾಖಲೆ ಪರಿಶೀಲಿಸಿ")} • <span style="color:var(--muted); font-weight:500;">${esc(item.createdAt || "")}</span>
          </div>
          <div style="display:flex; gap:7px; margin-top:9px; flex-wrap:wrap;">
            <button type="button" class="btn btn-sm btn-success" onclick="decideJoinApplication('${esc(item.id)}', 'Verified & Approved')">✓ Verify & Approve</button>
            <button type="button" class="btn btn-sm btn-danger" onclick="decideJoinApplication('${esc(item.id)}', 'Rejected')">✕ Reject</button>
            ${cleanPhone ? `<a href="${waHref}" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-blue">💬 WhatsApp Applicant</a>` : ""}
          </div>
        </div>
      `;
    }).join("");
  }

  function addMediaAd() {
    unlockAudioContext();
    const type = document.getElementById("admAdType").value;
    const fee = Math.max(0, safeNum(document.getElementById("admAdFee").value, 0));
    const durationSec = Math.min(60, Math.max(2, safeNum(document.getElementById("admAdDuration").value, 4)));
    const src = (document.getElementById("admAdSrc").value || "").trim();
    if (!src) { toast("Image ಅಥವಾ Video URL ನಮೂದಿಸಿ."); return; }

    const ads = readList(ADS_KEY, DEFAULT_MEDIA_ADS);
    ads.unshift({ id: "ad_" + Date.now(), type, src, fee, durationSec, active: true });
    writeList(ADS_KEY, ads, "ads");
    document.getElementById("admAdSrc").value = "";
    renderAllAdmin();
    toast(`${type.toUpperCase()} Ad ಸೇರಿಸಲಾಗಿದೆ!`);
  }

  function updateAdMeta(id, field, rawVal) {
    unlockAudioContext();
    const ads = readList(ADS_KEY, DEFAULT_MEDIA_ADS);
    const ad = ads.find(x => x && x.id === id);
    if (!ad) return;
    if (field === "fee") ad.fee = Math.max(0, safeNum(rawVal, 0));
    if (field === "durationSec") ad.durationSec = Math.min(60, Math.max(2, safeNum(rawVal, 4)));
    writeList(ADS_KEY, ads, "ads");
    renderAllAdmin();
    toast("Ad ಅಪ್‌ಡೇಟ್ ಆಗಿದೆ!");
  }

  function toggleAdActive(id) {
    unlockAudioContext();
    const ads = readList(ADS_KEY, DEFAULT_MEDIA_ADS);
    const ad = ads.find(x => x && x.id === id);
    if (!ad) return;
    ad.active = !ad.active;
    writeList(ADS_KEY, ads, "ads");
    renderAllAdmin();
  }

  function deleteMediaAd(id) {
    unlockAudioContext();
    writeList(ADS_KEY, readList(ADS_KEY, DEFAULT_MEDIA_ADS).filter(x => x && x.id !== id), "ads");
    renderAllAdmin();
    toast("Ad ತೆಗೆದುಹಾಕಲಾಗಿದೆ.");
  }

  function setProfitMode(mode) {
    unlockAudioContext();
    currentProfitMode = mode === "commission" ? "commission" : "fixed";
    document.getElementById("modeBtn-fixed").classList.toggle("active", currentProfitMode === "fixed");
    document.getElementById("modeBtn-commission").classList.toggle("active", currentProfitMode === "commission");
    document.getElementById("box-fixed-profit").style.display = currentProfitMode === "fixed" ? "block" : "none";
    document.getElementById("box-commission-profit").style.display = currentProfitMode === "commission" ? "block" : "none";
  }

  function loadFormInputs() {
    const cfg = getConfig();
    document.getElementById("cfgHeaderTagline").value = cfg.headerTagline || "";
    setProfitMode(cfg.profitMode);
    document.getElementById("cfgFixedProfit").value = safeNum(cfg.fixedProfitPerItem, 25);
    document.getElementById("cfgCommissionPct").value = safeNum(cfg.commissionPct, 15);
    document.getElementById("cfgDelCharge").value = safeNum(cfg.deliveryCharge, 25);
    document.getElementById("cfgServiceVisitCharge").value = safeNum(cfg.serviceVisitCharge, 50);
    document.getElementById("cfgFreeAbove").value = safeNum(cfg.freeDeliveryAbove, 499);
    document.getElementById("cfgPackCharge").value = safeNum(cfg.packingCharge, 15);
    document.getElementById("cfgExtraAddon").value = safeNum(cfg.extraAddonCharge, 10);
    document.getElementById("cfgExtraLabel").value = cfg.extraAddonLabel || "Ice Box & Hygienic Add-on";
    const r = getRiderRates();
    document.getElementById("cfgRiderBase").value = r.base;
    document.getElementById("cfgRiderKm").value = r.perKm;
  }

  function saveMasterConfig() {
    unlockAudioContext();
    const prev = getConfig();
    const cfg = {
      ...prev,
      headerTagline: (document.getElementById("cfgHeaderTagline").value || "").trim(),
      profitMode: currentProfitMode,
      fixedProfitPerItem: Math.max(0, safeNum(document.getElementById("cfgFixedProfit").value, 0)),
      commissionPct: Math.min(100, Math.max(0, safeNum(document.getElementById("cfgCommissionPct").value, 0))),
      deliveryCharge: Math.max(0, safeNum(document.getElementById("cfgDelCharge").value, 0)),
      serviceVisitCharge: Math.max(0, safeNum(document.getElementById("cfgServiceVisitCharge").value, 0)),
      freeDeliveryAbove: Math.max(0, safeNum(document.getElementById("cfgFreeAbove").value, 0)),
      packingCharge: Math.max(0, safeNum(document.getElementById("cfgPackCharge").value, 0)),
      extraAddonCharge: Math.max(0, safeNum(document.getElementById("cfgExtraAddon").value, 0)),
      extraAddonLabel: (document.getElementById("cfgExtraLabel").value || "Extra Add-on").trim()
    };
    localStorage.setItem(CONFIG_KEY, JSON.stringify(cfg));
    rtdbPut("config", cfg);

    const base = Math.max(0, safeNum(document.getElementById("cfgRiderBase").value, 0));
    const perKm = Math.max(1, safeNum(document.getElementById("cfgRiderKm").value, 6));
    const rateObj = { base, perKm };
    localStorage.setItem(RATE_KEY, JSON.stringify(rateObj));
    rtdbPut("rates", rateObj);

    renderAllAdmin();
    toast("Firebase ಗೆ ಸೇವ್ ಆಗಿದೆ!");
  }

  function resolveTargetShop(zone, cat) {
    const shopSel = document.getElementById("admItemShop");
    const newShopName = (document.getElementById("admNewShopName")?.value || "").trim();
    let shopId = shopSel ? shopSel.value : "";
    let shopName = shopSel && shopSel.options[shopSel.selectedIndex] ? (shopSel.options[shopSel.selectedIndex].getAttribute("data-name") || "") : "";

    if (newShopName) {
      shopId = "SHOP_" + Date.now();
      shopName = newShopName;
      const storedShops = getStoredShopsWithPins();
      storedShops.unshift({ id: shopId, shopId, name: shopName, zone, cat, pin: "" });
      writeList(SHOPS_KEY, storedShops, "shops");
      document.getElementById("admNewShopName").value = "";
    }

    if (!shopId) {
      shopId = `SHOP_${cat.toUpperCase()}_${Date.now()}`;
      shopName = `${zone.split("-")[0].trim()} ${cat.toUpperCase()}`;
    }
    return { shopId, shopName };
  }

  function adminAddItem() {
    unlockAudioContext();
    const zone = document.getElementById("admItemZone").value;
    const cat = document.getElementById("admItemCat").value;
    const name = (document.getElementById("admItemName").value || "").trim();
    const price = safeNum(document.getElementById("admItemPrice").value, 0);
    const img = (document.getElementById("admItemImg").value || "").trim();

    if (!zone || !cat || !name || price <= 0) { toast("Zone, Category, ಹೆಸರು ಮತ್ತು ಬೆಲೆ ನಮೂದಿಸಿ."); return; }

    const { shopId, shopName } = resolveTargetShop(zone, cat);
    const items = getCatalog();
    items.unshift({
      id: "adm_" + cat + "_" + Date.now() + "_" + Math.floor(Math.random() * 99),
      zone, shopId, shopName, cat, name,
      pricePer500g: Math.round(price),
      inStock: true, img
    });
    saveCatalog(items);
    document.getElementById("admItemName").value = "";
    document.getElementById("admItemPrice").value = "";
    document.getElementById("admItemImg").value = "";
    renderAllAdmin();
    toast(`'${name}' — ${shopName} (${zone}) ಗೆ ಸೇರಿಸಲಾಗಿದೆ!`);
  }

  function adminBulkAddItems() {
    unlockAudioContext();
    const zone = document.getElementById("admItemZone").value;
    const cat = document.getElementById("admItemCat").value;
    const raw = (document.getElementById("admBulkInput")?.value || "").trim();
    if (!raw) { toast("Bulk ಸೇವೆ/ಐಟಂ ಲಿಸ್ಟ್ ಬರೆಯಿರಿ (ಉದಾ: Fan Fitting:150, Tap Fitting:70)."); return; }

    const parts = raw.split(/[\n,]+/).map(s => s.trim()).filter(Boolean);
    const parsed = [];
    parts.forEach(part => {
      const m = part.match(/^(.+?)[:\-=]\s*(\d+(?:\.\d+)?)$/);
      if (m) {
        const iName = m[1].trim();
        const iPrice = Math.round(safeNum(m[2], 0));
        if (iName && iPrice > 0) parsed.push({ name: iName, price: iPrice });
      }
    });

    if (!parsed.length) { toast("ಸರಿಯಾದ ಫಾರ್ಮ್ಯಾಟ್ ಬಳಸಿ: ಹೆಸರು:ಬೆಲೆ (ಉದಾ: Fan Fitting:150)"); return; }

    const { shopId, shopName } = resolveTargetShop(zone, cat);
    const items = getCatalog();
    parsed.reverse().forEach((p, idx) => {
      items.unshift({
        id: "adm_" + cat + "_" + Date.now() + "_" + idx,
        zone, shopId, shopName, cat, name: p.name,
        pricePer500g: p.price, inStock: true, img: ""
      });
    });

    saveCatalog(items);
    document.getElementById("admBulkInput").value = "";
    renderAllAdmin();
    toast(`${parsed.length} ಐಟಂ / ಸೇವೆಗಳು ಸೇರಿಸಲಾಗಿದೆ!`);
  }

  function adminUpdateItemPrice(id, val) {
    unlockAudioContext();
    const p = safeNum(val, 0);
    if (p <= 0) return;
    const items = getCatalog();
    const target = items.find(i => i && i.id === id);
    if (!target) return;
    target.pricePer500g = Math.round(p);
    saveCatalog(items);
    renderAllAdmin();
  }

  function adminDeleteItem(id) {
    unlockAudioContext();
    if (!confirm("ಈ ಐಟಂ / ಸೇವೆ ತೆಗೆದುಹಾಕಬೇಕೇ?")) return;
    saveCatalog(getCatalog().filter(i => i && i.id !== id));
    renderAllAdmin();
  }

  function renderCatalogAdminList() {
    const zFilter = document.getElementById("admCatalogZoneFilter")?.value || "ALL";
    const allItems = getCatalog().filter(Boolean);
    const catItems = zFilter === "ALL" ? allItems : allItems.filter(i => i.zone === zFilter);
    const box = document.getElementById("admCatalogListBox");
    if (!box) return;

    box.innerHTML = !catItems.length
      ? "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ ಐಟಂ / ಸೇವೆ ಇಲ್ಲ.</p>"
      : catItems.map(it => {
          const unitTag = getAdminUnitLabel(it.cat);
          return `
            <div class="list-row row-flex">
              <div>
                <b>${esc(it.name)}</b> <span class="pill">${esc(it.cat)}</span>
                ${it.shopName ? `<span class="pill live" style="margin-left:3px;">🏪 ${esc(it.shopName)}</span>` : ""}<br>
                <small style="color:var(--muted);">📍 ${esc(it.zone)} • ₹ <input type="number" value="${safeNum(it.pricePer500g, 0)}" min="1" style="width:76px; display:inline-block; padding:3px 6px;" onchange="adminUpdateItemPrice('${esc(it.id)}', this.value)"> ${esc(unitTag)}</small>
              </div>
              <button type="button" class="btn btn-sm btn-danger" onclick="adminDeleteItem('${esc(it.id)}')">🗑️</button>
            </div>
          `;
        }).join("");
  }

  function addNewZone() {
    unlockAudioContext();
    const name = (document.getElementById("newZoneName").value || "").trim();
    if (!name) { toast("ಝೋನ್ ಹೆಸರು ನಮೂದಿಸಿ."); return; }
    const zones = readList(ZONES_KEY, DEFAULT_ZONES);
    if (!zones.includes(name)) { zones.push(name); writeList(ZONES_KEY, zones, "zones"); }
    document.getElementById("newZoneName").value = "";
    renderAllAdmin();
  }

  function removeZone(idx) {
    unlockAudioContext();
    const zones = readList(ZONES_KEY, DEFAULT_ZONES);
    if (zones.length <= 1) return;
    zones.splice(idx, 1);
    writeList(ZONES_KEY, zones, "zones");
    renderAllAdmin();
  }

  function toggleRiderVerify(riderId) {
    unlockAudioContext();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const r = riders.find(x => x && x.id === riderId);
    if (!r) return;
    r.verified = !r.verified;
    writeList(RIDERS_KEY, riders, "riders");
    renderAllAdmin();
  }

  function toggleRiderBlock(riderId) {
    unlockAudioContext();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const r = riders.find(x => x && x.id === riderId);
    if (!r) return;
    r.blocked = !r.blocked;
    writeList(RIDERS_KEY, riders, "riders");
    renderAllAdmin();
  }

  function addNewCategory() {
    unlockAudioContext();
    const keyRaw = (document.getElementById("newCatKey").value || "").trim().toLowerCase().replace(/[^a-z0-9_]/g, "_");
    const icon = (document.getElementById("newCatIcon").value || "✨").trim();
    const label = (document.getElementById("newCatLabel").value || "").trim();
    if (!keyRaw || !label) return;
    const cats = getCats();
    if (!cats.some(c => c && c.key === keyRaw)) { cats.push({ key: keyRaw, icon, label, live: true }); writeList(CATS_KEY, cats, "cats"); }
    document.getElementById("newCatKey").value = "";
    document.getElementById("newCatLabel").value = "";
    renderAllAdmin();
  }

  function toggleCategoryLive(key) {
    unlockAudioContext();
    const cats = getCats();
    const c = cats.find(x => x && x.key === key);
    if (!c) return;
    c.live = !c.live;
    writeList(CATS_KEY, cats, "cats");
    renderAllAdmin();
  }

  function assignOrderRider(oid, riderId) {
    unlockAudioContext();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    if (riderId) {
      const r = riders.find(x => x && x.id === riderId);
      if (r && r.blocked) { toast("ಈ Rider Block ಆಗಿದ್ದಾರೆ!"); renderOrdersList(); return; }
      if (r && !r.verified) { toast("ಈ Rider ಇನ್ನೂ Verify ಆಗಿಲ್ಲ!"); renderOrdersList(); return; }
    }
    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    o.assignedRider = riderId || null;
    if (riderId && o.status === "Pending") o.status = "Accepted";
    localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));
    rtdbPut("orders", orders);
    renderAllAdmin();
  }

  function setOrderStatus(oid, st) {
    unlockAudioContext();
    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    o.status = st;
    localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));
    rtdbPut("orders", orders);
    renderAllAdmin();
  }

  function renderOrdersList() {
    const allOrders = getOrders().filter(Boolean);
    const orders = selectedDateFilter
      ? allOrders.filter(o => extractOrderDateISO(o) === selectedDateFilter)
      : allOrders;

    const zFilter = document.getElementById("ordZoneFilter").value;
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS).filter(Boolean);
    const eligibleRiders = riders.filter(r => r.verified && !r.blocked);
    const list = zFilter === "ALL" ? orders : orders.filter(o => o.zone === zFilter);
    const box = document.getElementById("ordersListBox");
    if (!list.length) {
      box.innerHTML = `<p style='color:var(--muted); margin-top:8px;'>${selectedDateFilter ? esc(selectedDateFilter) + " ದಿನಾಂಕದಂದು " : ""}ಯಾವುದೇ ಆರ್ಡರ್‌ಗಳಿಲ್ಲ.</p>`;
      return;
    }
    box.innerHTML = list.map(o => {
      const pClass = o.status === "Delivered" ? "pill done" : o.status === "Ready for Pickup" ? "pill soon" : "pill";
      const itemsArr = Array.isArray(o.items) ? o.items : [];
      return `
        <div class="list-row">
          <div class="row-flex">
            <b>#${esc(o.id)} • ${esc(o.name || "ಗ್ರಾಹಕ")} • ₹${Math.max(0, safeNum(o.total || o.totalAmount, 0))} ${o.manualAssigned ? '<span class="pill" style="background:#e0e7ff; color:#3730a3;">Manual</span>' : ''}</b>
            <span class="${pClass}">${esc(o.status)}</span>
          </div>
          <small style="color:var(--muted); display:block; margin-top:3px;">📅 ${esc(extractOrderDateISO(o))} • 📍 ${esc(o.zone || "")} • ${Math.max(0, safeNum(o.distanceKm, 3.5))} km</small>
          <div style="margin-top:4px;">${itemsArr.map(i => {
            const isW = isWeightBasedCat(i.cat);
            const hasC = isCutPieceCat(i.cat);
            const qLabel = isW ? formatWeightLabel(i.qty) : `${safeNum(i.qty, 1)} ${isPacketCat(i.cat) ? "Packet" : "Service"}`;
            const cutPart = hasC && i.cut ? ` (${esc(i.cut)})` : "";
            return `${esc(i.name)}${cutPart} • ${qLabel}`;
          }).join(", ")}</div>
          <div class="grid-2" style="margin-top:8px;">
            <select onchange="assignOrderRider('${esc(o.id)}', this.value)">
              <option value="" ${!o.assignedRider ? "selected" : ""}>Rider: Unassigned</option>
              ${eligibleRiders.map(r => `<option value="${esc(r.id)}" ${o.assignedRider === r.id ? "selected" : ""}>${esc(r.code)} (${esc(r.id)})</option>`).join("")}
            </select>
            <select onchange="setOrderStatus('${esc(o.id)}', this.value)">
              ${["Pending", "Accepted", "Ready for Pickup", "Out for Delivery", "Delivered"].map(s => `<option value="${s}" ${o.status === s ? "selected" : ""}>${s}</option>`).join("")}
            </select>
          </div>
        </div>
      `;
    }).join("");
  }

  function renderAllAdmin() {
    updateAdminSoundBtnUI();
    const zones = readList(ZONES_KEY, DEFAULT_ZONES);
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS).filter(Boolean);
    const cats = getCats();
    const ads = readList(ADS_KEY, DEFAULT_MEDIA_ADS).filter(Boolean);
    const cfg = getConfig();
    const rates = getRiderRates();
    const allOrders = getOrders().filter(Boolean);

    const filteredOrders = selectedDateFilter
      ? allOrders.filter(o => extractOrderDateISO(o) === selectedDateFilter)
      : allOrders;

    const m = calcOrdersMetrics(filteredOrders, cfg, rates);
    const activeAdIncome = ads.filter(a => a.active !== false).reduce((s, a) => s + Math.max(0, safeNum(a.fee, 0)), 0);
    const netProfit = selectedDateFilter ? m.orderNetProfit : (m.itemProfit + activeAdIncome - m.deliveryPayout);
    const ridersOnDutyCount = riders.filter(r => getRiderLiveState(r, allOrders).isOnDuty).length;

    const dateBadge = document.getElementById("activeDateLabel");
    if (dateBadge) dateBadge.textContent = selectedDateFilter ? `ದಿನಾಂಕ: ${selectedDateFilter}` : "ಎಲ್ಲಾ ದಿನಗಳು (All Dates)";
    const periodEl = document.getElementById("mPeriodMode");
    if (periodEl) periodEl.textContent = selectedDateFilter || "All Dates";

    document.getElementById("mOrders").textContent = String(m.count);
    document.getElementById("mGmv").textContent = "₹" + m.gmv;
    document.getElementById("mProfitLabel").textContent = cfg.profitMode === "commission" ? `Commission (${cfg.commissionPct}%)` : `Fixed Profit (₹${cfg.fixedProfitPerItem}/it)`;
    document.getElementById("mProfitVal").textContent = "₹" + m.itemProfit;
    document.getElementById("mAdIncome").textContent = "₹" + activeAdIncome;
    document.getElementById("mDeliveryPayout").textContent = "₹" + m.deliveryPayout;
    document.getElementById("mNetProfit").textContent = "₹" + netProfit;
    document.getElementById("mRidersDuty").textContent = ridersOnDutyCount + " / " + riders.length;

    renderDayWiseTable(allOrders, cfg, rates);
    renderWithdrawalsSection();
    renderRiderLiveMonitor();
    renderJoinApplications();
    renderCouponsList();

    const shopCatSel = document.getElementById("admShopCatInput");
    if (shopCatSel) {
      const prevSC = shopCatSel.value;
      shopCatSel.innerHTML = cats.map(c => `<option value="${esc(c.key)}">${esc(c.icon)} ${esc(c.label)}</option>`).join("");
      if (prevSC && [...shopCatSel.options].some(op => op.value === prevSC)) shopCatSel.value = prevSC;
    }
    const shopZoneSel = document.getElementById("admShopZoneInput");
    if (shopZoneSel) {
      const prevSZ = shopZoneSel.value;
      shopZoneSel.innerHTML = zones.map(z => `<option value="${esc(z)}">${esc(z)}</option>`).join("");
      if (prevSZ && [...shopZoneSel.options].some(op => op.value === prevSZ)) shopZoneSel.value = prevSZ;
    }
    renderShopPinsList();

    document.getElementById("adsListBox").innerHTML = !ads.length
      ? "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ Ads ಇಲ್ಲ.</p>"
      : ads.map(ad => `
          <div class="list-row">
            <div class="row-flex">
              <div>
                <b>${ad.type === "video" ? "🎬 VIDEO" : "🖼️ IMAGE"}</b>
                <span class="pill ${ad.active !== false ? "live" : "soon"}">${ad.active !== false ? "ACTIVE" : "PAUSED"}</span>
              </div>
              <div style="display:flex; gap:6px;">
                <button type="button" class="btn btn-sm ${ad.active !== false ? "btn-accent" : "btn-success"}" onclick="toggleAdActive('${esc(ad.id)}')">${ad.active !== false ? "Pause" : "Activate"}</button>
                <button type="button" class="btn btn-sm btn-danger" onclick="deleteMediaAd('${esc(ad.id)}')">🗑️</button>
              </div>
            </div>
            <small style="color:var(--muted); display:block; margin-top:4px; word-break:break-all;">${esc(ad.src)}</small>
            <div class="grid-2" style="margin-top:8px;">
              <div>
                <label>Price (₹)</label>
                <input type="number" value="${safeNum(ad.fee, 0)}" min="0" onchange="updateAdMeta('${esc(ad.id)}', 'fee', this.value)">
              </div>
              <div>
                <label>Duration (sec)</label>
                <input type="number" value="${safeNum(ad.durationSec, 4)}" min="2" max="60" onchange="updateAdMeta('${esc(ad.id)}', 'durationSec', this.value)">
              </div>
            </div>
          </div>
        `).join("");

    let inqList = [];
    try { inqList = JSON.parse(localStorage.getItem(AD_INQ_KEY) || "[]"); } catch (e) {}
    document.getElementById("adInqListBox").innerHTML = !Array.isArray(inqList) || !inqList.length
      ? "<p style='color:var(--muted); margin-top:8px;'>ಯಾವುದೇ Ad Inquiries ಬಂದಿಲ್ಲ.</p>"
      : inqList.filter(Boolean).map(q => `
          <div class="list-row">
            <b>${esc(q.biz)}</b> • 📞 ${esc(q.phone)}<br>
            <small style="color:var(--muted);">User: ${esc(q.refUser || "")} • ${esc(q.offer || "")} • ${esc(q.createdAt || "")}</small>
          </div>
        `).join("");

    const zSel = document.getElementById("ordZoneFilter");
    const prevZ = zSel.value || "ALL";
    zSel.innerHTML = `<option value="ALL">ಎಲ್ಲಾ ಝೋನ್‌ಗಳು (All Zones)</option>` + zones.map(z => `<option value="${esc(z)}">${esc(z)}</option>`).join("");
    zSel.value = [...zSel.options].some(op => op.value === prevZ) ? prevZ : "ALL";

    const catZoneSel = document.getElementById("admCatalogZoneFilter");
    const prevCatZ = catZoneSel?.value || "ALL";
    if (catZoneSel) {
      catZoneSel.innerHTML = `<option value="ALL">ಎಲ್ಲಾ ಝೋನ್‌ಗಳು</option>` + zones.map(z => `<option value="${esc(z)}">${esc(z)}</option>`).join("");
      catZoneSel.value = [...catZoneSel.options].some(op => op.value === prevCatZ) ? prevCatZ : "ALL";
    }

    const admZSel = document.getElementById("admItemZone");
    const prevAdmZ = admZSel.value;
    admZSel.innerHTML = zones.map(z => `<option value="${esc(z)}">${esc(z)}</option>`).join("");
    if (prevAdmZ && [...admZSel.options].some(op => op.value === prevAdmZ)) admZSel.value = prevAdmZ;

    const admCSel = document.getElementById("admItemCat");
    const prevAdmC = admCSel.value;
    admCSel.innerHTML = cats.map(c => `<option value="${esc(c.key)}">${esc(c.icon)} ${esc(c.label)}</option>`).join("");
    if (prevAdmC && [...admCSel.options].some(op => op.value === prevAdmC)) admCSel.value = prevAdmC;

    onAdminCatChange();
    renderCatalogAdminList();

    document.getElementById("zonesListBox").innerHTML = zones.map((z, idx) => `
      <div class="list-row row-flex">
        <div><b>📍 ${esc(z)}</b></div>
        <button type="button" class="btn btn-sm btn-danger" onclick="removeZone(${idx})">Remove</button>
      </div>
    `).join("");

    document.getElementById("ridersListBox").innerHTML = riders.map(r => `
      <div class="list-row row-flex">
        <div>
          <b>🛵 ${esc(r.code)} (${esc(r.id)})</b>
          <span class="pill ${r.verified ? "verified" : ""}">${r.verified ? "✓ Verified" : "Unverified"}</span>
          <span class="pill ${r.blocked ? "blocked" : "live"}">${r.blocked ? "BLOCKED" : "ACTIVE"}</span><br>
          <small style="color:var(--muted);">Zone: ${esc(r.zone)}</small>
        </div>
        <div style="display:flex; gap:6px;">
          <button type="button" class="btn btn-sm btn-blue" onclick="toggleRiderVerify('${esc(r.id)}')">${r.verified ? "Unverify" : "Verify"}</button>
          <button type="button" class="btn btn-sm ${r.blocked ? "btn-success" : "btn-danger"}" onclick="toggleRiderBlock('${esc(r.id)}')">${r.blocked ? "Unblock" : "Block"}</button>
        </div>
      </div>
    `).join("");

    document.getElementById("catsListBox").innerHTML = cats.map(c => `
      <div class="list-row row-flex">
        <div>
          <b>${esc(c.icon)} ${esc(c.label)}</b> <small style="color:var(--muted);">(${esc(c.key)})</small>
          <span class="pill ${c.live ? "live" : "soon"}">${c.live ? "LIVE" : "SOON"}</span>
        </div>
        <button type="button" class="btn btn-sm ${c.live ? "btn-accent" : "btn-success"}" onclick="toggleCategoryLive('${esc(c.key)}')">
          ${c.live ? "Set SOON" : "Go LIVE"}
        </button>
      </div>
    `).join("");

    renderOrdersList();
  }

  function esc(s) {
    return String(s || "").replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
  }

  document.addEventListener("pointerdown", unlockAudioContext, { passive: true });
  document.addEventListener("keydown", unlockAudioContext, { passive: true });
  window.addEventListener("error", () => {});
  window.addEventListener("unhandledrejection", () => {});
  loadFormInputs();
  renderAllAdmin();
  pullAdminCloud(true);
  setInterval(() => pullAdminCloud(false), 5000);
</script>
</body>
</html>
