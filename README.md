<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Job Pricing & Mileage Estimator</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Leaflet CSS & JS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin=""/>
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            50: '#f0fdf4',
                            100: '#dcfce7',
                            500: '#22c55e',
                            600: '#16a34a',
                            700: '#15803d',
                            900: '#14532d',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #c1c1c1; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #a8a8a8; }
        
        /* Toast Notification Slide Animation */
        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        .toast-enter { animation: slideIn 0.3s ease-out forwards; }
    </style>
</head>
<body class="bg-gray-50 text-gray-800 font-sans antialiased min-h-screen">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Header -->
    <header class="bg-brand-700 text-white p-4 shadow-md sticky top-0 z-40">
        <div class="max-w-7xl mx-auto flex items-center gap-3">
            <i class="fa-solid fa-leaf text-2xl text-brand-100"></i>
            <h1 class="text-xl md:text-2xl font-bold tracking-wide">Job Pricing Estimator</h1>
        </div>
    </header>

    <main class="max-w-7xl mx-auto p-4 md:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- Left Column: Controls & Inputs -->
        <div class="lg:col-span-5 space-y-6">
            
            <!-- 1. Time Tracker (Stopwatch) -->
            <section class="bg-white rounded-2xl shadow-sm border border-gray-200 p-5">
                <div class="flex items-center justify-between mb-4">
                    <h2 class="text-lg font-semibold text-gray-700"><i class="fa-solid fa-stopwatch text-brand-500 mr-2"></i> Labor Time</h2>
                    <div class="flex items-center gap-2">
                        <label class="text-sm text-gray-500">Rate $/hr:</label>
                        <input type="number" id="hourly-rate" value="45" class="w-20 px-2 py-1 border border-gray-300 rounded text-right focus:ring-brand-500 focus:border-brand-500 outline-none transition" oninput="updateTotals()">
                    </div>
                </div>
                
                <div class="text-center mb-6">
                    <div id="stopwatch-display" class="text-5xl md:text-6xl font-mono font-light text-gray-800 tracking-wider">00:00:00</div>
                    <div id="time-cost-preview" class="text-brand-600 font-semibold mt-2 text-lg">$0.00</div>
                </div>

                <div class="flex justify-center gap-4">
                    <button id="btn-start" onclick="toggleTimer()" class="w-16 h-16 rounded-full bg-brand-500 hover:bg-brand-600 text-white shadow-lg flex items-center justify-center transition transform hover:scale-105">
                        <i id="play-icon" class="fa-solid fa-play text-xl ml-1"></i>
                    </button>
                    <button onclick="resetTimer()" class="w-16 h-16 rounded-full bg-gray-200 hover:bg-gray-300 text-gray-600 shadow flex items-center justify-center transition">
                        <i class="fa-solid fa-arrow-rotate-left text-xl"></i>
                    </button>
                </div>
            </section>

            <!-- 2. Extra Costs -->
            <section class="bg-white rounded-2xl shadow-sm border border-gray-200 p-5">
                <h2 class="text-lg font-semibold text-gray-700 mb-4"><i class="fa-solid fa-cart-plus text-brand-500 mr-2"></i> Extra Costs</h2>
                
                <form id="extra-form" class="flex gap-2 mb-4" onsubmit="addExtraCost(event)">
                    <input type="text" id="extra-name" placeholder="Item (e.g. Mulch, Gas)" class="flex-1 px-3 py-2 border border-gray-300 rounded outline-none focus:border-brand-500 transition" required>
                    <div class="relative w-28">
                        <span class="absolute left-3 top-2 text-gray-500">$</span>
                        <input type="number" id="extra-amount" step="0.01" min="0" placeholder="0.00" class="w-full pl-7 pr-2 py-2 border border-gray-300 rounded outline-none focus:border-brand-500 transition" required>
                    </div>
                    <button type="submit" class="bg-gray-800 hover:bg-gray-900 text-white px-4 rounded transition"><i class="fa-solid fa-plus"></i></button>
                </form>

                <div class="max-h-48 overflow-y-auto border-t border-gray-100 pt-2" id="extras-list">
                    <!-- Dynamic extras will appear here -->
                    <div class="text-center text-gray-400 text-sm py-4 italic" id="empty-extras-msg">No extra costs added yet.</div>
                </div>
                
                <div class="flex justify-between items-center mt-4 pt-4 border-t border-gray-100">
                    <span class="font-medium text-gray-600">Extras Total:</span>
                    <span class="font-semibold text-gray-800 text-lg" id="extras-total-display">$0.00</span>
                </div>
            </section>

        </div>

        <!-- Right Column: Map & Totals -->
        <div class="lg:col-span-7 space-y-6 flex flex-col">
            
            <!-- Map & Mileage Calculator -->
            <section class="bg-white rounded-2xl shadow-sm border border-gray-200 p-5 flex-1 flex flex-col">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-4">
                    <h2 class="text-lg font-semibold text-gray-700"><i class="fa-solid fa-route text-brand-500 mr-2"></i> Route & Mileage</h2>
                    <div class="flex items-center gap-2">
                        <label class="text-sm text-gray-500">Rate $/mi:</label>
                        <input type="number" id="mileage-rate" value="0.67" step="0.01" class="w-20 px-2 py-1 border border-gray-300 rounded text-right focus:ring-brand-500 focus:border-brand-500 outline-none transition" oninput="updateTotals()">
                    </div>
                </div>

                <div class="flex items-center justify-between mb-4 bg-gray-50 p-3 rounded-lg border border-gray-200 shadow-inner">
                    <label class="text-gray-700 font-medium">Job Distance (miles):</label>
                    <input type="number" id="manual-distance" value="0" step="0.1" min="0" class="w-24 px-3 py-2 border border-gray-300 rounded text-right focus:ring-brand-500 focus:border-brand-500 outline-none transition font-bold text-lg" oninput="updateTotals()">
                </div>

                <!-- Interactive Leaflet Map replacing Static Google Maps iFrame -->
                <div id="map" class="w-full flex-1 min-h-[350px] md:min-h-[400px] rounded-xl border border-gray-300 z-10"></div>

            </section>

            <!-- Grand Totals -->
            <section class="bg-gray-800 text-white rounded-2xl shadow-lg p-6">
                <h2 class="text-xl font-bold mb-4 border-b border-gray-600 pb-2">Job Summary</h2>
                
                <div class="space-y-3 mb-6">
                    <div class="flex justify-between items-center text-gray-300">
                        <span>Labor (<span id="summary-time">0.0</span> hrs @ $<span id="summary-hr-rate">45</span>/hr)</span>
                        <span id="summary-time-cost">$0.00</span>
                    </div>
                    <div class="flex justify-between items-center text-gray-300">
                        <span>Mileage (<span id="summary-miles">0.00</span> mi @ $<span id="summary-mi-rate">0.67</span>/mi)</span>
                        <span id="summary-mileage-cost">$0.00</span>
                    </div>
                    <div class="flex justify-between items-center text-gray-300">
                        <span>Additional Costs</span>
                        <span id="summary-extras-cost">$0.00</span>
                    </div>
                </div>

                <div class="flex justify-between items-center bg-gray-900 rounded-xl p-4 border border-brand-500 border-opacity-50 shadow-inner">
                    <span class="text-xl text-gray-200">Grand Total</span>
                    <span id="grand-total" class="text-4xl font-bold text-brand-400">$0.00</span>
                </div>
            </section>
        </div>

    </main>

    <script>
        /* --- Toast Notification System --- */
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            let bgClass = 'bg-gray-800 text-white';
            let icon = '<i class="fa-solid fa-circle-info"></i>';
            if (type === 'error') { bgClass = 'bg-red-500 text-white'; icon = '<i class="fa-solid fa-triangle-exclamation"></i>'; }
            if (type === 'success') { bgClass = 'bg-brand-600 text-white'; icon = '<i class="fa-solid fa-check-circle"></i>'; }

            toast.className = `toast-enter flex items-center gap-3 px-4 py-3 rounded shadow-lg pointer-events-auto ${bgClass}`;
            toast.innerHTML = `${icon} <span class="font-medium text-sm">${message}</span>`;
            
            container.appendChild(toast);
            
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateX(100%)';
                toast.style.transition = 'all 0.3s ease-in';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }


        /* --- State Variables --- */
        let state = {
            timer: { isRunning: false, seconds: 0, intervalId: null },
            costs: { hourly: 45, mileage: 0.67 },
            metrics: { distanceMiles: 0, extraTotal: 0 },
            extrasList: []
        };


        /* --- Stopwatch Logic --- */
        function formatTime(totalSeconds) {
            const h = Math.floor(totalSeconds / 3600).toString().padStart(2, '0');
            const m = Math.floor((totalSeconds % 3600) / 60).toString().padStart(2, '0');
            const s = (totalSeconds % 60).toString().padStart(2, '0');
            return `${h}:${m}:${s}`;
        }

        function toggleTimer() {
            const btn = document.getElementById('btn-start');
            const icon = document.getElementById('play-icon');
            
            if (state.timer.isRunning) {
                // Pause
                clearInterval(state.timer.intervalId);
                btn.classList.remove('bg-yellow-500', 'hover:bg-yellow-600');
                btn.classList.add('bg-brand-500', 'hover:bg-brand-600');
                icon.classList.remove('fa-pause');
                icon.classList.add('fa-play');
                icon.classList.add('ml-1'); // offset for play icon
            } else {
                // Start
                state.timer.intervalId = setInterval(() => {
                    state.timer.seconds++;
                    document.getElementById('stopwatch-display').innerText = formatTime(state.timer.seconds);
                    updateTotals();
                }, 1000);
                btn.classList.remove('bg-brand-500', 'hover:bg-brand-600');
                btn.classList.add('bg-yellow-500', 'hover:bg-yellow-600');
                icon.classList.remove('fa-play', 'ml-1');
                icon.classList.add('fa-pause');
            }
            state.timer.isRunning = !state.timer.isRunning;
        }

        function resetTimer() {
            if (state.timer.isRunning) toggleTimer(); // stop it first
            state.timer.seconds = 0;
            document.getElementById('stopwatch-display').innerText = formatTime(0);
            updateTotals();
        }


        /* --- Extra Costs Logic --- */
        function addExtraCost(e) {
            e.preventDefault();
            const nameInput = document.getElementById('extra-name');
            const amountInput = document.getElementById('extra-amount');
            const name = nameInput.value.trim();
            const amount = parseFloat(amountInput.value);

            if (name && amount >= 0) {
                state.extrasList.push({ id: Date.now(), name, amount });
                nameInput.value = '';
                amountInput.value = '';
                renderExtras();
                updateTotals();
            }
        }

        function removeExtraCost(id) {
            state.extrasList = state.extrasList.filter(item => item.id !== id);
            renderExtras();
            updateTotals();
        }

        function renderExtras() {
            const listDiv = document.getElementById('extras-list');
            
            if (state.extrasList.length === 0) {
                listDiv.innerHTML = '<div class="text-center text-gray-400 text-sm py-4 italic" id="empty-extras-msg">No extra costs added yet.</div>';
                return;
            }

            listDiv.innerHTML = '';
            
            state.extrasList.forEach(item => {
                const row = document.createElement('div');
                row.className = 'flex justify-between items-center py-2 border-b border-gray-100 group';
                row.innerHTML = `
                    <div class="text-gray-700">${item.name}</div>
                    <div class="flex items-center gap-3">
                        <span class="font-medium">$${item.amount.toFixed(2)}</span>
                        <button onclick="removeExtraCost(${item.id})" class="text-gray-400 hover:text-red-500 transition opacity-0 group-hover:opacity-100">
                            <i class="fa-solid fa-xmark"></i>
                        </button>
                    </div>
                `;
                listDiv.appendChild(row);
            });
        }


        /* --- Calculation Logic --- */
        function updateTotals() {
            // Read current inputs
            state.costs.hourly = parseFloat(document.getElementById('hourly-rate').value) || 0;
            state.costs.mileage = parseFloat(document.getElementById('mileage-rate').value) || 0;
            
            // 1. Time Math
            const hoursDecimal = state.timer.seconds / 3600;
            const timeCost = hoursDecimal * state.costs.hourly;
            
            // 2. Extras Math
            state.metrics.extraTotal = state.extrasList.reduce((sum, item) => sum + item.amount, 0);
            
            // 3. Mileage Math (Reading from manual input now)
            state.metrics.distanceMiles = parseFloat(document.getElementById('manual-distance').value) || 0;
            const mileageCost = state.metrics.distanceMiles * state.costs.mileage;

            // 4. Grand Total
            const grandTotal = timeCost + state.metrics.extraTotal + mileageCost;

            // Update UI - Controls
            document.getElementById('time-cost-preview').innerText = `$${timeCost.toFixed(2)}`;
            document.getElementById('extras-total-display').innerText = `$${state.metrics.extraTotal.toFixed(2)}`;
            
            // Update UI - Summary
            document.getElementById('summary-time').innerText = hoursDecimal.toFixed(2);
            document.getElementById('summary-hr-rate').innerText = state.costs.hourly.toFixed(2);
            document.getElementById('summary-time-cost').innerText = `$${timeCost.toFixed(2)}`;
            
            document.getElementById('summary-miles').innerText = state.metrics.distanceMiles.toFixed(2);
            document.getElementById('summary-mi-rate').innerText = state.costs.mileage.toFixed(2);
            document.getElementById('summary-mileage-cost').innerText = `$${mileageCost.toFixed(2)}`;
            
            document.getElementById('summary-extras-cost').innerText = `$${state.metrics.extraTotal.toFixed(2)}`;
            document.getElementById('grand-total').innerText = `$${grandTotal.toFixed(2)}`;
        }

        /* --- Interactive Map & OSM Data Logic --- */
        const HOME_BASE = { name: "Home Base (Bishop Post Office)", lat: 37.3615918, lon: -118.4003580 };
        
        // POIs extracted from the provided OpenStreetMap XML Data
        const osmPointsOfInterest = [
            { name: "West Bishop", lat: 37.3612756, lon: -118.4364728, type: "quarter" },
            { name: "Oteys Sierra Village", lat: 37.3595740, lon: -118.4596146, type: "hamlet" },
            { name: "Elm Street Elementary School", lat: 37.3651973, lon: -118.4052519, type: "school" },
            { name: "Lassen College", lat: 37.3677073, lon: -118.4223337, type: "school" },
            { name: "Pine Street School", lat: 37.3641803, lon: -118.4053197, type: "school" },
            { name: "Saint Timothys Episcopal Church", lat: 37.3664344, lon: -118.3996712, type: "place_of_worship" },
            { name: "Wildrose Home", lat: 37.3474295, lon: -118.4301114, type: "school" },
            { name: "Northern Inyo Hospital", lat: 37.3620480, lon: -118.4055188, type: "hospital" },
            { name: "Grandma's Seasoning Restaurant", lat: 37.3614919, lon: -118.4008074, type: "restaurant" },
            { name: "The Village Cafe", lat: 37.3752959, lon: -118.4139894, type: "restaurant" }
        ];

        function calculateDistanceInMiles(lat1, lon1, lat2, lon2) {
            const R = 3958.8; // Radius of the earth in miles
            const dLat = (lat2 - lat1) * (Math.PI / 180);
            const dLon = (lon2 - lon1) * (Math.PI / 180);
            const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                      Math.cos(lat1 * (Math.PI / 180)) * Math.cos(lat2 * (Math.PI / 180)) *
                      Math.sin(dLon / 2) * Math.sin(dLon / 2);
            const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
            return R * c; 
        }

        function initMap() {
            // Initialize map centered on Home Base
            const map = L.map('map').setView([HOME_BASE.lat, HOME_BASE.lon], 13);

            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                maxZoom: 19,
                attribution: '&copy; OpenStreetMap contributors'
            }).addTo(map);

            // Add Home Base Marker (Green)
            const homeIcon = L.icon({
                iconUrl: 'https://raw.githubusercontent.com/pointhi/leaflet-color-markers/master/img/marker-icon-2x-green.png',
                shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-shadow.png',
                iconSize: [25, 41],
                iconAnchor: [12, 41],
                popupAnchor: [1, -34],
                shadowSize: [41, 41]
            });

            L.marker([HOME_BASE.lat, HOME_BASE.lon], { icon: homeIcon }).addTo(map)
                .bindPopup(`<b>${HOME_BASE.name}</b><br>Operations Center`)
                .openPopup();

            // Add extracted POIs from the OSM XML
            osmPointsOfInterest.forEach(poi => {
                const marker = L.marker([poi.lat, poi.lon]).addTo(map);
                
                // Calculate distance for the popup
                const distMiles = calculateDistanceInMiles(HOME_BASE.lat, HOME_BASE.lon, poi.lat, poi.lon);
                
                marker.bindPopup(`
                    <div class="text-center">
                        <b class="block text-gray-800 text-sm mb-1">${poi.name}</b>
                        <span class="text-xs text-gray-500 capitalize block mb-2">${poi.type.replace('_', ' ')}</span>
                        <span class="text-brand-600 font-semibold text-sm mb-3 block">${distMiles.toFixed(1)} miles away</span>
                        <button onclick="setJobDistance(${distMiles})" class="bg-brand-500 text-white px-3 py-1.5 rounded text-xs hover:bg-brand-600 transition w-full shadow-sm">
                            Set as Job Location
                        </button>
                    </div>
                `);
            });
        }

        // Global function so the Leaflet popup button can call it
        window.setJobDistance = function(miles) {
            document.getElementById('manual-distance').value = miles.toFixed(1);
            updateTotals();
            showToast(`Job distance set to ${miles.toFixed(1)} miles`, 'success');
        };

        // Initialize on load
        window.onload = () => {
            updateTotals();
            initMap();
        };

    </script>
</body>
</html>
