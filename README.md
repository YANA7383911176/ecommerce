# ecommerce
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AURA — Intelligent Skincare</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts for Editorial Aesthetic -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@1,300;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        .serif-italic {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
        }
    </style>
</head>
<body class="bg-[#FAF9F6] text-stone-800 antialiased selection:bg-stone-200">

    <!-- Announcement Bar -->
    <div class="bg-stone-900 text-[#FAF9F6] text-[10px] sm:text-xs tracking-widest uppercase py-2 text-center px-4">
        Complimentary shipping on orders over $50 • 3 free samples with every ritual
    </div>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-[#FAF9F6]/80 backdrop-blur-md border-b border-stone-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <!-- Mobile Menu Toggle (Decorative) -->
            <button class="md:hidden text-stone-700 hover:text-stone-900">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" /></svg>
            </button>
            
            <!-- Desktop Navigation -->
            <nav class="hidden md:flex space-x-8 text-xs uppercase tracking-widest font-medium text-stone-600">
                <a href="#shop" class="hover:text-stone-900 transition">Shop All</a>
                <a href="#blueprint" class="hover:text-stone-900 transition">The Blueprint</a>
                <a href="#philosophy" class="hover:text-stone-900 transition">Our Philosophy</a>
            </nav>

            <!-- Brand Logo -->
            <div class="text-2xl tracking-[0.25em] font-light uppercase text-stone-900 absolute left-1/2 -translate-x-1/2 md:static md:translate-x-0">
                Aura
            </div>

            <!-- Bag Utility Icon -->
            <div class="flex items-center">
                <button class="relative p-2 text-stone-700 hover:text-stone-900 transition">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5"><path stroke-linecap="round" stroke-linejoin="round" d="M15.75 10.5V6a3.75 3.75 0 1 0-7.5 0v4.5m11.356-1.993 1.263 12c.07.665-.45 1.243-1.119 1.243H4.25a1.125 1.125 0 0 1-1.12-1.243l1.264-12A1.125 1.125 0 0 1 5.513 7.5h12.974c.576 0 1.059.435 1.119 1.007ZM8.625 10.5a.375.375 0 1 1-.75 0 .375.375 0 0 1 .75 0Zm7.5 0a.375.375 0 1 1-.75 0 .375.375 0 0 1 .75 0Z" /></svg>
                    <span class="absolute top-1 right-1 bg-stone-800 text-[#FAF9F6] text-[9px] w-3.5 h-3.5 rounded-full flex items-center justify-center font-bold">0</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <main>
        <section class="relative bg-[#EAE6DF] overflow-hidden">
            <div class="max-w-7xl mx-auto lg:grid lg:grid-cols-12 lg:gap-8 min-h-[calc(100vh-4rem)] items-center px-4 sm:px-6 lg:px-8 py-16 lg:py-0">
                
                <!-- Hero Text Content -->
                <div class="lg:col-span-5 flex flex-col justify-center z-10 space-y-6 max-w-xl">
                    <span class="text-xs font-semibold tracking-[0.2em] uppercase text-stone-500">Biocompatible Science</span>
                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-light tracking-tight text-stone-900 leading-[1.15]">
                        Formulated for <br />
                        <span class="serif-italic text-stone-600 text-5xl sm:text-6xl lg:text-7xl">cellular clarity.</span>
                    </h1>
                    <p class="text-stone-600 text-sm sm:text-base leading-relaxed font-light">
                        Botanical active elements engineered to cooperate directly with your skin's natural barrier. Zero fillers, no synthetic fragrances, just transparent clean skin health.
                    </p>
                    <div class="pt-4">
                        <a href="#shop" class="inline-flex items-center space-x-3 bg-stone-900 text-[#FAF9F6] px-8 py-4 uppercase tracking-widest text-xs font-medium hover:bg-stone-800 transition shadow-xs">
                            <span>Explore The Formulations</span>
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" /></svg>
                        </a>
                    </div>
                </div>
                
                <!-- Hero Visual Media -->
                <div class="mt-12 lg:mt-0 lg:col-span-7 relative h-[400px] sm:h-[550px] lg:h-full w-full flex items-center justify-center">
                    <div class="absolute inset-0 bg-[#E3ded7] rounded-tl-[100px] rounded-br-[100px] transform rotate-1 scale-95 pointer-events-none"></div>
                    <img 
                        src="https://images.unsplash.com/photo-1601049541289-9b1b7bbbfe19?auto=format&fit=crop&q=80&w=1000" 
                        alt="Minimalist AURA skincare product bottle" 
                        class="relative rounded-tl-[80px] rounded-br-[80px] object-cover h-[90%] w-[85%] shadow-xl border border-white/10"
                    />
                </div>
            </div>
        </section>

        <!-- Brand Value Pillars -->
        <section class="bg-white py-12 border-b border-stone-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
                <div class="space-y-1">
                    <h3 class="text-xs uppercase tracking-wider font-semibold text-stone-800">Dermatologist Tested</h3>
                    <p class="text-[11px] text-stone-500 font-light">Clinically proven results</p>
                </div>
                <div class="space-y-1">
                    <h3 class="text-xs uppercase tracking-wider font-semibold text-stone-800">100% Vegan</h3>
                    <p class="text-[11px] text-stone-500 font-light">Cruelty-free certification</p>
                </div>
                <div class="space-y-1">
                    <h3 class="text-xs uppercase tracking-wider font-semibold text-stone-800">Clean Actives</h3>
                    <p class="text-[11px] text-stone-500 font-light">Zero synthetic fillers</p>
                </div>
                <div class="space-y-1">
                    <h3 class="text-xs uppercase tracking-wider font-semibold text-stone-800">Circular Pack</h3>
                    <p class="text-[11px] text-stone-500 font-light">Recyclable glass vessels</p>
                </div>
            </div>
        </section>

        <!-- Product Collection Grid -->
        <section id="shop" class="py-20 sm:py-28 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-16 space-y-4 sm:space-y-0">
                <div>
                    <span class="text-xs uppercase tracking-widest font-semibold text-stone-400">The Core Ritual</span>
                    <h2 class="text-3xl font-light tracking-tight text-stone-900 sm:text-4xl mt-1">Shop Our Essentials</h2>
                </div>
                <div class="text-xs uppercase tracking-widest text-stone-500 font-medium border-b border-stone-300 pb-1">
                    4 Core Steps
                </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-x-6 gap-y-12">
                
                <!-- Product Card 1 -->
                <div class="group relative flex flex-col justify-between">
                    <div>
                        <div class="relative aspect-[4/5] w-full overflow-hidden bg-[#FAF9F6] rounded-md mb-4">
                            <img src="https://images.unsplash.com/photo-1620916566398-39f1143ab7be?auto=format&fit=crop&q=80&w=600" alt="Balancing Cleanser" class="h-full w-full object-cover object-center transition-transform duration-500 group-hover:scale-102" />
                            <div class="absolute bottom-3 left-3 bg-white/95 backdrop-blur-xs text-stone-800 text-[9px] tracking-widest uppercase font-semibold px-2 py-1 rounded shadow-xs">Step 01 / Cleanse</div>
                        </div>
                        <div class="flex justify-between items-start text-sm">
                            <h3 class="font-light tracking-tight text-stone-900 group-hover:text-stone-600 transition">Balancing Gel Cleanser</h3>
                            <p class="font-light text-stone-700 pl-4">$28</p>
                        </div>
                        <p class="text-xs text-stone-400 font-light mt-1">Gentle amino-acid matrix</p>
                    </div>
                    <button class="mt-4 w-full border border-stone-300 text-stone-700 py-2.5 text-[10px] uppercase tracking-widest font-semibold rounded hover:bg-stone-900 hover:text-white hover:border-stone-900 transition duration-300">Quick Add</button>
                </div>

                <!-- Product Card 2 -->
                <div class="group relative flex flex-col justify-between">
                    <div>
                        <div class="relative aspect-[4/5] w-full overflow-hidden bg-[#FAF9F6] rounded-md mb-4">
                            <img src="https://images.unsplash.com/photo-1608248597481-496100c80836?auto=format&fit=crop&q=80&w=600" alt="Niacinamide Serum" class="h-full w-full object-cover object-center transition-transform duration-500 group-hover:scale-102" />
                            <div class="absolute bottom-3 left-3 bg-white/95 backdrop-blur-xs text-stone-800 text-[9px] tracking-widest uppercase font-semibold px-2 py-1 rounded shadow-xs">Step 02 / Treat</div>
                        </div>
                        <div class="flex justify-between items-start text-sm">
                            <h3 class="font-light tracking-tight text-stone-900 group-hover:text-stone-600 transition">10% Niacinamide Serum</h3>
                            <p class="font-light text-stone-700 pl-4">$42</p>
                        </div>
                        <p class="text-xs text-stone-400 font-light mt-1">Tone & texture optimizer</p>
                    </div>
                    <button class="mt-4 w-full border border-stone-300 text-stone-700 py-2.5 text-[10px] uppercase tracking-widest font-semibold rounded hover:bg-stone-900 hover:text-white hover:border-stone-900 transition duration-300">Quick Add</button>
                </div>

                <!-- Product Card 3 -->
                <div class="group relative flex flex-col justify-between">
                    <div>
                        <div class="relative aspect-[4/5] w-full overflow-hidden bg-[#FAF9F6] rounded-md mb-4">
                            <img src="https://images.unsplash.com/photo-1601049541289-9b1b7bbbfe19?auto=format&fit=crop&q=80&w=600" alt="Barrier Cream" class="h-full w-full object-cover object-center transition-transform duration-500 group-hover:scale-102" />
                            <div class="absolute bottom-3 left-3 bg-white/95 backdrop-blur-xs text-stone-800 text-[9px] tracking-widest uppercase font-semibold px-2 py-1 rounded shadow-xs">Step 03 / Hydrate</div>
                        </div>
                        <div class="flex justify-between items-start text-sm">
                            <h3 class="font-light tracking-tight text-stone-900 group-hover:text-stone-600 transition">Barrier Renewal Cream</h3>
                            <p class="font-light text-stone-700 pl-4">$38</p>
                        </div>
                        <p class="text-xs text-stone-400 font-light mt-1">Ceramide lipid formulation</p>
                    </div>
                    <button class="mt-4 w-full border border-stone-300 text-stone-700 py-2.5 text-[10px] uppercase tracking-widest font-semibold rounded hover:bg-stone-900 hover:text-white hover:border-stone-900 transition duration-300">Quick Add</button>
                </div>

                <!-- Product Card 4 -->
                <div class="group relative flex flex-col justify-between">
                    <div>
                        <div class="relative aspect-[4/5] w-full overflow-hidden bg-[#FAF9F6] rounded-md mb-4">
                            <img src="https://images.unsplash.com/photo-1598440947619-2c35fc9aa908?auto=format&fit=crop&q=80&w=600" alt="Mineral Sunscreen" class="h-full w-full object-cover object-center transition-transform duration-500 group-hover:scale-102" />
                            <div class="absolute bottom-3 left-3 bg-white/95 backdrop-blur-xs text-stone-800 text-[9px] tracking-widest uppercase font-semibold px-2 py-1 rounded shadow-xs">Step 04 / Protect</div>
                        </div>
                        <div class="flex justify-between items-start text-sm">
                            <h3 class="font-light tracking-tight text-stone-900 group-hover:text-stone-600 transition">Mineral Sunscreen SPF 50</h3>
                            <p class="font-light text-stone-700 pl-4">$34</p>
                        </div>
                        <p class="text-xs text-stone-400 font-light mt-1">Weightless zinc barrier</p>
                    </div>
                    <button class="mt-4 w-full border border-stone-300 text-stone-700 py-2.5 text-[10px] uppercase tracking-widest font-semibold rounded hover:bg-stone-900 hover:text-white hover:border-stone-900 transition duration-300">Quick Add</button>
                </div>

            </div>
        </section>

        <!-- Brand Philosophy / Transparency Section -->
        <section id="philosophy" class="bg-[#F3EFE9] py-20 sm:py-28">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 lg:gap-20 items-center">
                
                <!-- Transparency Messaging -->
                <div class="space-y-6">
                    <span class="text-xs uppercase tracking-widest font-semibold text-stone-500">Radical Honesty</span>
                    <h2 class="text-3xl font-light tracking-tight text-stone-900 sm:text-4xl">What goes on your skin matters.</h2>
                    <p class="text-stone-600 font-light text-sm sm:text-base leading-relaxed">
                        We explicitly publish exact active element concentrations for every custom formula. No mystery proprietary complexes, no hidden perfumes—just verified clean molecular chemistry designed to strengthen your natural skin architecture.
                    </p>
                    <div class="space-y-4 pt-2">
                        <div class="flex items-start space-x-3 text-xs sm:text-sm text-stone-700 font-light">
                            <span class="mt-1 flex h-2 w-2 rounded-full bg-stone-900"></span>
                            <span>100% Traceable bio-botanical supply chain paths</span>
                        </div>
                        <div class="flex items-start space-x-3 text-xs sm:text-sm text-stone-700 font-light">
                            <span class="mt-1 flex h-2 w-2 rounded-full bg-stone-900"></span>
                            <span>Phthalate, sulfate, and petroleum derived inputs completely omitted</span>
                        </div>
                        <div class="flex items-start space-x-3 text-xs sm:text-sm text-stone-700 font-light">
                            <span class="mt-1 flex h-2 w-2 rounded-full bg-stone-900"></span>
                            <span>Dense violet glass protectively keeps active compound integrity safe</span>
                        </div>
                    </div>
                </div>
                
                <!-- Secondary Context Image -->
                <div class="relative aspect-[4/3] rounded-xl overflow-hidden shadow-md">
                    <img 
                        src="https://images.unsplash.com/photo-1608248597481-496100c80836?auto=format&fit=crop&q=80&w=800" 
                        alt="AURA skincare compound validation" 
                        class="w-full h-full object-cover"
                    />
                </div>
            </div>
        </section>
    </main>

    <!-- Editorial Footer -->
    <footer class="bg-stone-900 text-[#FAF9F6]/60 text-xs py-12 border-t border-stone-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row justify-between items-center space-y-4 sm:space-y-0">
            <div class="text-base tracking-[0.25em] font-light uppercase text-white">AURA</div>
            <p class="font-light text-[11px]">&copy; 2026 AURA Labs Inc. Engineered responsibly.</p>
        </div>
    </footer>

</body>
</html>
