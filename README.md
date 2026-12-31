<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Republic of Merovana | Official National Government Portal</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Libre Baskerville / Merriweather & Source Sans 3 -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Merriweather:wght@400;700;900&family=Source+Sans+3:ital,wght@0,300;0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">
    <!-- Tailwind Theme Configuration mirroring official sovereign civic palette -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        state: {
                            navy: '#1F1414',
                            navyMid: '#7F1D1D',
                            navyLight: '#991B1B',
                            crimson: '#B91C1C',
                            crimsonBright: '#DC2626',
                            gold: '#9A6B26',
                            goldLight: '#C59B27',
                            stone: '#FAF8F5',
                            stoneDark: '#F2EFE9',
                            ink: '#1A1A1A',
                        }
                    },
                    fontFamily: {
                        sans: ['"Source Sans 3"', 'system-ui', '-apple-system', 'sans-serif'],
                        serif: ['"Libre Baskerville"', 'Merriweather', 'Georgia', 'serif'],
                    }
                }
            }
        };
    </script>
</head>
<body class="bg-white text-state-ink font-sans antialiased">

    <!-- 1. Official White House-Style Sovereign Verification Banner -->
    <div class="bg-state-stoneDark text-slate-800 text-xs border-b border-stone-300/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-wrap items-center justify-between py-2 gap-2">
                <div class="flex items-center space-x-2">
                    <svg class="w-4 h-3 shrink-0 shadow-xs" viewBox="0 0 24 16" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                        <rect width="24" height="16" fill="#450A0A"/>
                        <rect y="5.5" width="24" height="5" fill="#B91C1C"/>
                        <path d="M12 2.5L13.4 6.2L17.3 6.5L14.3 9L15.2 12.8L12 10.7L8.8 12.8L9.7 9L6.7 6.5L10.6 6.2L12 2.5Z" fill="#FBBF24"/>
                    </svg>
                    <span class="font-normal text-slate-700">An official website of the <strong class="font-semibold text-slate-900">Executive Office &amp; Government of the Republic of Merovana</strong></span>
                </div>
                <button id="gov-verify-btn" type="button" aria-expanded="false" aria-controls="gov-verify-panel" class="inline-flex items-center space-x-1 text-state-navyMid hover:text-state-crimson font-semibold underline underline-offset-4 focus:outline-none focus:ring-2 focus:ring-state-navyMid rounded px-1.5 py-0.5 transition">
                    <span>Here’s how you know</span>
                    <svg id="gov-verify-chevron" class="w-3.5 h-3.5 transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
            </div>

            <div id="gov-verify-panel" class="hidden border-t border-slate-200 py-5 grid grid-cols-1 md:grid-cols-2 gap-6 text-slate-700">
                <div class="flex items-start space-x-3.5">
                    <div class="p-2.5 rounded-full bg-state-navyMid text-white shrink-0">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M8 14v3m4-3v3m4-3v3M3 21h18M3 10h18M3 7l9-4 9 4M4 10h16v11H4V10z"/>
                        </svg>
                    </div>
                    <div>
                        <p class="font-bold text-slate-900 mb-1">Official National Government Portal</p>
                        <p class="text-slate-600 leading-relaxed">Published by the Executive Government of the Republic of Merovana to provide constitutional records, Merovanian Municipal Laws, national history, diplomatic registries, and citizen services.</p>
                    </div>
                </div>
                <div class="flex items-start space-x-3.5">
                    <div class="p-2.5 rounded-full bg-emerald-800 text-white shrink-0">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
                        </svg>
                    </div>
                    <div>
                        <p class="font-bold text-slate-900 mb-1">Authenticated Civic &amp; Legal Records</p>
                        <p class="text-slate-600 leading-relaxed">All proclamations, treaties, statutory codes, historical archives, and Merovanian Municipal Laws published here reflect ratified enactments and records of the Merovanian government.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- 2. White House-Style Centered Presidential Header & Classical Navigation -->
    <header class="bg-white text-state-ink border-b border-stone-300">
        <div class="border-b border-stone-200 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2.5 flex flex-wrap items-center justify-between gap-3">
                <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-[11px] font-bold uppercase tracking-[0.14em] text-slate-600">
                    <a href="#bulletins" class="hover:text-state-crimson transition">Briefing Room</a>
                    <span class="text-stone-300">&bull;</span>
                    <a href="#history" class="hover:text-state-crimson transition">National History</a>
                    <span class="text-stone-300">&bull;</span>
                    <a href="#statements" class="hover:text-state-crimson transition">Official Statements</a>
                    <span class="text-stone-300">&bull;</span>
                    <a href="#constitution" class="hover:text-state-crimson transition">Constitution</a>
                    <span class="text-stone-300">&bull;</span>
                    <a href="#laws" class="hover:text-state-crimson transition">Municipal Laws (MML)</a>
                    <span class="text-stone-300">&bull;</span>
                    <a href="#secretaries" class="hover:text-state-crimson transition">Secretaries</a>
                    <span class="text-stone-300">&bull;</span>
                    <a href="#departments" class="hover:text-state-crimson transition">The Cabinet</a>
                    <span class="text-stone-300">&bull;</span>
                    <a href="#citizen-portal" class="hover:text-state-crimson transition">Write to the President</a>
                </div>

                <div class="relative w-full sm:w-64 lg:w-72">
                    <label for="site-search" class="sr-only">Search Merovanian laws, history, statements, bulletins, and ministries</label>
                    <input type="search" id="site-search" placeholder="Search MML laws, history, constitution..." class="w-full pl-3 pr-9 py-1.5 rounded-none border border-stone-300 bg-state-stone text-slate-900 placeholder-slate-500 text-xs focus:outline-none focus:border-state-navyMid">
                    <button type="button" id="search-clear-btn" aria-label="Search" class="absolute inset-y-0 right-0 px-2.5 flex items-center text-state-navyMid hover:text-state-crimson transition">
                        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-7 sm:py-9 text-center">
            <a href="#" class="inline-flex flex-col items-center group focus:outline-none">
                <div class="w-20 h-20 sm:w-24 sm:h-24 mb-3 flex items-center justify-center">
                    <svg class="w-full h-full" viewBox="0 0 96 96" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Executive Crest of the Republic of Merovana">
                        <circle cx="48" cy="48" r="45" fill="#FAF8F5" stroke="#9A6B26" stroke-width="1.5"/>
                        <circle cx="48" cy="48" r="40" fill="#7F1D1D" stroke="#C59B27" stroke-width="1.4"/>
                        <circle cx="48" cy="48" r="35" stroke="#FDE68A" stroke-width="0.7" stroke-dasharray="2 2"/>
                        <path d="M24 39L48 25L72 39H24Z" fill="#FAF8F5" stroke="#C59B27" stroke-width="1.2"/>
                        <rect x="27" y="39" width="42" height="3" fill="#C59B27"/>
                        <rect x="29" y="42" width="3.2" height="17" fill="#FAF8F5"/>
                        <rect x="36" y="42" width="3.2" height="17" fill="#FAF8F5"/>
                        <rect x="43" y="42" width="3.2" height="17" fill="#FAF8F5"/>
                        <rect x="50" y="42" width="3.2" height="17" fill="#FAF8F5"/>
                        <rect x="57" y="42" width="3.2" height="17" fill="#FAF8F5"/>
                        <rect x="64" y="42" width="3.2" height="17" fill="#FAF8F5"/>
                        <rect x="25" y="59" width="46" height="3.5" fill="#FAF8F5"/>
                        <rect x="22" y="62.5" width="52" height="3" fill="#C59B27"/>
                        <path d="M48 29.5L49 32L51.6 32.2L49.6 33.8L50.2 36.3L48 34.9L45.8 36.3L46.4 33.8L44.4 32.2L47 32L48 29.5Z" fill="#991B1B"/>
                    </svg>
                </div>
                <span class="text-[11px] font-bold uppercase tracking-[0.28em] text-state-crimson">
                    Liberty House &bull; District of Bazandia
                </span>
                <span class="font-serif text-2xl sm:text-4xl lg:text-[42px] font-bold tracking-[0.06em] text-state-navy uppercase mt-1">
                    The Republic of Merovana
                </span>
                <span class="mt-2 h-0.5 w-20 bg-state-crimson"></span>
            </a>
        </div>

        <!-- Main Menu -->
        <div class="border-t border-stone-200 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex items-center justify-center">
                    <nav class="hidden md:flex items-center space-x-1 lg:space-x-2" aria-label="Primary Government Navigation">
                        <a href="#about-merovana" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-crimson border-b-2 border-state-crimson hover:bg-state-stone transition">
                            The Administration
                        </a>
                        <a href="#history" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            History
                        </a>
                        <a href="#constitution" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            Constitution
                        </a>
                        <a href="#laws" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            Laws (MML)
                        </a>
                        <a href="#statements" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            Statements
                        </a>
                        <a href="#proclamations" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            Proclamations
                        </a>
                        <a href="#secretaries" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            Secretaries
                        </a>
                        <a href="#departments" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            Cabinet &amp; Ministries
                        </a>
                        <a href="#citizen-portal" class="px-3 lg:px-3.5 py-3.5 text-xs font-bold uppercase tracking-[0.15em] text-state-navy border-b-2 border-transparent hover:text-state-crimson hover:border-state-crimson hover:bg-state-stone transition">
                            Get Involved
                        </a>
                    </nav>

                    <div class="flex md:hidden items-center justify-between w-full py-2.5">
                        <span class="text-xs font-bold uppercase tracking-widest text-state-crimson">Executive Menu</span>
                        <button id="mobile-nav-btn" type="button" aria-expanded="false" aria-controls="mobile-nav-drawer" class="p-2 rounded text-state-navy hover:bg-state-stone focus:outline-none focus:ring-2 focus:ring-state-crimson">
                            <span class="sr-only">Open navigation menu</span>
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                            </svg>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Live Preview Strip & Expandable Panel for Meriden, Connecticut -->
            <div class="bg-state-navy text-white border-t border-stone-800">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <div class="flex flex-wrap items-center gap-x-3 gap-y-1">
                        <span class="inline-flex items-center gap-1.5 font-bold uppercase tracking-widest text-amber-300 text-[11px]">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                            Meriden, CT Live Preview
                        </span>
                        <span class="text-stone-500">|</span>
                        <span id="meriden-live-clock" class="font-mono text-stone-200">Sat, Dec 12 • 10:46 PM EST</span>
                        <span class="text-stone-500">|</span>
                        <span id="meriden-live-weather" class="font-semibold text-amber-200">29°F Clear • Wind S 1 mph</span>
                        <span class="hidden sm:inline text-stone-500">|</span>
                        <span class="hidden sm:inline text-stone-300">H: 47°F • L: 29°F</span>
                    </div>

                    <div class="flex items-center gap-2">
                        <button type="button" id="meriden-preview-toggle" aria-expanded="false" aria-controls="meriden-live-drawer" class="px-2.5 py-1 bg-state-navyMid hover:bg-state-crimson text-[11px] font-bold uppercase tracking-wider text-white transition">
                            Expand Live Feed
                        </button>
                        <button type="button" id="meriden-refresh-btn" title="Refresh local readout" class="px-2 py-1 border border-stone-600 hover:border-amber-300 text-[11px] font-bold uppercase tracking-wider text-stone-200 hover:text-amber-300 transition">
                            Sync
                        </button>
                    </div>
                </div>

                <div id="meriden-live-drawer" class="hidden border-t border-stone-700 bg-state-stone text-state-ink">
                    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
                        <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-3 border-b border-stone-200">
                            <div class="flex flex-wrap gap-1.5" role="tablist" aria-label="Meriden Connecticut Live Preview Tabs">
                                <button type="button" data-meriden-tab="weather" class="meriden-tab-btn px-3 py-1 text-[11px] font-bold uppercase tracking-wider bg-state-crimson text-white transition">Weather &amp; Clock</button>
                                <button type="button" data-meriden-tab="news" class="meriden-tab-btn px-3 py-1 text-[11px] font-bold uppercase tracking-wider bg-white text-state-navy border border-stone-300 hover:border-state-crimson transition">Local Dispatches</button>
                                <button type="button" data-meriden-tab="civic" class="meriden-tab-btn px-3 py-1 text-[11px] font-bold uppercase tracking-wider bg-white text-state-navy border border-stone-300 hover:border-state-crimson transition">City Hall &amp; KMMK</button>
                            </div>
                            <span id="meriden-sync-status" class="text-[11px] font-mono text-slate-600">Updated: Dec 12, 2026 • 10:46 PM EST</span>
                        </div>

                        <!-- Tab 1: Weather & Clock -->
                        <div data-meriden-panel="weather" class="meriden-tab-panel grid grid-cols-1 md:grid-cols-4 gap-4 text-xs">
                            <div class="bg-white border border-stone-200 p-3.5">
                                <p class="text-[10px] font-bold uppercase tracking-widest text-state-crimson">Current Conditions</p>
                                <p class="font-serif text-2xl font-bold text-state-navy mt-1">29°F <span class="font-sans text-sm font-semibold text-slate-700">Clear</span></p>
                                <p class="text-slate-600 mt-1">Humidity: 79% • Precip: 0%</p>
                            </div>
                            <div class="bg-white border border-stone-200 p-3.5">
                                <p class="text-[10px] font-bold uppercase tracking-widest text-state-navyMid">Today &amp; Tonight</p>
                                <p class="font-bold text-state-navy text-sm mt-1">High 47°F / Low 29°F</p>
                                <p class="text-slate-600 mt-1">Wind: 1 mph from South (daytime W 10 mph)</p>
                            </div>
                            <div class="bg-white border border-stone-200 p-3.5">
                                <p class="text-[10px] font-bold uppercase tracking-widest text-state-gold">Upcoming Outlook</p>
                                <p class="font-bold text-state-navy text-sm mt-1">Sun: 52°F / Mon: 61°F</p>
                                <p class="text-slate-600 mt-1">Partly sunny Sun; heavy rain expected Mon (85%)</p>
                            </div>
                            <div class="bg-white border border-stone-200 p-3.5">
                                <p class="text-[10px] font-bold uppercase tracking-widest text-slate-600">Meriden Local Time</p>
                                <p id="meriden-drawer-clock" class="font-mono text-sm font-bold text-state-navy mt-1">10:46:00 PM EST</p>
                                <p class="text-slate-600 mt-1">Meriden, CT • ZIP 06450 / 06451</p>
                            </div>
                        </div>

                        <!-- Tab 2: Local Dispatches -->
                        <div data-meriden-panel="news" class="meriden-tab-panel hidden grid grid-cols-1 md:grid-cols-2 gap-4 text-xs">
                            <div class="bg-white border border-stone-200 p-3.5">
                                <span class="text-[10px] font-bold uppercase tracking-widest text-state-crimson">Local Police Report • Dec 11, 2026</span>
                                <p class="font-bold text-state-navy text-sm mt-1">Arrests in South Vine Street Incident</p>
                                <p class="text-slate-700 mt-1">Meriden police arrested two juveniles following a stabbing and attempted robbery on South Vine Street; investigation remains active.</p>
                            </div>
                            <div class="bg-white border border-stone-200 p-3.5">
                                <span class="text-[10px] font-bold uppercase tracking-widest text-state-navyMid">Federal &amp; Local Enforcement • Dec 9, 2026</span>
                                <p class="font-bold text-state-navy text-sm mt-1">Federal Charges Announced in Meriden Hotel Case</p>
                                <p class="text-slate-700 mt-1">Federal and Meriden law enforcement reported charges tied to an investigation involving minor victims at local hotels.</p>
                            </div>
                        </div>

                        <!-- Tab 3: City Hall & KMMK -->
                        <div data-meriden-panel="civic" class="meriden-tab-panel hidden grid grid-cols-1 md:grid-cols-3 gap-4 text-xs">
                            <div class="bg-white border border-stone-200 p-3.5">
                                <span class="text-[10px] font-bold uppercase tracking-widest text-state-crimson">Municipal Calendar</span>
                                <p class="font-bold text-state-navy text-sm mt-1">142 East Main Street, Meriden</p>
                                <p class="text-slate-700 mt-1">City Council met Dec 7; Library Board of Trustees scheduled Mon, Dec 14, 2026; Civilian Police Review Board Thu, Dec 17, 2026.</p>
                            </div>
                            <div class="bg-white border border-stone-200 p-3.5">
                                <span class="text-[10px] font-bold uppercase tracking-widest text-state-navyMid">Meriden Markham Airport (KMMK)</span>
                                <p class="font-bold text-state-navy text-sm mt-1">Elev. 103 ft • 3 mi SW of Meriden</p>
                                <p class="text-slate-700 mt-1">41°30′31″N 072°49′46″W • CTAF/UNICOM 123.05 • Runway 18/36 (3,100 ft)</p>
                            </div>
                            <div class="bg-white border border-stone-200 p-3.5">
                                <span class="text-[10px] font-bold uppercase tracking-widest text-state-gold">Municipality Snapshot</span>
                                <p class="font-bold text-state-navy text-sm mt-1">Pop. 60,545 • New Haven County</p>
                                <p class="text-slate-700 mt-1">Central Connecticut corridor between Hartford and New Haven.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div id="mobile-nav-drawer" class="hidden md:hidden bg-state-stone border-t border-stone-200 px-4 py-3 space-y-1">
                <a href="#about-merovana" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-crimson border-l-2 border-state-crimson bg-white">The Administration</a>
                <a href="#history" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">National History (1:0–2:5)</a>
                <a href="#constitution" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">Constitution of Merovana</a>
                <a href="#laws" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">Merovanian Municipal Laws (MML)</a>
                <a href="#statements" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">Official Statements</a>
                <a href="#proclamations" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">Constitutional Proclamations</a>
                <a href="#secretaries" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">Secretaries</a>
                <a href="#departments" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">Cabinet &amp; Ministries</a>
                <a href="#citizen-portal" class="mobile-link block px-3 py-2.5 text-xs font-bold uppercase tracking-widest text-state-navy hover:text-state-crimson hover:bg-white">Get Involved</a>
            </div>
        </div>
    </header>

    <!-- Live Search Status Bar -->
    <div id="search-status-bar" class="hidden bg-amber-50 border-b border-amber-200 py-3">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between text-sm">
            <p class="text-slate-800">Filtering national records matching: <strong id="search-query-display" class="font-bold text-state-navy"></strong></p>
            <button type="button" id="reset-search-btn" class="text-state-crimson font-semibold underline hover:text-state-crimsonBright">Clear Filter</button>
        </div>
    </div>

    <!-- 3. White House Briefing Room & Editorial Hero -->
    <section id="bulletins" class="bg-state-stone border-b border-stone-200 py-12 sm:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-stretch">
                <article class="searchable-item lg:col-span-8 bg-white border border-stone-200 border-t-4 border-t-state-crimson shadow-xs flex flex-col justify-between">
                    <div class="relative bg-state-navyMid text-white px-7 sm:px-10 py-6 border-b border-stone-200 overflow-hidden">
                        <div class="relative flex flex-wrap items-center justify-between gap-2">
                            <span class="text-xs font-bold uppercase tracking-[0.22em] text-amber-300">
                                Briefing Room &bull; Statements &amp; Releases
                            </span>
                            <span class="text-[11px] font-semibold uppercase tracking-widest text-rose-100">
                                November 24, 2026
                            </span>
                        </div>
                    </div>

                    <div class="p-7 sm:p-10 lg:p-12 flex-grow flex flex-col justify-between">
                        <div>
                            <h1 class="font-serif text-3xl sm:text-4xl lg:text-[44px] font-bold text-state-navy leading-[1.18] mb-6">
                                Governing for the People of the Republic of Merovana
                            </h1>

                            <p class="text-base sm:text-lg text-slate-700 leading-relaxed max-w-3xl mb-8">
                                Dedicated to transparent constitutional governance, legislative integrity, civic participation, and peaceful international partnerships. Explore our National Historical Archives (Chapters 1:0–2:5), the Revised Executive &amp; Sovereign Charter (Re-Ratified November 24, 2026), the complete Merovanian Municipal Laws (MML) statutory code across Articles I–IX, presidential statements, and diplomatic initiatives of the Merovanian administration.
                            </p>

                            <div class="flex flex-wrap gap-3 mb-6">
                                <a href="#history" class="inline-flex items-center px-6 py-3 bg-state-crimson text-white font-bold text-xs uppercase tracking-[0.16em] hover:bg-state-navyMid transition">
                                    Read National History (1:0–2:5)
                                </a>
                                <a href="#constitution" class="inline-flex items-center px-6 py-3 bg-state-navy text-white font-bold text-xs uppercase tracking-[0.16em] hover:bg-state-navyMid transition">
                                    Read Full Constitution
                                </a>
                                <a href="#laws" class="inline-flex items-center px-6 py-3 bg-white border border-state-navy text-state-navy font-bold text-xs uppercase tracking-[0.16em] hover:bg-state-stone transition">
                                    Browse Municipal Laws (MML)
                                </a>
                            </div>
                        </div>

                        <div class="pt-6 border-t border-stone-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div class="text-xs uppercase tracking-wider text-slate-500">
                                <span class="font-bold text-state-navy">Office of the Press Secretary</span> &bull; Liberty House
                            </div>
                            <a href="#history" class="inline-flex items-center text-xs font-bold uppercase tracking-[0.15em] text-state-crimson hover:text-state-navy transition">
                                <span>Explore Founding &amp; Second Republic Archives</span>
                                <svg class="w-4 h-4 ml-1.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
                                </svg>
                            </a>
                        </div>
                    </div>
                </article>

                <aside class="lg:col-span-4 bg-white border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 flex flex-col justify-between shadow-xs">
                    <div>
                        <div class="flex items-center justify-between pb-3.5 mb-5 border-b border-stone-200">
                            <h2 class="font-serif text-lg font-bold text-state-navy tracking-wide">
                                Latest from the Briefing Room
                            </h2>
                            <span class="text-[11px] font-bold uppercase tracking-widest text-state-crimson">Gazette</span>
                        </div>

                        <div class="divide-y divide-stone-200">
                            <article class="searchable-item py-4 first:pt-0">
                                <div class="text-[11px] font-bold uppercase tracking-widest text-state-crimson mb-1">
                                    National Archives &bull; Chapters 1:0–2:5
                                </div>
                                <h3 class="font-serif text-base font-bold text-state-navy leading-snug mb-2">
                                    <a href="#history" class="text-left hover:text-state-crimson hover:underline">
                                        History of the Republic of Merovana
                                    </a>
                                </h3>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    From founding on July 11, 2024 and the NMUA to Vice Presidents, state unifications, Great Reform, Clatland, Royalty, and the Second Republic.
                                </p>
                            </article>

                            <article class="searchable-item py-4">
                                <div class="text-[11px] font-bold uppercase tracking-widest text-state-gold mb-1">
                                    Supreme Charter &bull; Nov 24, 2026
                                </div>
                                <h3 class="font-serif text-base font-bold text-state-navy leading-snug mb-2">
                                    <a href="#constitution" class="text-left hover:text-state-crimson hover:underline">
                                        Constitution of the Republic of Merovana — Amended &amp; Re-Ratified
                                    </a>
                                </h3>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    Revised Executive &amp; Sovereign Charter codified in full across Articles I–XVIII, signed by President Aetreyu Washington.
                                </p>
                            </article>

                            <article class="searchable-item py-4 last:pb-0">
                                <div class="text-[11px] font-bold uppercase tracking-widest text-state-navyMid mb-1">
                                    Executive Statement &bull; Dec 28, 2026
                                </div>
                                <h3 class="font-serif text-base font-bold text-state-navy leading-snug mb-2">
                                    <a href="#stmt-cuba-us-dec28" class="text-left hover:text-state-crimson hover:underline">
                                        On Arising Conflicts Between Cuba and the United States &amp; Travel Advisory
                                    </a>
                                </h3>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    President Aetreyu Washington addresses rising U.S.–Cuba tensions, expresses solidarity with the Cuban people, and advises canceling travel to Cuba.
                                </p>
                            </article>
                        </div>
                    </div>

                    <div class="mt-6 pt-4 border-t border-stone-200">
                        <a href="#statements" class="inline-flex items-center text-xs font-bold uppercase tracking-[0.15em] text-state-crimson hover:text-state-navy transition">
                            <span>View All Official Statements</span>
                            <svg class="w-4 h-4 ml-1.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                            </svg>
                        </a>
                    </div>
                </aside>
            </div>
        </div>
    </section>

    <!-- NATIONAL HISTORICAL ARCHIVES (CHAPTERS 1:0 THROUGH 2:5) -->
    <section id="history" class="py-16 sm:py-20 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="relative bg-state-navy text-white border-b-4 border-state-crimson mb-10 overflow-hidden shadow-sm">
                <div class="relative px-8 py-12 sm:py-14 text-center flex flex-col items-center">
                    <span class="text-[11px] font-bold uppercase tracking-[0.28em] text-amber-300 mb-2">
                        Office of National Archives &bull; Liberty House • District of Bazandia
                    </span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-white uppercase">
                        History of Merovana
                    </h2>
                    <p class="mt-3 max-w-2xl text-xs sm:text-sm font-bold uppercase tracking-[0.18em] text-rose-200">
                        Chapters 1:0 through 2:5 &bull; Founded July 11, 2024
                    </p>
                </div>
            </div>

            <!-- Chapter Filter Bar -->
            <div class="bg-state-stone border border-stone-200 p-5 sm:p-6 mb-10 shadow-2xs">
                <div class="flex flex-wrap items-center justify-between gap-3 pb-3 mb-3 border-b border-stone-200">
                    <span class="text-xs font-bold uppercase tracking-[0.18em] text-state-crimson">Filter Historical Chapters</span>
                    <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Chapters 1:0 – 2:5</span>
                </div>
                <div class="flex flex-wrap gap-2" role="tablist" aria-label="Filter Merovana National History">
                    <button type="button" data-hist-filter="all" class="hist-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-crimson text-white transition">All Chapters (1:0–2:5)</button>
                    <button type="button" data-hist-filter="founding" class="hist-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-white text-state-navy border border-stone-300 hover:border-state-crimson transition">Founding &amp; Gov (1:0–1:2)</button>
                    <button type="button" data-hist-filter="leadership" class="hist-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-white text-state-navy border border-stone-300 hover:border-state-crimson transition">VPs &amp; NMUA (1:3–1:4)</button>
                    <button type="button" data-hist-filter="states" class="hist-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-white text-state-navy border border-stone-300 hover:border-state-crimson transition">States, Reform &amp; Elections (1:5–1:7)</button>
                    <button type="button" data-hist-filter="crown" class="hist-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-white text-state-navy border border-stone-300 hover:border-state-crimson transition">Clatland &amp; Royalty (1:8–1:9)</button>
                    <button type="button" data-hist-filter="second" class="hist-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-white text-state-navy border border-stone-300 hover:border-state-crimson transition">Second Republic (2:0–2:5)</button>
                </div>
            </div>

            <div class="space-y-8" id="history-chapters-list">

                <!-- 1:0 -->
                <article id="hist-1-0" data-hist-era="founding" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:0</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">July 11, 2024</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">DISCOVERING A NEW NATION</h3>
                    <p>A new Nation born on July 11th, 2024.</p>
                    <p>The Nation/Micronation we live in today, Merovana, was first founded by First President Aetreyu Washington.</p>
                    <p>What’s a Micronation? A Micronation is a self-proclaimed entity that claims to be an independent nation or state but lacks legal recognition from the international community or sovereign states. A micronation basically makes their own laws, international relations, and government, even if they are owned by an actual country. Some might say this is treason, an act of rebellion, etc. to the person's country. But President Aetreyu started Merovana off as the motivation for real change.</p>
                </article>

                <!-- 1:1 -->
                <article id="hist-1-1" data-hist-era="founding" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:1</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Allies &amp; Territories</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">OWNERSHIP AMONGST ALLIES, AND OTHERS</h3>
                    <p>Ever since 2024, Merovana has been gaining attraction for their allies to join them as a territory. On July 24th, 2024, The President of the Republic Of Uba had asked The President if they can join. After that they became a territory. A day later, Uba was given sovereignty as wished.</p>
                    <p>A few months later on October 17th, was when Merovana’s best ally Oriax united under Merovana as a state under a new agreement. December 2nd, they broke away from the Republic as they also wanted their sovereignty.</p>
                    <p>President Aetreyu often thinks of this occurrence happening due to the decline of micronations over the years. “They leave because they lack the resources, inspiration, motivation, ideas and support to keep going. The very things a nation/Micronation fuels off of."</p>
                    <p>You can all find other micronations who used to be their own independent micronations today that are still territories and states of Merovana such as Serdia, Ashveria, Alpanja, Lexington, and Sicea who all used to be Merovana’s allies at one point.</p>
                </article>

                <!-- 1:2 -->
                <article id="hist-1-2" data-hist-era="founding" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:2</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">2024–2025</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">BUILDING MILITARY AND GOVERNMENT</h3>
                    <p>Building a Government was not hard, but took a lot of work. Aetreyu didn’t let that stop him.</p>
                    <p>September 22, 2024 Merovana has made two army training bases one in Indiana, one in Missouri. Indiana one is named: Fort Nervana, and Missouri one is named Fort Magerdale (Indiana Military Base Land Country Owner: Nacholand | Missouri: Lexington), then had another one in Falcon named Fort Haven, located in Colorado. This helps the Merovanian Government stabilize the American-wide Military.</p>
                    <p>Allies were also important around this time. As of Today, Merovana has up to 20+ Allies, and around 85% of them are in an alliance called the NMUA which had been founded by Merovana, and Uba.</p>
                    <p>During this time, many threats were either directed to Merovana, or its allies. Every war declared on an ally, the President never backed down to join in. No ally was left behind. But all the wars Merovana had been in were usually just threats between the allies and the enemies, and never a physical war.</p>
                    <p>November 10th, the President delivered an RC Jet after buying it for $60 USD. The Merovanian Pentagon has now had its first Defense Mechanism. Till this day, the Merovanian Military relies on it, but the President is seeking to have extremely advanced military technology, and stronger military capabilities by the future!</p>
                    <p>January 24th, 2025, President Aetreyu formed the Senate. Merovana’s biggest workforce of today. President Aetreyu often works for a balanced, fair senate.</p>
                    <p>He then started working on the Constitution for Merovana which still today, the Constitution is often being worked on to create a better running country with Justice Stability.</p>
                </article>

                <!-- 1:3 -->
                <article id="hist-1-3" data-hist-era="leadership" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-4 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:3</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Executive Office</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">VICE PRESIDENTS</h3>

                    <div class="bg-white border border-stone-200 p-5 space-y-2">
                        <h4 class="font-serif font-bold text-state-navy uppercase">VICE PRESIDENT ANGEL</h4>
                        <p>Our first ever Vice President was Angel Lopez. Angel also had his own Micronation too named Oriax. Oriax is known to be Merovana’s best ally for both President Aetreyu and President Angel's friendship history (they were friends together before they knew about micronations), past deals, and leadership.</p>
                        <p>He was even offered Secretary Of Air Force and he’s the first ever Secretary Of National Intelligence of Merovana ever.</p>
                        <p>Angel then quit for a while and soon after became VP again! One day, news came to Vice President Angel that Azalea was offered the opportunity to become Vice President, and Angel was offered retirement to work on his own Micronation. He took up the opportunity, leaving the dedication finally at rest.</p>
                    </div>

                    <div class="bg-white border border-stone-200 p-5 space-y-2">
                        <h4 class="font-serif font-bold text-state-navy uppercase">VICE PRESIDENT AZALEA</h4>
                        <p>Mid 2023, President Aetreyu has met Azalea in a game named Roblox. Ever since then, they’ve been best friends.</p>
                        <p>She was chosen out of nowhere to be VP, and was sworn in on December 4th, 2024.</p>
                        <p>She also ran for the Democrat Party for the 2026 Merovana Elections as Party President.</p>
                    </div>

                    <div class="bg-white border border-stone-200 p-5 space-y-2">
                        <h4 class="font-serif font-bold text-state-navy uppercase">VICE PRESIDENT BLAKE</h4>
                        <p>Blake was an Emperor of the Micronation Satisia, a Senator, and the former Governor of Derby.</p>
                        <p>He ran for Acting Vice President when President Aetreyu made Azalea temporary President. And overall Aetreyu had a lot of trust in Blake.</p>
                        <p>One of the biggest things Blake has contributed as Governor is allowing 3 Tribal lands to be added in Derby in the near-future!</p>
                    </div>

                    <div class="bg-white border border-stone-200 p-5 space-y-2">
                        <h4 class="font-serif font-bold text-state-navy uppercase">VICE PRESIDENT ADAN</h4>
                        <p>Before Merovanian Elections, Adan was a Senator, and then Merovana’s first Merovanian Attorney, who defended the overall legality for Merovana. And throughout the whole time he was a Democrat.</p>
                        <p>During the start of Merovana Presidential 2025 Elections, Adan was picked to be the current President at the time Aetreyu's running mate when Aetreyu ran for the Republican Party.</p>
                        <p>He soon then retired and resigned his position as Vice President on October 5th, 2025. Focusing on his life outside of the media.</p>
                    </div>

                    <div class="bg-white border border-stone-200 p-5 space-y-2">
                        <h4 class="font-serif font-bold text-state-navy uppercase">VICE PRESIDENT JOHNATHAN</h4>
                        <p>On October 26th, 2024, President Aetreyu gave his friend a spot to become the second Governor of Greenlandia. Throughout being Governor, over the months Johnathan had proposed laws on Child Safety, Expansion, and overall Environment Protection, crucial for the state.</p>
                        <p>On January 7th, 2025, Johnathan had run for the position of Victoria Islands Governor, while being able to be Governor of Greenlandia at the same time. It was even for one day, both states were controlled by him as Victoria Islands needed a temporary Governor. He went up against Secretary Of Pace on January 11th, but he didn’t win.</p>
                        <p>On September 17th, for President Aetreyu’s Second Term, he was picked as Secretary of Defense. For 22 days, he served until later on former Vice President Adan resigned. He was then appointed to be Vice President and the Senate passed his appointment as VP. It wasn’t till October 9th till he had done his oath with the Chief Justice/President, and was deemed Vice President of Merovana.</p>
                    </div>

                    <div class="bg-white border border-stone-200 p-5 space-y-2">
                        <h4 class="font-serif font-bold text-state-navy uppercase">VICE PRESIDENT JAY</h4>
                        <p>Serving Vice President of the Republic of Merovana.</p>
                    </div>
                </article>

                <!-- 1:4 -->
                <article id="hist-1-4" data-hist-era="leadership" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:4</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">N.M.U.A. &amp; Freeland</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">FOUNDING AN ALLIANCE</h3>
                    <p>On August 2nd, 2024, Merovana and Uba founded the alliance called the N.M.U.A (also known as the National Micronation Unity Alliance). This alliance offered protection amongst each other, connected, and brought leadership. Many people started joining in, and the group chat amongst all members was active! The group chat of the members averaged 6 people typing for every hour. This was truly the Golden start for the NMUA.</p>
                    <p>Everyone was having fun, until micronations in the alliance started getting inactive, or kicked out.</p>
                    <p>How did this all start? October 29th, 2024, Republic Of Shovia (former NMUA Member), was caught in the NMUA by Merovana and other members saying a racial slur along with the support of Kingdom Of Molensia. They then started another alliance against the NMUA (a rip-off of the NMUA) which they then left the NMUA for, leaving betrayal to the whole alliance. On November 18th, 2024, the betrayers of the NMUA declared war against the whole NMUA. Molensia alone declared war on the 16th.</p>
                    <p>It didn’t take long for Molensia to then surrender, along with the M.G.C.A (the betrayers' alliance), 4 days later sending a non-aggression pact to the whole NMUA, forever. Only Merovana accepted it a year later on July 22nd, 2025. Merovana then accepted all apologies, and became allies again on November 22nd, 2024. On January 5th, 2025, Molensia was then taken back to the alliance, as his old alliance never worked out. “Molensia is now matured, and learned from his mistakes” a quote from President Aetreyu Washington.</p>

                    <h4 class="font-serif font-bold text-state-navy uppercase pt-2">FREELAND</h4>
                    <p>Freeland (Now known as The Republic of Norcadia), is a well-known NMUA member. Also an ally to the squad of Merovana, Serdia, and Almazia. During this time, Freeland was part of Merovana.</p>
                    <p>On a random day, Freeland secretly allied another nation named Borialand to leave the allies. Freeland secretly underwent multiple operations to try to get independence from Merovana, and also take over Victoria Islands. He disguised as three different nations, Lepperland, Army Plastic Guy, and then Monarchy Of Zoflakia.</p>
                    <p>Merovana President was a bit fishy about Freeland and Lepperland because as soon as Lepperland showed up as a new nation with 0 followers, Freeland had notified Merovana about such an invasion, but President Aetreyu had thought of it as nothing. It was soon when Freeland eventually gave up with the allies backing up Merovana. Then Freeland came back as Army Plastic Guy, to take over Victoria Islands this time which again, he soon gave up. Then he founded the Monarchy Of Zoflakia. Once again, Freeland was the first to notify Merovana of such an invasion. The President had caught on that the nation might have been Freeland behind fake accounts. And soon enough, Freeland admitted.</p>
                    <p>Freeland eventually joined the allies again after Freeland was disrespected by Borialand for not replying to Boria's messages.</p>
                </article>

                <!-- 1:5 -->
                <article id="hist-1-5" data-hist-era="states" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:5</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">States &amp; Megastate</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">UNIFICATION OF THE THREE ORIGINAL STATES</h3>
                    <p>After the resignation of Governor of Derby Exotic, following on the Bazandia Governor being fired for inactivity, President Aetreyu was ready to unify Derby and Bazandia under Greenlandia because of constant resignations, and inactivity on August 17th, 2025. But before doing so, Senator Brayden, and Senator Alfonso were both given the opportunity to take on the next role as Governors. The day after, with yet no response by the two, President Aetreyu announced the official unification under Greenlandia, at Greenlandian Palace, creating a new Megastate called Greenlandian Territories.</p>

                    <h4 class="font-serif font-bold text-state-navy uppercase pt-2">HISTORY OF GREENLANDIA</h4>
                    <p>Greenlandia was founded as the 2nd State Of Merovana, with its capital located in Timber, Greenlandia, right in the middle of the last form of Greenlandia. Before there was a Congress, the first ever law of Greenlandia the President made was the No Littering Act. August 29th, 2025, Merovana faced its first civil war with issues of territorial claims with another micronation named Goozwalayleya. This happened near the capital of Greenlandia at the time, Timber. Although Merovana claimed the land first, Goozwalayleya still wanted a piece. On September 3rd, the civil war finally finished with the win of Merovana. There were zero casualties during this Civil War. The Governor at the time was a Merovanian Citizen named Keegan, who would soon give his micronation named Sicea away to Merovana, becoming the first Governor of two states in history. This title was soon to be claimed again as New Governor Johnathan had a debate with the Victoria Islands candidate to see who would govern over Victoria Islands in the first month of the new year. Johnathan was the only person in Merovanian history to be able to govern over two states at a time. But sadly, he lost the elections, making him lose the opportunity to become Governor of two of Merovana’s most influential states at the same time. An opportunity that would have also given him the title of most influential person in Merovana history. To this day, he’s still one of the most influential. Greenlandia also claims Mary Place, known to be the most beautiful city of all of Merovana! Greenlandia, was Merovana’s first popular state. During the royal times of Merovana, most of Mary Place had been made into a new National Park within Merovana.</p>

                    <h4 class="font-serif font-bold text-state-navy uppercase pt-2">HISTORY OF BAZANDIA</h4>
                    <p>Bazandia was always, and still is home to the Capital Of Merovana. Bazandia was the state with the most Governors. Home to the founded currency, Constitution, and many more that functions Merovana. The former politician, and Senator of the state Brayden, assisted former Governor, and Senator Exotic on fighting the Ice Cream Tariffs placed on the allies.</p>

                    <h4 class="font-serif font-bold text-state-navy uppercase pt-2">HISTORY OF DERBY</h4>
                    <p>On September 25th, 2024, the State of Derby was made, founded on a big open field. 13 days later, it had perished from the union, just to return again 26 days later on November 2nd. A state also founded off agriculture, and peace with its beautiful side view coming down the road from Bazandia. Also with beautiful homes that fill the landscape with multi-architecture. The state had its disappearance again due to the Employment Crisis for a Governor and Senators, but on February 28th, 2026, Derby was brought back.</p>
                </article>

                <!-- 1:6 -->
                <article id="hist-1-6" data-hist-era="states" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:6</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Late 2025–2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">GREAT REFORM ERA</h3>
                    <p>The Great Reform Era was a time period in Merovana between late 2025-2026. It was the time where the President of Merovana rebuilt the structure of the Merovanan Republic through LEOs, Judicial System, and Constitution. This was all to create a more modern, prosperous, democratic, and efficient system for Merovana.</p>
                    <p>It kicked off with the introduction of LEOs by the President created to fix his own problems and make improvements. Laws were rebranded, redefined, replaced, and redeveloped; departments were added and removed.</p>
                    <p>For example, Merovana as of February 17th, 2026, had a Department of Transportation and Travel, Department of Commerce, Department of Treasury, Department of Air Force, and Department of National Security. But unfortunately through a new LEO introduced the very same day, it all perished. Where did all the secretaries that were the last secretaries of those departments go?</p>
                    <p>Fortunately, the LEO made new departments and offices to replace the one before such as the Department of Homeland Security, Merovanian Central Intelligence Agency, Department of Tourism, Department of Finance &amp; Investment, National Security Agency, and Office of Aerospace. With two new offices being integrated into Executive Departments, dividing Department of Transportation &amp; Travel into Department of Homeland Security and Department of Aerospace, integrating Department of Commerce and Department of Treasury, and the creation of a new Intelligence</p>
                    <p>But most important of them all, is The Infrastructure, Security, and Territorial Integration Act. It ensured the creation of two new army bases for Merovana, Established two new Law Enforcement Agencies, Blocked enemies from broadcasting their media on Merovanian Services, and brought back the iconic state of Derby, known to be the state that disappears and comes back the most. While this might not be considered the most important LEO in Merovanian History, it’s seen as the most important of the Great Reform Era.</p>
                </article>

                <!-- 1:7 -->
                <article id="hist-1-7" data-hist-era="states" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:7</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Mid-2025</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">FIRST PRESIDENTIAL ELECTIONS</h3>
                    <p>During Mid 2025, President of Merovana Aetreyu decided to run an election after an unsure decision to leave the Presidency or not. Four Parties ran in the race. Independent, Republican, Democrat, and Progressive.</p>
                    <p>President Aetreyu ran The Republican Party with Adan, Exotic of Progressive ran with Bea, Pace of Independent ran with Johnathan, and Azalea of Democrat with Gavin. The Elections ran for a total of 3-4 months before ending with a victory for the Republicans Party, winning President Aetreyu a second term in Office.</p>
                </article>

                <!-- 1:8 -->
                <article id="hist-1-8" data-hist-era="crown" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:8</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">February 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">DOWN THE RED</h3>
                    <p>At the start of February 2026, Merovana saw that a rebellion within a now-former ally, the Clatland Empire, was uprising. Merovana had offered Clatland to “civilize” Cloveland, and then give them back again once peace was ensured. But Clatland didn’t like this idea, but Merovana wanted peace.</p>
                    <p>The breakaway state argued that under their rule, they were tortured and unfairly treated. This gave Merovana even more of a reason to protest for the rights of Cloveland, when the person in charge of Cloveland couldn’t speak for themselves. Clatland’s Emperor raised the bars by saying that he would still hold Cloveland under their rule, and forcibly.</p>
                    <p>However, the MP of Cloveland easily left rule by leaving Head of Cloveland (perishing Cloveland as it had no MP to govern the land over), and rebranding as Alpanja, which is now a territory of Merovana today, marking Merovana’s first English claim. After weeks of conflict, Clatland had finally surrendered.</p>
                </article>

                <!-- 1:9 -->
                <article id="hist-1-9" data-hist-era="crown" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">1:9</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">March 9, 2026 (2 Weeks)</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">HIS MAJESTY’S ROYALTY OF MEROVANA</h3>
                    <p>For 2 weeks during March 9th, the President of Merovana was crowned (by himself) King of Merovana, and that the Republic will be a Kingdom. A New Constitution was created, alongside the Congress rebranding into the National Assembly. The Kingdom was at rest, meaning not much had happened during the days of Royalty.</p>
                    <p>But despite the lack of workforce and days, a lot of great things came out The Kingdom of Merovana. The King was able to create Royal Decrees establishing a new National Park inside of Mary's Place Greenlandia, Create a new Environmental Science-based University, and establish environmental protection laws for the Kingdom. Former Secretary of Aerospace, Bea, and Former Under Secretary of Wildlife, Blake, were princes of Merovana at the time.</p>
                </article>

                <!-- 2:0 -->
                <article id="hist-2-0" data-hist-era="second" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">2:0</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Second Republic</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">SECOND REPUBLIC OF MEROVANA</h3>
                    <ul class="list-disc pl-6 space-y-1">
                        <li>Months without Senate</li>
                        <li>Merovana v. Bea</li>
                        <li>Ghost Diplomat</li>
                        <li>Project 2027</li>
                        <li>Treason Amongst Us</li>
                        <li>Return of Congress</li>
                        <li>Election System</li>
                    </ul>
                </article>

                <!-- 2:1 -->
                <article id="hist-2-1" data-hist-era="second" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-2 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">2:1</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">National Symbols</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">THE FLAG OF MEROVANA AND A HONORABLE ANTHEM</h3>
                </article>

                <!-- 2:2 -->
                <article id="hist-2-2" data-hist-era="second" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">2:2</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Legislative Chambers</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">THE AGE OF A NEW DEMOCRACY</h3>
                    <ul class="list-disc pl-6 space-y-1">
                        <li>House of Citizens</li>
                        <li>Council of State</li>
                    </ul>
                </article>

                <!-- 2:3 -->
                <article id="hist-2-3" data-hist-era="second" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-2 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">2:3</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Civic &amp; Workforce</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">THE LABOR AND POPULATION CRISIS</h3>
                </article>

                <!-- 2:4 -->
                <article id="hist-2-4" data-hist-era="second" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-2 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">2:4</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Defense</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">FOUNDATION OF MODERN FORCES</h3>
                </article>

                <!-- 2:5 -->
                <article id="hist-2-5" data-hist-era="second" class="hist-chapter-card searchable-item bg-state-stone/60 border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-2 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-200 pb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">2:5</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Continental Conflict</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase">THE WAR OF NORTH AMERICA</h3>
                </article>

            </div>
        </div>
    </section>

    <!-- MEROVANIAN MUNICIPAL LAWS (MML) STATUTORY CODE -->
    <section id="laws" class="py-16 sm:py-20 bg-state-stone border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="relative bg-state-navy text-white border-b-4 border-state-crimson mb-10 overflow-hidden shadow-sm">
                <div class="relative px-8 py-12 sm:py-14 text-center flex flex-col items-center">
                    <span class="text-[11px] font-bold uppercase tracking-[0.28em] text-amber-300 mb-2">
                        Statutory Code of the Republic &bull; Merovanian Municipal Laws (MML)
                    </span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-white uppercase">
                        Merovanian Municipal Laws
                    </h2>
                    <p class="mt-3 max-w-2xl text-xs sm:text-sm font-bold uppercase tracking-[0.18em] text-rose-200">
                        Articles I through IX &bull; Liberty House &bull; District of Bazandia
                    </p>
                </div>
            </div>

            <!-- Article Filter Bar -->
            <div class="bg-white border border-stone-200 p-5 sm:p-6 mb-10 shadow-2xs">
                <div class="flex flex-wrap items-center justify-between gap-3 pb-3 mb-3 border-b border-stone-200">
                    <span class="text-xs font-bold uppercase tracking-[0.18em] text-state-crimson">Filter Municipal Laws by Article</span>
                    <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">9 Statutory Articles</span>
                </div>
                <div class="flex flex-wrap gap-2" role="tablist" aria-label="Filter Merovanian Municipal Laws by Article">
                    <button type="button" data-mml-filter="all" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-crimson text-white transition">All Articles (I–IX)</button>
                    <button type="button" data-mml-filter="art-1" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. I &bull; Citizenship &amp; Civil Rights</button>
                    <button type="button" data-mml-filter="art-2" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. II &bull; Government &amp; Elections</button>
                    <button type="button" data-mml-filter="art-3" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. III &bull; Judicial &amp; Criminal Code</button>
                    <button type="button" data-mml-filter="art-4" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. IV &bull; Healthcare &amp; Wellness</button>
                    <button type="button" data-mml-filter="art-5" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. V &bull; Environment &amp; Geography</button>
                    <button type="button" data-mml-filter="art-6" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. VI &bull; Economy &amp; Finance</button>
                    <button type="button" data-mml-filter="art-7" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. VII &bull; Infrastructure &amp; Transit</button>
                    <button type="button" data-mml-filter="art-8" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. VIII &bull; Security &amp; Media</button>
                    <button type="button" data-mml-filter="art-9" class="mml-filter-btn px-3.5 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">Art. IX &bull; Military &amp; Defense</button>
                </div>
            </div>

            <div class="space-y-8" id="mml-articles-list">
                <!-- ARTICLE I -->
                <article id="mml-art-1" data-mml-article="art-1" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE I: CITIZENSHIP, CIVIL RIGHTS, AND PUBLIC ORDER</h3>
                    <p><strong>MML 1:</strong> It is legal to change your legal name provided it is non-offensive and officially registered through the Department of Justice (DOJ).</p>
                    <p><strong>MML 4:</strong> It is illegal for physical businesses under the Merovanian Business Registry to operate without three-gendered bathroom facilities (Female, Male, and Intersex).</p>
                    <p><strong>MML 8:</strong> It is legal for citizens to receive a 50-day free trial from any digital software, streaming service, or online subscription they use, provided the platform is Merovanian-owned.</p>
                    <p><strong>MML 9:</strong> It is illegal to impose wealth status requirements for any citizenship processes.</p>
                    <p><strong>MML 11:</strong> It is illegal to conduct warrantless government phone surveillance; phone monitoring is restricted strictly to the DOJ, National Security, and the Merovanian Police Patrol acting upon a valid judicial warrant.</p>
                    <p><strong>MML 17:</strong> It is illegal to burn or desecrate the Merovanian, American, or Almazian flags.</p>
                    <p><strong>MML 18:</strong> This law establishes and authorizes the only private organizations permitted to operate: For-Profit, Non-Profit, Religious, Professional Associations, and Labor Unions.</p>
                    <p><strong>MML 20:</strong> [Expunged / Superseded by unified military structure under MML 164–168.]</p>
                    <p><strong>MML 21:</strong> It is illegal for any state agency to racially profile individuals for crimes or attacks.</p>
                    <p><strong>MML 43:</strong> It is legal for the President to suspend a citizen's E-Residency or driving privileges for repeated traffic violations while preserving their foundational citizenship.</p>
                    <p><strong>MML 47:</strong> It is illegal to discriminate in employment based on race, color, or gender.</p>
                    <p><strong>MML 49:</strong> This law establishes universal human rights, ensuring strict legal equality where no individual is above the law.</p>
                    <p><strong>MML 58:</strong> It is illegal to engage in discriminatory hiring practices across all labor sectors.</p>
                    <p><strong>MML 61:</strong> It is legal for the federal government to grant necessary departments access to citizen background records strictly in accordance with their defined statutory duties and jurisdictions.</p>
                    <p><strong>MML 68:</strong> This law establishes the official Merovanian calendar and designated national holidays.</p>
                    <p><strong>MML 74:</strong> [Expunged / National Collar System repealed.]</p>
                    <p><strong>MML 95:</strong> It is illegal for anyone other than biological human citizens to hold the office of the President, Senate seats, or judicial seats.</p>
                    <p><strong>MML 97:</strong> It is illegal for artificial intelligence to design or author national history, anthems, and the flag.</p>
                    <p><strong>MML 100:</strong> This law designates the "Nation Under Blood" flag as the sole legal ensign of the Republic.</p>
                    <p><strong>MML 101:</strong> It is illegal for workers to remain in Merovana without maintaining valid employment and residency status.</p>
                    <p><strong>MML 102:</strong> This law establishes age and medical mandates, permitting self-application at age 10 and physical residency at 18.</p>
                    <p><strong>MML 106:</strong> It is illegal for unregistered persons to vote or hold representation rights until civic compliance is met.</p>
                    <p><strong>MML 107:</strong> This law legally binds the eight amendments of the Merovanian Bill of Rights to the Constitution.</p>
                    <p><strong>MML 108:</strong> This law establishes French, Spanish, and English as the official national languages of the Republic.</p>
                    <p><strong>MML 125:</strong> This law establishes sole State Department authority over citizenship certificates, making unauthorized duplication illegal under penalty of passport revocation and public office suspension.</p>
                    <p><strong>MML 126:</strong> It is illegal to hold membership in hate groups or white supremacist organizations, barring active members from state facilities, public office, and subsidized medical assistance.</p>
                    <p><strong>MML 129:</strong> It is illegal to impersonate a government authority, punishable by the permanent forfeiture of citizenship, passports, and positions.</p>
                    <p><strong>MML 197:</strong> It is illegal to operate ghost or unregistered digital aliases on national servers that do not match verified Department of State registry data.</p>
                    <p><strong>MML 198:</strong> This law establishes the Public Speech and Assembly Decorum Act, protecting public testimony while penalizing the disruption of government proceedings.</p>
                    <p><strong>MML 206:</strong> This law establishes the Digital Privacy and Child Protection Act, making it strictly illegal for any individual formally registered on a sex offender registry or convicted of crimes against minors to purchase, own, possess, wear, or operate smart glasses within the territorial jurisdiction of Merovana, carrying device confiscation, destruction, and high-level misdemeanor penalties.</p>
                    <p><strong>MML 224:</strong> This law officially enshrines the elimination and dissolution of all three recognized tribal reservations in the State of Derby (the Taino, Aztec, and Comanche reservations) due to geographic misplacement, lack of regional cultural influence, and jurisdictional conflicts with civilian residential zones.</p>
                    <p><strong>MML 225:</strong> This law codifies The Residents of America and Australia Act (R.O.A.A.A.), establishing that Merovanian statutory compliance and jurisdiction apply exclusively to voluntary citizens, making it strictly illegal to enforce M.V. laws on ordinary U.S. and Australian residents, and establishing that host-nation law enforcement retains absolute primary criminal jurisdiction.</p>
                    <p><strong>MML 230:</strong> Biological Baseline Documentation: Mandates that all official Merovanian documents, Citizen Records, state databases, passports, and identification cards shall record and refer to citizens strictly by the biological gender assigned to them at birth, while preserving full civil rights and legal protections for transgender individuals.</p>
                    <p><strong>MML 232:</strong> Biological Categorization in Sports: Strictly prohibits transgender women from participating in female athletic categories and transgender men from participating in male athletic categories across all state-sanctioned athletic leagues, competitions, and scholastic sports, determining all participation strictly by biological sex assigned at birth.</p>
                    <p><strong>MML 233:</strong> Compliance and Enforcement Mandate: Establishes that any government official, department head, agency director, or sports league administrator found in violation of the Stop the Illusion Act provisions shall be subject to immediate administrative review, public censure, and the forfeiture of official office pursuant to the Attorney General.</p>
                </article>

                <!-- ARTICLE II -->
                <article id="mml-art-2" data-mml-article="art-2" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE II: GOVERNMENT STRUCTURE, ELECTIONS, AND ADMINISTRATION</h3>
                    <p><strong>MML 7:</strong> It is legal for the Senate to debate with only one senator present, but it is illegal to pass constitutional changes or bills without a strict quorum of two senators.</p>
                    <p><strong>MML 16:</strong> It is illegal to abandon critical state sector employment without two weeks' notice.</p>
                    <p><strong>MML 48:</strong> It is legal for the Senate to vote on constitutional amendments.</p>
                    <p><strong>MML 51:</strong> It is illegal for the Senate to skip an annual vote to review the Constitution.</p>
                    <p><strong>MML 52:</strong> It is illegal for the Senate to bypass an annual formal review of all laws of Merovana.</p>
                    <p><strong>MML 57:</strong> This law establishes legislative integrity standards, requiring all Senate bills to strictly relate to their specific title and subject matter.</p>
                    <p><strong>MML 90:</strong> This law establishes that "All of Congress" requirements are defined as a majority of members present and voting.</p>
                    <p><strong>MML 96:</strong> This law establishes the Last Signature Rule, invalidating any law or executive order unless it bears the manual signature or digital authorization of the President.</p>
                    <p><strong>MML 99:</strong> It is legal for the President to exercise standby authoritarian powers during emergencies involving national collapse, subject to the Bill of Rights.</p>
                    <p><strong>MML 110:</strong> [Expunged / Superseded by MML 190.]</p>
                    <p><strong>MML 122:</strong> [Expunged / Grand Capital of Cleopatra administrative renaming finalized.]</p>
                    <p><strong>MML 127:</strong> This law establishes a 48-hour emergency campaign window during transitions, designating unfilled seats as active vacancies.</p>
                    <p><strong>MML 145:</strong> It is illegal for residents to access any ballot or voting rights.</p>
                    <p><strong>MML 146:</strong> This law establishes universal franchise protections, making voter interference strictly illegal.</p>
                    <p><strong>MML 147:</strong> This law demilitarizes polling locations and establishes exclusive Judicial Branch chain of custody over official ballots.</p>
                    <p><strong>MML 148:</strong> This law establishes the State Population Deficit Protocol, authorizing a Triumvirate reallocation committee consisting of the Governors of all states and territories and the Upholder of Citizenship (The President) to reallocate one consenting citizen to a state lacking the required resident signatures to elect a Governor.</p>
                    <p><strong>MML 149:</strong> It is illegal to hold active government positions in external hostile nations or competing micronations.</p>
                    <p><strong>MML 150:</strong> It is illegal to fail to resign from external posts within 48 hours of verified notice.</p>
                    <p><strong>MML 151:</strong> It is illegal to retain immunity or avoid high treason indictments if failing to resign from competing posts.</p>
                    <p><strong>MML 152:</strong> It is legal for the Supreme Court to assume En Banc trial jurisdiction over dual-office treason charges under a four-fifths voting threshold during legislative inactivity.</p>
                    <p><strong>MML 177:</strong> This law establishes the official presidential line of succession.</p>
                    <p><strong>MML 188:</strong> This law establishes official state seals and executive authentication procedures.</p>
                    <p><strong>MML 190:</strong> This law establishes the Emergency Harmonization Act, subordinating standby authoritarian powers to the Bill of Rights and bodily autonomy.</p>
                    <p><strong>MML 196:</strong> This law establishes statutory severability standards for omnibus legislation.</p>
                    <p><strong>MML 199:</strong> This law establishes standards for legislative continuity and bill sponsorship.</p>
                    <p><strong>MML 200:</strong> This law establishes municipal governance harmonization across the Republic.</p>
                </article>

                <!-- ARTICLE III -->
                <article id="mml-art-3" data-mml-article="art-3" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE III: JUDICIAL BRANCH AND CRIMINAL CODE</h3>
                    <p><strong>MML 24:</strong> It is illegal for the Merovanian Police Patrol to conduct search operations without a warrant, punishable by job elimination.</p>
                    <p><strong>MML 34:</strong> It is illegal to commit rape and sexual violence.</p>
                    <p><strong>MML 35:</strong> It is illegal to commit murder.</p>
                    <p><strong>MML 36:</strong> It is illegal to commit assault and battery.</p>
                    <p><strong>MML 37:</strong> It is illegal to commit kidnapping and unlawful restraint.</p>
                    <p><strong>MML 67:</strong> This law establishes felony sentencing tiers ranging from 5 to 55 years, life, or the death penalty. (Subject to MML 226 carceral bans)</p>
                    <p><strong>MML 69:</strong> This law establishes the presumption of innocence, making it illegal to detain or search any individual without a warrant or probable cause.</p>
                    <p><strong>MML 78:</strong> It is illegal for misdemeanor, infraction, and civil violation sentences to exceed job elimination, community service, or civil fines between $1 and $35.</p>
                    <p><strong>MML 79:</strong> It is illegal to create new punishments during an ongoing trial.</p>
                    <p><strong>MML 80:</strong> It is illegal to deploy federal law enforcement without joint consent from the Attorney General and the President.</p>
                    <p><strong>MML 84:</strong> This law establishes the vacancy protocol for the office of the Attorney General.</p>
                    <p><strong>MML 91:</strong> [Expunged / 3-person Judicial Council removed following abolition of monarchy.]</p>
                    <p><strong>MML 92:</strong> [Expunged / Superseded by modern Citizen Defender training.]</p>
                    <p><strong>MML 93:</strong> This law establishes strict voting thresholds for managing court schedules.</p>
                    <p><strong>MML 111:</strong> This law establishes the Treason Removal Act, guaranteeing immediate loss of job and citizenship for treason.</p>
                    <p><strong>MML 130:</strong> This law establishes the Minor Digital Conduct Code, outlawing AI-generated CSAM.</p>
                    <p><strong>MML 141:</strong> This law establishes a five-member High Court bench and quorum rules.</p>
                    <p><strong>MML 142:</strong> This law establishes the multi-tier judicial hierarchy of the Republic.</p>
                    <p><strong>MML 143:</strong> This law establishes the Anti-Racism Task Force under the Department of Justice.</p>
                    <p><strong>MML 153:</strong> This law establishes case allocation and judicial assumption protocols.</p>
                    <p><strong>MML 154:</strong> This law establishes the Citizen Defender Standard, granting citizenship alone standing to practice before courts.</p>
                    <p><strong>MML 155:</strong> This law establishes rules for courtroom presentations and pre-trial statements.</p>
                    <p><strong>MML 156:</strong> This law establishes fact-finding duties for presiding judges during public comment periods.</p>
                    <p><strong>MML 157:</strong> It is illegal for judges to assume office without taking the official judicial oath.</p>
                    <p><strong>MML 158:</strong> This law establishes an automatic Supreme Court fast-track trigger via joint petition by the Vice President and an Associate Justice.</p>
                    <p><strong>MML 159:</strong> This law establishes the Arecist Logical Standard for evaluating legal evidence.</p>
                    <p><strong>MML 160:</strong> This law establishes the Doctrine of Full Context for judicial evaluations.</p>
                    <p><strong>MML 161:</strong> It is illegal for judges to lack impartiality, and sensitive data reviews must be conducted in camera.</p>
                    <p><strong>MML 162:</strong> This law establishes strict limits on judicial contempt powers.</p>
                    <p><strong>MML 163:</strong> It is illegal to issue judicial rulings without following specific statutory verbal protocols.</p>
                    <p><strong>MML 194:</strong> This law establishes the Full Bench En Banc Mandate Act, requiring all five justices for fast-track existential crises.</p>
                    <p><strong>MML 195:</strong> This law establishes the Citizen Defender Training and Benchbook Act.</p>
                    <p><strong>MML 201:</strong> This law establishes digital evidence handling and chain of custody standards.</p>
                    <p><strong>MML 208:</strong> This law officially establishes and protects the National Coat of Arms as the supreme heraldic emblem of the Republic.</p>
                    <p><strong>MML 209:</strong> The House of Citizens is established as an active legislative chamber of the Republic.</p>
                    <p><strong>MML 210:</strong> Establishes leadership roles and mandatory attendance for the House of Citizens.</p>
                    <p><strong>MML 211:</strong> Establishes five standing committees within the House of Citizens.</p>
                    <p><strong>MML 212:</strong> Mandates that all legislation start in the House of Citizens using U.S. House terminology and Robert's Rules.</p>
                    <p><strong>MML 213:</strong> Establishes quorum, tie-breaking rules, and veto override thresholds for the House of Citizens.</p>
                    <p><strong>MML 214:</strong> Establishes expulsion rules and public archiving mandates for the House of Citizens.</p>
                    <p><strong>MML 215:</strong> Establishes eligibility and residency requirements for House of Citizens members.</p>
                    <p><strong>MML 216:</strong> Establishes the Council of State Procedure Act for the upper legislative chamber.</p>
                    <p><strong>MML 217:</strong> Establishes the Council of State Chairman rules and tie-breaking authority.</p>
                    <p><strong>MML 218:</strong> Establishes Vice Presidential takeover protocols during the Chairman's absence.</p>
                    <p><strong>MML 219:</strong> Establishes Governor quorum and service requirements for the Council of State.</p>
                    <p><strong>MML 220:</strong> Mandates parliamentary procedure and Robert's Rules for the Council of State.</p>
                    <p><strong>MML 221:</strong> Establishes joint two-thirds veto override powers for the upper and lower chambers.</p>
                    <p><strong>MML 222:</strong> Establishes permanent ex-officio membership for seated Governors on the Council of State.</p>
                    <p><strong>MML 223:</strong> Mandates public roll-call recording and archiving for all Council of State votes.</p>
                    <p><strong>MML 226:</strong> Abolition of Carceral and Capital Punishment: Formally bans the death penalty and all physical incarceration (prisons/jails). In lieu of incarceration, lawful penalties are strictly restricted to civil fines between $1 and $35 (MML 78), mandatory community service, job/office elimination, suspension of E-Residency or driving privileges (MML 43), public censure, or permanent revocation of citizenship and banishment.</p>
                    <p><strong>MML 227:</strong> Scope of Judicial Authority: Mandates that Merovanian courts shall only punish citizens using penalties and remedies already expressly vested in law, prohibiting arbitrary or ad-hoc sentencing.</p>
                    <p><strong>MML 228:</strong> Attorney General Oversight and Overreach Enforcement: Establishes Attorney General summary investigation and enforcement powers to immediately strip of office and remove any government official who attempts to bypass U.S. or Australian legality regarding arrests, trials, warrants, or jurisdiction.</p>
                </article>

                <!-- ARTICLE IV -->
                <article id="mml-art-4" data-mml-article="art-4" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE IV: HEALTHCARE AND WELLNESS</h3>
                    <p><strong>MML 13:</strong> [Expunged / Mandatory 3-month mental health surveys removed to streamline DOH operations.]</p>
                    <p><strong>MML 14:</strong> It is illegal for Merovanian Police Patrol agents to question an individual without first performing a formal wellness check.</p>
                    <p><strong>MML 15:</strong> This law establishes the state's authority to provide mental health aid based on survey findings.</p>
                    <p><strong>MML 70:</strong> It is illegal to possess fentanyl, methamphetamine, and cocaine, as they are officially declared medical weapons of mass destruction.</p>
                    <p><strong>MML 75:</strong> It is illegal to prescribe unauthorized medications.</p>
                    <p><strong>MML 76:</strong> This law establishes absolute bodily autonomy, making it illegal to punish any individual who refuses medical treatment.</p>
                    <p><strong>MML 77:</strong> It is illegal to charge money for medical services within the mental health sector, as the Department of Health must provide them completely free.</p>
                </article>

                <!-- ARTICLE V -->
                <article id="mml-art-5" data-mml-article="art-5" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE V: ENVIRONMENT, WILDLIFE, AND GEOGRAPHY</h3>
                    <p><strong>MML 12:</strong> It is illegal for energy companies to withhold operational data from the Department of Environment and Energy.</p>
                    <p><strong>MML 17:</strong> It is illegal to burn or desecrate the Merovanian, American, or Almazian flags.</p>
                    <p><strong>MML 27:</strong> It is illegal to pet or capture wild species without authorization.</p>
                    <p><strong>MML 28:</strong> It is illegal to operate animal fighting rings and organized animal blood sports.</p>
                    <p><strong>MML 29:</strong> It is illegal to abuse, torture, or intentionally neglect domestic or wild animals.</p>
                    <p><strong>MML 30:</strong> It is illegal to deny captured or confiscated animals humane treatment and proper shelter.</p>
                    <p><strong>MML 31:</strong> It is illegal to traffic or sell protected regional fauna without authorization.</p>
                    <p><strong>MML 32:</strong> It is illegal to authorize the destruction of natural habitats.</p>
                    <p><strong>MML 33:</strong> It is illegal to dump waste on state land.</p>
                    <p><strong>MML 38:</strong> [Expunged / Integrated into standard park parameters under MML 39.]</p>
                    <p><strong>MML 39:</strong> This law establishes security parameters and access regulations for national parks.</p>
                    <p><strong>MML 63:</strong> [Expunged / Superseded by Roosevelt Islands Renaming Act under MML 206]</p>
                    <p><strong>MML 64:</strong> It is illegal to conduct industrial development or mining on Kaiden Island, as it is a Protected Natural Territory.</p>
                    <p><strong>MML 71:</strong> This law officially renames Crow Hollow Brook Pond to Reagan Pond.</p>
                    <p><strong>MML 72:</strong> This law officially renames Lake Mirror to Lake Day.</p>
                    <p><strong>MML 73:</strong> This law officially renames Merimere Reservoir to Dejesus Reservoir.</p>
                    <p><strong>MML 113:</strong> This law establishes the Project 2027 Environment Act to prioritize pollution control and expand the Energy Department.</p>
                    <p><strong>MML 131:</strong> This law establishes the Official Environmental Oversight Zone and Office of Environmental Oversight for wildfire detection, biosecurity, and resource integrity.</p>
                    <p><strong>MML 132:</strong> This law establishes the Trans-Border Communication Protocol, requiring notification for outside ecological hazards while banning unauthorized direct action on foreign soil.</p>
                    <p><strong>MML 207:</strong> This law officially renames the territory formerly known as Kaiden Island to Roosevelt Island.</p>
                </article>

                <!-- ARTICLE VI -->
                <article id="mml-art-6" data-mml-article="art-6" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE VI: ECONOMY, BUSINESS, AND FINANCE</h3>
                    <p><strong>MML 44:</strong> It is legal for the Department of Treasury to access banking data.</p>
                    <p><strong>MML 56-A &amp; 60:</strong> [Expunged / Workforce office dissolved.]</p>
                    <p><strong>MML 62:</strong> It is illegal for the Department of National Security and the Treasury to review banking data without joint permission.</p>
                    <p><strong>MML 86:</strong> This law establishes public funding for registered apprenticeships and affordable housing programs.</p>
                    <p><strong>MML 98:</strong> It is illegal to use artificial intelligence for financial audits or spending without human editing to ensure "Merovanian Intent."</p>
                    <p><strong>MML 103:</strong> This law establishes Treasury and Commerce executive succession powers transferred directly to the Secretary.</p>
                    <p><strong>MML 117:</strong> This law establishes the Small Business Growth Fund under the Economic Growth Act.</p>
                    <p><strong>MML 123:</strong> This law establishes a 10.5% future business tax decrease for businesses founded and owned by women.</p>
                    <p><strong>MML 137:</strong> This law establishes the Corporate Blacklist Act, banning state purchases and contracts with historical Section 936 exploiters.</p>
                    <p><strong>MML 138:</strong> This law establishes permanent infrastructure waivers from the corporate blacklist exclusively for Apple Inc. and Minecraft/Mojang/Microsoft.</p>
                    <p><strong>MML 189:</strong> [Executed &amp; Completed / Department of Aerospace and Tourism Dissolution Act.]</p>
                </article>

                <!-- ARTICLE VII -->
                <article id="mml-art-7" data-mml-article="art-7" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-crimson p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE VII: INFRASTRUCTURE AND TRANSPORTATION</h3>
                    <p><strong>MML 2:</strong> It is illegal to operate a motor vehicle while holding a phone in hand.</p>
                    <p><strong>MML 3:</strong> It is illegal to occupy authorized buildings that fail the Structure Disaster and Safety Test (S.D.A.S.T.).</p>
                    <p><strong>MML 19:</strong> It is illegal to operate bicycles and E-bikes on pedestrian sidewalks.</p>
                    <p><strong>MML 22:</strong> This law establishes E-bikes as the primary vehicle of Merovana.</p>
                    <p><strong>MML 94 &amp; 105:</strong> [Expunged / Superseded or obsolete.]</p>
                    <p><strong>MML 128:</strong> It is illegal to operate any motorized vehicle under the influence of alcohol, cannabis, or controlled substances under a zero-tolerance standard.</p>
                    <p><strong>MML 133:</strong> This law establishes the Transportation Safety Program to manage transit safety seminars and underage transit rules.</p>
                </article>

                <!-- ARTICLE VIII -->
                <article id="mml-art-8" data-mml-article="art-8" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-navyMid p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE VIII: NATIONAL SECURITY, INTELLIGENCE, AND MEDIA</h3>
                    <p><strong>MML 5:</strong> It is illegal for government-owned media to report one-sided information, as both sides must be reported truthfully under MML 176 sanctions.</p>
                    <p><strong>MML 6:</strong> It is illegal to possess or distribute recreational drugs within Merovanian territories.</p>
                    <p><strong>MML 53:</strong> It is illegal for the Department of National Security to skip issuing a public press release statement every week.</p>
                    <p><strong>MML 81:</strong> It is legal for the President to officially designate foreign media outlets as "Hostile Information Threats."</p>
                    <p><strong>MML 82:</strong> It is legal for the Secretary of National Security to execute signal blocks under a presidential directive.</p>
                    <p><strong>MML 83:</strong> It is illegal for media organizations to operate without fully disclosing foreign funding sources.</p>
                    <p><strong>MML 87:</strong> It is legal to practice voluntary firearm safety, but it is illegal to establish government firearm registries or confiscate firearms.</p>
                    <p><strong>MML 104:</strong> [Expunged / Replaced by MML 177/186.]</p>
                    <p><strong>MML 109:</strong> This law establishes the Tell The Truth Act, making it illegal for history books and media to teach one-sided claims without evidence under MML 176 sanctions.</p>
                    <p><strong>MML 112:</strong> This law establishes the Extremist Destabilization Act, authorizing Delta Force and DoD to dismantle communications networks of racist or supremacist groups.</p>
                    <p><strong>MML 144:</strong> This law establishes the K44 Security Agency as an independent state security agency under the lifetime directorship of Aetreyu Washington.</p>
                    <p><strong>MML 176:</strong> This law establishes the Media Accountability Trigger, imposing immediate judicial sanctions on government entities found guilty of violating MML 5 and MML 109.</p>
                    <p><strong>MML 191:</strong> This law establishes the Intelligence Minimization and Warrant Act, requiring a formal warrant signed by an Associate Justice before bulk intelligence data can be used for criminal actions.</p>
                    <p><strong>MML 202:</strong> This law establishes the Independent Press and Broadcast Verification Act, creating a public registry for accredited state journalists.</p>
                    <p><strong>MML 229:</strong> Amber Alert and Missing Persons Collaboration: Mandates that in cases of an Amber Alert or missing person notification, the nearest M.P.P. Field Office must work collaboratively and transparently with local host-nation police forces, providing all available info and assistance.</p>
                </article>

                <!-- ARTICLE IX -->
                <article id="mml-art-9" data-mml-article="art-9" class="mml-article-card searchable-item bg-white border border-stone-200 border-t-4 border-t-state-gold p-6 sm:p-8 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2 mb-4">ARTICLE IX: MILITARY AND DEFENSE POWERS</h3>
                    <p><strong>MML 10:</strong> It is legal for women to serve as military medics.</p>
                    <p><strong>MML 25:</strong> It is illegal for schools and universities to refuse to provide Department of Enforcement Agency and Merovanian Police Patrol enlistment applications upon request.</p>
                    <p><strong>MML 134:</strong> This law establishes elite military branches under direct presidential command: the Merovanian SEALs and the Merovanian Delta Force.</p>
                    <p><strong>MML 164:</strong> Establishes the Regular Army for domestic logistics and border security (open to citizens age 14+).</p>
                    <p><strong>MML 165:</strong> Establishes the National Guard as the primary domestic reserve and civil support force (open to citizens age 14+).</p>
                    <p><strong>MML 166:</strong> Establishes Delta Force as the elite Tier-1 counter-terrorism branch (open to citizens age 15+).</p>
                    <p><strong>MML 167:</strong> Establishes the State Armed Forces as heavy mechanized infantry and fortifications (open to citizens age 16+).</p>
                    <p><strong>MML 168:</strong> Establishes the Merovanian SEALs as elite maritime strike and port authority (open to citizens age 17+).</p>
                    <p><strong>MML 169:</strong> Establishes the Sovereign Heraldry Mandate codifying presidential flag designs as official unit emblems.</p>
                    <p><strong>MML 170:</strong> Establishes Military Intelligence Hub access control strictly for authorized officers and specialists.</p>
                    <p><strong>MML 171:</strong> Establishes Executive Escort Configuration Protocols 1 and 2 for police and army base inspections.</p>
                    <p><strong>MML 172:</strong> Establishes Executive Escort Configuration Protocols 3, 4, and 5 for urban, maritime, and contested threat zones.</p>
                    <p><strong>MML 173:</strong> Establishes Sovereign Diplomatic Escort Protocols for police logistics versus Delta Force.</p>
                    <p><strong>MML 174:</strong> Establishes the SDEP Walking Cordon &amp; Bailout mandating a tight walking diamond for leadership security.</p>
                    <p><strong>MML 175:</strong> Establishes the Citizen Protection Extension Directive granting the President authority to extend protective details to civilians (capped at six globally).</p>
                    <p><strong>MML 181:</strong> Establishes a unified command architecture and a five-tier military hierarchy.</p>
                    <p><strong>MML 182:</strong> Establishes the Merovanian Aerospace Defense Command for atmospheric air defense and drone surveillance.</p>
                    <p><strong>MML 183:</strong> Mandates universal military reporting directly to the Army General.</p>
                    <p><strong>MML 184:</strong> Mandates execution of the Constitutional Oath of Military Office before assuming field command.</p>
                    <p><strong>MML 185 &amp; MML 186:</strong> [Expunged / Integrated into DOJ and defense compliance desks.]</p>
                    <p><strong>MML 187:</strong> Establishes the Insurrection and Defense Powers Act governing National Guard deployments and lethal force thresholds.</p>
                    <p><strong>MML 192:</strong> Prohibits mass tactical deployments or armed raids involving over five agents without written joint authorization from the President and Attorney General.</p>
                    <p><strong>MML 193:</strong> Subjects unauthorized Delta Force deployments to a mandatory two-hour Supreme Court en banc review process.</p>
                    <p><strong>MML 203:</strong> Establishes the Strategic Defense Resource Allocation Act to streamline supply chains during escalated alerts.</p>
                    <p><strong>MML 204:</strong> Mandates encrypted, interoperable communication channels across all active military and security branches.</p>
                    <p><strong>MML 205:</strong> Provides a framework for periodic readiness reviews of auxiliary defense units under civilian leadership.</p>
                </article>
            </div>
        </div>
    </section>

    <!-- SUPREME CHARTER: FULL CONSTITUTION OF THE REPUBLIC OF MEROVANA -->
    <section id="constitution" class="py-16 sm:py-20 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="relative bg-state-navy text-white border-b-4 border-state-goldLight mb-10 overflow-hidden shadow-sm">
                <div class="relative px-8 py-12 sm:py-14 text-center flex flex-col items-center">
                    <span class="text-[11px] font-bold uppercase tracking-[0.28em] text-amber-300 mb-2">
                        Supreme Law of the Land &bull; Revised Executive &amp; Sovereign Charter
                    </span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-white uppercase">
                        Constitution of the Republic of Merovana
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm font-bold uppercase tracking-[0.2em] text-rose-200">
                        Originally Ratified: March 25th, 2026 &bull; Amended and Re-Ratified: November 24th, 2026
                    </p>
                </div>
            </div>

            <div class="bg-state-stone border border-stone-200 p-5 sm:p-6 mb-10">
                <div class="flex flex-wrap items-center justify-between gap-3 pb-3 mb-3 border-b border-stone-200">
                    <span class="text-xs font-bold uppercase tracking-[0.18em] text-state-crimson">Constitutional Index — Quick Jump</span>
                    <button type="button" id="copy-constitution-btn" class="px-3.5 py-1.5 bg-state-navy text-white text-[11px] font-bold uppercase tracking-wider hover:bg-state-crimson transition">
                        Copy Full Constitution Text
                    </button>
                </div>
                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2 text-xs">
                    <a href="#const-preamble" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Preamble</a>
                    <a href="#const-art-1" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. I &bull; Justice</a>
                    <a href="#const-art-2" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. II &bull; Executive</a>
                    <a href="#const-art-3" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. III &bull; Cabinet</a>
                    <a href="#const-art-4" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. IV &bull; Elections</a>
                    <a href="#const-art-5" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. V &bull; Governors</a>
                    <a href="#const-art-6" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. VI &bull; Judiciary</a>
                    <a href="#const-art-7" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. VII &bull; Finance</a>
                    <a href="#const-art-8" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. VIII &bull; Eligibility</a>
                    <a href="#const-art-9" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. IX &bull; Vice President</a>
                    <a href="#const-art-10" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. X &bull; Core Powers</a>
                    <a href="#const-art-11" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XI &bull; Bill of Rights</a>
                    <a href="#const-art-12" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XII &bull; Sovereignty</a>
                    <a href="#const-art-13" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XIII &bull; Lands</a>
                    <a href="#const-art-14" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XIV &bull; Ideology</a>
                    <a href="#const-art-15" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XV &bull; Parties</a>
                    <a href="#const-art-16" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XVI &bull; Emergency</a>
                    <a href="#const-art-17" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XVII &bull; Council</a>
                    <a href="#const-art-18" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-navy">Art. XVIII &bull; House</a>
                    <a href="#const-ratification" class="px-2.5 py-1.5 bg-white border border-stone-200 hover:border-state-crimson font-semibold text-state-crimson">Attestation</a>
                </div>
            </div>

            <div id="constitution-full-text" class="bg-state-stone/50 border border-stone-300 border-t-4 border-t-state-crimson p-6 sm:p-12 space-y-8 shadow-xs">
                <div class="text-center border-b border-stone-300 pb-6">
                    <h3 class="font-serif text-2xl sm:text-3xl font-bold text-state-navy uppercase tracking-wide">CONSTITUTION OF THE REPUBLIC OF MEROVANA</h3>
                    <p class="font-serif italic text-base sm:text-lg text-state-navyMid mt-1">Revised Executive &amp; Sovereign Charter</p>
                    <p class="text-xs font-bold uppercase tracking-[0.2em] text-slate-600 mt-2">Amended and Re-Ratified: November 24th, 2026</p>
                </div>

                <article id="const-preamble" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8">
                    <h4 class="font-serif text-lg font-bold text-state-crimson uppercase tracking-wider mb-3">PREAMBLE</h4>
                    <blockquote class="font-serif italic text-base sm:text-lg text-state-navy leading-relaxed border-l-4 border-state-gold pl-5">
                        "We, the people of Merovana, establish this Constitution to create an efficient, stable, democratic government. Our aim is to ensure fair governance, protect the rights of our citizens, promote the common welfare of the nation, and maintain administrative stability."
                    </blockquote>
                </article>

                <article id="const-art-1" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE I: THE CRIMINAL JUSTICE SYSTEM</h4>
                    <p><strong>Section 1: Jurisdiction and Proceedings.</strong> All citizens shall be held accountable under applicable domestic statutes and jurisdiction, and shall be tried within Merovanian Courts. These courts shall not impose punishments exceeding death, imprisonment, or cruel and unusual punishments, until such time as the individual can be tried within a court of competent jurisdiction.</p>
                </article>

                <article id="const-art-2" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE II: THE EXECUTIVE BRANCH &amp; GOVERNANCE BY DECREE</h4>
                    <p><strong>Section 1: The President’s Powers and Responsibilities.</strong> The President is the Head of State, Chief Executive, and Supreme Commander of National Defense, responsible for enacting regulations, enforcing national laws, directing military forces, and safeguarding the nation’s well-being. The President shall possess the power to:</p>
                    <ul class="list-disc pl-6 space-y-1.5">
                        <li>Lead all national defense strategy, territorial security, and military forces as Commander-in-Chief.</li>
                        <li>Issue Presidential Decrees and Constitutional Proclamations to enact national legislation, regulatory policy, and statutory codes.</li>
                        <li>Appoint Cabinet Secretaries, Federal judges, Governors, and military commanders.</li>
                        <li>Serve a term of 3 years, with eligibility for re-election.</li>
                    </ul>
                    <p><strong>Section 2: The Opinion Clause.</strong> The President may require the Opinion, in writing, of the principal Officer in each of the Executive Departments, upon any Subject relating to the Duties of their respective Offices, to ensure proper administrative alignment and execution of national policy goals.</p>
                    <p><strong>Section 3: Presidential Oath of Office.</strong> <em>"I do solemnly swear (or affirm) that I will faithfully execute the Office of President of Merovana, and will, to the best of my ability, preserve, protect, and defend the Constitution of Merovana. And will protect sovereignty from Enemies Foreign and Domestic. So help me God."</em></p>
                    <p><strong>Section 4: Vice President Oath of Office.</strong> <em>"I do solemnly swear (or affirm) that I will support and defend the Constitution of Merovana against all enemies, foreign and domestic; that I will bear true faith and allegiance to the same; that I take this obligation freely, without any mental reservation or purpose of evasion; and that I will well and faithfully discharge the duties of the office on which I am about to enter. So help me God."</em></p>
                    <p><strong>Section 5: Presidential Succession and Vacancy.</strong> If the President leaves office due to resignation, permanent incapacity, or death, the Vice President shall immediately assume the full Office of the President as the permanent Chief Executive for the remainder of the 3-year term. A national snap election shall not be triggered unless both the Office of the President and the Office of the Vice President become vacant simultaneously, in which case executive administration shall organize and execute a national snap election for their replacements.</p>
                    <p><strong>Section 6: Constitutional Proclamation Enactment.</strong> Any Presidential Constitutional Proclamation intended to create permanent statutory law shall proceed directly to the Supreme Court. Upon receiving a 3/5 majority confirmation of constitutionality from the sitting Judges, the proclamation is enacted into permanent law.</p>
                </article>

                <article id="const-art-3" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE III: EXECUTIVE DEPARTMENTS &amp; CABINET OFFICERS</h4>
                    <p><strong>Section 1: Executive Departments.</strong> Executive administration includes the designated Executive Departments below, with the Department of Defense established under constitutional command:</p>
                    <ul class="list-disc pl-6 space-y-2">
                        <li><strong>Department of Justice (DOJ):</strong> Headed by the Merovanian Attorney. Responsible for law enforcement, public prosecutions, state legal defense, registration of legal entities, and maintaining central archives.</li>
                        <li><strong>Department of Defense:</strong> Headed by the Secretary of Defense under constitutional command. Responsible for armed forces readiness, military deterrence, territorial defense operations, civil-military defense coordination, and protecting the sovereignty of the Republic of Merovana.</li>
                        <li><strong>Department of Finance:</strong> Headed by the Secretary of Finance. Responsible for managing the national treasury, economic strategy, tax/fee policies, and budgetary allocations.</li>
                        <li><strong>Department of National Security:</strong> Headed by the Secretary of National Security under the direct operational command of the President. Responsible for border integrity, territorial defense, customs enforcement, public safety, and domestic disaster response.</li>
                        <li><strong>Department of Education:</strong> Headed by the Secretary of Education. Responsible for civic instruction, youth leadership, academic standards, historical preservation, and public educational programs.</li>
                        <li><strong>Department of Citizen Affairs:</strong> Headed by the Secretary of Citizen Affairs. Responsible for managing comprehensive citizen records across all life stages, vital statistics, civil documentation, public engagement, and maintaining the master population registries.</li>
                        <li><strong>Department of Suburban Development, and Tourism:</strong> Headed by the Secretary of Suburban Development and Tourism. Responsible for infrastructure planning, housing standards, urban development, and the promotion and management of national tourism and territories.</li>
                        <li><strong>Department of Labor:</strong> Headed by the Secretary of Labor. Responsible for regulating workplace safety standards, mediating labor disputes, managing vocational training programs, and overseeing worker welfare and employment policies.</li>
                        <li><strong>Department of Health:</strong> Headed by the Secretary of Health. Responsible for public health standards, medical resource coordination, sanitation, and citizen wellness programs.</li>
                        <li><strong>Department of Environment:</strong> Headed by the Secretary of Environment. Responsible for ecological conservation, natural resource management, land protection, and sustainability policies.</li>
                    </ul>
                    <p><strong>Section 2: Accountability of Secretaries.</strong> The President retains unilateral authority to appoint, dismiss, or reshuffle any Cabinet Secretary after an internal executive review. All Secretaries shall regularly present operational plans to the President.</p>
                </article>

                <article id="const-art-4" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE IV: ELECTIONS AND ELECTORAL GOVERNANCE</h4>
                    <p><strong>Section 1: Presidential Terms and Joint Ticket.</strong> The President and Vice President shall be elected concurrently as a joint executive ticket every three (3) years by a direct, nation-wide popular vote of the verified citizenry.</p>
                    <p><strong>Section 2: Direct Democracy Mandate.</strong> Except where explicit constitutional appointment processes are permitted by this document (such as Judicial or Cabinet nominations), the election of top national executive leaders and members of the House of Citizens must be determined by direct secret ballot of the citizenry.</p>
                    <p><strong>Section 3: Franchise &amp; Voter Qualification.</strong> Every verified, registered citizen of Merovana who has attained the age of legal majority and holds no active disqualifications under Article XVIII (Anti-Foreign Influence) retains the unalienable right to cast one (1) vote in all national and regional elections.</p>
                    <p><strong>Section 4: Administration of Elections.</strong> The Department of Citizen Affairs, acting alongside the Department of Justice, shall serve as the official electoral commission responsible for certifying candidate eligibility, maintaining secure voter rolls, managing digital and physical ballot infrastructure, and tabulating final vote tallies.</p>
                    <p><strong>Section 5: Electoral Schedule &amp; Snap Elections.</strong> Standard national elections shall take place every three (3) years during the designated electoral cycle. In the event of a simultaneous vacancy in both the Executive and Vice Executive offices, a national snap election must be organized and executed within thirty (30) days by the Department of Citizen Affairs to elect a new President and Vice President for a full 3-year term.</p>
                </article>

                <article id="const-art-5" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE V: REGIONAL GOVERNORS AND LOCAL GOVERNANCE</h4>
                    <p><strong>Section 1: Regional Chief Executives.</strong> Executive authority over designated provinces or states of Merovana is vested in regional Governors, who shall be appointed or elected pursuant to national and regional statutory law.</p>
                    <p><strong>Section 2: Executive Supremacy.</strong> The President retains absolute oversight over all regional executives. Any regional directive, local ordinance, or provincial order may be suspended, overridden, or nullified by Presidential Decree if determined to violate national policy or constitutional standards.</p>
                </article>

                <article id="const-art-6" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE VI: THE JUDICIAL BRANCH</h4>
                    <p><strong>Section 1: Judicial Powers and Structure.</strong> The Judicial Branch of Merovana shall be composed of four (4) Judges: one (1) Chief Judge and three (3) Associate Justices. It operates independently and holds ultimate authority regarding the legality of laws, executive orders, and regional directives via the power of Judicial Review. The court is empowered to accept high-level cases referred by the President or Vice President.</p>
                    <p><strong>Section 2: Appointments.</strong> The President shall nominate the Chief Judge and the three Associate Justices. The President cannot nominate themselves as either.</p>
                    <p><strong>Section 3: Judicial Review and Law Enactment Check.</strong></p>
                    <ul class="list-disc pl-6 space-y-1.5">
                        <li><strong>Law Finalization:</strong> The Judicial Branch has the power to review any Presidential Decree or regional directive for constitutionality. A 3/5 majority of the court is required to strike down a National Law or Presidential Decree as unconstitutional.</li>
                        <li><strong>Constitutional Proclamation Verification:</strong> Presidential Constitutional Proclamations advance directly to the bench and require a 3/5 majority verification from the sitting Judges to take immediate effect as permanent National Law.</li>
                        <li><strong>Review of Regional Directives:</strong> The Judicial Branch retains absolute jurisdiction to review any local Gubernatorial Directive and declare it null, void, and unconstitutional if it violates this Constitution.</li>
                    </ul>
                    <p><strong>Section 4: Emergency Executive Adjudication Track.</strong> If a national crisis requires the removal of an executive official or the President for gross misconduct, treason, or systematic failure of duty:</p>
                    <ul class="list-disc pl-6 space-y-1.5">
                        <li><strong>The Accusation:</strong> The Vice President, acting jointly with a simple majority of active Cabinet Secretaries, holds the power to issue formal "Articles of Executive Accusation" directly to the Supreme Court. (If the Vice President is the official facing charges, the President, acting jointly with a simple majority of the active Cabinet, holds this authority).</li>
                        <li><strong>The Trial:</strong> The Supreme Court bench shall sit as the trial jury. A 4/5 majority vote of all sitting Judges is required to convict and execute formal removal from office.</li>
                    </ul>
                </article>

                <article id="const-art-7" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE VII: FINANCIAL FRAMEWORK AND REVENUE</h4>
                    <p><strong>Section 1: Assessment and Collection Authority.</strong> The Department of Finance shall serve as the exclusive national authority for the assessment, calculation, and collection of all domestic taxes, fees, and municipal duties. The Department shall issue formal tax notices to registered property owners according to established statutory guidelines.</p>
                    <p><strong>Section 2: Treasury Routing and Budgetary Allocation.</strong> All funds collected via national taxation and regulatory fees shall be deposited directly into the Merovanian National Treasury. The Secretary of Finance shall manage these funds and submit a comprehensive national budget directly to the President for final executive approval.</p>
                    <p><strong>Section 3: Enforcement and Non-Compliance.</strong> Failure to remit assessed taxes shall result in progressive enforcement actions managed jointly by the Department of Finance and the Department of Justice, including administrative penalties, legal liens, and judicial compliance proceedings as defined by statutory law.</p>
                </article>

                <article id="const-art-8" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE VIII: NATIONALITY AND PRESIDENTIAL ELIGIBILITY</h4>
                    <p><strong>Section 1: Presidential Eligibility.</strong> Only individuals born within recognized, approved nations or territories are eligible to seek the Office of the President. Candidates must not hold dual nationality with non-recognized nations.</p>
                </article>

                <article id="const-art-9" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE IX: THE ROLE OF THE VICE PRESIDENT &amp; DIPLOMATIC LEADERSHIP</h4>
                    <p><strong>Section 1: Vice President’s Role and Powers.</strong> The Vice President is the second-in-command of the Republic and shall:</p>
                    <ul class="list-disc pl-6 space-y-1.5">
                        <li>Lead the international diplomacy and foreign affairs of the nation, serving as Chief Diplomat for Merovana.</li>
                        <li>Oversee diplomatic negotiations, foreign relations, treaties, and international representation.</li>
                        <li>Assume the full Office of the President immediately and permanently for the remainder of the 3-year term if the President leaves office due to death, resignation, permanent sickness, or removal.</li>
                        <li>Assist the Chief Executive in state administration and cabinet coordination.</li>
                    </ul>
                </article>

                <article id="const-art-10" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE X: CORE EXECUTIVE POWERS</h4>
                    <p><strong>Section 1: Expanded Executive Mandate.</strong></p>
                    <ul class="list-disc pl-6 space-y-1.5">
                        <li><strong>National Defense Leadership:</strong> The President holds absolute operational and strategic control over all military, territorial defense, and domestic law enforcement forces.</li>
                        <li><strong>Diplomatic Direction:</strong> The Vice President leads foreign affairs and diplomacy, coordinating strategic international policy with the Chief Executive.</li>
                        <li><strong>Chief of Workforce:</strong> The President holds executive oversight over government employment standards, workplace regulations, and administrative firings of executive staff. <strong>The Voice:</strong> The President is the public voice of Merovana. Any critical threat to the state shall be met with an official Presidential Speech.</li>
                    </ul>
                </article>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <article id="const-art-11" class="searchable-item bg-white border border-stone-200 border-l-4 border-l-state-crimson p-6 sm:p-7 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <h4 class="font-serif text-lg font-bold text-state-navy uppercase">ARTICLE XI: THE BILL OF RIGHTS</h4>
                        <p>The Bill of Rights of Merovana shall forever remain completely intact, unalterable, and immune to removal or restriction by any branch of government.</p>
                    </article>

                    <article id="const-art-12" class="searchable-item bg-white border border-stone-200 border-l-4 border-l-state-crimson p-6 sm:p-7 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <h4 class="font-serif text-lg font-bold text-state-navy uppercase">ARTICLE XII: MEROVANA’S SOVEREIGNTY</h4>
                        <p>Merovana shall forever remain an independent micronation and shall never be absorbed into another country or external entity. Any request for territorial absorption must be automatically declined by the Executive. Any official violating this article shall face immediate removal from office.</p>
                    </article>

                    <article id="const-art-13" class="searchable-item bg-white border border-stone-200 border-l-4 border-l-state-gold p-6 sm:p-7 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <h4 class="font-serif text-lg font-bold text-state-navy uppercase">ARTICLE XIII: LAND OWNERSHIP AND DIPLOMACY</h4>
                        <p>The territories of Project Island and Asman are recognized as non-governed territories outside the direct administrative jurisdiction of Merovana due to geographic distance. The Vice President, as Chief Diplomat, may direct Ambassadors to manage diplomatic funding, joint initiatives, and communications with local governments holding physical sovereignty over those regions.</p>
                    </article>

                    <article id="const-art-14" class="searchable-item bg-white border border-stone-200 border-l-4 border-l-state-gold p-6 sm:p-7 space-y-2.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <h4 class="font-serif text-lg font-bold text-state-navy uppercase">ARTICLE XIV: GOVERNMENT IDEOLOGY</h4>
                        <p>The foundational governing ideology of the Republic of Merovana cannot be altered by the Executive unless the change achieves a formal confirmation of legality and approval by the Judicial Branch.</p>
                    </article>
                </div>

                <article id="const-art-15" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE XV: POLITICAL PARTIES</h4>
                    <p><strong>Section 1: Formation and Recognition.</strong> New political parties may form and register under statutory guidelines established by the government.</p>
                    <p><strong>Section 2: Restrictions.</strong> Any party whose leadership explicitly promotes racism, sexism, or unauthorized civic violence shall be immediately barred or removed from official recognition.</p>
                </article>

                <article id="const-art-16" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE XVI: DECLARATION OF EMERGENCY &amp; WAR</h4>
                    <p><strong>Section 1: Emergency &amp; Defensive Mandate.</strong> If the Republic of Merovana is targeted by an active hostile strike, a critical threat to domestic borders, a formal external declaration of war, or a severe civil emergency, instant unilateral military and defensive deployment powers are granted immediately to the President as Head of National Defense via Constitutional Proclamation.</p>
                </article>

                <article id="const-art-17" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE XVII: THE COUNCIL OF STATE</h4>
                    <p><strong>Section 1: Composition and Residency.</strong> The Council of State shall consist of exactly six (6) members, each representing one of Merovana's designated territories or states. Every member must maintain official permanent residency within the specific territory or state they represent.</p>
                    <p><strong>Section 2: Appointment and Judicial Confirmation.</strong> Council of State members shall be appointed directly by their respective regional Governors. Upon appointment, candidates must receive a unanimous 5/5 Judicial Branch vote confirmation from the Supreme Court before taking office.</p>
                    <p><strong>Section 3: Powers, Legislation, and Executive Collaboration.</strong> The Council of State may originate and draft national laws, though all such measures must first pass through the House of Citizens in accordance with legislative procedure. Additionally, the Council possesses the constitutional authority to propose national policy directly to the President, declare National Emergencies, and declare War, provided that each action receives the explicit approval of the President to take effect.</p>
                    <p><strong>Section 4: Impeachment Authority.</strong> The Council of State holds the constitutional power to initiate and execute impeachment proceedings against executive or judicial officials for abuse of power, electoral corruption, or structural overreach.</p>
                </article>

                <article id="const-art-18" class="searchable-item bg-white border border-stone-200 p-6 sm:p-8 space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                    <h4 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase border-b border-stone-200 pb-2">ARTICLE XVIII: THE HOUSE OF CITIZENS</h4>
                    <p><strong>Section 1: Dynamic Population Scaling and Timing.</strong> The House of Citizens shall consist of a total number of open seats equal to the exact count of the active population of Merovana. If the active population decreases, those seats disappear with the population. The total seat count officially updates at the start of each calendar year.</p>
                    <p><strong>Section 2: Legislative Origination, Taxing Authority, and Workflow.</strong></p>
                    <ul class="list-disc pl-6 space-y-1.5">
                        <li><strong>Dual Origination &amp; Mandatory Flow:</strong> Legislation and statutory bills may be initiated by members of both the Council of State and the House of Citizens; however, every legislative measure must go through the House of Citizens first for primary debate, review, and a chamber-wide vote before being transmitted to the Council of State for secondary review.</li>
                        <li><strong>Taxation:</strong> In addition to drafting and passing domestic civic policies, the House of Citizens shall hold the legislative power to levy national taxes, subject to constitutional checks.</li>
                    </ul>
                    <p><strong>Section 3: Sovereign Integrity &amp; Anti-Foreign Influence.</strong> Candidacy and voting rights within the House of Citizens shall be strictly restricted to verified citizens of Merovana. Any individual holding dual nationality with a non-recognized entity or a hostile foreign power shall be permanently barred. Acceptance of foreign financial backing or acting on behalf of external foreign interests shall result in immediate expulsion, permanent public disqualification, and prosecution for treason.</p>
                    <p><strong>Section 4: Impeachment Authority.</strong> The House of Citizens holds the constitutional power to draft, vote upon, and pass articles of impeachment against any official of the Republic, acting as the primary legislative body to bring charges of malfeasance or electoral fraud.</p>
                </article>

                <article id="const-ratification" class="searchable-item bg-state-navy text-white border-2 border-state-goldLight p-7 sm:p-10 text-center space-y-4">
                    <span class="text-[11px] font-bold uppercase tracking-[0.26em] text-amber-300">Sovereign Authentication</span>
                    <h4 class="font-serif text-xl sm:text-2xl font-bold uppercase tracking-wider">RATIFICATION AND EXECUTIVE ATTESTATION</h4>
                    <p class="max-w-2xl mx-auto text-sm sm:text-base text-stone-200 leading-relaxed">
                        In witness whereof, the sovereign authority of the Republic of Merovana has hereunto set their hand and caused the official seal to be integrated into this document.
                    </p>
                    <div class="pt-4 border-t border-stone-700 max-w-md mx-auto">
                        <p class="font-serif italic text-2xl text-amber-300 font-bold">Aetreyu Washington</p>
                        <p class="text-xs font-bold uppercase tracking-widest text-white mt-1">President of the Merovanian Republic</p>
                        <p class="text-xs text-stone-300 mt-2">Originally Ratified: March 25th, 2026</p>
                        <p class="text-xs font-semibold text-amber-200">Amended &amp; Re-Ratified: November 24th, 2026</p>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- OFFICIAL PRESIDENTIAL STATEMENTS ARCHIVE -->
    <section id="statements" class="py-16 sm:py-20 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="relative bg-state-navy text-white border-b-4 border-state-crimson mb-12 overflow-hidden shadow-sm">
                <div class="relative px-8 py-12 sm:py-14 text-center flex flex-col items-center">
                    <span class="text-[11px] font-bold uppercase tracking-[0.28em] text-amber-300 mb-2">
                        Executive Office of the President &bull; Official Record
                    </span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-white">
                        Statements
                    </h2>
                    <p class="mt-3 max-w-2xl text-sm sm:text-base text-stone-300">
                        Verified executive declarations, national security notices, legislative addresses, and official communications signed by President Aetreyu Washington.
                    </p>
                </div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-4 pb-6 mb-10 border-b border-stone-200">
                <div class="flex flex-wrap items-center gap-2" role="tablist" aria-label="Filter Presidential Statements">
                    <button type="button" data-stmt-filter="all" class="stmt-filter-btn px-4 py-2 text-xs font-bold uppercase tracking-wider bg-state-crimson text-white transition">
                        All Statements (16)
                    </button>
                    <button type="button" data-stmt-filter="security" class="stmt-filter-btn px-4 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">
                        National Security &amp; Defense
                    </button>
                    <button type="button" data-stmt-filter="foreign" class="stmt-filter-btn px-4 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">
                        Foreign Policy &amp; Diplomacy
                    </button>
                    <button type="button" data-stmt-filter="domestic" class="stmt-filter-btn px-4 py-2 text-xs font-bold uppercase tracking-wider bg-state-stone text-state-navy border border-stone-300 hover:border-state-crimson transition">
                        Domestic &amp; Governance
                    </button>
                </div>
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">
                    Chronological Archive &bull; 2026
                </span>
            </div>

            <div class="space-y-10" id="statements-list">
                <article id="stmt-cuba-us-dec28" data-stmt-category="foreign" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-crimson text-white">Executive Statement &bull; Travel Advisory</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">December 28th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        ON ARISING CONFLICTS BETWEEN CUBA AND THE UNITED STATES &amp; TRAVEL ADVISORY
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>People of Merovana. It is this afternoon that came to my attention of the news of arising conflicts between Cuba and the United States of America, potentially involving war. Believe me, I've been informed about the White House statements involving Cuba. But it is within my understanding that at this point, we can see a war between the two nations occurring soon. Since Fidel Castro, Cuba has been in desperate need of liberation. Whether it's under the Trump Administration, or not, Cuba deserves to be free from its struggles.</p>
                        <p>By all means, we stand with the United States of America and the Cuban People. Cuba today is one of the world's biggest examples of why communism is ineffective. We suggest that those with plans to travel to Cuba in the next few days to cancel them for your safety. Democracy for Cuba.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>

                    <div class="mt-6 pt-5 border-t border-stone-300 bg-white/80 border-l-4 border-l-state-navyMid p-5 sm:p-6">
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                            <span class="text-[10px] font-bold uppercase tracking-widest text-state-navyMid">Cabinet Sub-Statement &bull; Department of National Security</span>
                            <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Secretary Wolfenstein</span>
                        </div>
                        <p class="text-sm sm:text-base text-slate-800 leading-relaxed">
                            As Secretary of National Security, I stand in support of the United States taking a firm stance against the Cuban regime. We believe that defending democracy, protecting regional stability, and opposing authoritarian aggression are essential to national security. Our nation stands alongside the United States in its efforts to safeguard freedom and uphold security throughout the Western Hemisphere, while urging that all actions remain responsible and protect innocent civilians.
                        </p>
                        <p class="mt-3 font-serif italic text-sm sm:text-base text-state-navy font-semibold">Secretary of National Security Wolfenstein</p>
                    </div>
                </article>

                <article id="stmt-clatland-marcus-dec13" data-stmt-category="foreign" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-crimson text-white">Executive Statement</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">December 13th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        RESPONSE TO THE LEADER OF CLATLAND (MARCUS) &amp; SOVEREIGNTY RECORD
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Hello people—President of Merovana here. It has been brought to my attention that the Leader of Clatland, Marcus, has made another statement regarding our micronation.</p>
                        <p>First, I’d like to address the claim that we tear communities apart by turning them into “colonies” without rights. We are not imperialist like Clatland; in fact, we have never been truly imperialist. We have always given our territories the right to secede, establish their own government, and form their own militia, reaching a level of freedom the Clatlandian government cannot match. Unlike them, we have actually stood up for our micronation’s mainland and the safety around it in front of the City Council—something Clatland hasn't done in a room of real government officials.</p>
                        <p>Second, Clatland claims to support free sovereignty across North American micronations, yet its actions say otherwise. If Marcus wants democracy in this community as much as he claims, he should free his territories and admit that Pleasant Hill, Missouri, isn’t his—especially with our General of Armies stationed near the community.</p>
                        <p>A message to Marcus, Leader of Clatland: If you want to claim I’m not doing well, look at the facts. Two of your allies turned against you to join our side, and you keep putting out statements to defend yourself from last month’s allegations—which doesn’t change the fact that you spread CSAM material and are being investigated by authorities. When you’re held accountable for your crimes, that’s when we’ll truly have the last laugh. Until then, we continue the fight.</p>
                        <p>And if you want to attack us after our diplomacy, look at how Clatland actually handles it: rushed treaties, violence, and harassment. When we tried to help a micronation that didn’t want to be under Clatland’s rule, you resorted to bullying and inciting violence to pull it back in.</p>
                        <p>The leader of Clatland is also neurologically challenged, which may explain his behavior and his responses to these situations. For these reasons, Marcus should resign and never seek micronational office again. He leads with serious flaws, and we’re working to dismantle that impact before it spreads any further.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <article id="stmt-school-officials" data-stmt-category="domestic" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navyMid text-white">Executive Statement</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">November 16th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING THE SITUATION BETWEEN THE PRESIDENT OF MEROVANA, AND HIS SCHOOL'S OFFICIALS TODAY
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>To the people, allies, and friends,</p>
                        <p>Earlier today, I was unexpectedly pulled out of class to the principal's office by an administrator because someone decided to waste the school's time with a malicious, bad-faith report about past remarks from a year ago.</p>
                        <p>Let's be clear: those past remarks were already dealt with, handled, and I held myself accountable for them a long time ago. They do not reflect who I am today, nor who we are as a micronation.</p>
                        <p>This was never about real accountability; it was a pathetic attempt to attack my reputation and deflect from much worse behavior happening behind the scenes. It was an effort to take me down because I refuse to stay quiet. It didn't work.</p>
                        <p>School officials and the School Resource Officer already talked to me, and I am completely in the clear because I didn't do anything wrong. Having my education disrupted and being forced to deal with this random scare is deeply disappointing.</p>
                        <p>I appreciate everyone in our community who keeps their focus on our actual work and values. To the person behind this stunt: I won't be dragged into a petty online argument, and proper channels are already handling things. But let this be a boundary—if you continue trying to target me or my staff with bad-faith actions, I will keep going straight to the appropriate adults and authorities.</p>
                        <p>I'll also keep on continuing to protect our children, allies, friends, myself, and the disadvantaged. My focus is right back where it belongs: on my education, my responsibilities, and moving forward.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <!-- Instant Statement: November 11, 2026 -->
                <article id="stmt-veterans-day-nov11" data-stmt-category="domestic" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navyMid text-white">For Immediate Release &bull; Instant Statement</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">November 11, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        INSTANT STATEMENT FROM THE OFFICE OF THE PRESIDENT
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>To the Merovanian and American People, today is another day. But not just another day, as today is Veterans Day. From the Revolutionary War, War of 1812, WW1, WW2, War of Terror, all away up to now, The War of Iran. We ought to give every single soldier our deepest gratitude for not only serving its nation with unwavering commitment, but also its people. Today, I'll be drafting legislation establishing U.S Veterans Day as a Federal Holiday for Merovana. That's all I have for you all, have a good day off today people.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Alexis R. Dejesus</p>
                    <p class="mt-1 text-xs italic text-slate-500">(Retrieved and translated from the Merovanian Community Discord Server)</p>
                </article>

                <!-- Instant Statement: November 8, 2026 -->
                <article id="stmt-meriden-ice-nov08" data-stmt-category="security" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-crimson text-white">For Immediate Release &bull; Instant Statement</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">November 8, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        INSTANT STATEMENT FROM THE OFFICE OF THE PRESIDENT
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p><strong>MERIDEN, CT —</strong> The Executive Office is actively monitoring reports regarding an incident involving U.S. Immigration and Customs Enforcement (ICE) suspected to have occurred within the area of where Merovana resides in, four days ago. The administration is conducting a thorough review of the facts surrounding this matter. A comprehensive official statement will be delivered tomorrow outlining the findings and the administration's official response.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Alexis R. Dejesus</p>
                    <p class="mt-1 text-xs italic text-slate-500">(Retrieved and translated from the Merovanian Community Discord Server)</p>
                </article>

                <article id="stmt-north-american-resolve" data-stmt-category="security" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-crimson text-white">War &amp; Sovereignty Proclamation</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">November 6th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING THE LAUNCH OF OPERATION NORTH AMERICAN RESOLVE, DECLARATION OF WAR AGAINST THE EMPIRE OF CLATLAND, AND TEMPORARY SHUTDOWN OF SERVICES.
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>The Republic of Merovana issues this formal declaration to address the escalating misconduct of the Empire of Clatland and its leadership. For far too long, the micronational community has observed their actions with growing dismay, despite repeated early warnings regarding the risks of their influence. Regrettably, past cautions were dismissed, allowing greater harm and instability to take root within the region.</p>
                        <p>Following the events of October 31st and the gathering of substantial evidence, the leadership of Merovana can no longer remain silent. The conduct of King Marcus "Lordy II" and his immediate circle represents an unacceptable breach of basic ethical standards and community safety. Direct reports and evidence brought to our attention reveal a pattern of severe misconduct among their leadership that no responsible state can ignore or tolerate.</p>
                        <p>The Republic of Merovana remains strictly committed to the rule of law, integrity, and the absolute protection of our people and allies. Merovana completely repudiates the current administration of Clatland, rejects any diplomatic validity claimed by their leadership, and strictly prohibits any tolerance for illicit or harmful behavior within our region. The security of every Merovanian citizen and allied partner is non-negotiable, and any hostile action, threat, or infringement by individuals associated with Clatland will be met with immediate, decisive, and uncompromising defensive and/or legal action without exception.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <article id="stmt-bend-oregon" data-stmt-category="security" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navyMid text-white">Public Safety Directive</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">October 18th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING THE TRAGEDY IN BEND, OREGON AND MEROVANIAN PUBLIC SAFETY MEASURES
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>The Executive Office of the Republic of Merovana extends its deepest condolences and solidarity to the victims, families, and community affected by the horrific mass shooting at Silver Rail Elementary School in Bend, Oregon, on October 15, 2026. Four innocent lives were tragically cut short when a gunman shot his way into the building—taking the lives of three young children, ages five, eight, and eleven, alongside 25-year-old teacher Megan Lambert, who valiantly fought to protect her students inside her classroom. We hold five-year-old Rhoam Summer, teacher Megan Lambert, and their fallen companions in our highest honor, while praying for the full recovery of those hospitalized, including seven-year-old student survivor and 54-year-old teacher Becky Drury. We also recognize the brave actions of armed resident Kaylub Giamanco, whose swift intervention directly halted further loss of life.</p>
                        <p>Tragedies of this scale reinforce the paramount duty of any sovereign government to ensure robust physical security, immediate rapid-response readiness, and proactive threat management across all civic and public spaces. In response to this event and to uphold our sacred obligation toward public safety, the Executive Branch and the Department of Justice officially announce the immediate establishment of a specialized law enforcement division: the Merovanian Police Special Tactical &amp; Response Unit (STRU).</p>
                        <p>The newly formed Special Tactics &amp; Response Unit will operate under clear, highly focused operational directives designed to safeguard Merovanian territory, infrastructure, and citizens. STRU will be tasked with conducting rigorous threat assessments and securing perimeter standards for state-managed public venues, athletic centers, and administrative facilities under Merovanian jurisdiction. Furthermore, the unit will maintain specialized standard operating procedures tailored for rapid intervention, immediate threat neutralization, and critical facility defense during active-hazard scenarios.</p>
                        <p>In alignment with Merovanian Municipal Law and the Residents of America and Australia Act (R.O.A.A.A.), STRU will maintain strict inter-agency coordination protocols with local host-nation authorities during multi-agency emergency operations, missing persons investigations, and immediate life-safety calls. By maintaining complete compliance with R.O.A.A.A., STRU's operational reach will remain strictly focused on registered Merovanian citizens, state assets, and designated sovereign properties, guaranteeing zero legal overreach while ensuring peak tactical preparedness. Through these decisive structural measures, the Republic of Merovana converts solemn reflection into concrete, lasting security for our sovereign nation.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <!-- Instant Statement: October 16, 2026 -->
                <article id="stmt-silver-rail-oct16" data-stmt-category="security" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-crimson text-white">For Immediate Release &bull; Instant Statement</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">October 16, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        INSTANT STATEMENT FROM THE OFFICE OF THE PRESIDENT
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Hello everyone. Despite today being my birthday, <strong>I want to take a moment to honor the families whom lost their loved ones during yesterday's school shooting in Silver Rail Elementary School, Bend, Oregon.</strong> Too often, our nation (America) gets made fun of for the stereotype of school shootings. I find it disgusting, and I condemn each and every single part of it. Later on, ill make a longer statement about this, provide more information regarding the situation, and how we will move forward regarding this tragedy.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Alexis R. Dejesus</p>
                    <p class="mt-1 text-xs italic text-slate-500">(Retrieved and translated from the Merovanian Community Discord Server)</p>
                </article>

                <!-- Instant Statement: October 7, 2026 -->
                <article id="stmt-mayor-ymca-oct07" data-stmt-category="domestic" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navyMid text-white">For Immediate Release &bull; Instant Statement</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">October 7, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        INSTANT STATEMENT FROM THE OFFICE OF THE PRESIDENT
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>I've been given the opportunity to work with my city's mayor. In 2027, I'll also have the opportunity to do YMCA Mock Government. Obviously, on days when I'm super busy, Vice President Jay will take charge. I will be giving the Vice President a list of people whom I think, personally, will serve as a great Acting VP whenever Jay takes the presidency temporarily. This does not mean I will discontinue Merovana, as we've come too far to stop now.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Alexis R. Dejesus</p>
                    <p class="mt-1 text-xs italic text-slate-500">(Retrieved and translated from the Merovanian Community Discord Server)</p>
                </article>

                <article id="stmt-tribal-reservations" data-stmt-category="domestic" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-gold text-white">Territorial &amp; Civic Notice</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">September 30th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING THE REMOVAL OF THE TAINO, COMANCHE, AND AZTEC TRIBAL RESERVATIONS.
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Hello everyone. As you may or may not have heard, I announced yesterday that our three tribal reservations—all located in the State of Derby—will soon be removed. It is an unfortunate decision of mine, but what forced this decision is their geographic location and influence. When I originally set this up, I did it with the intent of giving Native Americans equal representation in Merovana.</p>
                        <p>The problem is that when placing the reservations, I designated them to two tribes who do not even have an influence here in Connecticut: the Aztec and Comanche tribes. Not only that, but the tribal reservations do not even have actual jurisdiction. This wasn't because of the micronation itself, but because the area where the reservations were placed is a residential zone populated by everyday living residents.</p>
                        <p>It simply did not make any sense at all, and I offer my deepest apologies to our tribal population. In the future, I do hope to continue reservation placement whenever we acquire the appropriate land—just not in someone's neighborhood.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <article id="stmt-911-remembrance" data-stmt-category="security" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navyMid text-white">Solemn Commemoration &amp; Security</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">September 11th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING 25 YEARS SINCE THE 9/11 TERROR ATTACK ON AMERICAN GROUNDS.
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Hello everyone. Twenty-five years ago, on September 11th, 2001, a profound tragedy unfolded at the World Trade Center in New York City. It was a coordinated series of terrorist attacks led by the extremist group al-Qaeda, striking the Pentagon and both towers, claiming 2,977 innocent lives. Yet, we must always remember: these were not merely 2,977 statistics—they were 2,977 families who lost a part of themselves. Across nearly a quarter-century, the weight of that day has left an enduring mark of sadness and unwavering resolve.</p>
                        <p>We extend our deepest gratitude to the firefighters, police officers, and everyday heroes who rushed into danger to save lives. I also extend our appreciation to the United Nations, our allies, and nations worldwide who stood by the United States during those dark hours.</p>
                        <p>We carry the grief of those families, and we remain relentlessly committed to preventing such horrors from ever happening again. National Security has been a cornerstone of Merovana since our very inception. Therefore, tomorrow, I will introduce legislation establishing a new Global Anti-Terrorism Alliance dedicated to securing Terrorist Immunity for all nations. Friend or adversary, no country and no micronation should ever have to suffer the scourge of terrorism on its soil. Furthermore, I will sign a Constitutional Proclamation enacting strict new standards to fortify our own National Security for the future.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <article id="stmt-israel-russia-uk" data-stmt-category="foreign" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-gold text-white">Foreign Policy Declaration</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">September 5th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING RISING TENSIONS BETWEEN ISRAEL AND RUSSIA AGAINST THE UNITED KINGDOM.
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Good morning, allies, friends, associates, and the people of Merovana. Yesterday I made a statement on the tensions between Argentina and the U.K., but Russia and Israel also moving against the U.K. keeps popping up in my feed. I denounce the Prime Minister of Israel, Benjamin Netanyahu's, support for Argentina to reclaim the Falkland Islands, while the U.K. has every right to protect Ukraine against the hungry superpower Russia. The support from Israel for Argentina on the Falklands comes after the U.K. imposed sanctions against Israel, with Israeli Foreign Minister Gideon Sa'ar warning that "if Britain acts against Israel, Israel will act against Britain." What upsets me most dearly is Israel's involvement. Israel has displaced up to 2 million Palestinians through years of back-to-back war crimes. Israel, out of any country, should be the last to use its power to push an agenda across the entirety of the world.</p>
                        <p>In response to Israeli aggression, I hereby place the Israeli government on our Watch List of Terror and Human Rights. Britannia is taking the necessary measures to protect its national security against a state that serves as the world's number one state sponsor of terrorism. To this day, it will never sit right with me how a nation that relies on the U.S. could act so hostile toward others. It is pure ego.</p>
                        <p>This dangerous overreach of ego and disregard for sovereignty extends far beyond the Atlantic, directly connecting to the ongoing struggle in Eastern Europe. On the Russia-Ukraine conflict, Merovana has stood with Ukraine in its long, bloody fight for liberty since 2023. I was in 5th grade when the war between Russia and Ukraine broke out; I am now in 10th grade, yet the war still continues.</p>
                        <p>NATO has every right to back Ukraine. The reason why Russia even invaded Ukraine was because the Kremlin knew Ukraine would join NATO. Another reason is because the Russians wanted to "denazify" Ukraine, even though Ukraine was never run by Nazis. We also denounce Russia for this. Every day, the world gets closer to World War III. However, we will stand with Britannia throughout its diplomatic crisis, as they did no wrong, yet they are getting attacked for doing what is right. Long live the Commonwealth.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <article id="stmt-argentina-uk" data-stmt-category="foreign" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-gold text-white">Foreign Affairs Advisory</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">September 4th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING RISING TENSIONS BETWEEN ARGENTINA AND THE UNITED KINGDOM.
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Good morning, allies, friends, associates, and the people of Merovana. It has come to my attention that, forty-four years after the Falklands War, tensions are again running high between Argentina and the UK. Argentinian President Javier Milei says he will speed up sanctions against companies tied to oil exploration around the islands, while London reaffirmed its commitment to the Falklands. U.S. President Donald Trump says Washington could also review its position on the islands, according to TRT World.</p>
                        <p>I must tell you myself how deeply concerned I am by such an issue. For 193 years, the Falklands have belonged to the United Kingdom, and we will forever stand by that fact. The land was founded and conquered by the English during the 1690s. The sudden decision for Buenos Aires to say they'll reclaim the Falkland Islands is selfish and greedy, for the land was never theirs. We will stand with the British on this one.</p>
                        <p>If the U.S. ever decides to help Argentina wage a war against the U.K., a longtime and NATO ally, we will denounce Washington and impose restrictions. A war like this can spark World War III, cost millions of lives, and collapse civilizations overnight. It is devastating and something that we, the people, do not want to be a part of. I've notified allies within the U.K. and my cabinet on the issue. A statement from our Secretary of National Security, Chief of Diplomacy (the Vice President), and General of Armies shall come pretty soon. We are closely monitoring the conflict and actively notifying citizens of Merovana of it live.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <article id="stmt-cabinet-threats" data-stmt-category="security" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-crimson text-white">National Security &amp; Justice Notice</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">August 27th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING THE RECENT EVENTS OF DEATH THREATS TO THE MEROVANIAN CABINET.
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Good Morning Allies, Friends, Associates, and the people of Merovana. On August 21st, 2026, an Associate Justice of ours notified me of another death threat posed against the Merovanian Government, specifically myself, the President. This is not the first time this has happened to us. Over the last couple of days, we've been working with friends and Executive Departments to resolve this issue. Originally, the death threat had names attached to it such as "— (From) United States of Libertaria / Bea Savel, Kaiden Davidson." There was also a threat of war attached to the Libertaria label. Although both Kaiden and Bea are already charged with high treason in our nation, I didn't suspect the threat from any of them. It was clear to me from the beginning; something was not right.</p>
                        <p>Working alongside Secretary of National Security Wolfenstein, General of Armies Johnathan, Vice President Jay, and President Bea, President Bea denied any statement having to do with the involvement of Libertaria. Kaiden also denied any involvement. Richard, someone who threatened death and revolution for our nation before, was the first suspected. It turns out that Richard indeed made the threat. They even tried spying into our nation.</p>
                        <p>See, at the end, I was told he was trying to spy for Libertaria without governmental approval from their government. He was granted a fake Secretary of State position in exchange for admitting to making the threat. Eventually, he owned up to it. Not only did he attempt to start conflict and make a death threat, but he also tried espionage. We will not allow this to continue. Prior to the Bea Savel Act, we allowed the Merovanian Department of Justice and Office of the President to authorize coordinating with local American Law Enforcement and the Department of Homeland Security to dismantle future threats like the ones we face during these times. Whenever we'll need to, we'll use them.</p>
                        <p>We will not ever tolerate threats against our lives. We'll throw anything and everything we have at them before they get to us and the lives of loved ones around us. Forever lives the eagle.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <article id="stmt-restoration-congress" data-stmt-category="domestic" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navyMid text-white">Constitutional &amp; Legislative Address</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">August 15th, 2026</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-4">
                        REGARDING THE RESTORATION OF OUR CONGRESS AND LEGISLATION REGARDING ELECTION SYSTEM
                    </h3>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>Good evening people of Merovana. For far too long, I've told our Judicial Branch that we do not need a Congress for multiple reasons. Our last Congress, were slowing down the Democratic Process of necessary laws being emplaced. I propose many bills of my own during those days, but every single time a bill would be put out, the Senators wouldn't vote at all. At the same time, the Legislature of Merovana was the same place where I found qualified workers to serve the people inside my administration. Congress allowed me to judge people to see if they were good enough to execute executive duties. I'm a big fan of having total privilege to lead, and manage our military, although, I do find power of leading a country, its military, and legislation is not only too much work, but overpowering. The people around me always knew about me I despised having too much power as it makes me look like a dictator, and leaves suspicion and possibility for tyranny.</p>
                        <p>By bringing back our Congress, it'll allow us to do more like we were meant to do before. This time, we'll make sure all Congresswomen and Congressmen will be working hard and are committed. Congress will come back so great, no foreign influence (including foreign leaders working within Congress), treason, and rivalry will ever spark. My administration will do what's best to rebuild Congress, in such to prevent such problems. As you may or may not already know, I've always advocated for Bipartisanship. Under my leadership both Democrats, Independents, and Republicans were able to work together to solve great issues facing our civilization. With a Congress, we invite more ideas that make us who we are today. The Merovanian Office of Community Safety and Opportunity (MOSCO), I think was one of the greatest ideas that came out of the old Congress, as it created a Department dedicated to solving the homelessness crisis, and providing jobs, created by two amazing Democrats: Senator Marrion and Senator Kyler.</p>
                        <p>As of now, we do not have a solid election system. In fact, in the Merovanian Presidential Elections of 2025, the votes were counted by the President, the party candidate nominees were accepted by the President, and the voting start to end dates were managed by the President. This is one that will cause great confusion to our future generation of leaders, and the current. I rest assured you as President, I did and will not EVER rig elections if they were all up to me again. As much as my party won and I ran the whole election, I counted each vote fairly. Now that I mentioned, I will soon be releasing the Public Voting Records with the consent of the Judicial Branch. Before we have a Congress, in the meantime, I'll be forming together the system of elections, then review it with the Judicial Branch. Thank you all for the support, and move strong!</p>
                    </div>
                    <p class="mt-4 text-xs font-bold uppercase tracking-wider text-state-crimson underline">Merovanian Presidential Elections 2025 Voting Records</p>
                    <p class="mt-3 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Aetreyu Washington</p>
                </article>

                <!-- Presidential Article: Truth. Background. Analysis. (AI & ADHD) -->
                <article id="stmt-article-ai-adhd" data-stmt-category="domestic" class="statement-card searchable-item bg-state-stone/60 border border-stone-200 border-l-4 border-l-state-gold p-6 sm:p-10 shadow-2xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-gold text-white">Presidential Article</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Articles Written by the President of Merovana</span>
                    </div>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-state-navy uppercase tracking-wide leading-snug mb-2">
                        TRUTH. BACKGROUND. ANALYSIS.
                    </h3>
                    <p class="text-xs sm:text-sm italic text-slate-600 mb-5">
                        The purpose of this section is to give the Merovanian people a broader perspective on my thought process, and to explain the reasoning behind decisions that may be perceived negatively.
                    </p>
                    <div class="space-y-3.5 text-sm sm:text-base text-slate-800 leading-relaxed">
                        <p>For a while, many criticize my use of Artificial Intelligence for our great nation. It was a couple of months back when I made legislation limiting the President's Office (alongside Congress and other Offices') use of it. It established that only man or woman, not a robot nor artificial intelligence, can serve ANY governmental office. Also, this bill made it to where every signature that's used to sign a bill must be the President's signature or it is void. Logos are created by humans, history is told by humans, flags are designed by humans, and so on. I find it an exaggeration whenever another micronational leader points out that I "use AI to make everything for my country." If this was so today, I would not be in Office as of now. A majority of my AI use is just fixing up my horrendous spelling and grammar errors. It's not that I feel lazy, nor just tell an online bot to make a statement for me regarding an issue, it's that as President, I am expected to act professionally. I'd rather be accused of using AI 100 times over than leave my writing to the people now, and generations, to be embarrassed by it. I don't need to be looked up to for my spelling, I need to be looked up to for my efforts. I also do not need to be looked up to as a leader who cannot read properly. That is what matters to me the most. Whenever I do ask the AI to just fix up spelling, it completely changes up the words, so I just go for it. I really only ever wanted to fix my spelling, I didn't care about my vocabulary. This whole thing truly sounds like a confession, exposing myself, but in reality people deserve to know their leader and their intent. If I'm being honest, I find it disappointing every day. I really do look forward to educating myself more to being able to form together coherent paragraphs, without having to pause, stutter, or ask the AI to dumb it down for me. But it just so happens that I have Attention-deficit/hyperactivity disorder (ADHD), never been known to the public before, but now you all know. "How does ADHD correlate with using AI?" you might be wondering. A lot, at least for me. According to multiple studies, it's been found that ADHD can significantly affect a person's ability to read, primarily by impairing reading comprehension, sustained focus, and processing speed rather than their ability to recognize individual words. While ADHD is not a learning disability itself, its impact on executive functioning makes longer, like dense, complex texts much harder to navigate. So if you run any writing of mine, regardless if it's a bill, statement, or letter, it's most likely been proofread by AI. Even during micronational meetings and outside of micronations, even talking to myself, I start to lose focus. While I am a very open-minded person, the patterns have led me into believing that it can be my ADHD kicking in. Ironically, despite all the use of AI, the people who criticize us for such an assistive tool, rather than a general decision maker, are the same people leading a nation less advanced than Merovana. It's true.</p>
                    </div>
                    <p class="mt-5 font-serif italic text-base sm:text-lg text-state-navy font-semibold">President Alexis R. Dejesus</p>
                </article>
            </div>
        </div>
    </section>

    <!-- CONSTITUTIONAL PROCLAMATIONS ARCHIVE -->
    <section id="proclamations" class="py-16 sm:py-20 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="relative bg-state-navyMid text-white border-b-4 border-state-goldLight mb-12 overflow-hidden shadow-sm">
                <div class="relative px-8 py-12 sm:py-14 text-center flex flex-col items-center">
                    <span class="text-[11px] font-bold uppercase tracking-[0.28em] text-amber-300 mb-2">
                        Liberty House &bull; Official Registry
                    </span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-white">
                        Constitutional Proclamations
                    </h2>
                    <p class="mt-3 max-w-2xl text-sm sm:text-base text-rose-100">
                        During the Restoration Period of the Republic — Complete Legislative, Judicial, Defense, and Governance Proclamations (2026-001 through 2026-P012).
                    </p>
                </div>
            </div>

            <div class="space-y-8" id="proclamations-list">
                <article id="proc-2026-p012" data-proc-category="defense" class="proc-card searchable-item bg-state-stone border-2 border-state-crimson p-6 sm:p-9 shadow-xs">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-crimson text-white">Presidential Constitutional Proclamation No. 2026-P012</span>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-600">4th Day of November, 2026 &bull; District of Bazandia</span>
                    </div>
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-state-navy uppercase tracking-wide mb-3">
                        A CONSTITUTIONAL PROCLAMATION EXECUTING UNILATERAL NATIONAL DEFENSE POWERS, DECLARING A STATE OF WAR WITH THE CLATLAND EMPIRE, AND AUTHORIZING OPERATION NORTH AMERICAN RESOLVE FOR IMMEDIATE JUDICIAL BRANCH CONFIRMATION
                    </h3>
                    <div class="space-y-3 text-sm text-slate-800 leading-relaxed">
                        <p><strong>PREAMBLE:</strong> Pursuant to Article XVI, Section 1 and Article VI, Section 3 of the Constitution of the Republic of Merovana, I, <strong>AETREYU WASHINGTON</strong>, President of the Republic of Merovana and Supreme Commander of National Defense, do hereby issue and promulgate this Sovereign Constitutional Proclamation declaring a formal state of war between the Republic of Merovana and the Clatland Empire and authorizing <strong>Operation North American Resolve</strong>.</p>
                        <p class="font-serif italic text-state-navy font-semibold pt-2">Ratified by the Supreme Court of the Republic of Merovana (Chief Justice Porter Wall, Associate Justice Kane French, Associate Justice Crelay Dodds).</p>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- 4. About the Republic & National Pillars -->
    <section id="about-merovana" class="py-16 sm:py-20 bg-state-stone border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
                <div class="lg:col-span-8">
                    <div class="flex items-center space-x-3 mb-3">
                        <span class="h-1 w-10 bg-state-crimson"></span>
                        <span class="text-xs font-bold uppercase tracking-[0.2em] text-state-crimson">National Identity</span>
                    </div>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-state-navy mb-6">
                        About the Republic of Merovana
                    </h2>
                    <p class="text-lg text-slate-800 leading-relaxed mb-4">
                        The Republic of Merovana is an organized civic and constitutional micronational project founded on the principles of democratic deliberation, clear statutory law, and constructive diplomacy. Our institutions exist to foster active citizenship, structured public administration, and respectful relations with allied communities.
                    </p>
                </div>

                <aside class="lg:col-span-4 bg-white border border-slate-200 border-t-4 border-t-state-gold p-6">
                    <h3 class="font-serif text-lg font-bold text-state-navy pb-3 mb-4 border-b border-slate-200">
                        National Fact Sheet
                    </h3>
                    <dl class="space-y-3 text-sm">
                        <div class="flex justify-between gap-2">
                            <dt class="font-semibold text-slate-600">Official Name</dt>
                            <dd class="font-bold text-state-navy text-right">Republic of Merovana</dd>
                        </div>
                        <div class="flex justify-between gap-2 border-t border-slate-200 pt-2.5">
                            <dt class="font-semibold text-slate-600">Seat of Government</dt>
                            <dd class="font-semibold text-slate-900 text-right">Liberty House &bull; District of Bazandia</dd>
                        </div>
                        <div class="flex justify-between gap-2 border-t border-slate-200 pt-2.5">
                            <dt class="font-semibold text-slate-600">Executive Head</dt>
                            <dd class="font-semibold text-slate-900 text-right">President Aetreyu Washington</dd>
                        </div>
                        <div class="flex justify-between gap-2 border-t border-slate-200 pt-2.5">
                            <dt class="font-semibold text-slate-600">Constitution Re-Ratified</dt>
                            <dd class="font-semibold text-state-crimson text-right">November 24th, 2026</dd>
                        </div>
                        <div class="flex justify-between gap-2 border-t border-slate-200 pt-2.5">
                            <dt class="font-semibold text-slate-600">Official Contact</dt>
                            <dd class="font-mono text-xs text-slate-800 text-right">merovaniannation@gmail.com</dd>
                        </div>
                    </dl>
                </aside>
            </div>
        </div>
    </section>

    <!-- 5. Executive Leadership -->
    <section id="leadership" class="py-16 sm:py-20 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="max-w-3xl mb-12">
                <div class="flex items-center space-x-3 mb-3">
                    <span class="h-1 w-10 bg-state-crimson"></span>
                    <span class="text-xs font-bold uppercase tracking-[0.2em] text-state-crimson">The Executive &amp; Branches</span>
                </div>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-state-navy mb-4">
                    Executive Leadership &amp; Constitutional Officers
                </h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="searchable-item bg-state-stone border border-stone-200 border-t-4 border-t-state-crimson p-7">
                    <span class="text-xs font-bold uppercase tracking-widest text-state-crimson">Head of State &amp; Chief Executive</span>
                    <h3 class="font-serif text-xl font-bold text-state-navy mt-2">Aetreyu Washington</h3>
                    <p class="text-xs font-bold uppercase tracking-wider text-slate-500 mt-0.5 mb-3">President of the Republic of Merovana</p>
                    <p class="text-sm text-slate-700 leading-relaxed">Supreme Commander of National Defense, issuer of Presidential Decrees and Constitutional Proclamations, and chief steward of national sovereignty.</p>
                </div>

                <div class="searchable-item bg-state-stone border border-stone-200 border-t-4 border-t-state-navyMid p-7">
                    <span class="text-xs font-bold uppercase tracking-widest text-state-navyMid">Chief Diplomat &amp; Second-in-Command</span>
                    <h3 class="font-serif text-xl font-bold text-state-navy mt-2">Vice President Jay</h3>
                    <p class="text-xs font-bold uppercase tracking-wider text-slate-500 mt-0.5 mb-3">Vice President &amp; Chief of Diplomacy</p>
                    <p class="text-sm text-slate-700 leading-relaxed">Leads international diplomacy, bilateral negotiations, treaty implementation, and cabinet coordination under Article IX of the Constitution.</p>
                </div>

                <div class="searchable-item bg-state-stone border border-stone-200 border-t-4 border-t-state-gold p-7">
                    <span class="text-xs font-bold uppercase tracking-widest text-state-gold">Supreme Judicial Bench</span>
                    <h3 class="font-serif text-xl font-bold text-state-navy mt-2">Chief Justice Porter &amp; Bench</h3>
                    <p class="text-xs font-bold uppercase tracking-wider text-slate-500 mt-0.5 mb-3">Supreme Court of Merovana</p>
                    <p class="text-sm text-slate-700 leading-relaxed">Exercises independent judicial review over decrees, constitutional proclamations, and regional directives alongside Associate Justices under Article VI.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- SECRETARIES & CABINET ROSTER -->
    <section id="secretaries" class="py-16 sm:py-20 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 pb-6 mb-10 border-b border-stone-200">
                <div>
                    <div class="flex items-center space-x-3 mb-2">
                        <span class="h-1 w-10 bg-state-crimson"></span>
                        <span class="text-xs font-bold uppercase tracking-[0.2em] text-state-crimson">Executive Roster</span>
                    </div>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-state-navy">
                        Secretaries of the Republic
                    </h2>
                    <p class="text-sm text-slate-600 mt-2">
                        Appointed and acting department heads serving the Executive Office at Liberty House.
                    </p>
                </div>
                <span class="text-xs font-bold uppercase tracking-widest text-state-gold">
                    4 Active Listings
                </span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <article class="searchable-item bg-state-stone border border-stone-200 border-t-4 border-t-state-navyMid p-7 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="text-[11px] font-bold uppercase tracking-widest text-state-navyMid">Secretary</span>
                            <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-blue-900 text-white">Democrat</span>
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-state-navy">McKinley</h3>
                        <p class="text-xs font-bold uppercase tracking-wider text-slate-600 mt-1 mb-4">
                            Secretary of Education
                        </p>
                        <p class="text-sm text-slate-700 leading-relaxed">
                            Leads civic instruction, academic standards, youth leadership initiatives, and historical preservation across the Republic.
                        </p>
                    </div>
                    <div class="mt-6 pt-3 border-t border-stone-200 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
                        Department of Education
                    </div>
                </article>

                <article class="searchable-item bg-state-stone border border-stone-200 border-t-4 border-t-state-gold p-7 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="text-[11px] font-bold uppercase tracking-widest text-state-gold">Acting Secretary</span>
                            <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-blue-900 text-white">Democrat</span>
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-state-navy">Eric</h3>
                        <p class="text-xs font-bold uppercase tracking-wider text-slate-600 mt-1 mb-4">
                            Acting Secretary of Finance &amp; Investment
                        </p>
                        <p class="text-sm text-slate-700 leading-relaxed">
                            Oversees treasury operations, fiscal strategy, investment coordination, and budgetary execution in an acting capacity.
                        </p>
                    </div>
                    <div class="mt-6 pt-3 border-t border-stone-200 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
                        Finance &amp; Investment Portfolio
                    </div>
                </article>

                <article class="searchable-item bg-state-stone border border-stone-200 border-t-4 border-t-state-crimson p-7 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="text-[11px] font-bold uppercase tracking-widest text-state-crimson">Secretary</span>
                            <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-state-navy text-amber-300">Independent</span>
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-state-navy">Wolfenstein</h3>
                        <p class="text-xs font-bold uppercase tracking-wider text-slate-600 mt-1 mb-4">
                            Secretary of National Security
                        </p>
                        <p class="text-sm text-slate-700 leading-relaxed">
                            Directs border integrity, threat response, customs coordination, and public safety advisories under executive command.
                        </p>
                    </div>
                    <div class="mt-6 pt-3 border-t border-stone-200 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
                        Department of National Security
                    </div>
                </article>

                <article class="searchable-item bg-state-stone border border-stone-200 border-t-4 border-t-state-gold p-7 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="text-[11px] font-bold uppercase tracking-widest text-state-gold">Secretary</span>
                            <span class="px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-widest bg-blue-900 text-white">Democrat</span>
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-state-navy">Logan</h3>
                        <p class="text-xs font-bold uppercase tracking-wider text-slate-600 mt-1 mb-4">
                            Secretary of Labor
                        </p>
                        <p class="text-sm text-slate-700 leading-relaxed">
                            Regulates workplace safety standards, mediates labor disputes, manages vocational training programs, and oversees worker welfare and employment policies.
                        </p>
                    </div>
                    <div class="mt-6 pt-3 border-t border-stone-200 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
                        Department of Labor
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- 6. Cabinet & Executive Departments (All 10 Article III Departments) -->
    <section id="departments" class="py-16 sm:py-20 bg-state-stone border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="max-w-3xl mb-12">
                <div class="flex items-center space-x-3 mb-3">
                    <span class="h-1 w-10 bg-state-crimson"></span>
                    <span class="text-xs font-bold uppercase tracking-[0.2em] text-state-crimson">Article III &bull; Executive Administration</span>
                </div>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-state-navy mb-4">
                    Cabinet &amp; Executive Departments
                </h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-crimson">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-crimson">Department of Justice (DOJ)</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Merovanian Attorney</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Law enforcement, public prosecutions, state legal defense, registration of legal entities, and maintaining central archives.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-navy">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-navy">Department of Defense</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Secretary of Defense</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Armed forces readiness, military deterrence, territorial defense operations, civil-military defense coordination, and protecting sovereignty.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-gold">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-gold">Department of Finance</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Acting Sec. Eric (Democrat)</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Managing the national treasury, economic strategy, tax/fee policies, and budgetary allocations.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-navyMid">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-navyMid">Department of National Security</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Sec. Wolfenstein (Independent)</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Under the direct operational command of the President for border integrity, territorial defense, customs enforcement, public safety, and domestic disaster response.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-navyMid">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-navyMid">Department of Education</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Sec. McKinley (Democrat)</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Civic instruction, youth leadership, academic standards, historical preservation, and public educational programs.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-navyMid">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-navyMid">Department of Citizen Affairs</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Secretary of Citizen Affairs</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Comprehensive citizen records across all life stages, vital statistics, civil documentation, public engagement, and maintaining the master population registries.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-gold">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-gold">Suburban Development, and Tourism</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Secretary of Suburban Development &amp; Tourism</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Infrastructure planning, housing standards, urban development, and the promotion and management of national tourism and territories.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-gold">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-gold">Department of Labor</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Sec. Logan (Democrat)</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Regulating workplace safety standards, mediating labor disputes, managing vocational training programs, and overseeing worker welfare and employment policies.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-crimson">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-crimson">Department of Health</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Secretary of Health</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Public health standards, medical resource coordination, sanitation, and citizen wellness programs.</p>
                </div>
                <div class="searchable-item bg-white border border-stone-200 p-6 border-t-4 border-t-state-crimson">
                    <span class="text-[11px] font-bold uppercase tracking-widest text-state-crimson">Department of Environment</span>
                    <h3 class="font-serif text-lg font-bold text-state-navy mt-1 mb-2">Secretary of Environment</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">Ecological conservation, natural resource management, land protection, and sustainability policies.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 7. Presidential Actions & Ratified Statutes -->
    <section id="statutes" class="py-16 sm:py-20 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="max-w-3xl mb-12">
                <div class="flex items-center space-x-3 mb-3">
                    <span class="h-1 w-10 bg-state-crimson"></span>
                    <span class="text-xs font-bold uppercase tracking-[0.2em] text-state-crimson">Public Gazette &amp; Statutory Code</span>
                </div>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-state-navy mb-4">
                    Presidential Actions &amp; Ratified Laws
                </h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <article class="searchable-item bg-state-stone border border-stone-200 p-7 flex flex-col justify-between">
                    <div>
                        <span class="text-xs font-bold uppercase tracking-widest text-state-crimson">Supreme Charter &bull; Amended &amp; Re-Ratified Nov 24, 2026</span>
                        <h3 class="font-serif text-xl font-bold text-state-navy mt-2 mb-3">Constitution of the Republic of Merovana</h3>
                        <p class="text-sm text-slate-700 leading-relaxed mb-5">
                            Establishes the separation of powers across the Executive Branch, Judicial Branch, Council of State, and House of Citizens, alongside the unalterable Bill of Rights (Article XI) and Sovereign Integrity (Article XII).
                        </p>
                    </div>
                    <a href="#constitution" class="self-start text-xs font-bold uppercase tracking-widest text-state-crimson hover:text-state-navy underline underline-offset-4">
                        Read Full Constitutional Charter &rarr;
                    </a>
                </article>

                <article class="searchable-item bg-state-stone border border-stone-200 p-7 flex flex-col justify-between">
                    <div>
                        <span class="text-xs font-bold uppercase tracking-widest text-state-gold">Statutory Code &bull; Merovanian Municipal Laws (MML)</span>
                        <h3 class="font-serif text-xl font-bold text-state-navy mt-2 mb-3">Merovanian Municipal Laws (Articles I–IX)</h3>
                        <p class="text-sm text-slate-700 leading-relaxed mb-5">
                            Codifies MML statutes governing citizenship, civil rights, elections, judicial and criminal law, healthcare, environment, economy, transit, security, and military defense.
                        </p>
                    </div>
                    <a href="#laws" class="self-start text-xs font-bold uppercase tracking-widest text-state-crimson hover:text-state-navy underline underline-offset-4">
                        Browse Merovanian Municipal Laws &rarr;
                    </a>
                </article>
            </div>
        </div>
    </section>

    <!-- 8. Citizen Portal & Write to the President -->
    <section id="citizen-portal" class="py-16 sm:py-20 bg-state-stone border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-white border border-stone-300 border-t-4 border-t-state-crimson p-8 sm:p-12 shadow-xs">
                <div class="text-center mb-8">
                    <span class="text-xs font-bold uppercase tracking-[0.22em] text-state-crimson">Executive Correspondence Desk</span>
                    <h2 class="font-serif text-3xl font-bold text-state-navy mt-2">Write to the President &amp; Administration</h2>
                    <p class="text-sm text-slate-600 mt-2 max-w-xl mx-auto">
                        Submit official inquiries, diplomatic correspondence, or citizen petitions directly to <span class="font-mono text-state-navy font-semibold">merovaniannation@gmail.com</span>.
                    </p>
                </div>

                <form id="citizen-contact-form" class="space-y-5">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                        <div>
                            <label for="sender-name" class="block text-xs font-bold uppercase tracking-wider text-state-navy mb-1.5">Full Name / Official Title</label>
                            <input type="text" id="sender-name" required placeholder="e.g., Citizen Jane Doe" class="w-full px-3.5 py-2.5 border border-stone-300 bg-state-stone text-sm focus:outline-none focus:border-state-crimson">
                        </div>
                        <div>
                            <label for="sender-topic" class="block text-xs font-bold uppercase tracking-wider text-state-navy mb-1.5">Correspondence Category</label>
                            <select id="sender-topic" class="w-full px-3.5 py-2.5 border border-stone-300 bg-state-stone text-sm focus:outline-none focus:border-state-crimson">
                                <option>Office of the President — General Inquiry</option>
                                <option>Press &amp; Statements Verification</option>
                                <option>Office of the Vice President — Diplomatic Affairs</option>
                                <option>Department of Citizen Affairs — Voter &amp; Civic Registry</option>
                                <option>Department of Justice &amp; Public Safety</option>
                            </select>
                        </div>
                    </div>
                    <div>
                        <label for="sender-message" class="block text-xs font-bold uppercase tracking-wider text-state-navy mb-1.5">Official Message</label>
                        <textarea id="sender-message" rows="4" required placeholder="Write your message to the Executive Office of the Republic of Merovana..." class="w-full px-3.5 py-2.5 border border-stone-300 bg-state-stone text-sm focus:outline-none focus:border-state-crimson"></textarea>
                    </div>
                    <div class="flex flex-wrap items-center justify-between gap-4 pt-2">
                        <span class="text-xs text-slate-500">Opens your default mail client addressed to merovaniannation@gmail.com</span>
                        <button type="submit" class="px-7 py-3 bg-state-crimson text-white font-bold text-xs uppercase tracking-[0.16em] hover:bg-state-navyMid transition">
                            Transmit Official Dispatch
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- 9. Official Footer -->
    <footer class="bg-state-navy text-stone-300 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-stone-700">
                <div>
                    <p class="font-serif text-lg font-bold text-white uppercase tracking-wider">Republic of Merovana</p>
                    <p class="text-xs text-amber-300 uppercase tracking-widest mt-1">Liberty House &bull; District of Bazandia</p>
                    <p class="text-xs text-stone-400 mt-3 leading-relaxed">
                        Official digital archive of the Executive Office, Cabinet Departments, National History, Merovanian Municipal Laws, and Presidential Statements of the Republic of Merovana.
                    </p>
                </div>
                <div>
                    <p class="text-xs font-bold uppercase tracking-widest text-white mb-3">Quick Navigation</p>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#bulletins" class="hover:text-amber-300 transition">Briefing Room</a></li>
                        <li><a href="#history" class="hover:text-amber-300 transition">National History (1:0–2:5)</a></li>
                        <li><a href="#constitution" class="hover:text-amber-300 transition">Constitution of Merovana</a></li>
                        <li><a href="#laws" class="hover:text-amber-300 transition">Merovanian Municipal Laws (MML)</a></li>
                        <li><a href="#statements" class="hover:text-amber-300 transition">Official Statements</a></li>
                        <li><a href="#proclamations" class="hover:text-amber-300 transition">Constitutional Proclamations</a></li>
                        <li><a href="#secretaries" class="hover:text-amber-300 transition">Secretaries of the Republic</a></li>
                        <li><a href="#departments" class="hover:text-amber-300 transition">Cabinet &amp; Executive Departments</a></li>
                    </ul>
                </div>
                <div>
                    <p class="text-xs font-bold uppercase tracking-widest text-white mb-3">Official Registry</p>
                    <p class="text-xs text-stone-400 leading-relaxed">
                        Direct Correspondence: <span class="font-mono text-stone-200">merovaniannation@gmail.com</span><br>
                        Seat of Government: Liberty House, District of Bazandia<br>
                        President: Aetreyu Washington
                    </p>
                </div>
            </div>
            <div class="pt-6 flex flex-wrap items-center justify-between gap-4 text-xs text-stone-400">
                <p>&copy; 2026 Government of the Republic of Merovana. All Sovereign Rights Reserved.</p>
                <p>Published by the Office of the Press Secretary</p>
            </div>
        </div>
    </footer>

    <script>
        // Meriden, CT Live Clock, Preview Drawer, Tabs & Sync
        const meridenClockEl = document.getElementById('meriden-live-clock');
        const meridenDrawerClockEl = document.getElementById('meriden-drawer-clock');
        const meridenSyncStatusEl = document.getElementById('meriden-sync-status');
        const meridenToggleBtn = document.getElementById('meriden-preview-toggle');
        const meridenDrawer = document.getElementById('meriden-live-drawer');
        const meridenRefreshBtn = document.getElementById('meriden-refresh-btn');
        const meridenTabBtns = document.querySelectorAll('.meriden-tab-btn');
        const meridenTabPanels = document.querySelectorAll('.meriden-tab-panel');

        function updateMeridenClock() {
            const now = new Date();
            const dayPart = new Intl.DateTimeFormat('en-US', {
                timeZone: 'America/New_York',
                weekday: 'short',
                month: 'short',
                day: 'numeric'
            }).format(now);
            const timePart = new Intl.DateTimeFormat('en-US', {
                timeZone: 'America/New_York',
                hour: 'numeric',
                minute: '2-digit',
                second: '2-digit',
                hour12: true,
                timeZoneName: 'short'
            }).format(now);
            const shortTime = new Intl.DateTimeFormat('en-US', {
                timeZone: 'America/New_York',
                hour: 'numeric',
                minute: '2-digit',
                hour12: true,
                timeZoneName: 'short'
            }).format(now);

            if (meridenClockEl) meridenClockEl.textContent = `${dayPart} • ${shortTime}`;
            if (meridenDrawerClockEl) meridenDrawerClockEl.textContent = timePart;
            if (meridenSyncStatusEl) meridenSyncStatusEl.textContent = `Synced: ${dayPart}, ${now.getFullYear()} • ${timePart}`;
        }

        updateMeridenClock();
        setInterval(updateMeridenClock, 1000);

        if (meridenToggleBtn && meridenDrawer) {
            meridenToggleBtn.addEventListener('click', () => {
                const isHidden = meridenDrawer.classList.toggle('hidden');
                meridenToggleBtn.setAttribute('aria-expanded', String(!isHidden));
                meridenToggleBtn.textContent = isHidden ? 'Expand Live Feed' : 'Hide Live Feed';
            });
        }

        if (meridenRefreshBtn) {
            meridenRefreshBtn.addEventListener('click', () => {
                updateMeridenClock();
                meridenRefreshBtn.textContent = 'Synced';
                setTimeout(() => { meridenRefreshBtn.textContent = 'Sync'; }, 1200);
            });
        }

        meridenTabBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const targetTab = btn.getAttribute('data-meriden-tab');
                meridenTabBtns.forEach(b => {
                    b.classList.remove('bg-state-crimson', 'text-white');
                    b.classList.add('bg-white', 'text-state-navy', 'border', 'border-stone-300');
                });
                btn.classList.add('bg-state-crimson', 'text-white');
                btn.classList.remove('bg-white', 'text-state-navy', 'border', 'border-stone-300');
                meridenTabPanels.forEach(panel => {
                    panel.classList.toggle('hidden', panel.getAttribute('data-meriden-panel') !== targetTab);
                });
            });
        });

        // Verification Drawer Toggle
        const verifyBtn = document.getElementById('gov-verify-btn');
        const verifyPanel = document.getElementById('gov-verify-panel');
        const verifyChevron = document.getElementById('gov-verify-chevron');
        if (verifyBtn && verifyPanel) {
            verifyBtn.addEventListener('click', () => {
                const isHidden = verifyPanel.classList.toggle('hidden');
                verifyBtn.setAttribute('aria-expanded', String(!isHidden));
                verifyChevron.classList.toggle('rotate-180', !isHidden);
            });
        }

        // Mobile Navigation Toggle
        const mobileNavBtn = document.getElementById('mobile-nav-btn');
        const mobileNavDrawer = document.getElementById('mobile-nav-drawer');
        if (mobileNavBtn && mobileNavDrawer) {
            mobileNavBtn.addEventListener('click', () => {
                const isHidden = mobileNavDrawer.classList.toggle('hidden');
                mobileNavBtn.setAttribute('aria-expanded', String(!isHidden));
            });
            document.querySelectorAll('.mobile-link').forEach(link => {
                link.addEventListener('click', () => mobileNavDrawer.classList.add('hidden'));
            });
        }

        // Copy Full Constitution Text
        const copyConstBtn = document.getElementById('copy-constitution-btn');
        const constFullText = document.getElementById('constitution-full-text');
        if (copyConstBtn && constFullText) {
            copyConstBtn.addEventListener('click', () => {
                navigator.clipboard.writeText(constFullText.innerText).then(() => {
                    const orig = copyConstBtn.textContent;
                    copyConstBtn.textContent = 'Copied to Clipboard';
                    setTimeout(() => { copyConstBtn.textContent = orig; }, 2000);
                });
            });
        }

        // History Era Filtering
        const histFilterBtns = document.querySelectorAll('.hist-filter-btn');
        const histChapterCards = document.querySelectorAll('.hist-chapter-card');
        histFilterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const filter = btn.getAttribute('data-hist-filter');
                histFilterBtns.forEach(b => {
                    b.classList.remove('bg-state-crimson', 'text-white');
                    b.classList.add('bg-white', 'text-state-navy', 'border', 'border-stone-300');
                });
                btn.classList.add('bg-state-crimson', 'text-white');
                btn.classList.remove('bg-white', 'text-state-navy', 'border', 'border-stone-300');
                histChapterCards.forEach(card => {
                    const era = card.getAttribute('data-hist-era');
                    card.style.display = (filter === 'all' || era === filter) ? '' : 'none';
                });
            });
        });

        // MML Article Filtering
        const mmlFilterBtns = document.querySelectorAll('.mml-filter-btn');
        const mmlArticleCards = document.querySelectorAll('.mml-article-card');
        mmlFilterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const filter = btn.getAttribute('data-mml-filter');
                mmlFilterBtns.forEach(b => {
                    b.classList.remove('bg-state-crimson', 'text-white');
                    b.classList.add('bg-state-stone', 'text-state-navy', 'border', 'border-stone-300');
                });
                btn.classList.add('bg-state-crimson', 'text-white');
                btn.classList.remove('bg-state-stone', 'text-state-navy', 'border', 'border-stone-300');
                mmlArticleCards.forEach(card => {
                    const art = card.getAttribute('data-mml-article');
                    card.style.display = (filter === 'all' || art === filter) ? '' : 'none';
                });
            });
        });

        // Statement Category Filtering
        const stmtFilterBtns = document.querySelectorAll('.stmt-filter-btn');
        const stmtCards = document.querySelectorAll('.statement-card');
        stmtFilterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const filter = btn.getAttribute('data-stmt-filter');
                stmtFilterBtns.forEach(b => {
                    b.classList.remove('bg-state-crimson', 'text-white');
                    b.classList.add('bg-state-stone', 'text-state-navy', 'border', 'border-stone-300');
                });
                btn.classList.add('bg-state-crimson', 'text-white');
                btn.classList.remove('bg-state-stone', 'text-state-navy', 'border', 'border-stone-300');
                stmtCards.forEach(card => {
                    const cat = card.getAttribute('data-stmt-category');
                    card.style.display = (filter === 'all' || cat === filter) ? '' : 'none';
                });
            });
        });

        // Live Search Across Portal
        const searchInput = document.getElementById('site-search');
        const searchStatusBar = document.getElementById('search-status-bar');
        const searchQueryDisplay = document.getElementById('search-query-display');
        const resetSearchBtn = document.getElementById('reset-search-btn');
        const searchableItems = document.querySelectorAll('.searchable-item');

        function applySearchFilter(query) {
            const q = query.trim().toLowerCase();
            if (!q) {
                searchStatusBar.classList.add('hidden');
                searchableItems.forEach(el => el.style.display = '');
                return;
            }
            searchStatusBar.classList.remove('hidden');
            searchQueryDisplay.textContent = query;
            searchableItems.forEach(el => {
                const text = el.textContent.toLowerCase();
                el.style.display = text.includes(q) ? '' : 'none';
            });
        }

        if (searchInput) {
            searchInput.addEventListener('input', (e) => applySearchFilter(e.target.value));
        }
        if (resetSearchBtn) {
            resetSearchBtn.addEventListener('click', () => {
                searchInput.value = '';
                applySearchFilter('');
            });
        }

        // Mailto Form Handler
        const contactForm = document.getElementById('citizen-contact-form');
        if (contactForm) {
            contactForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('sender-name').value;
                const topic = document.getElementById('sender-topic').value;
                const message = document.getElementById('sender-message').value;
                const subject = encodeURIComponent(`[Merovana Portal] ${topic} — From ${name}`);
                const body = encodeURIComponent(`From: ${name}\nDepartment/Topic: ${topic}\n\n${message}`);
                window.location.href = `mailto:merovaniannation@gmail.com?subject=${subject}&body=${body}`;
            });
        }
    </script>
</body>
</html>
