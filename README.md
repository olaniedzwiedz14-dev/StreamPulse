# StreamPulse
[index.html](https://github.com/user-attachments/files/24675069/index.html)
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StreamPulse - Projekt Platformy VOD</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700;900&display=swap');
        
        body {
            font-family: 'Roboto', sans-serif;
            background-color: #141414;
            color: white;
            overflow-x: hidden;
        }

        .netflix-nav {
            background: linear-gradient(to bottom, rgba(0,0,0,0.7) 10%, rgba(0,0,0,0));
            transition: background-color 0.5s;
        }

        .netflix-nav.scrolled {
            background-color: #141414;
        }

        .hero-gradient {
            background: linear-gradient(77deg, rgba(0,0,0,.6) 0, rgba(0,0,0,0) 85%);
        }

        .hero-vignette {
            background: linear-gradient(to top, #141414, transparent 20%), 
                        linear-gradient(to right, #141414, transparent 50%);
        }

        .movie-card {
            transition: transform 0.3s ease;
            cursor: pointer;
        }

        .movie-card:hover {
            transform: scale(1.1);
            z-index: 50;
        }

        .price-card {
            background: #1f1f1f;
            transition: all 0.3s;
        }

        .price-card.active {
            border: 2px solid #E50914;
        }

        .price-card:hover {
            background: #2f2f2f;
        }

        .custom-scrollbar::-webkit-scrollbar {
            height: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #E50914;
            border-radius: 10px;
        }

        .free-badge {
            background: #E50914;
            box-shadow: 0 0 10px rgba(229, 9, 20, 0.5);
        }

        section {
            scroll-margin-top: 80px;
        }
    </style>
</head>
<body class="bg-[#141414] text-white">

    <!-- Navigation -->
    <nav id="mainNav" class="fixed top-0 w-full z-100 netflix-nav transition-all duration-500">
        <div class="px-4 md:px-12 flex items-center h-16 md:h-20 gap-8">
            <div class="flex items-center cursor-pointer">
                <span class="text-2xl md:text-3xl font-black text-[#E50914] tracking-tighter">STREAMPULSE</span>
            </div>
            
            <div class="hidden lg:flex items-center gap-5 text-sm">
                <a href="#home" class="hover:text-neutral-300 transition font-medium">Strona główna</a>
                <a href="#free-zone" class="hover:text-neutral-300 transition font-medium">STREFA FREE</a>
                <a href="#pricing" class="hover:text-neutral-300 transition font-medium">Cennik</a>
                <a href="#tech-specs" class="hover:text-neutral-300 transition font-medium text-neutral-400">Specyfikacja Projektu</a>
            </div>

            <div class="ml-auto flex items-center gap-6">
                <button class="hover:text-neutral-300"><i class="fas fa-search text-lg"></i></button>
                <div class="hidden sm:block text-sm font-medium">Dzieci</div>
                <button class="hover:text-neutral-300"><i class="fas fa-bell text-lg"></i></button>
                <div class="w-8 h-8 rounded bg-blue-500 flex items-center justify-center text-xs font-bold">SP</div>
            </div>
        </div>
    </nav>

    <main id="home">
        <!-- Netflix Style Hero -->
        <div class="relative w-full h-[85vh] md:h-[95vh] flex items-center overflow-hidden">
            <!-- Background Image -->
            <div class="absolute inset-0">
                <img src="https://images.unsplash.com/photo-1616530940355-351fabd9524b?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80" alt="Hero Background" class="w-full h-full object-cover">
                <div class="absolute inset-0 hero-vignette"></div>
            </div>

            <!-- Content -->
            <div class="relative z-10 px-4 md:px-12 w-full max-w-2xl">
                <div class="flex items-center gap-2 mb-4">
                    <div class="bg-red-600 p-1 rounded-sm">
                        <i class="fas fa-play text-[10px] text-white"></i>
                    </div>
                    <span class="text-xs font-bold tracking-[0.3em] uppercase opacity-80">Serial Oryginalny StreamPulse</span>
                </div>
                <h1 class="text-4xl md:text-7xl font-black mb-4 uppercase tracking-tighter leading-none italic">
                    CYBERPUNK<br><span class="text-red-600">REVOLUTION</span>
                </h1>
                <div class="flex items-center gap-3 mb-6 font-bold text-sm">
                    <span class="text-green-500">98% dopasowania</span>
                    <span class="border border-neutral-500 px-1.5 py-0.5 rounded text-[10px]">18+</span>
                    <span>1 Sezon</span>
                    <span class="bg-neutral-700/50 px-1 rounded text-[10px]">4K Ultra HD</span>
                </div>
                <p class="text-lg text-neutral-200 mb-8 line-clamp-3 font-medium drop-shadow-lg">
                    W świecie, gdzie technologia przejęła kontrolę nad ludzką duszą, młody haker odkrywa spisek, który może zresetować całą cywilizację. Ostatnia nadzieja ludzkości leży w kodzie ukrytym w jego wspomnieniach.
                </p>
                <div class="flex gap-4">
                    <button class="bg-white text-black px-8 py-3 rounded-md font-bold text-xl flex items-center gap-3 hover:bg-neutral-200 transition">
                        <i class="fas fa-play"></i> Odtwórz
                    </button>
                    <button class="bg-neutral-500/50 text-white px-8 py-3 rounded-md font-bold text-xl backdrop-blur-md flex items-center gap-3 hover:bg-neutral-600/50 transition">
                        <i class="fas fa-circle-info"></i> Więcej informacji
                    </button>
                </div>
            </div>
        </div>
        <!-- Movie Rows -->
        <div class="relative z-10 -mt-24 md:-mt-48 pb-12 space-y-12">
            
            <!-- STREFA FREE -->
            <section id="free-zone" class="px-4 md:px-12">
                <div class="flex items-center gap-4 mb-4">
                    <h2 class="text-xl md:text-2xl font-bold">STREFA FREE: Darmowe w tym tygodniu</h2>
                    <div class="flex items-center gap-2 text-xs text-[#E50914] font-bold uppercase animate-pulse">
                        <i class="fas fa-clock"></i>
                        <span>Koniec za: 02d 14h 55m</span>
                    </div>
                </div>
                <div class="flex gap-2 overflow-x-auto pb-8 custom-scrollbar scroll-smooth">
                    <!-- Free Movie 1 -->
                    <div class="min-w-[200px] md:min-w-[300px] movie-card relative">
                        <div class="aspect-video rounded-md overflow-hidden bg-zinc-800">
                            <img src="https://images.unsplash.com/photo-1536440136628-849c177e76a1?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Free Movie" class="w-full h-full object-cover">
                            <div class="absolute top-2 left-2 free-badge text-[10px] px-2 py-0.5 rounded font-black uppercase">Darmowy Film</div>
                        </div>
                        <div class="mt-2 text-sm font-bold">Stranger Worlds: Origins</div>
                    </div>
                    <!-- Free Movie 2 -->
                    <div class="min-w-[200px] md:min-w-[300px] movie-card relative">
                        <div class="aspect-video rounded-md overflow-hidden bg-zinc-800">
                            <img src="https://images.unsplash.com/photo-1485846234645-a62644f84728?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Free Movie" class="w-full h-full object-cover">
                            <div class="absolute top-2 left-2 free-badge text-[10px] px-2 py-0.5 rounded font-black uppercase">Darmowy Odcinek</div>
                        </div>
                        <div class="mt-2 text-sm font-bold">The Last Frontier: S01E01</div>
                    </div>
                    <!-- More placeholders -->
                    <div class="min-w-[200px] md:min-w-[300px] movie-card relative">
                        <div class="aspect-video rounded-md overflow-hidden bg-zinc-800">
                            <img src="https://images.unsplash.com/photo-1594909122845-11baa439b7bf?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Free Movie" class="w-full h-full object-cover">
                            <div class="absolute top-2 left-2 free-badge text-[10px] px-2 py-0.5 rounded font-black uppercase">Darmowa Próbka</div>
                        </div>
                        <div class="mt-2 text-sm font-bold">Cyber City: Preview</div>
                    </div>
                    <div class="min-w-[200px] md:min-w-[300px] movie-card relative">
                        <div class="aspect-video rounded-md overflow-hidden bg-zinc-800">
                            <img src="https://images.unsplash.com/photo-1626814026160-2237a95fc5a0?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Free Movie" class="w-full h-full object-cover">
                            <div class="absolute top-2 left-2 free-badge text-[10px] px-2 py-0.5 rounded font-black uppercase">Weekendowy Hit</div>
                        </div>
                        <div class="mt-2 text-sm font-bold">Oppenheimer: The Making Of</div>
                    </div>
                    <div class="min-w-[200px] md:min-w-[300px] movie-card relative">
                        <div class="aspect-video rounded-md overflow-hidden bg-zinc-800">
                            <img src="https://images.unsplash.com/photo-1478720568477-152d9b164e26?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Free Movie" class="w-full h-full object-cover">
                            <div class="absolute top-2 left-2 free-badge text-[10px] px-2 py-0.5 rounded font-black uppercase">Kino Niezależne</div>
                        </div>
                        <div class="mt-2 text-sm font-bold">Silent Echoes</div>
                    </div>
                </div>
            </section>

            <!-- Trending Now -->
            <section class="px-4 md:px-12">
                <h2 class="text-xl md:text-2xl font-bold mb-4">Popularne teraz</h2>
                <div class="flex gap-2 overflow-x-auto pb-8 custom-scrollbar">
                    <div class="min-w-[160px] md:min-w-[240px] movie-card"><div class="aspect-[2/3] rounded-md bg-zinc-800 overflow-hidden"><img src="https://images.unsplash.com/photo-1536440136628-849c177e76a1?w=400&q=80" class="w-full h-full object-cover"></div></div>
                    <div class="min-w-[160px] md:min-w-[240px] movie-card"><div class="aspect-[2/3] rounded-md bg-zinc-800 overflow-hidden"><img src="https://images.unsplash.com/photo-1542204172-358a0035655e?w=400&q=80" class="w-full h-full object-cover"></div></div>
                    <div class="min-w-[160px] md:min-w-[240px] movie-card"><div class="aspect-[2/3] rounded-md bg-zinc-800 overflow-hidden"><img src="https://images.unsplash.com/photo-1616530940355-351fabd9524b?w=400&q=80" class="w-full h-full object-cover"></div></div>
                    <div class="min-w-[160px] md:min-w-[240px] movie-card"><div class="aspect-[2/3] rounded-md bg-zinc-800 overflow-hidden"><img src="https://images.unsplash.com/photo-1509248961158-e54f6934749c?w=400&q=80" class="w-full h-full object-cover"></div></div>
                    <div class="min-w-[160px] md:min-w-[240px] movie-card"><div class="aspect-[2/3] rounded-md bg-zinc-800 overflow-hidden"><img src="https://images.unsplash.com/photo-1585951237318-9ea5e175b891?w=400&q=80" class="w-full h-full object-cover"></div></div>
                    <div class="min-w-[160px] md:min-w-[240px] movie-card"><div class="aspect-[2/3] rounded-md bg-zinc-800 overflow-hidden"><img src="https://images.unsplash.com/photo-1621955964441-c173e01c135b?w=400&q=80" class="w-full h-full object-cover"></div></div>
                </div>
            </section>
        </div>

        <!-- PRICING SECTION -->
        <section id="pricing" class="py-24 bg-gradient-to-b from-[#141414] to-black px-4 md:px-12">
            <div class="max-w-5xl mx-auto text-center">
                <h2 class="text-4xl md:text-5xl font-black mb-4">Wybierz swój plan</h2>
                <p class="text-neutral-400 mb-12">Oglądaj gdzie chcesz. Anuluj kiedy chcesz.</p>
                
                <div class="grid md:grid-cols-3 gap-6">
                    <!-- Basic -->
                    <div class="price-card p-8 rounded-xl flex flex-col text-left border border-neutral-800">
                        <h3 class="text-2xl font-bold mb-2">Basic</h3>
                        <p class="text-neutral-400 text-sm mb-6 leading-tight">Dobra jakość obrazu dla jednego urządzenia.</p>
                        <div class="text-3xl font-black mb-8">29 PLN<span class="text-sm font-normal text-neutral-500">/mies.</span></div>
                        <ul class="space-y-4 mb-8 flex-1">
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> Jakość HD (720p)</li>
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> 1 ekran jednocześnie</li>
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> Brak reklam</li>
                        </ul>
                        <button class="w-full bg-[#E50914] py-3 rounded font-bold hover:bg-[#ff1e1e] transition">Wybierz Basic</button>
                    </div>
                    <!-- Standard -->
                    <div class="price-card active p-8 rounded-xl flex flex-col text-left relative transform scale-105 shadow-2xl">
                        <div class="absolute -top-4 left-1/2 -translate-x-1/2 bg-[#E50914] text-[10px] font-black px-4 py-1 rounded-full uppercase tracking-widest">Najczęściej wybierany</div>
                        <h3 class="text-2xl font-bold mb-2">Standard</h3>
                        <p class="text-neutral-400 text-sm mb-6 leading-tight">Bardzo dobra jakość dla całej rodziny.</p>
                        <div class="text-3xl font-black mb-8">43 PLN<span class="text-sm font-normal text-neutral-500">/mies.</span></div>
                        <ul class="space-y-4 mb-8 flex-1">
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> Full HD (1080p)</li>
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> 2 ekrany jednocześnie</li>
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> Pobieranie na 2 urządzenia</li>
                        </ul>
                        <button class="w-full bg-[#E50914] py-3 rounded font-bold hover:bg-[#ff1e1e] transition">Wybierz Standard</button>
                    </div>
                    <!-- Premium -->
                    <div class="price-card p-8 rounded-xl flex flex-col text-left border border-neutral-800">
                        <h3 class="text-2xl font-bold mb-2">Premium</h3>
                        <p class="text-neutral-400 text-sm mb-6 leading-tight">Najlepsza jakość obrazu i dźwięku.</p>
                        <div class="text-3xl font-black mb-8">60 PLN<span class="text-sm font-normal text-neutral-500">/mies.</span></div>
                        <ul class="space-y-4 mb-8 flex-1">
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> Ultra HD (4K) + HDR</li>
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> 4 ekrany jednocześnie</li>
                            <li class="flex items-center gap-3 text-sm"><i class="fas fa-check text-[#E50914]"></i> Dźwięk Dolby Atmos</li>
                        </ul>
                        <button class="w-full bg-[#E50914] py-3 rounded font-bold hover:bg-[#ff1e1e] transition">Wybierz Premium</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- TECH SPECS (DOCUMENTATION INTEGRATED) -->
        <section id="tech-specs" class="py-24 bg-zinc-900/50 border-t border-neutral-800">
            <div class="max-w-6xl mx-auto px-4">
                <div class="flex flex-col md:flex-row gap-12">
                    <div class="md:w-1/3">
                        <h2 class="text-3xl font-black mb-6 uppercase tracking-tight text-[#E50914]">Specyfikacja<br>Techniczna</h2>
                        <p class="text-neutral-400 text-sm leading-relaxed mb-8">
                            Projekt StreamPulse został zaprojektowany jako nowoczesna alternatywa dla gigantów VOD, z naciskiem na retencję użytkownika poprzez darmowy dostęp czasowy.
                        </p>
                        <nav class="space-y-2">
                            <a href="#spec-1" class="block text-xs font-bold uppercase hover:text-[#E50914] transition">1. Logika Biznesowa</a>
                            <a href="#spec-2" class="block text-xs font-bold uppercase hover:text-[#E50914] transition">2. Architektura Systemu</a>
                            <a href="#spec-3" class="block text-xs font-bold uppercase hover:text-[#E50914] transition">3. Model Danych</a>
                            <a href="#spec-4" class="block text-xs font-bold uppercase hover:text-[#E50914] transition">4. Bezpieczeństwo</a>
                        </nav>
                    </div>
                    <div class="md:w-2/3 space-y-16">
                        <div id="spec-1">
                            <h4 class="text-xl font-bold mb-4 flex items-center gap-2"><span class="text-[#E50914]">01.</span> Model "Free Content"</h4>
                            <p class="text-neutral-300 text-sm">System co poniedziałek automatycznie oznacza jeden odcinek lub film jako "Free". Uprawnienie to jest weryfikowane na poziomie API Gateway przed przesłaniem klucza deszyfrującego DRM. Użytkownik bez subskrypcji otrzymuje token sesji ważny tylko dla konkretnego ContentID w danym oknie czasowym.</p>
                        </div>
                        <div id="spec-2">
                            <h4 class="text-xl font-bold mb-4 flex items-center gap-2"><span class="text-[#E50914]">02.</span> Architektura Mikroserwisowa</h4>
                            <div class="grid grid-cols-2 gap-4">
                                <div class="bg-black/40 p-4 rounded border border-neutral-800">
                                    <h5 class="text-xs font-black mb-2 text-neutral-500 uppercase">Frontend</h5>
                                    <p class="text-xs">React/Next.js zoptymalizowany pod SSR dla SEO katalogu filmowego.</p>
                                </div>
                                <div class="bg-black/40 p-4 rounded border border-neutral-800">
                                    <h5 class="text-xs font-black mb-2 text-neutral-500 uppercase">Transcoding</h5>
                                    <p class="text-xs">AWS Elemental MediaConvert do tworzenia strumieni HLS/DASH.</p>
                                </div>
                            </div>
                        </div>
                        <div id="spec-3">
                            <h4 class="text-xl font-bold mb-4 flex items-center gap-2"><span class="text-[#E50914]">03.</span> Struktura Encji</h4>
                            <ul class="text-xs text-neutral-400 space-y-2 font-mono">
                                <li>User (UUID, email, tier_id, country_code)</li>
                                <li>Profile (id, user_id, avatar_url, maturity_level)</li>
                                <li>VideoAsset (id, s3_path, duration, resolution_map)</li>
                                <li>WatchHistory (profile_id, video_id, last_position, updated_at)</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-black py-12 border-t border-neutral-900 text-center text-neutral-600 text-xs">
        <p>&copy; 2023 StreamPulse Design Document. Wszystkie prawa zastrzeżone.</p>
        <div class="mt-4 flex justify-center gap-6">
            <a href="#" class="hover:text-white transition">Prywatność</a>
            <a href="#" class="hover:text-white transition">Regulamin</a>
            <a href="#" class="hover:text-white transition">Kontakt</a>
        </div>
    </footer>

    <script>
        // Navbar scroll effect
        const nav = document.getElementById('mainNav');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                nav.classList.add('scrolled');
                nav.classList.add('bg-[#141414]');
            } else {
                nav.classList.remove('scrolled');
                nav.classList.remove('bg-[#141414]');
            }
        });

        // Smooth scroll for anchors
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
