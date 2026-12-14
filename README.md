# lingolab
only for lingolab staff


<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WorkFlow Hub - 開會紀錄與採購清單管理系統</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&display=swap');
    body {
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #f1f5f9;
      color: #0f172a;
    }
    .tab-active {
      border-bottom: 2px solid #0284c7;
      color: #0284c7;
      font-weight: 600;
    }
    .modal-backdrop {
      background-color: rgba(15, 23, 42, 0.55);
      backdrop-filter: blur(2px);
    }
    @media print {
      .no-print { display: none !important; }
      body { background: white; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- ==================== 登入畫面 ==================== -->
  <div id="authView" class="min-h-screen flex items-center justify-center p-4 bg-gradient-to-br from-slate-900 via-slate-800 to-sky-950">
    <div class="w-full max-w-md bg-white rounded-2xl shadow-2xl overflow-hidden border border-slate-200">
      <div class="bg-slate-900 px-6 py-7 text-center">
        <div class="inline-flex items-center justify-center w-12 h-12 rounded-xl bg-sky-500/20 text-sky-400 mb-3">
          <i data-lucide="briefcase" class="w-6 h-6"></i>
        </div>
        <h1 class="text-xl font-bold text-white tracking-wide">WorkFlow Hub</h1>
        <p class="text-xs text-slate-400 mt-1">開會紀錄與採購清單管理系統</p>
      </div>

      <!-- 角色切換 Tabs -->
      <div class="grid grid-cols-2 border-b border-slate-200 bg-slate-50 text-sm font-medium">
        <button type="button" id="roleTabAdmin" onclick="switchAuthRole('admin')" class="py-3.5 text-center border-b-2 border-sky-600 text-sky-700 bg-white transition">
          管理員登入（完整權限）
        </button>
        <button type="button" id="roleTabViewer" onclick="switchAuthRole('viewer')" class="py-3.5 text-center border-b-2 border-transparent text-slate-500 hover:text-slate-700 transition">
          成員／訪客（僅限觀看）
        </button>
      </div>

      <!-- 管理員表單 -->
      <form id="adminLoginForm" onsubmit="handleAdminLogin(event)" class="p-6 space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1">管理員帳號</label>
          <input type="text" id="adminAccountInput" placeholder="請輸入管理員帳號" required
            class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1">管理員密碼</label>
          <input type="password" id="adminPassInput" placeholder="請輸入管理員密碼" required
            class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500" />
        </div>
        <p id="authErrorMsg" class="hidden text-xs text-rose-600 bg-rose-50 border border-rose-200 rounded-lg px-3 py-2"></p>
        <button type="submit" class="w-full py-2.5 bg-sky-600 hover:bg-sky-700 text-white text-sm font-semibold rounded-lg shadow transition flex items-center justify-center gap-2">
          <i data-lucide="shield-check" class="w-4 h-4"></i>
          以管理員身分登入
        </button>
      </form>

      <!-- 訪客／成員表單 -->
      <form id="viewerLoginForm" onsubmit="handleViewerLogin(event)" class="hidden p-6 space-y-4">
        <div class="bg-amber-50 border border-amber-200 rounded-lg p-3 text-xs text-amber-800 flex items-start gap-2">
          <i data-lucide="eye" class="w-4 h-4 shrink-0 mt-0.5 text-amber-600"></i>
          <span>此模式為<strong>唯讀檢視權限</strong>，僅可查閱開會紀錄、採購進度與匯出報表，無法新增、修改或刪除資料。</span>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1">成員帳號</label>
          <input type="text" id="viewerAccountInput" placeholder="請輸入成員帳號" required
            class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1">成員密碼</label>
          <input type="password" id="viewerPassInput" placeholder="請輸入成員密碼" required
            class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500" />
        </div>
        <p id="viewerAuthErrorMsg" class="hidden text-xs text-rose-600 bg-rose-50 border border-rose-200 rounded-lg px-3 py-2"></p>
        <button type="submit" class="w-full py-2.5 bg-slate-800 hover:bg-slate-900 text-white text-sm font-semibold rounded-lg shadow transition flex items-center justify-center gap-2">
          <i data-lucide="log-in" class="w-4 h-4"></i>
          進入唯讀檢視模式
        </button>
      </form>
    </div>
  </div>

  <!-- ==================== 主系統畫面 ==================== -->
  <div id="appView" class="hidden flex-1 flex flex-col">
    <!-- 頂部導覽列 -->
    <header class="bg-slate-900 text-white shadow-md sticky top-0 z-30 no-print">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-lg bg-sky-500/20 text-sky-400 flex items-center justify-center">
            <i data-lucide="briefcase" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span class="font-bold text-base tracking-wide">WorkFlow Hub</span>
              <span id="syncStatusBadge" class="text-[11px] px-2 py-0.5 rounded-full bg-slate-800 text-slate-300 border border-slate-700">本機儲存模式</span>
            </div>
            <p class="text-[11px] text-slate-400 hidden sm:block">開會紀錄與採購清單管理系統</p>
          </div>
        </div>

        <div class="flex items-center gap-2 sm:gap-3">
          <!-- 角色徽章 -->
          <div id="roleBadge" class="flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium"></div>

          <!-- 權限與雲端設定按鈕（僅管理員可見） -->
          <button id="btnAdminSettings" onclick="openSettingsModal()" class="hidden px-2.5 py-1.5 text-xs bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-lg border border-slate-700 flex items-center gap-1.5 transition">
            <i data-lucide="settings" class="w-3.5 h-3.5"></i>
            <span class="hidden md:inline">權限與雲端設定</span>
          </button>

          <!-- 登出 -->
          <button onclick="logout()" class="px-2.5 py-1.5 text-xs bg-rose-500/10 hover:bg-rose-500/20 text-rose-300 rounded-lg border border-rose-500/30 flex items-center gap-1.5 transition">
            <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
            <span>登出</span>
          </button>
        </div>
      </div>
    </header>

    <!-- 唯讀提示橫幅 -->
    <div id="readOnlyBanner" class="hidden bg-amber-50 border-b border-amber-200 text-amber-900 text-xs py-2 px-4 text-center no-print">
      目前為<strong>唯讀訪客模式（僅限觀看）</strong>，所有新增、編輯、刪除與狀態變更功能已鎖定。
    </div>

    <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 flex-1 space-y-6">
      <!-- 數據統計卡片 -->
      <section class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium">
            <span>累計會議場次</span>
            <i data-lucide="calendar-days" class="w-4 h-4 text-sky-600"></i>
          </div>
          <div id="statMeetings" class="text-2xl font-bold text-slate-800 mt-2">0</div>
          <div class="text-[11px] text-slate-400 mt-1">已建立之會議紀錄</div>
        </div>

        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium">
            <span>未完成待辦追蹤</span>
            <i data-lucide="check-square" class="w-4 h-4 text-amber-500"></i>
          </div>
          <div id="statPendingTodos" class="text-2xl font-bold text-amber-600 mt-2">0</div>
          <div class="text-[11px] text-slate-400 mt-1">跨會議未結案事項</div>
        </div>

        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium">
            <span>待處理採購項目</span>
            <i data-lucide="shopping-cart" class="w-4 h-4 text-indigo-600"></i>
          </div>
          <div id="statPendingItems" class="text-2xl font-bold text-indigo-600 mt-2">0</div>
          <div class="text-[11px] text-slate-400 mt-1">待採購與已下單總數</div>
        </div>

        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium">
            <span>採購總預算金額</span>
            <i data-lucide="wallet" class="w-4 h-4 text-emerald-600"></i>
          </div>
          <div id="statTotalBudget" class="text-2xl font-bold text-emerald-700 mt-2">NT$ 0</div>
          <div id="statCompletedBudget" class="text-[11px] text-slate-400 mt-1">已到貨結案：NT$ 0</div>
        </div>
      </section>

      <!-- 主分頁切換與全局資料工具 -->
      <section class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="px-4 sm:px-6 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3 bg-slate-50/70">
          <div class="flex items-center gap-6">
            <button id="tabBtnMeetings" onclick="switchMainTab('meetings')" class="py-3.5 text-sm tab-active flex items-center gap-2 transition">
              <i data-lucide="file-text" class="w-4 h-4"></i>
              開會紀錄
            </button>
            <button id="tabBtnProcurement" onclick="switchMainTab('procurement')" class="py-3.5 text-sm text-slate-500 hover:text-slate-800 flex items-center gap-2 transition">
              <i data-lucide="clipboard-list" class="w-4 h-4"></i>
              採購清單
            </button>
          </div>

          <div class="flex items-center gap-2 py-2 no-print">
            <button onclick="exportBackupJSON()" class="px-3 py-1.5 text-xs font-medium text-slate-600 bg-white hover:bg-slate-100 border border-slate-300 rounded-lg flex items-center gap-1.5 transition">
              <i data-lucide="download" class="w-3.5 h-3.5"></i>
              匯出備份 (JSON)
            </button>
            <label id="btnImportBackup" class="admin-only cursor-pointer px-3 py-1.5 text-xs font-medium text-slate-600 bg-white hover:bg-slate-100 border border-slate-300 rounded-lg flex items-center gap-1.5 transition">
              <i data-lucide="upload" class="w-3.5 h-3.5"></i>
              匯入還原
              <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
            </label>
          </div>
        </div>

        <!-- ==================== 分頁一：開會紀錄 ==================== -->
        <div id="panelMeetings" class="p-4 sm:p-6 space-y-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 no-print">
            <div class="flex flex-wrap items-center gap-2 flex-1">
              <div class="relative flex-1 min-w-[200px] max-w-xs">
                <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-2.5"></i>
                <input type="text" id="meetingSearchInput" oninput="renderMeetings()" placeholder="搜尋會議標題、與會者或內容..."
                  class="w-full pl-9 pr-3 py-2 text-xs border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500" />
              </div>
              <select id="meetingStatusFilter" onchange="renderMeetings()" class="px-3 py-2 text-xs border border-slate-300 rounded-lg bg-white focus:outline-none focus:ring-2 focus:ring-sky-500">
                <option value="all">全部狀態</option>
                <option value="pending">尚有未完成待辦</option>
                <option value="done">待辦已全數完成</option>
              </select>
            </div>

            <button onclick="openMeetingModal()" class="admin-only px-4 py-2 bg-sky-600 hover:bg-sky-700 text-white text-xs font-semibold rounded-lg shadow-sm flex items-center justify-center gap-1.5 transition">
              <i data-lucide="plus" class="w-4 h-4"></i>
              新增會議紀錄
            </button>
          </div>

          <div id="meetingsListContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
        </div>

        <!-- ==================== 分頁二：採購清單 ==================== -->
        <div id="panelProcurement" class="hidden p-4 sm:p-6 space-y-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 no-print">
            <div class="flex flex-wrap items-center gap-2 flex-1">
              <div class="relative flex-1 min-w-[200px] max-w-xs">
                <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-2.5"></i>
                <input type="text" id="procSearchInput" oninput="renderProcurement()" placeholder="搜尋品項名稱、規格或申請人..."
                  class="w-full pl-9 pr-3 py-2 text-xs border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500" />
              </div>
              <select id="procCategoryFilter" onchange="renderProcurement()" class="px-3 py-2 text-xs border border-slate-300 rounded-lg bg-white focus:outline-none focus:ring-2 focus:ring-sky-500">
                <option value="all">全部分類</option>
                <option value="辦公用品">辦公用品</option>
                <option value="硬體設備">硬體設備</option>
                <option value="工程耗材">工程耗材</option>
                <option value="軟體服務">軟體服務</option>
                <option value="其他">其他</option>
              </select>
              <select id="procStatusFilter" onchange="renderProcurement()" class="px-3 py-2 text-xs border border-slate-300 rounded-lg bg-white focus:outline-none focus:ring-2 focus:ring-sky-500">
                <option value="all">全部進度</option>
                <option value="待採購">待採購</option>
                <option value="已下單">已下單</option>
                <option value="已到貨">已到貨</option>
              </select>
            </div>

            <div class="flex items-center gap-2">
              <button onclick="exportProcurementCSV()" class="px-3 py-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold rounded-lg shadow-sm flex items-center gap-1.5 transition">
                <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                匯出 CSV
              </button>
              <button onclick="openProcModal()" class="admin-only px-4 py-2 bg-sky-600 hover:bg-sky-700 text-white text-xs font-semibold rounded-lg shadow-sm flex items-center gap-1.5 transition">
                <i data-lucide="plus" class="w-4 h-4"></i>
                新增採購項目
              </button>
            </div>
          </div>

          <div class="overflow-x-auto border border-slate-200 rounded-xl">
            <table class="w-full text-left border-collapse text-xs">
              <thead>
                <tr class="bg-slate-100 text-slate-600 border-b border-slate-200 font-semibold">
                  <th class="py-3 px-4">狀態（點擊切換）</th>
                  <th class="py-3 px-4">分類</th>
                  <th class="py-3 px-4">品項名稱與規格</th>
                  <th class="py-3 px-4 text-right">數量</th>
                  <th class="py-3 px-4 text-right">單價</th>
                  <th class="py-3 px-4 text-right">小計</th>
                  <th class="py-3 px-4">申請人／備註</th>
                  <th class="py-3 px-4 text-center admin-only no-print">操作</th>
                </tr>
              </thead>
              <tbody id="procTableBody" class="divide-y divide-slate-200 bg-white"></tbody>
            </table>
          </div>
        </div>
      </section>
    </main>
  </div>

  <!-- ==================== 彈窗：新增/編輯開會紀錄 ==================== -->
  <div id="meetingModal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-xl max-w-lg w-full max-h-[90vh] flex flex-col overflow-hidden">
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <h3 id="meetingModalTitle" class="font-bold text-sm">新增開會紀錄</h3>
        <button onclick="closeMeetingModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form onsubmit="saveMeeting(event)" class="p-6 space-y-4 overflow-y-auto text-xs">
        <input type="hidden" id="meetingIdInput" />
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">會議日期 *</label>
            <input type="date" id="meetingDateInput" required class="w-full px-3 py-2 border border-slate-300 rounded-lg" />
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">會議標題 *</label>
            <input type="text" id="meetingTitleInput" placeholder="例如：週例行進度檢討會" required class="w-full px-3 py-2 border border-slate-300 rounded-lg" />
          </div>
        </div>
        <div>
          <label class="block font-semibold text-slate-700 mb-1">與會人員</label>
          <input type="text" id="meetingAttendeesInput" placeholder="例如：阿祥、吉明、採購部" class="w-full px-3 py-2 border border-slate-300 rounded-lg" />
        </div>
        <div>
          <label class="block font-semibold text-slate-700 mb-1">會議重點摘要</label>
          <textarea id="meetingSummaryInput" rows="3" placeholder="輸入本次討論重點與結論..." class="w-full px-3 py-2 border border-slate-300 rounded-lg"></textarea>
        </div>
        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label class="font-semibold text-slate-700">決議與待辦追蹤事項</label>
            <button type="button" onclick="addTodoInputRow()" class="text-sky-600 hover:text-sky-700 font-semibold flex items-center gap-1">
              <i data-lucide="plus-circle" class="w-3.5 h-3.5"></i> 新增一項
            </button>
          </div>
          <div id="todoInputsContainer" class="space-y-2"></div>
        </div>
        <div class="pt-3 border-t border-slate-200 flex justify-end gap-2">
          <button type="button" onclick="closeMeetingModal()" class="px-4 py-2 border border-slate-300 rounded-lg text-slate-600 hover:bg-slate-50">取消</button>
          <button type="submit" class="px-5 py-2 bg-sky-600 hover:bg-sky-700 text-white font-semibold rounded-lg">儲存紀錄</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== 彈窗：新增/編輯採購項目 ==================== -->
  <div id="procModal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-xl max-w-md w-full overflow-hidden">
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <h3 id="procModalTitle" class="font-bold text-sm">新增採購項目</h3>
        <button onclick="closeProcModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form onsubmit="saveProcItem(event)" class="p-6 space-y-4 text-xs">
        <input type="hidden" id="procIdInput" />
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">分類</label>
            <select id="procCategoryInput" class="w-full px-3 py-2 border border-slate-300 rounded-lg bg-white">
              <option value="辦公用品">辦公用品</option>
              <option value="硬體設備">硬體設備</option>
              <option value="工程耗材">工程耗材</option>
              <option value="軟體服務">軟體服務</option>
              <option value="其他">其他</option>
            </select>
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">目前狀態</label>
            <select id="procStatusInput" class="w-full px-3 py-2 border border-slate-300 rounded-lg bg-white">
              <option value="待採購">待採購</option>
              <option value="已下單">已下單</option>
              <option value="已到貨">已到貨</option>
            </select>
          </div>
        </div>
        <div>
          <label class="block font-semibold text-slate-700 mb-1">品項名稱與規格 *</label>
          <input type="text" id="procNameInput" placeholder="例如：A4 影印紙 70磅 (5包/箱)" required class="w-full px-3 py-2 border border-slate-300 rounded-lg" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">數量 *</label>
            <input type="number" id="procQtyInput" min="1" value="1" required class="w-full px-3 py-2 border border-slate-300 rounded-lg" />
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">預估單價 (NT$) *</label>
            <input type="number" id="procPriceInput" min="0" value="0" required class="w-full px-3 py-2 border border-slate-300 rounded-lg" />
          </div>
        </div>
        <div>
          <label class="block font-semibold text-slate-700 mb-1">申請人／廠商備註</label>
          <input type="text" id="procNoteInput" placeholder="例如：阿祥申請 / PChome採購" class="w-full px-3 py-2 border border-slate-300 rounded-lg" />
        </div>
        <div class="pt-3 border-t border-slate-200 flex justify-end gap-2">
          <button type="button" onclick="closeProcModal()" class="px-4 py-2 border border-slate-300 rounded-lg text-slate-600 hover:bg-slate-50">取消</button>
          <button type="submit" class="px-5 py-2 bg-sky-600 hover:bg-sky-700 text-white font-semibold rounded-lg">儲存項目</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== 彈窗：管理員權限與雲端設定 ==================== -->
  <div id="settingsModal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-xl max-w-lg w-full max-h-[90vh] flex flex-col overflow-hidden">
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <h3 class="font-bold text-sm">管理員密碼與雲端即時同步設定</h3>
        <button onclick="closeSettingsModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <div class="p-6 space-y-5 overflow-y-auto text-xs">
        <div class="space-y-2">
          <label class="block font-bold text-slate-800">1. 變更管理員帳號與密碼</label>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            <input type="text" id="newAdminAccountInput" placeholder="新管理員帳號（留空維持原帳號）" class="px-3 py-2 border border-slate-300 rounded-lg" />
            <input type="text" id="newAdminPassInput" placeholder="新管理員密碼（留空維持原密碼）" class="px-3 py-2 border border-slate-300 rounded-lg" />
          </div>
          <div class="flex justify-end">
            <button type="button" onclick="updateAdminCredentials()" class="px-4 py-2 bg-slate-800 hover:bg-slate-900 text-white font-semibold rounded-lg">更新帳號密碼</button>
          </div>
        </div>

        <div class="border-t border-slate-200 pt-4 space-y-2">
          <label class="block font-bold text-slate-800">2. 唯讀觀看帳號管理（僅指定成員可登入觀看）</label>
          <div id="viewerAccountsList" class="bg-slate-50 border border-slate-200 rounded-lg p-2.5 space-y-1.5"></div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 pt-1">
            <input type="text" id="newViewerAccountInput" placeholder="新增帳號" class="px-3 py-2 border border-slate-300 rounded-lg" />
            <input type="text" id="newViewerPassInput" placeholder="設定密碼" class="px-3 py-2 border border-slate-300 rounded-lg" />
            <button type="button" onclick="addViewerAccount()" class="px-3 py-2 bg-slate-700 hover:bg-slate-800 text-white font-semibold rounded-lg">新增觀看帳號</button>
          </div>
        </div>

        <div class="border-t border-slate-200 pt-4 space-y-2">
          <label class="block font-bold text-slate-800">3. 綁定 Firebase Realtime Database（實現多人跨裝置即時同步）</label>
          <p class="text-slate-500 leading-relaxed">
            若要在外出時讓團隊成員直接開啟網址看到您最新更新的內容，請至 Firebase Console 建立免費專案與 Realtime Database，並將 <code class="bg-slate-100 px-1 rounded">firebaseConfig</code> JSON 貼於下方：
          </p>
          <textarea id="firebaseConfigInput" rows="5" placeholder='{"apiKey": "...", "authDomain": "...", "databaseURL": "https://xxx.firebaseio.com", "projectId": "..."}'
            class="w-full p-3 font-mono text-[11px] border border-slate-300 rounded-lg bg-slate-50"></textarea>
          <div class="flex justify-between items-center pt-1">
            <button type="button" onclick="clearFirebaseConfig()" class="text-rose-600 hover:underline">清除雲端設定（切回單機模式）</button>
            <button type="button" onclick="saveFirebaseConfig()" class="px-4 py-2 bg-sky-600 hover:bg-sky-700 text-white font-semibold rounded-lg">儲存並連線</button>
          </div>
        </div>

        <div class="border-t border-slate-200 pt-4 flex justify-between items-center">
          <span class="text-slate-500">清空目前工作區所有會議與採購資料：</span>
          <button type="button" onclick="resetAllWorkspaceData()" class="px-3 py-1.5 bg-rose-50 text-rose-600 hover:bg-rose-100 border border-rose-200 rounded-lg font-semibold">
            一鍵清空全部資料
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Firebase SDK (Compat for single-file portability) -->
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>

  <script>
    // ==================== 狀態與儲存鍵值 ====================
    const STORAGE_KEYS = {
      SESSION: 'wfh_session_v5',
      ADMIN_ACCOUNT: 'wfh_admin_account_v5',
      ADMIN_PASS: 'wfh_admin_pass_v5',
      VIEWER_ACCOUNTS: 'wfh_viewer_accounts_v5',
      DATA: 'wfh_workspace_data_v5',
      FB_CONFIG: 'wfh_firebase_config_v5'
    };

    const DEFAULT_ADMIN = {
      account: 'steven.lin',
      pass: '815645'
    };

    const DEFAULT_VIEWERS = [
      { account: 'leo', pass: '0000' },
      { account: 'doris', pass: '0000' }
    ];

    let currentUser = null; // { name, role: 'admin' | 'viewer' }
    let workspaceData = { meetings: [], procurement: [] }; // 預設完全空白，無範例資料
    let fbDb = null;

    // ==================== 初始化 ====================
    window.addEventListener('DOMContentLoaded', () => {
      lucide.createIcons();
      initFirebaseIfConfigured();

      const savedSession = sessionStorage.getItem(STORAGE_KEYS.SESSION);
      if (savedSession) {
        currentUser = JSON.parse(savedSession);
        enterApp();
      }
    });

    function getAdminAccount() {
      return localStorage.getItem(STORAGE_KEYS.ADMIN_ACCOUNT) || DEFAULT_ADMIN.account;
    }

    function getAdminPassword() {
      return localStorage.getItem(STORAGE_KEYS.ADMIN_PASS) || DEFAULT_ADMIN.pass;
    }

    // ==================== 登入與權限控制 ====================
    function switchAuthRole(role) {
      const isAdmin = role === 'admin';
      document.getElementById('roleTabAdmin').className = isAdmin
        ? 'py-3.5 text-center border-b-2 border-sky-600 text-sky-700 bg-white transition'
        : 'py-3.5 text-center border-b-2 border-transparent text-slate-500 hover:text-slate-700 transition';
      document.getElementById('roleTabViewer').className = !isAdmin
        ? 'py-3.5 text-center border-b-2 border-sky-600 text-sky-700 bg-white transition'
        : 'py-3.5 text-center border-b-2 border-transparent text-slate-500 hover:text-slate-700 transition';

      document.getElementById('adminLoginForm').classList.toggle('hidden', !isAdmin);
      document.getElementById('viewerLoginForm').classList.toggle('hidden', isAdmin);
      document.getElementById('authErrorMsg').classList.add('hidden');
    }

    function handleAdminLogin(e) {
      e.preventDefault();
      const account = document.getElementById('adminAccountInput').value.trim();
      const pass = document.getElementById('adminPassInput').value;
      const errEl = document.getElementById('authErrorMsg');

      if (account !== getAdminAccount() || pass !== getAdminPassword()) {
        errEl.textContent = '管理員帳號或密碼錯誤，請重新輸入。';
        errEl.classList.remove('hidden');
        return;
      }

      errEl.classList.add('hidden');
      currentUser = { name: account, role: 'admin' };
      sessionStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(currentUser));
      enterApp();
    }

    function getViewerAccounts() {
      const raw = localStorage.getItem(STORAGE_KEYS.VIEWER_ACCOUNTS);
      if (!raw) {
        localStorage.setItem(STORAGE_KEYS.VIEWER_ACCOUNTS, JSON.stringify(DEFAULT_VIEWERS));
        return [...DEFAULT_VIEWERS];
      }
      try {
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) ? parsed : [...DEFAULT_VIEWERS];
      } catch (e) {
        return [...DEFAULT_VIEWERS];
      }
    }

    function handleViewerLogin(e) {
      e.preventDefault();
      const account = document.getElementById('viewerAccountInput').value.trim().toLowerCase();
      const pass = document.getElementById('viewerPassInput').value;
      const errEl = document.getElementById('viewerAuthErrorMsg');
      const viewers = getViewerAccounts();

      const matched = viewers.find(v => v.account.toLowerCase() === account && v.pass === pass);
      if (!matched) {
        errEl.textContent = '觀看帳號或密碼錯誤，請重新輸入。';
        errEl.classList.remove('hidden');
        return;
      }

      errEl.classList.add('hidden');
      currentUser = { name: matched.account, role: 'viewer' };
      sessionStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(currentUser));
      enterApp();
    }

    function logout() {
      currentUser = null;
      sessionStorage.removeItem(STORAGE_KEYS.SESSION);
      document.getElementById('appView').classList.add('hidden');
      document.getElementById('authView').classList.remove('hidden');
      document.getElementById('adminPassInput').value = '';
      if (document.getElementById('viewerPassInput')) {
        document.getElementById('viewerPassInput').value = '';
      }
    }

    function isAdmin() {
      return currentUser && currentUser.role === 'admin';
    }

    function enterApp() {
      document.getElementById('authView').classList.add('hidden');
      document.getElementById('appView').classList.remove('hidden');

      const adminMode = isAdmin();
      const roleBadge = document.getElementById('roleBadge');

      if (adminMode) {
        roleBadge.className = 'flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium bg-sky-500/20 text-sky-300 border border-sky-500/30';
        roleBadge.innerHTML = `<i data-lucide="shield-check" class="w-3.5 h-3.5"></i><span>${escapeHTML(currentUser.name)}（管理員）</span>`;
        document.getElementById('btnAdminSettings').classList.remove('hidden');
        document.getElementById('readOnlyBanner').classList.add('hidden');
      } else {
        roleBadge.className = 'flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium bg-amber-500/20 text-amber-300 border border-amber-500/30';
        roleBadge.innerHTML = `<i data-lucide="eye" class="w-3.5 h-3.5"></i><span>${escapeHTML(currentUser.name)}（僅限觀看）</span>`;
        document.getElementById('btnAdminSettings').classList.add('hidden');
        document.getElementById('readOnlyBanner').classList.remove('hidden');
      }

      // 控制所有 admin-only 元素顯示狀態
      document.querySelectorAll('.admin-only').forEach(el => {
        el.classList.toggle('hidden', !adminMode);
      });

      loadWorkspaceData();
      lucide.createIcons();
    }

    // ==================== 資料讀寫（雲端即時同步 / 本機雙模） ====================
    function initFirebaseIfConfigured() {
      const raw = localStorage.getItem(STORAGE_KEYS.FB_CONFIG);
      if (!raw) return;
      try {
        const cfg = JSON.parse(raw);
        if (!firebase.apps.length) {
          firebase.initializeApp(cfg);
        }
        fbDb = firebase.database();
        const badge = document.getElementById('syncStatusBadge');
        badge.textContent = '雲端即時同步中';
        badge.className = 'text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/30';
      } catch (err) {
        console.error('Firebase 初始化失敗:', err);
      }
    }

    function loadWorkspaceData() {
      if (fbDb) {
        fbDb.ref('workflow_hub_shared').on('value', snapshot => {
          const val = snapshot.val();
          workspaceData = {
            meetings: val && val.meetings ? Object.values(val.meetings) : [],
            procurement: val && val.procurement ? Object.values(val.procurement) : []
          };
          refreshAllViews();
        });
      } else {
        const raw = localStorage.getItem(STORAGE_KEYS.DATA);
        if (raw) {
          try {
            workspaceData = JSON.parse(raw);
          } catch (e) {
            workspaceData = { meetings: [], procurement: [] };
          }
        } else {
          workspaceData = { meetings: [], procurement: [] };
        }
        refreshAllViews();
      }
    }

    function persistWorkspaceData() {
      if (!isAdmin()) return;
      if (fbDb) {
        fbDb.ref('workflow_hub_shared').set(workspaceData);
      } else {
        localStorage.setItem(STORAGE_KEYS.DATA, JSON.stringify(workspaceData));
        refreshAllViews();
      }
    }

    function refreshAllViews() {
      updateStats();
      renderMeetings();
      renderProcurement();
      lucide.createIcons();
    }

    // ==================== 分頁切換與統計 ====================
    function switchMainTab(tab) {
      const isMeetings = tab === 'meetings';
      document.getElementById('panelMeetings').classList.toggle('hidden', !isMeetings);
      document.getElementById('panelProcurement').classList.toggle('hidden', isMeetings);

      document.getElementById('tabBtnMeetings').className = isMeetings
        ? 'py-3.5 text-sm tab-active flex items-center gap-2 transition'
        : 'py-3.5 text-sm text-slate-500 hover:text-slate-800 flex items-center gap-2 transition';
      document.getElementById('tabBtnProcurement').className = !isMeetings
        ? 'py-3.5 text-sm tab-active flex items-center gap-2 transition'
        : 'py-3.5 text-sm text-slate-500 hover:text-slate-800 flex items-center gap-2 transition';
    }

    function updateStats() {
      const meetings = workspaceData.meetings || [];
      const procurement = workspaceData.procurement || [];

      let pendingTodos = 0;
      meetings.forEach(m => {
        (m.todos || []).forEach(t => { if (!t.done) pendingTodos++; });
      });

      let pendingItems = 0;
      let totalBudget = 0;
      let completedBudget = 0;
      procurement.forEach(p => {
        const sub = (Number(p.qty) || 0) * (Number(p.price) || 0);
        totalBudget += sub;
        if (p.status === '已到貨') {
          completedBudget += sub;
        } else {
          pendingItems++;
        }
      });

      document.getElementById('statMeetings').textContent = meetings.length;
      document.getElementById('statPendingTodos').textContent = pendingTodos;
      document.getElementById('statPendingItems').textContent = pendingItems;
      document.getElementById('statTotalBudget').textContent = `NT$ ${totalBudget.toLocaleString()}`;
      document.getElementById('statCompletedBudget').textContent = `已到貨結案：NT$ ${completedBudget.toLocaleString()}`;
    }

    // ==================== 開會紀錄功能 ====================
    function renderMeetings() {
      const container = document.getElementById('meetingsListContainer');
      const keyword = document.getElementById('meetingSearchInput').value.trim().toLowerCase();
      const statusFilter = document.getElementById('meetingStatusFilter').value;
      const adminMode = isAdmin();

      let list = [...(workspaceData.meetings || [])].sort((a, b) => (b.date || '').localeCompare(a.date || ''));

      list = list.filter(m => {
        const todos = m.todos || [];
        const hasPending = todos.some(t => !t.done);
        if (statusFilter === 'pending' && !hasPending) return false;
        if (statusFilter === 'done' && (todos.length === 0 || hasPending)) return false;

        if (keyword) {
          const hay = `${m.title} ${m.attendees} ${m.summary} ${todos.map(t => t.text).join(' ')}`.toLowerCase();
          if (!hay.includes(keyword)) return false;
        }
        return true;
      });

      if (list.length === 0) {
        container.innerHTML = `
          <div class="col-span-full py-12 text-center border-2 border-dashed border-slate-200 rounded-xl bg-slate-50/50">
            <i data-lucide="folder-open" class="w-10 h-10 text-slate-300 mx-auto mb-2"></i>
            <p class="text-sm font-medium text-slate-500">目前尚無任何開會紀錄</p>
            <p class="text-xs text-slate-400 mt-1">${adminMode ? '點擊右上角「新增會議紀錄」建立第一筆紀錄' : '等待管理員新增會議紀錄後即可在此查閱'}</p>
          </div>`;
        return;
      }

      container.innerHTML = list.map(m => {
        const todos = m.todos || [];
        const doneCount = todos.filter(t => t.done).length;
        const todosHTML = todos.length
          ? todos.map((t, idx) => `
              <label class="flex items-start gap-2 text-xs py-1 ${adminMode ? 'cursor-pointer hover:bg-slate-50 rounded px-1' : 'cursor-default'}">
                <input type="checkbox" ${t.done ? 'checked' : ''} ${adminMode ? `onchange="toggleTodo('${m.id}', ${idx})"` : 'disabled'}
                  class="mt-0.5 rounded border-slate-300 text-sky-600 focus:ring-sky-500" />
                <span class="${t.done ? 'line-through text-slate-400' : 'text-slate-700'}">${escapeHTML(t.text)}</span>
              </label>`).join('')
          : '<p class="text-xs text-slate-400 italic">無待辦追蹤事項</p>';

        return `
          <article class="bg-white border border-slate-200 rounded-xl p-5 shadow-sm hover:shadow transition flex flex-col justify-between">
            <div>
              <div class="flex items-start justify-between gap-2">
                <div>
                  <span class="inline-block text-[11px] font-semibold px-2 py-0.5 rounded bg-sky-50 text-sky-700 border border-sky-200 mb-1.5">${escapeHTML(m.date || '未指定日期')}</span>
                  <h3 class="font-bold text-base text-slate-800">${escapeHTML(m.title)}</h3>
                </div>
                <div class="flex items-center gap-1 no-print">
                  <button onclick="copyMeetingText('${m.id}')" title="複製純文字分享" class="p-1.5 text-slate-400 hover:text-sky-600 rounded-lg hover:bg-slate-100">
                    <i data-lucide="copy" class="w-4 h-4"></i>
                  </button>
                  ${adminMode ? `
                    <button onclick="openMeetingModal('${m.id}')" title="編輯" class="p-1.5 text-slate-400 hover:text-amber-600 rounded-lg hover:bg-slate-100">
                      <i data-lucide="pencil" class="w-4 h-4"></i>
                    </button>
                    <button onclick="deleteMeeting('${m.id}')" title="刪除" class="p-1.5 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-slate-100">
                      <i data-lucide="trash-2" class="w-4 h-4"></i>
                    </button>` : ''}
                </div>
              </div>

              ${m.attendees ? `<p class="text-xs text-slate-500 mt-1.5 flex items-center gap-1.5"><i data-lucide="users" class="w-3.5 h-3.5 text-slate-400"></i>與會：${escapeHTML(m.attendees)}</p>` : ''}
              ${m.summary ? `<p class="text-xs text-slate-600 bg-slate-50 p-3 rounded-lg mt-3 whitespace-pre-line leading-relaxed border border-slate-100">${escapeHTML(m.summary)}</p>` : ''}
            </div>

            <div class="mt-4 pt-3 border-t border-slate-100">
              <div class="flex items-center justify-between text-[11px] font-semibold text-slate-500 mb-1.5">
                <span>決議與待辦事項</span>
                <span>進度 ${doneCount} / ${todos.length}</span>
              </div>
              <div class="space-y-0.5">${todosHTML}</div>
            </div>
          </article>`;
      }).join('');
    }

    function openMeetingModal(id = null) {
      if (!isAdmin()) return;
      const modal = document.getElementById('meetingModal');
      const container = document.getElementById('todoInputsContainer');
      container.innerHTML = '';

      if (id) {
        const m = workspaceData.meetings.find(x => x.id === id);
        if (!m) return;
        document.getElementById('meetingModalTitle').textContent = '編輯開會紀錄';
        document.getElementById('meetingIdInput').value = m.id;
        document.getElementById('meetingDateInput').value = m.date || '';
        document.getElementById('meetingTitleInput').value = m.title || '';
        document.getElementById('meetingAttendeesInput').value = m.attendees || '';
        document.getElementById('meetingSummaryInput').value = m.summary || '';
        (m.todos || []).forEach(t => addTodoInputRow(t.text, t.done));
      } else {
        document.getElementById('meetingModalTitle').textContent = '新增開會紀錄';
        document.getElementById('meetingIdInput').value = '';
        document.getElementById('meetingDateInput').value = new Date().toISOString().split('T')[0];
        document.getElementById('meetingTitleInput').value = '';
        document.getElementById('meetingAttendeesInput').value = '';
        document.getElementById('meetingSummaryInput').value = '';
        addTodoInputRow();
      }

      modal.classList.remove('hidden');
      lucide.createIcons();
    }

    function closeMeetingModal() {
      document.getElementById('meetingModal').classList.add('hidden');
    }

    function addTodoInputRow(text = '', done = false) {
      const container = document.getElementById('todoInputsContainer');
      const div = document.createElement('div');
      div.className = 'flex items-center gap-2';
      div.innerHTML = `
        <input type="checkbox" ${done ? 'checked' : ''} class="todo-done-chk rounded border-slate-300 text-sky-600" />
        <input type="text" value="${escapeHTML(text)}" placeholder="輸入待辦事項內容..." class="todo-text-inp flex-1 px-3 py-1.5 border border-slate-300 rounded-lg" />
        <button type="button" onclick="this.parentElement.remove()" class="text-slate-400 hover:text-rose-600 p-1"><i data-lucide="x" class="w-4 h-4"></i></button>
      `;
      container.appendChild(div);
      lucide.createIcons();
    }

    function saveMeeting(e) {
      e.preventDefault();
      if (!isAdmin()) return;
      const id = document.getElementById('meetingIdInput').value;
      const date = document.getElementById('meetingDateInput').value;
      const title = document.getElementById('meetingTitleInput').value.trim();
      const attendees = document.getElementById('meetingAttendeesInput').value.trim();
      const summary = document.getElementById('meetingSummaryInput').value.trim();

      const todos = [];
      document.querySelectorAll('#todoInputsContainer > div').forEach(row => {
        const text = row.querySelector('.todo-text-inp').value.trim();
        const done = row.querySelector('.todo-done-chk').checked;
        if (text) todos.push({ text, done });
      });

      if (id) {
        const idx = workspaceData.meetings.findIndex(x => x.id === id);
        if (idx > -1) workspaceData.meetings[idx] = { id, date, title, attendees, summary, todos };
      } else {
        workspaceData.meetings.push({ id: 'm_' + Date.now(), date, title, attendees, summary, todos });
      }

      persistWorkspaceData();
      closeMeetingModal();
    }

    function toggleTodo(meetingId, todoIdx) {
      if (!isAdmin()) return;
      const m = workspaceData.meetings.find(x => x.id === meetingId);
      if (m && m.todos && m.todos[todoIdx]) {
        m.todos[todoIdx].done = !m.todos[todoIdx].done;
        persistWorkspaceData();
      }
    }

    function deleteMeeting(id) {
      if (!isAdmin()) return;
      if (!confirm('確定要刪除此筆開會紀錄嗎？')) return;
      workspaceData.meetings = workspaceData.meetings.filter(x => x.id !== id);
      persistWorkspaceData();
    }

    function copyMeetingText(id) {
      const m = workspaceData.meetings.find(x => x.id === id);
      if (!m) return;
      const todosText = (m.todos || []).map(t => `${t.done ? '[已完成]' : '[待辦]'} ${t.text}`).join('\n');
      const text = `【會議紀錄】${m.title}\n日期：${m.date}\n與會：${m.attendees || '無'}\n\n重點摘要：\n${m.summary || '無'}\n\n決議與待辦：\n${todosText || '無'}`;
      navigator.clipboard.writeText(text).then(() => alert('已複製會議紀錄文字，可直接貼上至 Line 或 Email！'));
    }

    // ==================== 採購清單功能 ====================
    function renderProcurement() {
      const tbody = document.getElementById('procTableBody');
      const keyword = document.getElementById('procSearchInput').value.trim().toLowerCase();
      const catFilter = document.getElementById('procCategoryFilter').value;
      const statusFilter = document.getElementById('procStatusFilter').value;
      const adminMode = isAdmin();

      let list = [...(workspaceData.procurement || [])];
      list = list.filter(p => {
        if (catFilter !== 'all' && p.category !== catFilter) return false;
        if (statusFilter !== 'all' && p.status !== statusFilter) return false;
        if (keyword) {
          const hay = `${p.name} ${p.category} ${p.note}`.toLowerCase();
          if (!hay.includes(keyword)) return false;
        }
        return true;
      });

      if (list.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="8" class="py-12 text-center text-slate-400">
              目前尚無符合條件的採購項目${adminMode ? '，請點擊右上角「新增採購項目」建立' : ''}
            </td>
          </tr>`;
        return;
      }

      const badgeStyles = {
        '待採購': 'bg-amber-50 text-amber-700 border-amber-200',
        '已下單': 'bg-sky-50 text-sky-700 border-sky-200',
        '已到貨': 'bg-emerald-50 text-emerald-700 border-emerald-200'
      };

      tbody.innerHTML = list.map(p => {
        const sub = (Number(p.qty) || 0) * (Number(p.price) || 0);
        const badgeClass = badgeStyles[p.status] || 'bg-slate-100 text-slate-700 border-slate-200';
        return `
          <tr class="hover:bg-slate-50/80 transition">
            <td class="py-3 px-4">
              <button ${adminMode ? `onclick="cycleProcStatus('${p.id}')"` : 'disabled'}
                title="${adminMode ? '點擊切換進度狀態' : '僅管理員可切換狀態'}"
                class="px-2.5 py-1 rounded-full text-[11px] font-semibold border ${badgeClass} ${adminMode ? 'cursor-pointer hover:opacity-80' : 'cursor-default'}">
                ${escapeHTML(p.status)}
              </button>
            </td>
            <td class="py-3 px-4 text-slate-500">${escapeHTML(p.category)}</td>
            <td class="py-3 px-4 font-medium text-slate-800">${escapeHTML(p.name)}</td>
            <td class="py-3 px-4 text-right font-mono">${Number(p.qty).toLocaleString()}</td>
            <td class="py-3 px-4 text-right font-mono">NT$ ${Number(p.price).toLocaleString()}</td>
            <td class="py-3 px-4 text-right font-mono font-semibold text-slate-800">NT$ ${sub.toLocaleString()}</td>
            <td class="py-3 px-4 text-slate-500">${escapeHTML(p.note || '-')}</td>
            ${adminMode ? `
              <td class="py-3 px-4 text-center no-print">
                <button onclick="openProcModal('${p.id}')" class="p-1 text-slate-400 hover:text-amber-600"><i data-lucide="pencil" class="w-4 h-4"></i></button>
                <button onclick="deleteProcItem('${p.id}')" class="p-1 text-slate-400 hover:text-rose-600"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
              </td>` : ''}
          </tr>`;
      }).join('');
    }

    function openProcModal(id = null) {
      if (!isAdmin()) return;
      const modal = document.getElementById('procModal');
      if (id) {
        const p = workspaceData.procurement.find(x => x.id === id);
        if (!p) return;
        document.getElementById('procModalTitle').textContent = '編輯採購項目';
        document.getElementById('procIdInput').value = p.id;
        document.getElementById('procCategoryInput').value = p.category;
        document.getElementById('procStatusInput').value = p.status;
        document.getElementById('procNameInput').value = p.name;
        document.getElementById('procQtyInput').value = p.qty;
        document.getElementById('procPriceInput').value = p.price;
        document.getElementById('procNoteInput').value = p.note || '';
      } else {
        document.getElementById('procModalTitle').textContent = '新增採購項目';
        document.getElementById('procIdInput').value = '';
        document.getElementById('procCategoryInput').value = '辦公用品';
        document.getElementById('procStatusInput').value = '待採購';
        document.getElementById('procNameInput').value = '';
        document.getElementById('procQtyInput').value = 1;
        document.getElementById('procPriceInput').value = 0;
        document.getElementById('procNoteInput').value = '';
      }
      modal.classList.remove('hidden');
    }

    function closeProcModal() {
      document.getElementById('procModal').classList.add('hidden');
    }

    function saveProcItem(e) {
      e.preventDefault();
      if (!isAdmin()) return;
      const id = document.getElementById('procIdInput').value;
      const item = {
        id: id || 'p_' + Date.now(),
        category: document.getElementById('procCategoryInput').value,
        status: document.getElementById('procStatusInput').value,
        name: document.getElementById('procNameInput').value.trim(),
        qty: Number(document.getElementById('procQtyInput').value) || 1,
        price: Number(document.getElementById('procPriceInput').value) || 0,
        note: document.getElementById('procNoteInput').value.trim()
      };

      if (id) {
        const idx = workspaceData.procurement.findIndex(x => x.id === id);
        if (idx > -1) workspaceData.procurement[idx] = item;
      } else {
        workspaceData.procurement.push(item);
      }

      persistWorkspaceData();
      closeProcModal();
    }

    function cycleProcStatus(id) {
      if (!isAdmin()) return;
      const order = ['待採購', '已下單', '已到貨'];
      const p = workspaceData.procurement.find(x => x.id === id);
      if (!p) return;
      const nextIdx = (order.indexOf(p.status) + 1) % order.length;
      p.status = order[nextIdx];
      persistWorkspaceData();
    }

    function deleteProcItem(id) {
      if (!isAdmin()) return;
      if (!confirm('確定要刪除此採購項目嗎？')) return;
      workspaceData.procurement = workspaceData.procurement.filter(x => x.id !== id);
      persistWorkspaceData();
    }

    function exportProcurementCSV() {
      const rows = [['狀態', '分類', '品項名稱與規格', '數量', '單價', '小計', '申請人/備註']];
      (workspaceData.procurement || []).forEach(p => {
        const sub = (Number(p.qty) || 0) * (Number(p.price) || 0);
        rows.push([p.status, p.category, p.name, p.qty, p.price, sub, p.note || '']);
      });
      const csv = '\uFEFF' + rows.map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(',')).join('\n');
      downloadFile(csv, `採購清單_${new Date().toISOString().split('T')[0]}.csv`, 'text/csv;charset=utf-8;');
    }

    // ==================== 備份與管理員設定 ====================
    function exportBackupJSON() {
      const json = JSON.stringify(workspaceData, null, 2);
      downloadFile(json, `WorkFlowHub_備份_${new Date().toISOString().split('T')[0]}.json`, 'application/json');
    }

    function importBackupJSON(e) {
      if (!isAdmin()) return;
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          const parsed = JSON.parse(ev.target.result);
          if (Array.isArray(parsed.meetings) && Array.isArray(parsed.procurement)) {
            workspaceData = parsed;
            persistWorkspaceData();
            alert('資料還原成功！');
          } else {
            alert('JSON 格式不符，請確認是否為本系統匯出的備份檔。');
          }
        } catch (err) {
          alert('檔案解析失敗：' + err.message);
        }
        e.target.value = '';
      };
      reader.readAsText(file);
    }

    function openSettingsModal() {
      if (!isAdmin()) return;
      document.getElementById('newAdminAccountInput').value = '';
      document.getElementById('newAdminPassInput').value = '';
      document.getElementById('newViewerAccountInput').value = '';
      document.getElementById('newViewerPassInput').value = '';
      renderViewerAccountsList();
      document.getElementById('firebaseConfigInput').value = localStorage.getItem(STORAGE_KEYS.FB_CONFIG) || '';
      document.getElementById('settingsModal').classList.remove('hidden');
      lucide.createIcons();
    }

    function renderViewerAccountsList() {
      const listEl = document.getElementById('viewerAccountsList');
      const viewers = getViewerAccounts();
      if (!viewers.length) {
        listEl.innerHTML = '<p class="text-slate-400">目前無已設定的觀看帳號</p>';
        return;
      }
      listEl.innerHTML = viewers.map(v => `
        <div class="flex items-center justify-between bg-white px-2.5 py-1.5 rounded border border-slate-200">
          <span>帳號：<strong class="text-slate-800">${escapeHTML(v.account)}</strong>（密碼：<span class="font-mono text-slate-600">${escapeHTML(v.pass)}</span>）</span>
          <button type="button" onclick="removeViewerAccount('${escapeHTML(v.account)}')" class="text-rose-600 hover:underline text-[11px]">移除</button>
        </div>
      `).join('');
    }

    function addViewerAccount() {
      if (!isAdmin()) return;
      const acc = document.getElementById('newViewerAccountInput').value.trim();
      const pass = document.getElementById('newViewerPassInput').value.trim();
      if (!acc || !pass) return alert('請同時填寫觀看帳號與密碼！');
      const viewers = getViewerAccounts();
      const idx = viewers.findIndex(v => v.account.toLowerCase() === acc.toLowerCase());
      if (idx > -1) {
        viewers[idx] = { account: acc, pass };
      } else {
        viewers.push({ account: acc, pass });
      }
      localStorage.setItem(STORAGE_KEYS.VIEWER_ACCOUNTS, JSON.stringify(viewers));
      document.getElementById('newViewerAccountInput').value = '';
      document.getElementById('newViewerPassInput').value = '';
      renderViewerAccountsList();
      alert('已更新觀看帳號設定！');
    }

    function removeViewerAccount(acc) {
      if (!isAdmin()) return;
      if (!confirm(`確定要移除觀看帳號「${acc}」嗎？`)) return;
      const viewers = getViewerAccounts().filter(v => v.account !== acc);
      localStorage.setItem(STORAGE_KEYS.VIEWER_ACCOUNTS, JSON.stringify(viewers));
      renderViewerAccountsList();
    }

    function closeSettingsModal() {
      document.getElementById('settingsModal').classList.add('hidden');
    }

    function updateAdminCredentials() {
      if (!isAdmin()) return;
      const newAcc = document.getElementById('newAdminAccountInput').value.trim();
      const newPass = document.getElementById('newAdminPassInput').value.trim();
      if (!newAcc && !newPass) return alert('請輸入要變更的新帳號或新密碼！');
      if (newAcc) {
        localStorage.setItem(STORAGE_KEYS.ADMIN_ACCOUNT, newAcc);
        currentUser.name = newAcc;
        sessionStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(currentUser));
      }
      if (newPass) {
        localStorage.setItem(STORAGE_KEYS.ADMIN_PASS, newPass);
      }
      document.getElementById('newAdminAccountInput').value = '';
      document.getElementById('newAdminPassInput').value = '';
      enterApp();
      alert('管理員帳號密碼已更新！下次登入請使用新設定。');
    }

    function saveFirebaseConfig() {
      if (!isAdmin()) return;
      const raw = document.getElementById('firebaseConfigInput').value.trim();
      if (!raw) return alert('請貼上 Firebase Config JSON！');
      try {
        const parsed = JSON.parse(raw);
        if (!parsed.databaseURL) return alert('設定中缺少 databaseURL 欄位，請確認已啟用 Realtime Database。');
        localStorage.setItem(STORAGE_KEYS.FB_CONFIG, JSON.stringify(parsed));
        alert('雲端設定已儲存，頁面將重新載入以建立連線。');
        location.reload();
      } catch (err) {
        alert('JSON 格式錯誤，請確認屬性名稱皆有雙引號包覆。');
      }
    }

    function clearFirebaseConfig() {
      if (!isAdmin()) return;
      localStorage.removeItem(STORAGE_KEYS.FB_CONFIG);
      alert('已清除雲端設定，頁面將重新載入並切回單機模式。');
      location.reload();
    }

    function resetAllWorkspaceData() {
      if (!isAdmin()) return;
      if (!confirm('警告：此動作將清空所有開會紀錄與採購清單且無法復原，確定繼續？')) return;
      workspaceData = { meetings: [], procurement: [] };
      persistWorkspaceData();
      closeSettingsModal();
    }

    // ==================== 工具函式 ====================
    function escapeHTML(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function downloadFile(content, filename, mimeType) {
      const blob = new Blob([content], { type: mimeType });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }
  </script>
</body>
</html>
