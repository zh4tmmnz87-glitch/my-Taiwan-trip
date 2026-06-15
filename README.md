# my-Taiwan-trip
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>日本旅遊規劃 MASTER</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        // 定義自訂日系主題顏色
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        bgMain: '#F8F9FA',
                        jpRed: '#BC002D',
                        basaltBlack: '#2D3436',
                        sakuraPink: '#FFB7C5',
                        matchaGreen: '#00A86B'
                    }
                }
            }
        }
    </script>
    <style>
        /* 隱藏滾動條但保持功能 */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        body { font-family: 'Inter', 'Noto Sans TC', sans-serif; }
    </style>
</head>
<body class="bg-bgMain text-basaltBlack min-h-screen flex flex-col md:flex-row antialiased">

    <aside class="hidden md:flex flex-col justify-between w-64 bg-white border-r border-gray-100 p-6 sticky top-0 h-screen">
        <div>
            <div class="flex items-center gap-3 mb-10 px-2">
                <div class="bg-jpRed/5 p-2 rounded-xl text-jpRed">
                    <i data-lucide="plane"></i>
                </div>
                <span class="font-bold tracking-widest text-lg">日本旅遊</span>
            </div>
            <nav class="space-y-1">
                <a href="#" class="flex items-center gap-4 px-4 py-3.5 rounded-xl text-[14px] font-medium text-jpRed bg-red-50/50">
                    <i data-lucide="calendar" class="w-5 h-5"></i> 行程規劃器
                </a>
                <a href="#" class="flex items-center gap-4 px-4 py-3.5 rounded-xl text-[14px] font-medium text-gray-400 hover:text-basaltBlack hover:bg-gray-50">
                    <i data-lucide="map-pin" class="w-5 h-5"></i> 地圖導航
                </a>
            </nav>
        </div>
        <div class="bg-sakuraPink/20 p-4 rounded-2xl border border-sakuraPink/30">
            <p class="text-xs text-jpRed font-medium leading-relaxed">「一生懸命，規劃每一場與世界的浪漫邂逅。」</p>
        </div>
    </aside>

    <header class="md:hidden bg-white/80 backdrop-blur-md border-b border-gray-100 p-4 flex justify-between items-center sticky top-0 z-50">
        <div class="flex items-center gap-2">
            <i data-lucide="plane" class="text-jpRed w-6 h-6"></i>
            <span class="font-bold tracking-wider">日本旅遊 MASTER</span>
        </div>
        <i data-lucide="menu" class="w-6 h-6"></i>
    </header>

    <main class="flex-1 p-4 md:p-10 max-w-7xl mx-auto w-full grid grid-cols-1 lg:grid-cols-3 gap-8">
        
        <div class="lg:col-span-1 space-y-6">
            <div>
                <span class="text-xs font-mono text-jpRed font-bold tracking-widest">DAY 01 · TOKYO</span>
                <h1 class="text-2xl font-bold tracking-tight text-basaltBlack mt-1">今日行程與地圖導航</h1>
            </div>

            <div class="space-y-4">
                <div onclick="updateMap('淺草寺', 35.714765, 139.796655)" class="bg-white border border-gray-100 rounded-2xl p-4 shadow-sm hover:border-jpRed/30 transition-all cursor-pointer group">
                    <div class="flex items-start justify-between">
                        <div class="flex gap-3">
                            <div class="p-3 rounded-xl bg-blue-50 text-blue-600 h-11 w-11 flex items-center justify-center">
                                <i data-lucide="camera" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                  <span class="font-mono text-xs font-bold text-jpRed">10:00</span>
                                  <h4 class="font-bold text-base group-hover:text-jpRed transition-colors">淺草寺</h4>
                                </div>
                                <p class="text-xs text-gray-400 mt-1">雷門大燈籠、仲見世通散策</p>
                            </div>
                        </div>
                        <a href="https://www.google.com/maps/dir/?api=1&destination=淺草寺" target="_blank" class="p-2 bg-gray-50 group-hover:bg-jpRed group-hover:text-white rounded-xl transition-all" title="導航到這裡">
                            <i data-lucide="navigation" class="w-4 h-4"></i>
                        </a>
                    </div>
                </div>

                <div onclick="updateMap('一蘭拉麵 淺草店', 35.711311, 139.798155)" class="bg-white border border-gray-100 rounded-2xl p-4 shadow-sm hover:border-jpRed/30 transition-all cursor-pointer group">
                    <div class="flex items-start justify-between">
                        <div class="flex gap-3">
                            <div class="p-3 rounded-xl bg-orange-50 text-orange-600 h-11 w-11 flex items-center justify-center">
                                <i data-lucide="utensils" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                  <span class="font-mono text-xs font-bold text-jpRed">12:30</span>
                                  <h4 class="font-bold text-base group-hover:text-jpRed transition-colors">一蘭拉麵</h4>
                                </div>
                                <p class="text-xs text-gray-400 mt-1">經典豚骨拉麵、體驗個人格子座位</p>
                            </div>
                        </div>
                        <a href="https://www.google.com/maps/dir/?api=1&destination=一蘭拉麵+淺草店" target="_blank" class="p-2 bg-gray-50 group-hover:bg-jpRed group-hover:text-white rounded-xl transition-all" title="導航到這裡">
                            <i data-lucide="navigation" class="w-4 h-4"></i>
                        </a>
                    </div>
                </div>

                <div onclick="updateMap('東京晴空塔', 35.710063, 139.8107" class="bg-white border border-gray-100 rounded-2xl p-4 shadow-sm hover:border-jpRed/30 transition-all cursor-pointer group">
                    <div class="flex items-start justify-between">
                        <div class="flex gap-3">
                            <div class="p-3 rounded-xl bg-purple-50 text-purple-600 h-11 w-11 flex items-center justify-center">
                                <i data-lucide="landmark" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                  <span class="font-mono text-xs font-bold text-jpRed">15:00</span>
                                  <h4 class="font-bold text-base group-hover:text-jpRed transition-colors">東京晴空塔</h4>
                                </div>
                                <p class="text-xs text-gray-400 mt-1">俯瞰東京全景、商場購物</p>
                            </div>
                        </div>
                        <a href="https://www.google.com/maps/dir/?api=1&destination=東京晴空塔" target="_blank" class="p-2 bg-gray-50 group-hover:bg-jpRed group-hover:text-white rounded-xl transition-all" title="導航到這裡">
                            <i data-lucide="navigation" class="w-4 h-4"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>

        <div class="lg:col-span-2 flex flex-col h-[500px] lg:h-[calc(100vh-80px)] sticky top-20">
            <div class="bg-white border border-gray-100 border-b-0 p-4 rounded-t-2xl flex justify-between items-center shadow-sm">
                <div class="flex items-center gap-2">
                    <i data-lucide="map" class="text-jpRed w-5 h-5"></i>
                    <span id="current-target" class="font-bold text-sm">目前觀看：淺草寺</span>
                </div>
                <a id="nav-button" href="https://www.google.com/maps/dir/?api=1&destination=淺草寺" target="_blank" class="flex items-center gap-1.5 px-3 py-1.5 bg-jpRed text-white text-xs font-semibold rounded-xl shadow-sm hover:opacity-90 transition-all">
                    <i data-lucide="navigation-2" class="w-3.5 h-3.5"></i> 開始導航
                </a>
            </div>
            
            <div class="flex-1 bg-gray-100 rounded-b-2xl overflow-hidden border border-gray-100 shadow-sm relative">
                <iframe 
                    id="google-map"
                    class="w-full h-full border-0"
                    src="https://maps.google.com/maps?q=淺草寺&t=&z=15&ie=UTF8&iwloc=&output=embed" 
                    allowfullscreen>
                </iframe>
            </div>
        </div>

    </main>

    <script>
        // 初始化 Lucide 圖標
        lucide.createIcons();

        // 點擊列表切換地圖與導航目標的函式
        function updateMap(locationName, lat, lng) {
            // 1. 更新上方文字提示
            document.getElementById('current-target').innerText = `目前觀看：${locationName}`;
            
            // 2. 動態更換 Iframe 內的 Google Map 搜尋目標
            const mapIframe = document.getElementById('google-map');
            mapIframe.src = `https://maps.google.com/maps?q=${encodeURIComponent(locationName)}&t=&z=15&ie=UTF8&iwloc=&output=embed`;
            
            // 3. 更新「開始導航」按鈕的超連結 (採用 Google Maps 官方通用 URL Scheme)
            // 當使用者在手機上點擊此連結時，會自動喚醒 Google Maps App 並帶入導航
            const navBtn = document.getElementById('nav-button');
            navBtn.href = `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(locationName)}`;
        }
    </script>
</body>
</html>
