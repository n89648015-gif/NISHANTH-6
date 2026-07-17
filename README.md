<!DOCTYPE html>
<html lang="en" class="h-full bg-slate-950">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MindCheck - Student Wellness Triage Platform</title>
    <!-- Tailwind CSS Script -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght=300;400;500;600;700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    animation: {
                        'gradient-bg': 'vibrantBG 12s ease infinite',
                        'pop-in': 'popIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) forwards',
                        'float-up': 'floatUp var(--duration, 8s) linear infinite',
                        'pulse-glow': 'pulseGlow 3s ease-in-out infinite',
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            @keyframes vibrantBG {
                0%, 100% { background-position: 0% 50%; }
                50% { background-position: 100% 50%; }
            }
            @keyframes popIn {
                from { opacity: 0; transform: scale(0.97) translateY(8px); }
                to { opacity: 1; transform: scale(1) translateY(0); }
            }
            @keyframes floatUp {
                0% { transform: translateY(0) rotate(0deg); opacity: 0; }
                10% { opacity: var(--max-opacity, 0.6); }
                90% { opacity: var(--max-opacity, 0.6); }
                100% { transform: translateY(-110vh) rotate(var(--rot, 360deg)); opacity: 0; }
            }
            @keyframes pulseGlow {
                0%, 100% { filter: drop-shadow(0 0 2px rgba(34, 211, 238, 0.4)) drop-shadow(0 0 8px rgba(168, 85, 247, 0.2)); }
                50% { filter: drop-shadow(0 0 8px rgba(34, 211, 238, 0.7)) drop-shadow(0 0 20px rgba(168, 85, 247, 0.5)); }
            }
            .animate-gradient-bg {
                background-size: 300% 300%;
                animation: vibrantBG 12s ease infinite;
            }
            .animate-float-up {
                animation: floatUp var(--duration, 10s) linear infinite;
                animation-delay: var(--delay, 0s);
            }
            .animate-pulse-glow {
                animation: pulseGlow 3s ease-in-out infinite;
            }
        }
    </style>
