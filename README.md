<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Andersons Job Card - Fillable Digital Form</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
    }

    /* Clean Print Styles so the form prints just like a crisp paper job card */
    @media print {
      body {
        background-color: #ffffff !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      .no-print {
        display: none !important;
      }
      .print-container {
        box-shadow: none !important;
        border: 1.5px solid #000000 !important;
        max-width: 100% !important;
        width: 100% !important;
        margin: 0 !important;
        border-radius: 0 !important;
      }
      .card-table, .card-table th, .card-table td, .grid-cell {
        border-color: #000000 !important;
      }
      input, select, textarea {
        background: transparent !important;
        color: #000000 !important;
        appearance: none !important;
        -webkit-appearance: none !important;
      }
      input::placeholder, textarea::placeholder {
        color: transparent !important;
      }
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-900 min-h-screen py-4 px-2 sm:py-8 sm:px-4">

  <!-- Toast / Message Box Notification (replaces alert/confirm) -->
  <div id="toast" class="no-print fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-2 bg-slate-900 text-white text-sm font-medium px-4 py-3 rounded-xl shadow-xl transition-all duration-200">
    <span id="toast-icon">✓</span>
    <span id="toast-message">Action completed</span>
  </div>

  <!-- Confirmation Modal for Clearing Form -->
  <div id="clear-modal" class="no-print fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl border border-slate-200">
      <h3 class="text-lg font-bold text-slate-900 mb-2">Clear Job Card?</h3>
      <p class="text-sm text-slate-600 mb-5">This will erase all entered details on the current job card. Are you sure you want to continue?</p>
      <div class="flex justify-end gap-2">
        <button type="button" id="cancel-clear-btn" class="px-4 py-2.5 rounded-xl text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 transition">
          Cancel
        </button>
        <button type="button" id="confirm-clear-btn" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700 transition">
          Clear All
        </button>
      </div>
    </div>
  </div>

  <!-- Main Wrapper -->
  <div class="max-w-3xl mx-auto">

    <!-- Top Action Toolbar (Hidden on Print) -->
    <div class="no-print mb-4 bg-white p-3 sm:p-4 rounded-2xl shadow-sm border border-slate-200 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2">
        <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-slate-900 text-white font-bold text-sm">A</span>
        <div>
          <h2 class="text-sm font-bold text-slate-800 leading-tight">Digital Job Card</h2>
          <p class="text-xs text-slate-500">Auto-saves locally as you type</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto justify-end">
        <button type="button" id="btn-sample" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-xl bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100 active:scale-[0.99] transition">
          Load Sample Data
        </button>
        <button type="button" id="btn-clear" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-xl bg-slate-100 text-slate-700 hover:bg-slate-200 active:scale-[0.99] transition">
          Clear Form
        </button>
        <button type="button" id="btn-copy" class="px-3 py-2 text-xs sm:text-sm font-semibold rounded-xl bg-emerald-600 text-white hover:bg-emerald-700 active:scale-[0.99] transition shadow-xs">
          Copy Text Summary
        </button>
        <button type="button" id="btn-print" class="px-3 py-2 text-xs sm:text-sm font-semibold rounded-xl bg-slate-900 text-white hover:bg-slate-800 active:scale-[0.99] transition shadow-xs">
          Print / Save PDF
        </button>
      </div>
    </div>

    <!-- Printable Job Card Sheet -->
    <form id="job-card-form" class="print-container bg-white rounded-2xl shadow-md border-2 border-slate-800 overflow-hidden" autocomplete="off">

      <!-- Card Header -->
      <div class="border-b-2 border-slate-800 bg-slate-50 py-3 px-4 text-center">
        <h1 class="text-lg sm:text-xl font-extrabold tracking-wider text-slate-900 uppercase">
          ANDERSONS JOB CARD
        </h1>
      </div>

      <!-- Top Details Section (Key / Value Grid matching the paper form) -->
      <div class="divide-y divide-slate-400">

        <!-- Driver Name -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="driverName" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            Driver Name
          </label>
          <div class="col-span-7 sm:col-span-8 relative flex items-center">
            <input type="text" id="driverName" name="driverName" placeholder="Full Name" autocomplete="off"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 focus:outline-none focus:bg-blue-50/50" />
            <!-- Saved Driver Name Suggestions Dropdown -->
            <div id="driver-suggestions"
              class="no-print hidden absolute left-0 right-0 top-full z-30 mt-0.5 bg-white border border-slate-300 rounded-xl shadow-lg max-h-44 overflow-y-auto divide-y divide-slate-100">
            </div>
          </div>
        </div>

        <!-- Customer -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="customer" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            Customer
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center">
            <select id="customer" name="customer"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 bg-white focus:outline-none focus:bg-blue-50/50 cursor-pointer">
              <option value="">Select Customer...</option>
              <option value="Royal Mail">Royal Mail</option>
              <option value="B and M">B and M</option>
            </select>
          </div>
        </div>

        <!-- Job Reference -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="jobReference" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            Job Reference
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center">
            <input type="text" id="jobReference" name="jobReference" placeholder="e.g. NPSC5013" autocapitalize="characters"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-semibold uppercase tracking-wide text-slate-900 focus:outline-none focus:bg-blue-50/50" />
          </div>
        </div>

        <!-- Day / Date -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="dayDate" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            Day / Date
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center gap-2 pr-2">
            <input type="text" id="dayDate" name="dayDate" placeholder="DD/MM/YYYY"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 focus:outline-none focus:bg-blue-50/50" />
            <button type="button" id="btn-today" title="Set Today's Date"
              class="no-print shrink-0 px-2.5 py-1 text-xs font-medium rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-300">
              Today
            </button>
          </div>
        </div>

        <!-- Truck Reg -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="truckReg" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            Truck Reg
          </label>
          <div class="col-span-7 sm:col-span-8 relative flex items-center">
            <input type="text" id="truckReg" name="truckReg" placeholder="e.g. PX61 BJU" autocomplete="off"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-semibold uppercase tracking-wide text-slate-900 focus:outline-none focus:bg-blue-50/50" />
            <!-- Saved Truck Reg Suggestions Dropdown -->
            <div id="truck-reg-suggestions"
              class="no-print hidden absolute left-0 right-0 top-full z-30 mt-0.5 bg-white border border-slate-300 rounded-xl shadow-lg max-h-44 overflow-y-auto divide-y divide-slate-100">
            </div>
          </div>
        </div>

        <!-- Start Mileage -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="startMileage" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            Start Mileage
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center">
            <input type="number" inputmode="numeric" id="startMileage" name="startMileage" placeholder="0"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 focus:outline-none focus:bg-blue-50/50" />
          </div>
        </div>

        <!-- End Mileage -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="endMileage" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            End Mileage
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center">
            <input type="number" inputmode="numeric" id="endMileage" name="endMileage" placeholder="0"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 focus:outline-none focus:bg-blue-50/50" />
          </div>
        </div>

        <!-- Total Mileage (Auto-calculated + Manual Override) -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="totalMileage" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center justify-between">
            <span>Total Mileage</span>
            <span id="mileage-badge" class="no-print text-[10px] font-semibold uppercase px-1.5 py-0.5 rounded bg-blue-100 text-blue-700">Auto</span>
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center pr-2">
            <input type="text" id="totalMileage" name="totalMileage" placeholder="Auto-calculated"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-bold text-slate-900 focus:outline-none focus:bg-blue-50/50" />
            <button type="button" id="reset-mileage-auto" class="no-print hidden shrink-0 px-2 py-1 text-xs font-medium rounded-lg bg-slate-100 text-slate-600 hover:bg-slate-200">
              Auto
            </button>
          </div>
        </div>

        <!-- Start Shift Time -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="startShiftTime" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            Start Shift Time
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center">
            <input type="time" id="startShiftTime" name="startShiftTime"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 focus:outline-none focus:bg-blue-50/50" />
          </div>
        </div>

        <!-- End Shift Time -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="endShiftTime" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center">
            End Shift Time
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center">
            <input type="time" id="endShiftTime" name="endShiftTime"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 focus:outline-none focus:bg-blue-50/50" />
          </div>
        </div>

        <!-- Total Shift Time (Auto-calculated + Manual Override) -->
        <div class="grid grid-cols-12 items-stretch">
          <label for="totalShiftTime" class="col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center justify-between">
            <span>Total Shift Time</span>
            <span id="shift-badge" class="no-print text-[10px] font-semibold uppercase px-1.5 py-0.5 rounded bg-blue-100 text-blue-700">Auto</span>
          </label>
          <div class="col-span-7 sm:col-span-8 flex items-center pr-2">
            <input type="text" id="totalShiftTime" name="totalShiftTime" placeholder="Auto-calculated (e.g. 8h 30m)"
              class="w-full px-3 py-2.5 text-sm sm:text-base font-bold text-slate-900 focus:outline-none focus:bg-blue-50/50" />
            <button type="button" id="reset-shift-auto" class="no-print hidden shrink-0 px-2 py-1 text-xs font-medium rounded-lg bg-slate-100 text-slate-600 hover:bg-slate-200">
              Auto
            </button>
          </div>
        </div>

      </div>

      <!-- Dynamic Delivery / Collection Section -->
      <div class="border-t-2 border-slate-800">
        <div id="stops-container" class="divide-y divide-slate-800">
          <!-- Stops are rendered dynamically here -->
        </div>

        <!-- Add Another Delivery / Collection Button -->
        <div class="no-print p-3 bg-slate-50 border-t border-slate-300 flex justify-center">
          <button type="button" id="btn-add-stop"
            class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-semibold rounded-xl bg-blue-600 text-white hover:bg-blue-700 active:scale-[0.99] transition shadow-xs">
            <span class="text-base leading-none">+</span>
            <span>Add Delivery / Collection</span>
          </button>
        </div>
      </div>
    </form>

    <!-- Bottom Quick Action Bar (Mobile Friendly, Hidden on Print) -->
    <div class="no-print mt-4 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-500 px-1">
      <p>Tip: Tap <strong>Copy Text Summary</strong> to paste directly into WhatsApp or SMS.</p>
      <div class="flex items-center gap-2 w-full sm:w-auto">
        <button type="button" id="btn-copy-bottom" class="w-full sm:w-auto px-4 py-2.5 text-sm font-semibold rounded-xl bg-emerald-600 text-white hover:bg-emerald-700 transition shadow-xs">
          Copy Summary for WhatsApp
        </button>
        <button type="button" id="btn-print-bottom" class="w-full sm:w-auto px-4 py-2.5 text-sm font-semibold rounded-xl bg-slate-900 text-white hover:bg-slate-800 transition shadow-xs">
          Print / PDF
        </button>
      </div>
    </div>

  </div>

  <!-- Hidden textarea fallback for reliable clipboard copy inside iframes -->
  <textarea id="clipboard-helper" class="sr-only" aria-hidden="true"></textarea>

  <script>
    /**
     * Andersons Job Card Application Logic
     * Handles auto-calculations (mileage & overnight shift durations),
     * local storage persistence, sample data prefill, WhatsApp summary formatting, and print.
     */
    document.addEventListener('DOMContentLoaded', () => {
      const STORAGE_KEY = 'andersons_job_card_v1';
      const DRIVER_NAMES_KEY = 'andersons_driver_names_v1';
      const TRUCK_REGS_KEY = 'andersons_truck_regs_v1';

      // Form elements
      const form = document.getElementById('job-card-form');
      const customerInput = document.getElementById('customer');
      const dayDateInput = document.getElementById('dayDate');
      const driverNameInput = document.getElementById('driverName');
      const driverSuggestionsEl = document.getElementById('driver-suggestions');
      const truckRegInput = document.getElementById('truckReg');
      const truckRegSuggestionsEl = document.getElementById('truck-reg-suggestions');
      const startMileageInput = document.getElementById('startMileage');
      const endMileageInput = document.getElementById('endMileage');
      const totalMileageInput = document.getElementById('totalMileage');
      const startShiftInput = document.getElementById('startShiftTime');
      const endShiftInput = document.getElementById('endShiftTime');
      const totalShiftInput = document.getElementById('totalShiftTime');
      const jobReferenceInput = document.getElementById('jobReference');
      const stopsContainer = document.getElementById('stops-container');
      const addStopBtn = document.getElementById('btn-add-stop');

      // Badges & Auto-reset buttons
      const mileageBadge = document.getElementById('mileage-badge');
      const resetMileageAutoBtn = document.getElementById('reset-mileage-auto');
      const shiftBadge = document.getElementById('shift-badge');
      const resetShiftAutoBtn = document.getElementById('reset-shift-auto');

      // Track manual overrides and dynamic stops
      let manualMileageOverride = false;
      let manualShiftOverride = false;
      let stops = [{ type: '', location: '', postcode: '' }];

      // Toast helper (never uses alert)
      let toastTimer = null;
      function showToast(message, isError = false) {
        const toast = document.getElementById('toast');
        const toastMsg = document.getElementById('toast-message');
        const toastIcon = document.getElementById('toast-icon');
        toastMsg.textContent = message;
        toastIcon.textContent = isError ? '!' : '✓';
        toast.classList.remove('hidden', 'bg-slate-900', 'bg-rose-600');
        toast.classList.add('flex', isError ? 'bg-rose-600' : 'bg-slate-900');

        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toast.classList.add('hidden');
          toast.classList.remove('flex');
        }, 2800);
      }

      // Retrieve saved driver names from localStorage
      function getSavedDriverNames() {
        try {
          const raw = localStorage.getItem(DRIVER_NAMES_KEY);
          const parsed = raw ? JSON.parse(raw) : [];
          return Array.isArray(parsed) ? parsed : [];
        } catch (err) {
          return [];
        }
      }

      // Save a driver name to localStorage (deduplicated, most recent first)
      function saveDriverName(name) {
        const cleaned = (name || '').trim();
        if (cleaned.length < 2) return;
        try {
          const existing = getSavedDriverNames().filter(
            n => n.toLowerCase() !== cleaned.toLowerCase()
          );
          existing.unshift(cleaned);
          localStorage.setItem(DRIVER_NAMES_KEY, JSON.stringify(existing.slice(0, 30)));
        } catch (err) {
          // Ignore storage errors
        }
      }

      // Remove a specific saved driver name (in case of typos)
      function removeSavedDriverName(nameToRemove) {
        try {
          const updated = getSavedDriverNames().filter(
            n => n.toLowerCase() !== nameToRemove.toLowerCase()
          );
          localStorage.setItem(DRIVER_NAMES_KEY, JSON.stringify(updated));
        } catch (err) {
          // Ignore storage errors
        }
      }

      function hideDriverSuggestions() {
        driverSuggestionsEl.classList.add('hidden');
      }

      // Render matching driver name suggestions under the Driver Name input
      function renderDriverSuggestions(query = '') {
        const names = getSavedDriverNames();
        const q = query.trim().toLowerCase();
        const matches = names.filter(name =>
          q === '' ? true : name.toLowerCase().includes(q) && name.toLowerCase() !== q
        );

        if (matches.length === 0) {
          hideDriverSuggestions();
          return;
        }

        driverSuggestionsEl.innerHTML = '';
        matches.forEach(name => {
          const row = document.createElement('div');
          row.className = 'flex items-center justify-between hover:bg-blue-50 transition';

          const selectBtn = document.createElement('button');
          selectBtn.type = 'button';
          selectBtn.textContent = name;
          selectBtn.className = 'flex-1 text-left px-3 py-2.5 text-sm font-medium text-slate-800';
          selectBtn.addEventListener('pointerdown', (e) => {
            e.preventDefault();
            driverNameInput.value = name;
            saveDriverName(name);
            saveToLocalStorage();
            hideDriverSuggestions();
          });

          const removeBtn = document.createElement('button');
          removeBtn.type = 'button';
          removeBtn.title = `Remove ${name}`;
          removeBtn.textContent = '×';
          removeBtn.className = 'px-3 py-2.5 text-slate-400 hover:text-rose-600 text-base font-bold leading-none';
          removeBtn.addEventListener('pointerdown', (e) => {
            e.preventDefault();
            removeSavedDriverName(name);
            renderDriverSuggestions(driverNameInput.value);
          });

          row.appendChild(selectBtn);
          row.appendChild(removeBtn);
          driverSuggestionsEl.appendChild(row);
        });

        driverSuggestionsEl.classList.remove('hidden');
      }

      // Retrieve saved truck registration numbers from localStorage
      function getSavedTruckRegs() {
        try {
          const raw = localStorage.getItem(TRUCK_REGS_KEY);
          const parsed = raw ? JSON.parse(raw) : [];
          return Array.isArray(parsed) ? parsed : [];
        } catch (err) {
          return [];
        }
      }

      // Save a truck registration number to localStorage (uppercased, deduplicated, most recent first)
      function saveTruckReg(reg) {
        const cleaned = (reg || '').trim().toUpperCase();
        if (cleaned.length < 2) return;
        try {
          const existing = getSavedTruckRegs().filter(
            r => r.toUpperCase() !== cleaned
          );
          existing.unshift(cleaned);
          localStorage.setItem(TRUCK_REGS_KEY, JSON.stringify(existing.slice(0, 30)));
        } catch (err) {
          // Ignore storage errors
        }
      }

      // Remove a specific saved truck registration number
      function removeSavedTruckReg(regToRemove) {
        try {
          const updated = getSavedTruckRegs().filter(
            r => r.toUpperCase() !== regToRemove.toUpperCase()
          );
          localStorage.setItem(TRUCK_REGS_KEY, JSON.stringify(updated));
        } catch (err) {
          // Ignore storage errors
        }
      }

      function hideTruckRegSuggestions() {
        truckRegSuggestionsEl.classList.add('hidden');
      }

      // Render matching truck reg suggestions under the Truck Reg input
      function renderTruckRegSuggestions(query = '') {
        const regs = getSavedTruckRegs();
        const q = query.trim().toUpperCase();
        const matches = regs.filter(reg =>
          q === '' ? true : reg.toUpperCase().includes(q) && reg.toUpperCase() !== q
        );

        if (matches.length === 0) {
          hideTruckRegSuggestions();
          return;
        }

        truckRegSuggestionsEl.innerHTML = '';
        matches.forEach(reg => {
          const row = document.createElement('div');
          row.className = 'flex items-center justify-between hover:bg-blue-50 transition';

          const selectBtn = document.createElement('button');
          selectBtn.type = 'button';
          selectBtn.textContent = reg;
          selectBtn.className = 'flex-1 text-left px-3 py-2.5 text-sm font-semibold uppercase tracking-wide text-slate-800';
          selectBtn.addEventListener('pointerdown', (e) => {
            e.preventDefault();
            truckRegInput.value = reg;
            saveTruckReg(reg);
            saveToLocalStorage();
            hideTruckRegSuggestions();
          });

          const removeBtn = document.createElement('button');
          removeBtn.type = 'button';
          removeBtn.title = `Remove ${reg}`;
          removeBtn.textContent = '×';
          removeBtn.className = 'px-3 py-2.5 text-slate-400 hover:text-rose-600 text-base font-bold leading-none';
          removeBtn.addEventListener('pointerdown', (e) => {
            e.preventDefault();
            removeSavedTruckReg(reg);
            renderTruckRegSuggestions(truckRegInput.value);
          });

          row.appendChild(selectBtn);
          row.appendChild(removeBtn);
          truckRegSuggestionsEl.appendChild(row);
        });

        truckRegSuggestionsEl.classList.remove('hidden');
      }

      // Update badge states for Auto vs Manual
      function updateOverrideUI() {
        if (manualMileageOverride) {
          mileageBadge.textContent = 'Manual';
          mileageBadge.className = 'no-print text-[10px] font-semibold uppercase px-1.5 py-0.5 rounded bg-amber-100 text-amber-800';
          resetMileageAutoBtn.classList.remove('hidden');
        } else {
          mileageBadge.textContent = 'Auto';
          mileageBadge.className = 'no-print text-[10px] font-semibold uppercase px-1.5 py-0.5 rounded bg-blue-100 text-blue-700';
          resetMileageAutoBtn.classList.add('hidden');
        }

        if (manualShiftOverride) {
          shiftBadge.textContent = 'Manual';
          shiftBadge.className = 'no-print text-[10px] font-semibold uppercase px-1.5 py-0.5 rounded bg-amber-100 text-amber-800';
          resetShiftAutoBtn.classList.remove('hidden');
        } else {
          shiftBadge.textContent = 'Auto';
          shiftBadge.className = 'no-print text-[10px] font-semibold uppercase px-1.5 py-0.5 rounded bg-blue-100 text-blue-700';
          resetShiftAutoBtn.classList.add('hidden');
        }
      }

      // Auto-calculate Total Mileage
      function calculateTotalMileage() {
        if (manualMileageOverride) return;
        const startVal = parseFloat(startMileageInput.value);
        const endVal = parseFloat(endMileageInput.value);

        if (!isNaN(startVal) && !isNaN(endVal)) {
          const diff = endVal - startVal;
          totalMileageInput.value = diff >= 0 ? `${diff} miles` : `${diff} (check readings)`;
        } else {
          totalMileageInput.value = '';
        }
      }

      // Auto-calculate Total Shift Time (supports overnight shifts crossing midnight)
      function calculateTotalShiftTime() {
        if (manualShiftOverride) return;
        const startStr = startShiftInput.value;
        const endStr = endShiftInput.value;

        if (startStr && endStr) {
          const [sh, sm] = startStr.split(':').map(Number);
          const [eh, em] = endStr.split(':').map(Number);

          let startMinutes = sh * 60 + sm;
          let endMinutes = eh * 60 + em;

          // If end time is earlier than start time, assume shift crossed midnight
          if (endMinutes < startMinutes) {
            endMinutes += 24 * 60;
          }

          const totalMinutes = endMinutes - startMinutes;
          const hours = Math.floor(totalMinutes / 60);
          const mins = totalMinutes % 60;

          const decimalHours = (totalMinutes / 60).toFixed(2);
          totalShiftInput.value = `${hours}h ${String(mins).padStart(2, '0')}m (${decimalHours} hrs)`;
        } else {
          totalShiftInput.value = '';
        }
      }

      // Render dynamic Delivery / Collection stops
      function renderStops() {
        stopsContainer.innerHTML = '';

        stops.forEach((stop, index) => {
          const stopBlock = document.createElement('div');
          stopBlock.className = 'divide-y divide-slate-400';

          // Stop Header Row
          const headerRow = document.createElement('div');
          headerRow.className = 'px-3 py-2 bg-slate-100/90 flex items-center justify-between';

          const titleSpan = document.createElement('span');
          titleSpan.className = 'text-xs sm:text-sm font-bold uppercase tracking-wide text-slate-800';
          titleSpan.textContent = `Deliver / Collect ${index + 1}`;
          headerRow.appendChild(titleSpan);

          if (stops.length > 1) {
            const removeBtn = document.createElement('button');
            removeBtn.type = 'button';
            removeBtn.textContent = 'Remove';
            removeBtn.className = 'no-print px-2.5 py-1 text-xs font-semibold rounded-lg text-rose-700 bg-rose-50 hover:bg-rose-100 border border-rose-200 transition';
            removeBtn.addEventListener('click', () => {
              stops.splice(index, 1);
              renderStops();
              saveToLocalStorage();
              showToast(`Removed Deliver / Collect ${index + 1}`);
            });
            headerRow.appendChild(removeBtn);
          }

          stopBlock.appendChild(headerRow);

          // Type Row (Collection / Delivery Dropdown)
          const typeRow = document.createElement('div');
          typeRow.className = 'grid grid-cols-12 items-stretch';

          const typeLabel = document.createElement('label');
          typeLabel.htmlFor = `stop-type-${index}`;
          typeLabel.className = 'col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center';
          typeLabel.textContent = 'Type';

          const typeCell = document.createElement('div');
          typeCell.className = 'col-span-7 sm:col-span-8 flex items-center';

          const typeSelect = document.createElement('select');
          typeSelect.id = `stop-type-${index}`;
          typeSelect.className = 'w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 bg-white focus:outline-none focus:bg-blue-50/50 cursor-pointer';
          typeSelect.innerHTML = `
            <option value="">Select Collection or Delivery...</option>
            <option value="Collection">Collection</option>
            <option value="Delivery">Delivery</option>
          `;
          typeSelect.value = stop.type || '';
          typeSelect.addEventListener('change', () => {
            stops[index].type = typeSelect.value;
            saveToLocalStorage();
          });

          typeCell.appendChild(typeSelect);
          typeRow.appendChild(typeLabel);
          typeRow.appendChild(typeCell);
          stopBlock.appendChild(typeRow);

          // Delivery / Collection Location Row
          const locRow = document.createElement('div');
          locRow.className = 'grid grid-cols-12 items-stretch';

          const locLabel = document.createElement('label');
          locLabel.htmlFor = `stop-location-${index}`;
          locLabel.className = 'col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center';
          locLabel.textContent = 'Site Name - Town';

          const locCell = document.createElement('div');
          locCell.className = 'col-span-7 sm:col-span-8 flex items-center';

          const locInput = document.createElement('input');
          locInput.type = 'text';
          locInput.id = `stop-location-${index}`;
          locInput.placeholder = 'e.g. Royal Mail - Northampton';
          locInput.value = stop.location || '';
          locInput.className = 'w-full px-3 py-2.5 text-sm sm:text-base font-medium text-slate-900 focus:outline-none focus:bg-blue-50/50';
          locInput.addEventListener('input', () => {
            stops[index].location = locInput.value;
            saveToLocalStorage();
          });

          locCell.appendChild(locInput);
          locRow.appendChild(locLabel);
          locRow.appendChild(locCell);
          stopBlock.appendChild(locRow);

          // Postcode Row (Auto-uppercased)
          const postRow = document.createElement('div');
          postRow.className = 'grid grid-cols-12 items-stretch';

          const postLabel = document.createElement('label');
          postLabel.htmlFor = `stop-postcode-${index}`;
          postLabel.className = 'col-span-5 sm:col-span-4 px-3 py-2.5 text-sm sm:text-base font-semibold text-slate-800 border-r border-slate-400 bg-slate-50/60 flex items-center';
          postLabel.textContent = 'Postcode';

          const postCell = document.createElement('div');
          postCell.className = 'col-span-7 sm:col-span-8 flex items-center';

          const postInput = document.createElement('input');
          postInput.type = 'text';
          postInput.id = `stop-postcode-${index}`;
          postInput.placeholder = 'e.g. MK13 8GW';
          postInput.autocapitalize = 'characters';
          postInput.value = (stop.postcode || '').toUpperCase();
          postInput.className = 'w-full px-3 py-2.5 text-sm sm:text-base font-semibold uppercase tracking-wide text-slate-900 focus:outline-none focus:bg-blue-50/50';
          postInput.addEventListener('input', () => {
            const pos = postInput.selectionStart;
            postInput.value = postInput.value.toUpperCase();
            if (pos !== null) postInput.setSelectionRange(pos, pos);
            stops[index].postcode = postInput.value;
            saveToLocalStorage();
          });
          postInput.addEventListener('blur', () => {
            postInput.value = postInput.value.trim().toUpperCase();
            stops[index].postcode = postInput.value;
            saveToLocalStorage();
          });

          postCell.appendChild(postInput);
          postRow.appendChild(postLabel);
          postRow.appendChild(postCell);
          stopBlock.appendChild(postRow);

          stopsContainer.appendChild(stopBlock);
        });
      }

      // Add a new Delivery / Collection stop
      addStopBtn.addEventListener('click', () => {
        stops.push({ type: '', location: '', postcode: '' });
        renderStops();
        saveToLocalStorage();
        const newSelect = document.getElementById(`stop-type-${stops.length - 1}`);
        if (newSelect) newSelect.focus();
        showToast(`Added Deliver / Collect ${stops.length}`);
      });

      // Save current form state to localStorage
      function saveToLocalStorage() {
        try {
          const topFieldIds = [
            'customer',
            'jobReference',
            'dayDate',
            'driverName',
            'truckReg',
            'startMileage',
            'endMileage',
            'totalMileage',
            'startShiftTime',
            'endShiftTime',
            'totalShiftTime'
          ];
          const fields = {};
          topFieldIds.forEach(id => {
            const el = document.getElementById(id);
            if (el) fields[id] = el.value;
          });
          const data = {
            manualMileageOverride,
            manualShiftOverride,
            fields,
            stops
          };
          localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
        } catch (err) {
          // Ignore storage quota or private browsing errors
        }
      }

      // Load state from localStorage
      function loadFromLocalStorage() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) {
            renderStops();
            return;
          }
          const data = JSON.parse(raw);
          manualMileageOverride = Boolean(data.manualMileageOverride);
          manualShiftOverride = Boolean(data.manualShiftOverride);
          updateOverrideUI();

          if (data.fields) {
            Object.entries(data.fields).forEach(([id, value]) => {
              const el = document.getElementById(id);
              if (el) el.value = value;
            });
          }

          if (Array.isArray(data.stops) && data.stops.length > 0) {
            stops = data.stops.map(s => ({
              type: s.type || '',
              location: s.location || '',
              postcode: (s.postcode || '').toUpperCase()
            }));
          } else {
            stops = [{ type: '', location: '', postcode: '' }];
          }
          renderStops();
        } catch (err) {
          stops = [{ type: '', location: '', postcode: '' }];
          renderStops();
        }
      }

      startMileageInput.addEventListener('input', () => {
        calculateTotalMileage();
        saveToLocalStorage();
      });

      endMileageInput.addEventListener('input', () => {
        calculateTotalMileage();
        saveToLocalStorage();
      });

      totalMileageInput.addEventListener('input', () => {
        manualMileageOverride = totalMileageInput.value.trim() !== '';
        updateOverrideUI();
        saveToLocalStorage();
      });

      resetMileageAutoBtn.addEventListener('click', () => {
        manualMileageOverride = false;
        updateOverrideUI();
        calculateTotalMileage();
        saveToLocalStorage();
        showToast('Mileage set to auto-calculate');
      });

      startShiftInput.addEventListener('input', () => {
        calculateTotalShiftTime();
        saveToLocalStorage();
      });

      endShiftInput.addEventListener('input', () => {
        calculateTotalShiftTime();
        saveToLocalStorage();
      });

      totalShiftInput.addEventListener('input', () => {
        manualShiftOverride = totalShiftInput.value.trim() !== '';
        updateOverrideUI();
        saveToLocalStorage();
      });

      resetShiftAutoBtn.addEventListener('click', () => {
        manualShiftOverride = false;
        updateOverrideUI();
        calculateTotalShiftTime();
        saveToLocalStorage();
        showToast('Shift time set to auto-calculate');
      });

      // Truck Reg autocomplete & uppercase events
      truckRegInput.addEventListener('focus', () => {
        renderTruckRegSuggestions(truckRegInput.value);
      });

      truckRegInput.addEventListener('input', () => {
        const pos = truckRegInput.selectionStart;
        truckRegInput.value = truckRegInput.value.toUpperCase();
        if (pos !== null) truckRegInput.setSelectionRange(pos, pos);
        renderTruckRegSuggestions(truckRegInput.value);
        saveToLocalStorage();
      });

      truckRegInput.addEventListener('blur', () => {
        saveTruckReg(truckRegInput.value);
        setTimeout(hideTruckRegSuggestions, 150);
      });

      // Job Reference uppercase events
      jobReferenceInput.addEventListener('input', () => {
        const pos = jobReferenceInput.selectionStart;
        jobReferenceInput.value = jobReferenceInput.value.toUpperCase();
        if (pos !== null) jobReferenceInput.setSelectionRange(pos, pos);
        saveToLocalStorage();
      });

      jobReferenceInput.addEventListener('blur', () => {
        jobReferenceInput.value = jobReferenceInput.value.trim().toUpperCase();
        saveToLocalStorage();
      });

      // Driver Name autocomplete & memory events
      driverNameInput.addEventListener('focus', () => {
        renderDriverSuggestions(driverNameInput.value);
      });

      driverNameInput.addEventListener('input', () => {
        renderDriverSuggestions(driverNameInput.value);
      });

      driverNameInput.addEventListener('blur', () => {
        saveDriverName(driverNameInput.value);
        setTimeout(hideDriverSuggestions, 150);
      });

      // Save any other input or select changes
      form.addEventListener('input', saveToLocalStorage);
      form.addEventListener('change', saveToLocalStorage);

      // Today button (formats as DD.MM.YY)
      document.getElementById('btn-today').addEventListener('click', () => {
        const now = new Date();
        const dd = String(now.getDate()).padStart(2, '0');
        const mm = String(now.getMonth() + 1).padStart(2, '0');
        const yy = String(now.getFullYear()).slice(-2);
        dayDateInput.value = `${dd}.${mm}.${yy}`;
        saveToLocalStorage();
        showToast('Date set to today');
      });

      // Load Sample Data (matching the handwritten values from the uploaded image)
      document.getElementById('btn-sample').addEventListener('click', () => {
        form.reset();
        manualMileageOverride = false;
        manualShiftOverride = false;
        updateOverrideUI();

        customerInput.value = 'Royal Mail';
        jobReferenceInput.value = 'NPSC5013';
        dayDateInput.value = '2.12.26';
        driverNameInput.value = 'Alex Popa';
        truckRegInput.value = 'PX61 BJU';
        startMileageInput.value = '540326';
        endMileageInput.value = '';
        totalMileageInput.value = '';
        startShiftInput.value = '05:00';
        endShiftInput.value = '';
        totalShiftInput.value = '';

        stops = [
          { type: 'Collection', location: 'MK R.M.', postcode: 'MK13 8GW' },
          { type: 'Delivery', location: 'Northampton R.M.', postcode: 'NN7 4GP' }
        ];
        renderStops();

        saveDriverName(driverNameInput.value);
        saveTruckReg(truckRegInput.value);
        saveToLocalStorage();
        showToast('Loaded sample data from photo');
      });

      // Clear Form Modal Workflow
      const clearModal = document.getElementById('clear-modal');
      document.getElementById('btn-clear').addEventListener('click', () => {
        clearModal.classList.remove('hidden');
        clearModal.classList.add('flex');
      });

      document.getElementById('cancel-clear-btn').addEventListener('click', () => {
        clearModal.classList.add('hidden');
        clearModal.classList.remove('flex');
      });

      document.getElementById('confirm-clear-btn').addEventListener('click', () => {
        form.reset();
        manualMileageOverride = false;
        manualShiftOverride = false;
        updateOverrideUI();
        stops = [{ type: '', location: '', postcode: '' }];
        renderStops();
        localStorage.removeItem(STORAGE_KEY);
        clearModal.classList.add('hidden');
        clearModal.classList.remove('flex');
        showToast('Job card cleared');
      });

      // Copy Formatted Text Summary for WhatsApp / Messages
      function copyTextSummary() {
        saveDriverName(driverNameInput.value);
        saveTruckReg(truckRegInput.value);
        const lines = [
          '*ANDERSONS JOB CARD*',
          `Driver: ${driverNameInput.value || '-'}`,
          `Customer: ${customerInput.value || '-'}`,
          `Job Reference: ${(jobReferenceInput.value || '').toUpperCase() || '-'}`,
          `Date: ${dayDateInput.value || '-'}`,
          `Truck Reg: ${truckRegInput.value || '-'}`,
          `Start Mileage: ${startMileageInput.value || '-'}`,
          `End Mileage: ${endMileageInput.value || '-'}`,
          `Total Mileage: ${totalMileageInput.value || '-'}`,
          `Start Shift: ${startShiftInput.value || '-'}`,
          `End Shift: ${endShiftInput.value || '-'}`,
          `Total Shift: ${totalShiftInput.value || '-'}`
        ];

        const activeStops = stops.filter(
          s => (s.type && s.type.trim()) || (s.location && s.location.trim()) || (s.postcode && s.postcode.trim())
        );

        if (activeStops.length > 0) {
          lines.push('', '*Deliveries / Collections:*');
          activeStops.forEach((stop, idx) => {
            const typePart = stop.type ? `${stop.type}: ` : '';
            const locPart = stop.location ? stop.location.trim() : '-';
            const postPart = stop.postcode ? ` (${stop.postcode.trim().toUpperCase()})` : '';
            lines.push(`${idx + 1}. ${typePart}${locPart}${postPart}`);
          });
        }

        const summaryText = lines.join('\n');

        // Use reliable textarea + execCommand('copy') for iframe compatibility
        const helper = document.getElementById('clipboard-helper');
        helper.value = summaryText;
        helper.classList.remove('sr-only');
        helper.select();
        helper.setSelectionRange(0, 99999);

        try {
          const ok = document.execCommand('copy');
          helper.classList.add('sr-only');
          if (ok) {
            showToast('Summary copied! Ready to paste in WhatsApp');
          } else {
            showToast('Could not copy automatically', true);
          }
        } catch (err) {
          helper.classList.add('sr-only');
          showToast('Copy failed on this browser', true);
        }
      }

      document.getElementById('btn-copy').addEventListener('click', copyTextSummary);
      document.getElementById('btn-copy-bottom').addEventListener('click', copyTextSummary);

      // Print / Save PDF
      function triggerPrint() {
        saveDriverName(driverNameInput.value);
        saveTruckReg(truckRegInput.value);
        window.print();
      }
      document.getElementById('btn-print').addEventListener('click', triggerPrint);
      document.getElementById('btn-print-bottom').addEventListener('click', triggerPrint);

      // Initialize: restore saved draft if available
      loadFromLocalStorage();
    });
  </script>
</body>
</html>
