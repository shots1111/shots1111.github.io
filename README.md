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
<body class="bg-gray-50 text-gray-800 font-sans antialiased min-h-screen pb-24 lg:pb-0">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Header -->
    <header class="bg-brand-700 text-white p-4 shadow-md sticky top-0 z-40">
        <div class="max-w-7xl mx-auto flex items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <i class="fa-solid fa-leaf text-2xl text-brand-100"></i>
                <h1 class="text-xl md:text-2xl font-bold tracking-wide">Estimator</h1>
            </div>
        </div>
    </header>

    <main class="max-w-7xl mx-auto p-3 sm:p-4 md:p-6 grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-6">
        
        <!-- Left Column: Controls & Inputs -->
        <div class="lg:col-span-5 space-y-4 md:space-y-6">
            
            <!-- 1. Time Tracker (Stopwatch) -->
            <section class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 md:p-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                    <h2 class="text-lg font-semibold text-gray-700"><i class="fa-solid fa-stopwatch text-brand-500 mr-2"></i> Labor Time</h2>
                    <div class="flex items-center gap-2 bg-gray-50 p-2 rounded-lg border border-gray-100">
                        <label class="text-sm font-medium text-gray-600">Rate $/hr:</label>
                        <input type="number" id="hourly-rate" value="45" class="w-20 px-3 py-2 text-lg border border-gray-300 rounded-md text-right focus:ring-brand-500 focus:border-brand-500 outline-none transition" oninput="updateTotals()">
                    </div>
                </div>
                
                <div class="text-center mb-6">
                    <div id="stopwatch-display" class="text-5xl md:text-6xl font-mono font-light text-gray-800 tracking-wider">00:00:00</div>
                    <div id="time-cost-preview" class="text-brand-600 font-semibold mt-2 text-xl">$0.00</div>
                </div>

                <div class="flex justify-center gap-6">
                    <button id="btn-start" onclick="toggleTimer()" class="w-20 h-20 md:w-16 md:h-16 rounded-full bg-brand-500 hover:bg-brand-600 text-white shadow-lg flex items-center justify-center transition transform hover:scale-105 active:scale-95">
                        <i id="play-icon" class="fa-solid fa-play text-2xl md:text-xl ml-1"></i>
                    </button>
                    <button onclick="resetTimer()" class="w-20 h-20 md:w-16 md:h-16 rounded-full bg-gray-200 hover:bg-gray-300 text-gray-600 shadow flex items-center justify-center transition active:scale-95">
                        <i class="fa-solid fa-arrow-rotate-left text-2xl md:text-xl"></i>
                    </button>
                </div>
            </section>

            <!-- 2. Extra Costs -->
            <section class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 md:p-5">
                <h2 class="text-lg font-semibold text-gray-700 mb-4"><i class="fa-solid fa-cart-plus text-brand-500 mr-2"></i> Extra Costs</h2>
                
                <form id="extra-form" class="flex flex-col sm:flex-row gap-3 mb-4" onsubmit="addExtraCost(event)">
                    <input type="text" id="extra-name" placeholder="Item (e.g. Mulch)" class="flex-1 px-4 py-3 sm:py-2 text-lg sm:text-base border border-gray-300 rounded-lg outline-none focus:border-brand-500 focus:ring-1 focus:ring-brand-500 transition" required>
                    <div class="flex gap-3">
                        <div class="relative flex-1 sm:w-32">
                            <span class="absolute left-4 sm:left-3 top-3 sm:top-2 text-gray-500 text-lg sm:text-base">$</span>
                            <input type="number" id="extra-amount" step="0.01" min="0" placeholder="0.00" class="w-full pl-8 pr-3 py-3 sm:py-2 text-lg sm:text-base border border-gray-300 rounded-lg outline-none focus:border-brand-500 focus:ring-1 focus:ring-brand-500 transition" required>
                        </div>
                        <button type="submit" class="bg-gray-800 hover:bg-gray-900 text-white px-6 sm:px-4 py-3 sm:py-2 rounded-lg transition active:scale-95 flex items-center justify-center">
                            <i class="fa-solid fa-plus text-lg"></i><span class="ml-2 sm:hidden font-medium">Add</span>
                        </button>
                    </div>
                </form>

                <div class="max-h-48 overflow-y-auto border-t border-gray-100 pt-2" id="extras-list">
                    <!-- Dynamic extras will appear here -->
                    <div class="text-center text-gray-400 text-sm py-4 italic" id="empty-extras-msg">No extra costs added yet.</div>
                </div>
                
                <div class="flex justify-between items-center mt-4 pt-4 border-t border-gray-100">
                    <span class="font-medium text-gray-600">Extras Total:</span>
                    <span class="font-semibold text-gray-800 text-xl" id="extras-total-display">$0.00</span>
                </div>
            </section>

        </div>

        <!-- Right Column: Map & Totals -->
        <div class="lg:col-span-7 space-y-4 md:space-y-6 flex flex-col">
            
            <!-- Map & Mileage Calculator -->
            <section class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 md:p-5 flex-1 flex flex-col">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                    <h2 class="text-lg font-semibold text-gray-700"><i class="fa-solid fa-route text-brand-500 mr-2"></i> Route & Mileage</h2>
                    <div class="flex items-center gap-2 bg-gray-50 p-2 rounded-lg border border-gray-100">
                        <label class="text-sm font-medium text-gray-600">Rate $/mi:</label>
                        <input type="number" id="mileage-rate" value="0.67" step="0.01" class="w-24 px-3 py-2 text-lg border border-gray-300 rounded-md text-right focus:ring-brand-500 focus:border-brand-500 outline-none transition" oninput="updateTotals()">
                    </div>
                </div>

                <div class="flex items-center justify-between mb-4 bg-blue-50 p-3 rounded-lg border border-blue-100 shadow-inner">
                    <label class="text-blue-800 font-medium text-lg">Job Distance (mi):</label>
                    <input type="number" id="manual-distance" value="0" step="0.1" min="0" class="w-28 px-3 py-2 border border-blue-300 rounded-md text-right focus:ring-brand-500 focus:border-brand-500 outline-none transition font-bold text-xl text-blue-900 bg-white" oninput="updateTotals()">
                </div>

                <p class="text-sm text-gray-500 mb-3 px-1"><i class="fa-solid fa-route mr-1"></i> Drag the <b>Green marker</b> (Start) and <b>Blue marker</b> (Job Site) to automatically find the best driving route.</p>
                
                <!-- Interactive Leaflet Map replacing Static Google Maps iFrame -->
                <div id="map" class="w-full flex-1 min-h-[300px] md:min-h-[400px] rounded-xl border border-gray-300 z-10"></div>

            </section>

            <!-- Grand Totals (Desktop mainly, kept for summary view) -->
            <section class="bg-gray-800 text-white rounded-2xl shadow-lg p-5 md:p-6 mb-4 md:mb-0">
                <h2 class="text-xl font-bold mb-4 border-b border-gray-600 pb-2">Job Summary</h2>
                
                <div class="space-y-3 mb-6">
                    <div class="flex justify-between items-center text-gray-300 text-sm md:text-base">
                        <span>Labor (<span id="summary-time">0.0</span> hrs @ $<span id="summary-hr-rate">45</span>/hr)</span>
                        <span id="summary-time-cost" class="font-medium">$0.00</span>
                    </div>
                    <div class="flex justify-between items-center text-gray-300 text-sm md:text-base">
                        <span>Mileage (<span id="summary-miles">0.00</span> mi @ $<span id="summary-mi-rate">0.67</span>/mi)</span>
                        <span id="summary-mileage-cost" class="font-medium">$0.00</span>
                    </div>
                    <div class="flex justify-between items-center text-gray-300 text-sm md:text-base">
                        <span>Additional Costs</span>
                        <span id="summary-extras-cost" class="font-medium">$0.00</span>
                    </div>
                </div>

                <div class="flex justify-between items-center bg-gray-900 rounded-xl p-4 border border-brand-500 border-opacity-50 shadow-inner">
                    <span class="text-lg md:text-xl text-gray-200">Grand Total</span>
                    <span id="grand-total" class="text-3xl md:text-4xl font-bold text-brand-400">$0.00</span>
                </div>
            </section>
        </div>

    </main>

    <!-- Mobile Sticky Footer for Grand Total -->
    <div class="fixed bottom-0 left-0 right-0 bg-gray-900 border-t border-gray-800 text-white p-4 shadow-[0_-10px_15px_-3px_rgba(0,0,0,0.2)] lg:hidden z-50 flex justify-between items-center pb-safe">
        <div class="flex flex-col">
            <span class="text-xs text-brand-400 uppercase font-bold tracking-wider">Live Estimate</span>
            <span class="text-sm text-gray-300">Grand Total</span>
        </div>
        <div id="mobile-grand-total" class="text-3xl font-bold text-white">$0.00</div>
    </div>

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
            
            // Update Mobile Sticky Footer
            const mobileTotalEl = document.getElementById('mobile-grand-total');
            if (mobileTotalEl) {
                mobileTotalEl.innerText = `$${grandTotal.toFixed(2)}`;
            }
        }

        /* --- Interactive Map Logic --- */
        const DEFAULT_START = { lat: 37.3615918, lon: -118.4003580 }; // Bishop area
        let map, startMarker, endMarker, routeLine;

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

        async function updateMapDistance() {
            const startPos = startMarker.getLatLng();
            const endPos = endMarker.getLatLng();
            
            try {
                // Fetch best driving route using Open Source Routing Machine (OSRM) API
                const url = `https://router.project-osrm.org/route/v1/driving/${startPos.lng},${startPos.lat};${endPos.lng},${endPos.lat}?overview=full&geometries=geojson`;
                const response = await fetch(url);
                const data = await response.json();

                if (data.code === 'Ok' && data.routes.length > 0) {
                    const route = data.routes[0];
                    
                    // Convert route distance from meters to miles
                    const distMiles = route.distance * 0.000621371; 
                    
                    // Map GeoJSON coordinates [lon, lat] to Leaflet coordinates [lat, lon]
                    const coordinates = route.geometry.coordinates.map(coord => [coord[1], coord[0]]);
                    
                    if (routeLine) {
                        routeLine.setLatLngs(coordinates);
                        // Make it a solid, thicker line to indicate a real road route
                        routeLine.setStyle({ dashArray: null, weight: 4, opacity: 0.9 }); 
                    }

                    // Sync with input and trigger cost recalculation
                    document.getElementById('manual-distance').value = distMiles.toFixed(1);
                    updateTotals();
                    return; // Exit out early if routing succeeded
                }
            } catch (error) {
                console.warn("Routing API failed, falling back to straight-line distance:", error);
            }

            // --- Fallback: Calculate straight-line Haversine distance if API fails ---
            const distMiles = calculateDistanceInMiles(startPos.lat, startPos.lng, endPos.lat, endPos.lng);
            
            // Update visual line connecting the markers (straight line)
            if(routeLine) {
                routeLine.setLatLngs([startPos, endPos]);
                // Dashed line indicates direct "as the crow flies" fallback
                routeLine.setStyle({ dashArray: '8, 8', weight: 3, opacity: 0.7 });
            }

            // Sync with input and trigger cost recalculation
            document.getElementById('manual-distance').value = distMiles.toFixed(1);
            updateTotals();
        }

        function initMap() {
            // Initialize map
            map = L.map('map').setView([DEFAULT_START.lat, DEFAULT_START.lon], 13);

            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                maxZoom: 19,
                attribution: '&copy; OpenStreetMap contributors'
            }).addTo(map);

            // Setup Start Marker (Green)
            const startIcon = L.icon({
                iconUrl: 'https://raw.githubusercontent.com/pointhi/leaflet-color-markers/master/img/marker-icon-2x-green.png',
                shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-shadow.png',
                iconSize: [25, 41], iconAnchor: [12, 41], popupAnchor: [1, -34], shadowSize: [41, 41]
            });
            
            // Setup End Marker (Blue)
            const endIcon = L.icon({
                iconUrl: 'https://raw.githubusercontent.com/pointhi/leaflet-color-markers/master/img/marker-icon-2x-blue.png',
                shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-shadow.png',
                iconSize: [25, 41], iconAnchor: [12, 41], popupAnchor: [1, -34], shadowSize: [41, 41]
            });

            // Add Draggable Markers
            startMarker = L.marker([DEFAULT_START.lat, DEFAULT_START.lon], { icon: startIcon, draggable: true }).addTo(map)
                .bindPopup(`<b>Start Location</b><br>Drag to move`);
                
            // Place job marker slightly offset so it doesn't overlap the start marker immediately
            endMarker = L.marker([DEFAULT_START.lat + 0.015, DEFAULT_START.lon - 0.015], { icon: endIcon, draggable: true }).addTo(map)
                .bindPopup(`<b>Job Site</b><br>Drag to move`);

            // Draw a dashed line between them
            routeLine = L.polyline([startMarker.getLatLng(), endMarker.getLatLng()], {
                color: '#3b82f6', // Tailwind blue-500
                dashArray: '8, 8',
                weight: 3,
                opacity: 0.7
            }).addTo(map);

            // Listen for drag events to recalculate distance dynamically
            startMarker.on('dragend', updateMapDistance);
            endMarker.on('dragend', updateMapDistance);
            
            // Run initial calculation once map loads
            updateMapDistance();
        }

        // Initialize on load
        window.onload = () => {
            updateTotals();
            initMap();
        };

    </script>
</body>
</html>