</head>
<body class="min-h-full font-sans text-slate-100 flex items-center justify-center p-4 md:p-6 bg-gradient-to-br from-slate-950 via-purple-900 to-teal-900 animate-gradient-bg relative overflow-x-hidden">

    <!-- Dynamic Canvas Emoji Particles Background Layer -->
    <div class="fixed inset-0 pointer-events-none z-0 overflow-hidden" id="emojiBg" aria-hidden="true"></div>

    <!-- CENTRAL INTERACTIVE DASHBOARD CONTAINER (FROSTED GLASS EFFECT) -->
    <main class="w-full max-w-2xl bg-white/[0.07] backdrop-blur-xl border border-white/20 rounded-3xl shadow-[0_25px_50px_-12px_rgba(0,0,0,0.6)] p-6 md:p-10 relative z-10 transition-all duration-300">
        
        <!-- MODULE 1: STUDENT PROFILE ENTRANCE DASHBOARD -->
        <section id="entrance-view" class="transition-all duration-300">
            <header class="text-center mb-6 flex flex-col items-center">
                <!-- BEAUTIFUL DYNAMIC LOGO ICON -->
                <div class="mb-4 bg-slate-950/50 p-3.5 rounded-2xl border border-white/10 shadow-inner animate-pulse-glow">
                    <svg class="w-16 h-16" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <defs>
                            <linearGradient id="logoGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#22d3ee" />
                                <stop offset="50%" stop-color="#a855f7" />
                                <stop offset="100%" stop-color="#f43f5e" />
                            </linearGradient>
                        </defs>
                        <!-- Stylized Brain Nodes & Mental Connection Web -->
                        <path d="M35 35C30 35 25 40 25 47C25 55 31 58 35 62C32 66 32 72 38 72C44 72 46 66 50 64C54 66 56 72 62 72C68 72 68 66 65 62C69 58 75 55 75 47C75 40 70 35 65 35C65 27 58 24 50 28C42 24 35 27 35 35Z" stroke="url(#logoGrad)" stroke-width="4" stroke-linecap="round" stroke-linejoin="round" opacity="0.3" fill="rgba(255,255,255,0.03)"/>
                        <circle cx="35" cy="35" r="3" fill="#22d3ee"/>
                        <circle cx="65" cy="35" r="3" fill="#a855f7"/>
                        <circle cx="25" cy="47" r="3" fill="#22d3ee"/>
                        <circle cx="75" cy="47" r="3" fill="#f43f5e"/>
                        <circle cx="50" cy="26" r="3.5" fill="#a855f7"/>
                        <!-- Dynamic Checkmark Triage Overlay Line -->
                        <path d="M32 50L45 62L68 36" stroke="url(#logoGrad)" stroke-width="5.5" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                </div>
                <h1 class="text-4xl md:text-5xl font-extrabold tracking-tight mb-2 bg-gradient-to-r from-cyan-400 via-purple-400 to-rose-400 bg-clip-text text-transparent">
                    MindCheck Portal
                </h1>
                <p class="text-slate-200/90 text-sm md:text-base font-medium">Student Wellness Triage Support Platform</p>
                
                <!-- ATTRIBUTION BOX -->
                <div class="mt-3 px-4 py-1.5 bg-slate-950/40 border border-white/10 rounded-xl text-xs font-bold tracking-wider text-cyan-400/90 shadow-sm">
                    💻 Editing by Nishanth
                </div>
            </header>
            
            <form id="entranceForm" onsubmit="submitProfileForm(event)" class="space-y-6">
                <!-- Student Name Input -->
                <div class="space-y-2">
                    <label for="studentName" class="block font-bold text-xs uppercase tracking-wider text-slate-200">Full Name</label>
                    <div class="p-[2px] rounded-2xl bg-gradient-to-br from-white/20 to-white/5 focus-within:from-cyan-400 focus-within:via-purple-500 focus-within:to-rose-400 transition-all duration-300">
                        <input type="text" id="studentName" placeholder="Enter your full name" required autocomplete="off" 
                               class="w-full px-5 py-4 bg-slate-950/40 rounded-[14px] text-base font-medium outline-none text-white placeholder-slate-300/60 backdrop-blur-md transition-colors">
                    </div>
                </div>

                <!-- School / College Selection & Name Input Boxes -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <!-- School or College Selector Toggle Option -->
                    <div class="space-y-2">
                        <label for="institutionType" class="block font-bold text-xs uppercase tracking-wider text-slate-200">Institution Type</label>
                        <div class="p-[2px] rounded-2xl bg-gradient-to-br from-white/20 to-white/5 focus-within:from-cyan-400 focus-within:to-purple-500 transition-all duration-300">
                            <select id="institutionType" class="w-full px-4 py-4 bg-slate-950/80 rounded-[14px] text-base font-medium outline-none text-white backdrop-blur-md cursor-pointer transition-colors">
                                <option value="College" selected class="bg-slate-950 text-white">🏫 College / Univ</option>
                                <option value="School" class="bg-slate-950 text-white">🎒 School</option>
                            </select>
                        </div>
                    </div>
                    <!-- School/College Custom Text Input Field -->
                    <div class="md:col-span-2 space-y-2">
                        <label for="institutionName" class="block font-bold text-xs uppercase tracking-wider text-slate-200">School / College Name</label>
                        <div class="p-[2px] rounded-2xl bg-gradient-to-br from-white/20 to-white/5 focus-within:from-cyan-400 focus-within:via-purple-500 focus-within:to-rose-400 transition-all duration-300">
                            <input type="text" id="institutionName" placeholder="e.g. Stanford University" required autocomplete="off" 
                                   class="w-full px-5 py-4 bg-slate-950/40 rounded-[14px] text-base font-medium outline-none text-white placeholder-slate-300/60 backdrop-blur-md transition-colors">
                        </div>
                    </div>
                </div>
                
                <!-- Student Registration Number Input -->
                <div class="space-y-2">
                    <label for="registerNo" class="block font-bold text-xs uppercase tracking-wider text-slate-200">Register Number</label>
                    <div class="p-[2px] rounded-2xl bg-gradient-to-br from-white/20 to-white/5 focus-within:from-cyan-400 focus-within:via-purple-500 focus-within:to-rose-400 transition-all duration-300">
                        <input type="text" id="registerNo" placeholder="Enter register number (Numbers only)" required autocomplete="off" inputmode="numeric" pattern="[0-9]*"
                               class="w-full px-5 py-4 bg-slate-950/40 rounded-[14px] text-base font-medium outline-none text-white placeholder-slate-300/60 backdrop-blur-md transition-colors"
                               oninput="validateNumericInput(this)">
                    </div>
                    <div id="registerNoError" class="text-xs font-bold text-rose-400 min-h-[1.25rem] transition-all duration-200 opacity-0 px-1" role="alert" aria-live="polite"></div>
                </div>

                <!-- Combined Age & Gender Row Box -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <!-- Student Age Input -->
                    <div class="space-y-2">
                        <label for="studentAge" class="block font-bold text-xs uppercase tracking-wider text-slate-200">Age</label>
                        <div class="p-[2px] rounded-2xl bg-gradient-to-br from-white/20 to-white/5 focus-within:from-cyan-400 focus-within:via-purple-500 focus-within:to-rose-400 transition-all duration-300">
                            <input type="text" id="studentAge" placeholder="Enter your age" required autocomplete="off" inputmode="numeric" pattern="[0-9]*" maxlength="2"
                                   class="w-full px-5 py-4 bg-slate-950/40 rounded-[14px] text-base font-medium outline-none text-white placeholder-slate-300/60 backdrop-blur-md transition-colors"
                                   oninput="validateAgeInput(this)">
                        </div>
                        <div id="ageError" class="text-xs font-bold text-rose-400 min-h-[1.25rem] transition-all duration-200 opacity-0 px-1" role="alert" aria-live="polite"></div>
                    </div>

                    <!-- Male / Female / Custom Gender Selector Box -->
                    <div class="space-y-2">
                        <label for="studentGender" class="block font-bold text-xs uppercase tracking-wider text-slate-200">Gender</label>
                        <div class="p-[2px] rounded-2xl bg-gradient-to-br from-white/20 to-white/5 focus-within:from-cyan-400 focus-within:to-purple-500 transition-all duration-300">
                            <select id="studentGender" class="w-full px-4 py-4 bg-slate-950/80 rounded-[14px] text-base font-medium outline-none text-white backdrop-blur-md cursor-pointer transition-colors">
                                <option value="" disabled selected class="bg-slate-950 text-slate-400">Select Gender</option>
                                <option value="Male" class="bg-slate-950 text-white">🙋‍♂️ Male</option>
                                <option value="Female" class="bg-slate-950 text-white">🙋‍♀️ Female</option>
                                <option value="Prefer not to say" class="bg-slate-950 text-white">🔒 Prefer not to say</option>
                            </select>
                        </div>
                    </div>
                </div>

                <!-- TEXT CAPTCHA: Type Security Code -->
                <div class="space-y-2">
                    <label class="block font-bold text-xs uppercase tracking-wider text-slate-200">Security Verification</label>
                    <div class="p-4 bg-white/5 border border-white/10 rounded-2xl space-y-4 shadow-inner backdrop-blur-lg">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-3">
                                <div id="captchaCodeDisplay" class="px-5 py-2 bg-purple-950/40 border border-purple-500/30 rounded-xl font-mono text-xl tracking-widest text-cyan-300 font-extrabold select-none pointer-events-none line-through decoration-rose-500/40 italic skew-x-12">
                                    XXXXXX
                                </div>
                                <button type="button" onclick="generateNewCaptcha()" class="p-2 text-slate-200 hover:text-white hover:bg-white/10 rounded-lg border border-white/10 active:scale-95 transition-all text-xs font-bold flex items-center gap-1">
                                    🔄 Refresh
                                </button>
                            </div>
                            <span class="text-xs font-semibold text-slate-200/80">Not a robot check</span>
                        </div>
                        <div class="p-[2px] rounded-xl bg-white/10 focus-within:bg-gradient-to-br focus-within:from-cyan-400 focus-within:to-purple-500 transition-all duration-300">
                            <input type="text" id="captchaInput" placeholder="Type the characters above" required autocomplete="off"
                                   class="w-full px-4 py-3 bg-slate-950/40 rounded-[10px] text-sm font-semibold outline-none text-white placeholder-slate-300/60 transition-colors">
                        </div>
                    </div>
                    <div id="captchaError" class="text-xs font-bold text-rose-400 min-h-[1.25rem] transition-all duration-200 opacity-0 px-1" role="alert" aria-live="polite"></div>
                </div>
                
                <!-- Main Submit Button -->
                <button type="submit" class="w-full py-4 px-6 text-xl font-extrabold tracking-wider text-white rounded-2xl bg-gradient-to-br from-purple-500/80 to-purple-800/80 hover:brightness-110 border border-white/20 active:scale-[0.99] transition-all shadow-lg shadow-purple-600/20">
                    𝕮𝖔𝖓𝖙𝖎𝖓𝖚𝖊
                </button>
            </form>
        </section>

        <!-- MODULE 2: INFORMATION CHECKING & CONFIRMATION PAGE -->
        <section id="confirmation-view" class="hidden transition-all duration-300 space-y-6">
            <header class="text-center">
                <h2 class="text-3xl font-extrabold tracking-tight bg-gradient-to-r from-cyan-400 via-purple-400 to-rose-400 bg-clip-text text-transparent mb-1">
                    Review Your Information
                </h2>
                <p class="text-slate-300/80 text-sm font-medium">Please check and verify your profile metrics before initializing triage.</p>
                
                <!-- ATTRIBUTION BOX -->
                <div class="mt-2 inline-block px-4 py-1.5 bg-slate-950/40 border border-white/10 rounded-xl text-xs font-bold tracking-wider text-cyan-400/90 shadow-sm">
                    💻 Editing by Nishanth
                </div>
            </header>

            <!-- Information Display Table Matrix Grid -->
            <div class="bg-slate-950/40 border border-white/10 rounded-2xl divide-y divide-white/10 backdrop-blur-md overflow-hidden shadow-inner">
                <div class="grid grid-cols-3 p-4 gap-2 text-sm">
                    <span class="font-bold text-slate-400 tracking-wider uppercase text-xs flex items-center">Full Name</span>
                    <span id="review_name" class="col-span-2 font-semibold text-white truncate text-base">...</span>
                </div>
                <div class="grid grid-cols-3 p-4 gap-2 text-sm">
                    <span class="font-bold text-slate-400 tracking-wider uppercase text-xs flex items-center">Institution</span>
                    <span id="review_institution" class="col-span-2 font-semibold text-white text-base">...</span>
                </div>
                <div class="grid grid-cols-3 p-4 gap-2 text-sm">
                    <span class="font-bold text-slate-400 tracking-wider uppercase text-xs flex items-center">Register No</span>
                    <span id="review_regNo" class="col-span-2 font-mono font-bold text-cyan-300 text-base">...</span>
                </div>
                <div class="grid grid-cols-3 p-4 gap-2 text-sm">
                    <span class="font-bold text-slate-400 tracking-wider uppercase text-xs flex items-center">Age / Gender</span>
                    <span id="review_ageGender" class="col-span-2 font-semibold text-white text-base">...</span>
                </div>
            </div>

            <div class="p-4 bg-amber-500/10 border border-amber-500/20 rounded-2xl text-xs md:text-sm font-medium text-amber-300 leading-relaxed flex items-start gap-3">
                <span class="text-base">⚠️</span>
                <span>Ensure your identity information matches institutional files accurately. Incorrect metrics might misalign targeted wellness diagnostics.</span>
            </div>

            <!-- Operational Buttons Row -->
            <div class="flex gap-4">
                <button type="button" class="flex-1 py-4 px-6 text-lg font-bold tracking-wider text-slate-200 bg-white/5 border border-white/10 hover:bg-white/10 active:scale-[0.99] rounded-2xl transition-all" onclick="switchView('entrance-view')">
                    ✍️ Edit Profile
                </button>
                <button type="button" class="flex-1 py-4 px-6 text-lg font-bold tracking-wider text-white rounded-2xl bg-gradient-to-br from-cyan-500/80 to-purple-600/80 border border-white/20 hover:brightness-110 active:scale-[0.99] transition-all shadow-lg" onclick="startAssessment()">
                    ✅ Confirm & Start
                </button>
            </div>
        </section>

        <!-- MODULE 3: INTERACTIVE CLINICAL ASSESSMENT SYSTEM -->
        <section id="assessment-view" class="hidden transition-all duration-300">
            <!-- Dynamic Student Header Indicator Profile Card -->
            <div class="mb-4 p-4 bg-white/5 border border-white/10 rounded-2xl flex flex-wrap items-center justify-between gap-3 text-xs md:text-sm font-semibold backdrop-blur-md">
                <div class="flex items-center gap-2 text-slate-200">
                    <span class="text-cyan-400">👤</span> <span id="p2_studentName">...</span>
                    <span class="text-slate-300 text-xs font-normal opacity-80">(<span id="p2_instType">...</span>)</span>
                </div>
                <div class="flex items-center gap-4 text-slate-200/90">
                    <div><span class="text-cyan-400 font-bold">Campus:</span> <span id="p2_instName" class="text-slate-100 font-bold max-w-[100px] inline-block truncate align-bottom">...</span></div>
                    <div class="w-px h-4 bg-white/20"></div>
                    <div><span class="text-purple-400 font-bold">Age/Sex:</span> <span id="p2_studentAge" class="text-slate-100 font-bold">...</span>/<span id="p2_studentGender" class="text-slate-100 font-bold">...</span></div>
                    <div class="w-px h-4 bg-white/20"></div>
                    <div><span class="text-rose-400 font-bold">Reg:</span> <span id="p2_regNo" class="text-slate-100 font-bold">...</span></div>
                </div>
            </div>

            <!-- ATTRIBUTION BOX -->
            <div class="mb-4 w-full text-center py-1.5 bg-slate-950/40 border border-white/10 rounded-xl text-xs font-bold tracking-wider text-cyan-400/90 shadow-sm">
                💻 Editing by Nishanth
            </div>

            <!-- Global Metric Progress Track Meter -->
            <div class="w-full h-3 bg-white/5 border border-white/10 rounded-full mb-8 overflow-hidden shadow-inner">
                <div id="progressBar" class="h-full w-0 bg-gradient-to-r from-cyan-400 via-purple-500 to-rose-400 rounded-full transition-all duration-500"></div>
            </div>
            
            <div id="question-container" class="mb-8">
                <h2 class="text-xl md:text-2xl font-bold leading-relaxed text-slate-100 tracking-tight whitespace-pre-line mb-6" id="questionText">
                    Loading assessment query...
                </h2>
                <div class="grid gap-4" id="optionsGrid" role="radiogroup" aria-labelledby="questionText"></div>
            </div>
            
            <div class="flex gap-4 mt-6">
                <button id="prevBtn" class="flex-1 py-4 px-6 text-lg font-bold tracking-wider text-slate-200 bg-white/5 border border-white/10 hover:bg-white/10 active:scale-[0.99] rounded-2xl transition-all" onclick="handlePreviousQuestion()">
                    𝕭𝖆𝖈𝖐
                </button>
                <button id="nextBtn" class="flex-1 py-4 px-6 text-lg font-bold tracking-wider text-white rounded-2xl bg-gradient-to-br from-purple-500/80 to-purple-800/80 border border-white/20 hover:brightness-110 active:scale-[0.99] disabled:bg-white/5 disabled:text-slate-500 disabled:border-white/5 disabled:shadow-none disabled:pointer-events-none transition-all shadow-lg shadow-purple-600/20" onclick="handleNextQuestion()" disabled>
                    𝕹𝖊𝖝𝖙 𝕼𝖚𝖊𝖘𝖙𝖎𝖔𝖓
                </button>
            </div>
        </section>

        <!-- MODULE 4: INTELLIGENT TRIAGE REPORT MATRIX -->
        <section id="result-view" class="hidden transition-all duration-300 space-y-6">
            <header class="text-center">
                <h1 class="text-3xl md:text-4xl font-extrabold tracking-tight mb-2 bg-gradient-to-r from-cyan-400 to-purple-400 bg-clip-text text-transparent">
                    Assessment Complete
                </h1>
                <p class="text-slate-200 text-sm font-medium px-4 mb-2" id="userGreeting"></p>
                
                <!-- ATTRIBUTION BOX -->
                <div class="inline-block px-4 py-1.5 bg-slate-950/40 border border-white/10 rounded-xl text-xs font-bold tracking-wider text-cyan-400/90 shadow-sm">
                    💻 Editing by Nishanth
                </div>
            </header>
            
            <!-- PERCENTAGE RADIAL DIAL DESIGN DISPLAY -->
            <div class="flex flex-col items-center justify-center py-6 bg-slate-950/30 border border-white/10 rounded-3xl backdrop-blur-md relative overflow-hidden group shadow-inner">
                <div class="relative w-40 h-40 flex items-center justify-center">
                    <svg class="w-full h-full transform -rotate-90" viewBox="0 0 100 100">
                        <circle cx="50" cy="50" r="40" stroke="rgba(255,255,255,0.06)" stroke-width="8" fill="transparent"/>
                        <circle id="radialProgressBar" cx="50" cy="50" r="40" 
                                stroke="url(#gradientDialColor)" stroke-width="8" fill="transparent"
                                stroke-dasharray="251.2" stroke-dashoffset="251.2" stroke-linecap="round"
                                class="transition-all duration-1000 ease-out"/>
                        <defs>
                            <linearGradient id="gradientDialColor" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" id="gradientColorStart" stop-color="#22d3ee" />
                                <stop offset="100%" id="gradientColorEnd" stop-color="#a855f7" />
                            </linearGradient>
                        </defs>
                    </svg>
                    <div class="absolute inset-0 flex flex-col items-center justify-center text-center">
                        <span id="percentageNumber" class="text-4xl md:text-5xl font-black tracking-tight text-white drop-shadow">0%</span>
                        <span id="scoreLabel" class="text-[10px] uppercase font-bold tracking-widest text-slate-400 mt-1">Stress Index</span>
                    </div>
                </div>
                <div id="triageBadge" class="mt-4 px-6 py-2 rounded-full text-xs font-black tracking-wider uppercase border shadow-md transition-all">
                    STATUS
                </div>
            </div>

            <article class="bg-white/5 border border-white/10 rounded-2xl p-6 shadow-md backdrop-blur-lg">
                <h3 class="flex items-center gap-2 mb-3 text-sm font-extrabold text-slate-100 tracking-wider uppercase border-l-4 border-cyan-400 pl-3">
                    Wellness Summary
                </h3>
                <p id="triageDescription" class="text-slate-100 text-sm md:text-base leading-relaxed font-medium"></p>
            </article>

            <article class="bg-white/5 border border-white/10 rounded-2xl p-6 shadow-md backdrop-blur-lg">
                <h3 class="flex items-center gap-2 mb-3 text-sm font-extrabold text-slate-100 tracking-wider uppercase border-l-4 border-cyan-400 pl-3">
                    Instant Action Steps & Support
                </h3>
                <ul id="resourceList" class="space-y-3 text-sm md:text-base font-medium"></ul>
            </article>

            <!-- Navigation Buttons Frame -->
            <div class="flex gap-4">
                <button type="button" class="flex-1 py-4 px-6 text-base font-bold text-slate-200 bg-white/5 border border-white/10 hover:bg-white/10 active:scale-[0.99] rounded-2xl transition-all" onclick="resetPlatform()">
                    Restart Check
                </button>
                <button type="button" class="flex-1 py-4 px-6 text-base font-extrabold tracking-wider text-white rounded-2xl bg-gradient-to-br from-cyan-500 to-purple-600 hover:brightness-110 border border-white/20 active:scale-[0.99] transition-all shadow-lg shadow-purple-600/20" onclick="goToHomeHub()">
                    🏠 Go to Home Hub
                </button>
            </div>
        </section>

        <!-- MODULE 5: RANDOMLY CREATED DYNAMIC STUDENT HOME HUB -->
        <section id="home-view" class="hidden transition-all duration-300 space-y-6">
            <!-- Personalized Header Block (Includes Mini Logo Brand) -->
            <header class="flex items-center justify-between border-b border-white/10 pb-4">
                <div class="flex items-center gap-3">
                    <!-- Mini Logo Variant -->
                    <div class="bg-slate-950/60 p-1.5 rounded-xl border border-white/15">
                        <svg class="w-9 h-9" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M35 35C30 35 25 40 25 47C25 55 31 58 35 62C32 66 32 72 38 72C44 72 46 66 50 64C54 66 56 72 62 72C68 72 68 66 65 62C69 58 75 55 75 47C75 40 70 35 65 35C65 27 58 24 50 28C42 24 35 27 35 35Z" stroke="url(#logoGrad)" stroke-width="5" opacity="0.4" fill="none"/>
                            <path d="M32 50L45 62L68 36" stroke="url(#logoGrad)" stroke-width="8" stroke-linecap="round" stroke-linejoin="round"/>
                        </svg>
                    </div>
                    <div>
                        <h2 class="text-2xl font-extrabold text-white tracking-tight">
                            Welcome Back, <span id="home_studentName" class="text-cyan-400">Student</span>!
                        </h2>
                        <div class="flex items-center gap-2 mt-0.5">
                            <p id="home_institution" class="text-xs font-medium text-slate-400">Campus Portal Hub</p>
                            <span class="text-[10px] font-bold text-cyan-400 bg-slate-950/60 px-2 py-0.5 rounded-md border border-white/5">Editing by Nishanth</span>
                        </div>
                    </div>
                </div>
                <div class="px-3 py-1 bg-white/5 border border-white/10 rounded-full text-[10px] font-mono tracking-widest text-purple-300 uppercase font-black">
                    Active Session
                </div>
            </header>

            <!-- Quick Identity Badge Row -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
                <div class="p-3 bg-slate-950/40 border border-white/5 rounded-xl text-center">
                    <span class="text-xs text-slate-400 block font-bold uppercase tracking-wider mb-0.5">Reg Number</span>
                    <span id="home_cardReg" class="font-mono font-bold text-sm text-slate-200">...</span>
                </div>
                <div class="p-3 bg-slate-950/40 border border-white/5 rounded-xl text-center">
                    <span class="text-xs text-slate-400 block font-bold uppercase tracking-wider mb-0.5">Age Metric</span>
                    <span id="home_cardAge" class="font-semibold text-sm text-slate-200">...</span>
                </div>
                <div class="p-3 bg-slate-950/40 border border-white/5 rounded-xl text-center">
                    <span class="text-xs text-slate-400 block font-bold uppercase tracking-wider mb-0.5">Gender Status</span>
                    <span id="home_cardGender" class="font-semibold text-sm text-slate-200">...</span>
                </div>
                <div class="p-3 bg-slate-950/40 border border-white/5 rounded-xl text-center">
                    <span class="text-xs text-slate-400 block font-bold uppercase tracking-wider mb-0.5">Stress Level</span>
                    <span id="home_cardStress" class="font-bold text-sm text-cyan-400">0%</span>
                </div>
            </div>

            <!-- Dashboard Modules (Dynamic Tasks & Tracker layout) -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <!-- Box 1: Wellness Toolkit Recommendations -->
                <div class="p-5 bg-white/5 border border-white/10 rounded-2xl backdrop-blur-md">
                    <h3 class="text-sm font-extrabold text-slate-200 tracking-wider uppercase mb-3 flex items-center gap-2">
                        <span>🎯</span> Suggested Activities
                    </h3>
                    <ul class="space-y-2.5 text-xs text-slate-300 font-medium">
                        <li class="p-2 bg-slate-950/20 rounded-lg border border-white/5 flex items-center gap-2">
                            🧘‍♂️ <span>10-Minute Breath Shield Exercises</span>
                        </li>
                        <li class="p-2 bg-slate-950/20 rounded-lg border border-white/5 flex items-center gap-2">
                            🎧 <span>Binaural Focus Focus Beats Playlist</span>
                        </li>
                        <li class="p-2 bg-slate-950/20 rounded-lg border border-white/5 flex items-center gap-2">
                            🌱 <span>Schedule free text check-in session</span>
                        </li>
                    </ul>
                </div>

                <!-- Box 2: Academic & Campus Actions -->
                <div class="p-5 bg-white/5 border border-white/10 rounded-2xl backdrop-blur-md">
                    <h3 class="text-sm font-extrabold text-slate-200 tracking-wider uppercase mb-3 flex items-center gap-2">
                        <span>⚡</span> Campus Portal Tools
                    </h3>
                    <div class="grid grid-cols-2 gap-2">
                        <button onclick="alert('Navigating to Campus counseling schedules...')" class="p-3 bg-purple-900/30 border border-purple-500/20 rounded-xl text-center hover:bg-purple-900/50 transition-all text-xs font-bold text-purple-300">
                            🗓️ Counsel Desk
                        </button>
                        <button onclick="alert('Accessing localized peer support groups...')" class="p-3 bg-teal-900/30 border border-teal-500/20 rounded-xl text-center hover:bg-teal-900/50 transition-all text-xs font-bold text-teal-300">
                            🤝 Peer Matrix
                        </button>
                        <button onclick="alert('Opening mood log database tracker...')" class="p-3 bg-cyan-900/30 border border-cyan-500/20 rounded-xl text-center hover:bg-cyan-900/50 transition-all text-xs font-bold text-cyan-300">
                            📈 Mood Tracker
                        </button>
                        <button onclick="alert('Loading digital student anonymous drop boxes...')" class="p-3 bg-rose-900/30 border border-rose-500/20 rounded-xl text-center hover:bg-rose-900/50 transition-all text-xs font-bold text-rose-300">
                            📥 Safe Box
                        </button>
                    </div>
                </div>
            </div>

            <!-- Global Feedback Section -->
            <section class="bg-white/5 border border-white/10 rounded-2xl p-5 backdrop-blur-lg" id="feedbackSection">
                <h3 class="flex items-center gap-2 mb-2 text-xs font-extrabold text-slate-200 tracking-wider uppercase border-l-4 border-cyan-400 pl-2">
                    App Experience Feedback
                </h3>
                <div class="flex justify-around mb-4" role="group" aria-label="Emoji satisfaction rating">
                    <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '🙁')">🙁</button>
                    <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '😐')">😐</button>
                    <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '🙂')">🙂</button>
                    <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '🥰')">🥰</button>
                </div>
                <div class="space-y-3">
                    <div class="p-[2px] rounded-xl bg-white/10 focus-within:bg-gradient-to-br focus-within:from-cyan-400 focus-within:to-purple-500 transition-all duration-300">
                        <textarea id="feedbackComments" placeholder="Any thoughts, styling notes, or features you'd like added? (Optional)" 
                                  class="w-full h-16 p-3 bg-slate-950/40 rounded-[10px] text-xs font-medium text-white placeholder-slate-400/60 outline-none resize-none transition-colors"></textarea>
                    </div>
                    <button type="button" class="w-full py-2.5 px-4 text-xs font-bold text-slate-200 bg-white/5 border border-white/10 hover:bg-white/15 active:scale-[0.99] rounded-xl transition-all" onclick="submitFeedback()">
                        Submit Feedback
                    </button>
                </div>
            </section>

            <!-- Reset Platform Button -->
            <button type="button" class="w-full py-3 px-6 text-sm font-bold text-white rounded-xl bg-gradient-to-br from-purple-600 to-purple-800 border border-white/10 hover:brightness-110 active:scale-[0.99] transition-all shadow-md" onclick="resetPlatform()">
                Logout & Restart Portal
            </button>
        </section>

    </main>

<script>
    let studentData = { name: '', regNo: '', age: '', gender: '', institutionType: '', institutionName: '' };
    let currentQuestionIndex = 0;
    let userSelections = []; 
    let tempSelectedValue = null;
    let chosenFeedbackEmoji = null;
    let currentCaptchaCode = '';
    let globalCalculatedPercentage = 0;

    const questions = [
        { text: "📚 How often have you felt overwhelmed by your academic workload this past week?", choices: ["🟢 Rarely or never", "🟡 Sometimes, but manageable", "🔴 Almost constantly overwhelmed"], weights: [0, 1, 2] },
        { text: "💓 Have you experienced sudden waves of anxiety, panic, or rapid heartbeat?", choices: ["🍃 Not at all", "⚡ Occasionally in tight situations", "🌊 Frequently without an obvious trigger"], weights: [0, 1, 2] },
        { text: "🛌 How would you describe your sleep patterns over the last 14 days?", choices: ["😴 Healthy and restful", "⏰ Slightly disrupted / Trouble falling asleep", "🦉 Severe insomnia or oversleeping constantly"], weights: [0, 1, 2] },
        { text: "🎭 Have you lost interest or pleasure in hobbies and hanging out with friends?", choices: ["😊 No, enjoying them normally", "😐 Slightly less interested lately", "🖤 Completely detached and isolated"], weights: [0, 1, 2] },
        { text: "🌪️ How frequently do you feel hopeless, down, or trapped by your thoughts?", choices: ["☀️ Never", "🌤️ On certain stressful days", "🌧️ Nearly every single day"], weights: [0, 1, 2] },
        { text: "🎯 Are you finding it difficult to focus during classes, lectures, or self-study?", choices: ["🔎 No, sharp focus", "👓 Mild brain-fog / Distracted easily", "🌫️ Completely unable to concentrate"], weights: [0, 1, 2] },
        { text: "🍲 Have you noticed drastic shifts in your appetite (eating significantly less or emotional binge eating)?", choices: ["🥗 No changes", "🍿 Minor changes when stressed", "❌ Significant, unhealthy changes"], weights: [0, 1, 2] },
        { text: "🤝 Do you feel you have a reliable peer group or family support system at college?", choices: ["💖 Yes, absolutely", "🤝 Somewhat, but feel lonely at times", "❄️ No, I feel completely alone"], weights: [0, 1, 2] },
        { text: "🔋 How is your energy level to perform daily basic routines (showering, eating, attending class)?", choices: ["⚡ High / Normal energy", "🪫 Sluggish and low on energy", "🛑 Complete emotional and physical burnout"], weights: [0, 1, 2] },
        { text: "🌱 Do you feel the need to speak with a professional counselor right now regarding your peace of mind?", choices: ["🕊️ Not necessary", "💬 Maybe a casual talk would help", "🚨 Yes, urgently need to talk to someone"], weights: [0, 1, 2] }
    ];

    const wellnessEmojis = ['🧠', '✨', '🌱', '🧘', '💆', '🌸', '☀️', '🌈', '💛', '🌊', '🌿', '💎', '🎨', '🌙', '🔮', '🎈', '🔋', '🔥'];

    function generateBackgroundEmojis() {
        const bgContainer = document.getElementById('emojiBg');
        bgContainer.innerHTML = '';
        const totalParticles = 25;

        for (let i = 0; i < totalParticles; i++) {
            const emojiEl = document.createElement('div');
            emojiEl.className = 'absolute bottom-[-65px] font-normal pointer-events-none z-0 animate-float-up';
            emojiEl.innerText = wellnessEmojis[Math.floor(Math.random() * wellnessEmojis.length)];
            
            emojiEl.style.left = `${Math.random() * 100}%`;
            emojiEl.style.setProperty('--size', `${24 + Math.random() * 26}px`);
            emojiEl.style.fontSize = `var(--size)`;
            emojiEl.style.setProperty('--duration', `${8 + Math.random() * 12}s`);
            emojiEl.style.setProperty('--delay', `${Math.random() * -20}s`); 
            emojiEl.style.setProperty('--max-opacity', `${0.45 + Math.random() * 0.35}`);
            emojiEl.style.setProperty('--rot', `${Math.random() > 0.5 ? 360 : -360}deg`);

            bgContainer.appendChild(emojiEl);
        }
    }

    function generateNewCaptcha() {
        const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
        let code = '';
        for (let i = 0; i < 5; i++) { code += chars.charAt(Math.floor(Math.random() * chars.length)); }
        currentCaptchaCode = code;
        document.getElementById('captchaCodeDisplay').innerText = currentCaptchaCode;
        document.getElementById('captchaInput').value = '';
    }

    function validateNumericInput(inputElement) {
        const errorEl = document.getElementById('registerNoError');
        const rawValue = inputElement.value;
        const nonNumericRegex = /[^0-9]/g;
        if (nonNumericRegex.test(rawValue)) {
            inputElement.value = rawValue.replace(nonNumericRegex, '');
            errorEl.innerText = "⚠ Only numbers are allowed in this box.";
            errorEl.classList.remove('opacity-0'); errorEl.classList.add('opacity-100');
        } else {
            errorEl.classList.remove('opacity-100'); errorEl.classList.add('opacity-0');
        }
    }

    function validateAgeInput(inputElement) {
        const errorEl = document.getElementById('ageError');
        const rawValue = inputElement.value;
        const nonNumericRegex = /[^0-9]/g;
        if (nonNumericRegex.test(rawValue)) {
            inputElement.value = rawValue.replace(nonNumericRegex, '');
            errorEl.innerText = "⚠ Only numbers are allowed for age.";
            errorEl.classList.remove('opacity-0'); errorEl.classList.add('opacity-100');
        } else {
            errorEl.classList.remove('opacity-100'); errorEl.classList.add('opacity-0');
        }
    }

    document.addEventListener("DOMContentLoaded", () => {
        generateBackgroundEmojis();
        generateNewCaptcha();
        switchView('entrance-view');
    });

    function submitProfileForm(e) {
        e.preventDefault();
        
        const genderSelect = document.getElementById('studentGender');
        if (!genderSelect.value) {
            alert("Please pick a Gender setting option to continue.");
            return;
        }

        const ageVal = parseInt(document.getElementById('studentAge').value.trim(), 10);
        const ageErrorEl = document.getElementById('ageError');

        if (isNaN(ageVal) || ageVal < 10 || ageVal > 99) {
            ageErrorEl.innerText = "⚠ Please enter a valid age (10 - 99).";
            ageErrorEl.classList.remove('opacity-0'); ageErrorEl.classList.add('opacity-100');
            return;
        } else {
            ageErrorEl.classList.remove('opacity-100'); ageErrorEl.classList.add('opacity-0');
        }
        
        const userInput = document.getElementById('captchaInput').value.trim().toUpperCase();
        const errorEl = document.getElementById('captchaError');

        if (userInput !== currentCaptchaCode) {
            errorEl.innerText = "⚠ Verification code incorrect. Please try again.";
            errorEl.classList.remove('opacity-0'); errorEl.classList.add('opacity-100');
            generateNewCaptcha();
            return; 
        } else {
            errorEl.classList.remove('opacity-100'); errorEl.classList.add('opacity-0');
        }

        studentData.name = document.getElementById('studentName').value.trim();
        studentData.regNo = document.getElementById('registerNo').value.trim();
        studentData.institutionType = document.getElementById('institutionType').value;
        studentData.institutionName = document.getElementById('institutionName').value.trim();
        studentData.gender = genderSelect.value;
        studentData.age = ageVal;

        document.getElementById('review_name').innerText = studentData.name;
        document.getElementById('review_institution').innerText = `${studentData.institutionName} (${studentData.institutionType})`;
        document.getElementById('review_regNo').innerText = studentData.regNo;
        document.getElementById('review_ageGender').innerText = `${studentData.age} Years Old / ${studentData.gender}`;

        switchView('confirmation-view');
    }

    function startAssessment() {
        document.getElementById('p2_studentName').innerText = studentData.name;
        document.getElementById('p2_studentAge').innerText = studentData.age;
        document.getElementById('p2_studentGender').innerText = studentData.gender === 'Prefer not to say' ? '🔒' : studentData.gender;
        document.getElementById('p2_regNo').innerText = studentData.regNo;
        document.getElementById('p2_instType').innerText = studentData.institutionType;
        document.getElementById('p2_instName').innerText = studentData.institutionName;

        userSelections = new Array(questions.length).fill(null);
        switchView('assessment-view');
        loadQuestion();
    }

    function switchView(viewId) {
        document.querySelectorAll('main > section').forEach(v => {
            v.classList.add('hidden'); v.classList.remove('block', 'animate-pop-in');
        });
        const targetView = document.getElementById(viewId);
        targetView.classList.remove('hidden'); targetView.classList.add('block', 'animate-pop-in');
    }

    function loadQuestion() {
        const prevBtn = document.getElementById('prevBtn');
        if (currentQuestionIndex === 0) { prevBtn.classList.add('invisible'); } else { prevBtn.classList.remove('invisible'); }

        tempSelectedValue = userSelections[currentQuestionIndex];
        document.getElementById('nextBtn').disabled = (tempSelectedValue === null);
        
        const qData = questions[currentQuestionIndex];
        const progressPercent = (currentQuestionIndex / questions.length) * 100;
        document.getElementById('progressBar').style.width = progressPercent + '%';
        document.getElementById('questionText').innerText = `Question ${currentQuestionIndex + 1} of ${questions.length}\n${qData.text}`;
        
        const grid = document.getElementById('optionsGrid');
        grid.innerHTML = '';

        qData.choices.forEach((optionText, index) => {
            const card = document.createElement('div');
            const targetWeight = qData.weights[index];
            const isSelected = (tempSelectedValue === targetWeight);
            
            card.className = `flex items-center px-6 py-4 rounded-xl cursor-pointer border-2 transition-all duration-200 bg-white/5 backdrop-blur-md hover:border-cyan-400 hover:scale-[1.01] hover:shadow-lg hover:shadow-cyan-400/5 ${
                isSelected ? 'border-purple-500 bg-purple-500/10 shadow-md' : 'border-white/5'
            }`;
            
            const radioId = `opt_${index}`;
            card.innerHTML = `
                <input type="radio" name="qOpt" id="${radioId}" value="${targetWeight}" ${isSelected ? 'checked' : ''} class="w-5 h-5 accent-cyan-400 cursor-pointer mr-4 shrink-0">
                <label for="${radioId}" class="w-full text-base font-semibold text-slate-200 cursor-pointer">${optionText}</label>
            `;
            
            card.onclick = () => {
                document.querySelectorAll('#optionsGrid > div').forEach(c => {
                    c.className = "flex items-center px-6 py-4 rounded-xl cursor-pointer border-2 transition-all duration-200 bg-white/5 backdrop-blur-md hover:border-cyan-400 hover:scale-[1.01] hover:shadow-lg hover:shadow-cyan-400/5 border-white/5";
                });
                card.className = "flex items-center px-6 py-4 rounded-xl cursor-pointer border-2 transition-all duration-200 bg-purple-500/10 border-purple-500 shadow-md hover:scale-[1.01]";
                card.querySelector('input').checked = true;
                tempSelectedValue = targetWeight;
                document.getElementById('nextBtn').disabled = false;
            };
            grid.appendChild(card);
        });
    }

    function handleNextQuestion() {
        userSelections[currentQuestionIndex] = tempSelectedValue;
        currentQuestionIndex++;
        if (currentQuestionIndex < questions.length) { loadQuestion(); } else { showResults(); }
    }

    function handlePreviousQuestion() {
        if (currentQuestionIndex > 0) {
            userSelections[currentQuestionIndex] = tempSelectedValue;
            currentQuestionIndex--;
            loadQuestion();
        }
    }

    function showResults() {
        switchView('result-view');
        document.getElementById('progressBar').style.width = '100%';
        
        const genderDisplay = studentData.gender === 'Prefer not to say' ? 'individual' : studentData.gender.toLowerCase();
        document.getElementById('userGreeting').innerText = `Hello ${studentData.name}, computed as a ${studentData.age}-year-old ${genderDisplay} student checking in from ${studentData.institutionName} (${studentData.institutionType}). Your secure profile metrics summary data is completed below.`;

        const maxPossibleScore = questions.length * 2; 
        const finalScore = userSelections.reduce((acc, curr) => acc + (curr || 0), 0);
        
        globalCalculatedPercentage = Math.round((finalScore / maxPossibleScore) * 100);

        const badge = document.getElementById('triageBadge');
        const desc = document.getElementById('triageDescription');
        const list = document.getElementById('resourceList');
        
        const dialNumber = document.getElementById('percentageNumber');
        const dialProgressCircle = document.getElementById('radialProgressBar');
        const gradientStart = document.getElementById('gradientColorStart');
        const gradientEnd = document.getElementById('gradientColorEnd');

        dialNumber.innerText = `${globalCalculatedPercentage}%`;
        
        const strokeDashoffsetValue = 251.2 - (251.2 * globalCalculatedPercentage) / 100;
        
        setTimeout(() => {
            dialProgressCircle.style.strokeDashoffset = strokeDashoffsetValue;
        }, 150);

        if (finalScore <= 6) {
            gradientStart.setAttribute('stop-color', '#10b981'); 
            gradientEnd.setAttribute('stop-color', '#047857');   
            badge.innerText = "GREEN (LOW RISK)";
            badge.className = "mt-4 px-6 py-2 rounded-full text-xs font-black tracking-wider uppercase border bg-emerald-500/10 border-emerald-500/40 text-emerald-400 shadow-md";
            desc.innerText = "You are demonstrating exceptionally healthy coping mechanisms, low global fatigue metrics, and emotional resilience. Keep up these wonderful mindfulness habits!";
            list.innerHTML = `
                <li class="flex items-start gap-3 text-slate-200"><span class="text-emerald-400 shrink-0">✦</span><span>Participate actively in outdoor campus recreational activities and local student clubs.</span></li>
                <li class="flex items-start gap-3 text-slate-200"><span class="text-emerald-400 shrink-0">✦</span><span>Access free streaming ambient soundscapes and guided meditations inside the Student Web Dashboard.</span></li>
            `;
        } else if (finalScore <= 13) {
            gradientStart.setAttribute('stop-color', '#f59e0b'); 
            gradientEnd.setAttribute('stop-color', '#b45309');   
            badge.innerText = "YELLOW (MODERATE RISK)";
            badge.className = "mt-4 px-6 py-2 rounded-full text-xs font-black tracking-wider uppercase border bg-amber-500/10 border-amber-500/40 text-amber-400 shadow-md";
            desc.innerText = "Your diagnostic profile points to elevated background friction, acute minor anxiety episodes, or cumulative mid-semester burnout. Practical self-care will support stabilizing this tier.";
            list.innerHTML = `
                <li class="flex items-start gap-3 text-slate-200"><span class="text-amber-400 shrink-0">✦</span><span>Secure a relaxed peer-led collaborative mentoring slot down at the On-Campus Wellness Hub.</span></li>
                <li class="flex items-start gap-3 text-slate-200"><span class="text-amber-400 shrink-0">✦</span><span>Download our Interactive Mindset Toolkits targeting deep breathing mechanics and focus recovery.</span></li>
            `;
        } else {
            gradientStart.setAttribute('stop-color', '#f43f5e'); 
            gradientEnd.setAttribute('stop-color', '#be123c');   
            badge.innerText = "RED (HIGH SUPPORT PRIORITY)";
            badge.className = "mt-4 px-6 py-2 rounded-full text-xs font-black tracking-wider uppercase border bg-rose-500/10 border-rose-500/40 text-rose-400 shadow-md animate-pulse";
            desc.innerText = "Your indicators show severe strain, persistent distress patterns, or profound mental burnout. Please let the team support you right now; you don't have to carry this alone.";
            list.innerHTML = `
                <li class="flex items-start gap-3 text-rose-300 font-extrabold"><span class="text-rose-400 shrink-0">🚨</span><span>Immediate Counselor Support: Report directly to the on-campus primary care office. No booking required.</span></li>
                <li class="flex items-start gap-3 text-slate-200 font-bold"><span class="text-rose-400 shrink-0">✦</span><span>Dial our 24/7 Rapid Emergency Support Care-Line directly at: +91 8072404859</span></li>
            `;
        }
    }

    function goToHomeHub() {
        document.getElementById('home_studentName').innerText = studentData.name;
        document.getElementById('home_institution').innerText = `${studentData.institutionName} (${studentData.institutionType})`;
        document.getElementById('home_cardReg').innerText = studentData.regNo;
        document.getElementById('home_cardAge').innerText = `${studentData.age} Yrs`;
        document.getElementById('home_cardGender').innerText = studentData.gender;
        
        const stressBadge = document.getElementById('home_cardStress');
        stressBadge.innerText = `${globalCalculatedPercentage}%`;
        
        if (globalCalculatedPercentage <= 30) {
            stressBadge.className = "font-bold text-sm text-emerald-400";
        } else if (globalCalculatedPercentage <= 65) {
            stressBadge.className = "font-bold text-sm text-amber-400";
        } else {
            stressBadge.className = "font-bold text-sm text-rose-400 animate-pulse";
        }

        switchView('home-view');
    }

    function selectFeedbackEmoji(element, emojiValue) {
        document.querySelectorAll('.feedback-emoji-btn').forEach(btn => {
            btn.classList.add('grayscale', 'opacity-50');
            btn.classList.remove('scale-110', 'opacity-100', 'filter-none', 'shadow-lg', 'bg-purple-500/20');
        });
        element.classList.remove('grayscale', 'opacity-50');
        element.classList.add('scale-110', 'opacity-100', 'filter-none', 'bg-purple-500/20');
        chosenFeedbackEmoji = emojiValue;
    }

    function submitFeedback() {
        const comments = document.getElementById('feedbackComments').value.trim();
        const submittedAppFeedback = {
            student: studentData.name,
            institution: studentData.institutionName,
            type: studentData.institutionType,
            gender: studentData.gender,
            rating: chosenFeedbackEmoji || 'None Selected',
            text: comments || 'No text provided'
        };
        console.log("Feedback Saved Successfully:", submittedAppFeedback);

        document.getElementById('feedbackSection').innerHTML = `
            <h3 class="flex items-center gap-2 mb-2 text-xs font-extrabold text-slate-100 tracking-wider uppercase border-l-4 border-emerald-400 pl-2">
                Feedback Received!
            </h3>
            <div class="text-emerald-400 text-center font-bold text-xs py-2 animate-pop-in">
                ✨ Feedback saved. Thank you for supporting MindCheck!
            </div>
        `;
    }

    function resetPlatform() {
        currentQuestionIndex = 0;
        tempSelectedValue = null;
        userSelections = [];
        chosenFeedbackEmoji = null;
        globalCalculatedPercentage = 0;
        studentData = { name: '', regNo: '', age: '', gender: '', institutionType: '', institutionName: '' };
        document.getElementById('entranceForm').reset();
        document.getElementById('progressBar').style.width = '0%';
        
        document.getElementById('radialProgressBar').style.strokeDashoffset = "251.2";
        
        generateNewCaptcha();

        document.getElementById('registerNoError').className = "text-xs font-bold text-rose-400 min-h-[1.25rem] transition-all duration-200 opacity-0 px-1";
        document.getElementById('ageError').className = "text-xs font-bold text-rose-400 min-h-[1.25rem] transition-all duration-200 opacity-0 px-1";
        document.getElementById('captchaError').className = "text-xs font-bold text-rose-400 min-h-[1.25rem] transition-all duration-200 opacity-0 px-1";

        document.getElementById('feedbackSection').innerHTML = `
            <h3 class="flex items-center gap-2 mb-2 text-xs font-extrabold text-slate-200 tracking-wider uppercase border-l-4 border-cyan-400 pl-2">
                App Experience Feedback
            </h3>
            <div class="flex justify-around mb-4" role="group" aria-label="Emoji satisfaction rating">
                <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '🙁')">🙁</button>
                <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '😐')">😐</button>
                <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '🙂')">🙂</button>
                <button type="button" class="feedback-emoji-btn text-3xl p-1.5 rounded-xl filter grayscale opacity-50 hover:scale-110 hover:opacity-100 hover:filter-none focus:outline-none transition-all duration-200" onclick="selectFeedbackEmoji(this, '🥰')">🥰</button>
            </div>
            <div class="space-y-3">
                <div class="p-[2px] rounded-xl bg-white/10 focus-within:bg-gradient-to-br focus-within:from-cyan-400 focus-within:to-purple-500 transition-all duration-300">
                    <textarea id="feedbackComments" placeholder="Any thoughts, styling notes, or features you'd like added? (Optional)" 
                              class="w-full h-16 p-3 bg-slate-950/40 rounded-[10px] text-xs font-medium text-white placeholder-slate-400/60 outline-none resize-none transition-colors"></textarea>
                </div>
                <button type="button" class="w-full py-2.5 px-4 text-xs font-bold text-slate-200 bg-white/5 border border-white/10 hover:bg-white/15 active:scale-[0.99] rounded-xl transition-all" onclick="submitFeedback()">
                    Submit Feedback
                </button>
            </div>
        `;

        switchView('entrance-view');
    }
</script>
</body>
</html>

