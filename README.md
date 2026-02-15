<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frío Comercial & Doméstico | Servicios de Refrigeración Profesional</title>
    <meta name="description" content="Expertos en refrigeración comercial y doméstica. Instalación, mantenimiento y reparación de equipos de frío. Servicio técnico especializado 24/7.">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- GSAP for Animations -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        primary: '#0EA5E9',
                        secondary: '#0F172A',
                        accent: '#06B6D4',
                        ice: '#E0F2FE',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            overflow-x: hidden;
        }
        
        .glass-effect {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .gradient-text {
            background: linear-gradient(135deg, #0EA5E9 0%, #06B6D4 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-pattern {
            background-image: 
                radial-gradient(circle at 20% 50%, rgba(14, 165, 233, 0.15) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(6, 182, 212, 0.1) 0%, transparent 50%);
        }

        .service-card {
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px -15px rgba(14, 165, 233, 0.3);
        }

        .float-animation {
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        .pulse-ring {
            position: absolute;
            border-radius: 50%;
            animation: pulse-ring 2s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
        }

        @keyframes pulse-ring {
            0% { transform: scale(0.8); opacity: 0.8; }
            100% { transform: scale(2); opacity: 0; }
        }

        .scroll-reveal {
            opacity: 0;
            transform: translateY(30px);
        }

        .ice-crystal {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(14, 165, 233, 0.6);
            border-radius: 50%;
            pointer-events: none;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 transition-all duration-300" id="navbar">
        <div class="glass-effect bg-white/80 backdrop-blur-md border-b border-slate-200/50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between items-center h-20">
                    <div class="flex items-center space-x-2">
                        <div class="relative">
                            <i class="fas fa-snowflake text-3xl text-primary animate-spin-slow"></i>
                            <div class="absolute inset-0 bg-primary/20 blur-xl rounded-full"></div>
                        </div>
                        <div>
                            <span class="font-display font-bold text-2xl text-secondary tracking-tight">FRÍO<span class="text-primary">PRO</span></span>
                            <p class="text-xs text-slate-500 -mt-1">Soluciones de Refrigeración</p>
                        </div>
                    </div>
                    
                    <div class="hidden md:flex items-center space-x-8">
                        <a href="#inicio" class="text-sm font-semibold text-slate-600 hover:text-primary transition-colors">Inicio</a>
                        <a href="#servicios" class="text-sm font-semibold text-slate-600 hover:text-primary transition-colors">Servicios</a>
                        <a href="#nosotros" class="text-sm font-semibold text-slate-600 hover:text-primary transition-colors">Nosotros</a>
                        <a href="#contacto" class="text-sm font-semibold text-slate-600 hover:text-primary transition-colors">Contacto</a>
                        <a href="tel:+56964049510" class="bg-primary hover:bg-primary/90 text-white px-6 py-2.5 rounded-full font-semibold text-sm transition-all transform hover:scale-105 shadow-lg shadow-primary/30 flex items-center gap-2">
                            <i class="fas fa-phone-alt"></i>
                            Llamar Ahora
                        </a>
                    </div>

                    <button class="md:hidden text-slate-600 hover:text-primary" onclick="toggleMobileMenu()">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-200 absolute w-full shadow-xl">
            <div class="px-4 pt-2 pb-6 space-y-1">
                <a href="#inicio" class="block px-3 py-3 text-base font-medium text-slate-600 hover:text-primary hover:bg-slate-50 rounded-lg">Inicio</a>
                <a href="#servicios" class="block px-3 py-3 text-base font-medium text-slate-600 hover:text-primary hover:bg-slate-50 rounded-lg">Servicios</a>
                <a href="#nosotros" class="block px-3 py-3 text-base font-medium text-slate-600 hover:text-primary hover:bg-slate-50 rounded-lg">Nosotros</a>
                <a href="#contacto" class="block px-3 py-3 text-base font-medium text-slate-600 hover:text-primary hover:bg-slate-50 rounded-lg">Contacto</a>
                <a href="tel:+56964049510" class="block px-3 py-3 text-base font-medium text-primary font-bold">+56 9 6404 9510</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="inicio" class="relative min-h-screen flex items-center pt-20 overflow-hidden hero-pattern bg-slate-900">
        <!-- Animated Background Elements -->
        <div class="absolute inset-0 overflow-hidden">
            <div class="absolute -top-40 -right-40 w-96 h-96 bg-primary/20 rounded-full blur-3xl animate-pulse"></div>
            <div class="absolute top-1/2 -left-20 w-72 h-72 bg-accent/20 rounded-full blur-3xl animate-pulse delay-1000"></div>
            <div id="particles-container" class="absolute inset-0"></div>
        </div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <div class="space-y-8 hero-content">
                    <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white/10 border border-white/20 text-cyan-300 text-sm font-medium backdrop-blur-sm">
                        <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
                        Servicio Técnico 24/7 Disponible
                    </div>
                    
                    <h1 class="font-display text-5xl lg:text-7xl font-bold text-white leading-tight">
                        Expertos en <br>
                        <span class="gradient-text">Refrigeración</span><br>
                        Comercial & Doméstica
                    </h1>
                    
                    <p class="text-lg text-slate-300 max-w-xl leading-relaxed">
                        Soluciones integrales para equipos de frío. Instalación profesional, mantenimiento preventivo y reparaciones urgentes con garantía de calidad.
                    </p>

                    <div class="flex flex-col sm:flex-row gap-4">
                        <a href="tel:+56964049510" class="group relative px-8 py-4 bg-primary hover:bg-primary/90 text-white rounded-full font-bold text-lg transition-all transform hover:scale-105 shadow-2xl shadow-primary/40 flex items-center justify-center gap-3 overflow-hidden">
                            <span class="relative z-10 flex items-center gap-2">
                                <i class="fas fa-phone-alt"></i>
                                +56 9 6404 9510
                            </span>
                            <div class="absolute inset-0 bg-white/20 translate-y-full group-hover:translate-y-0 transition-transform duration-300"></div>
                        </a>
                        <a href="#contacto" class="px-8 py-4 bg-white/10 hover:bg-white/20 text-white border border-white/30 rounded-full font-bold text-lg transition-all backdrop-blur-sm flex items-center justify-center gap-2">
                            <i class="fas fa-envelope"></i>
                            Cotizar Servicio
                        </a>
                    </div>

                    <div class="flex items-center gap-6 pt-4 text-slate-400 text-sm">
                        <div class="flex items-center gap-2">
                            <i class="fas fa-check-circle text-primary"></i>
                            <span>Garantía 12 meses</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i class="fas fa-check-circle text-primary"></i>
                            <span>Técnicos certificados</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i class="fas fa-check-circle text-primary"></i>
                            <span>Respuesta 24h</span>
                        </div>
                    </div>
                </div>

                <div class="relative lg:h-[600px] flex items-center justify-center hero-image">
                    <div class="relative w-full max-w-lg float-animation">
                        <div class="absolute inset-0 bg-gradient-to-r from-primary to-accent rounded-3xl blur-2xl opacity-30 transform rotate-6"></div>
                        <img src="https://images.unsplash.com/photo-1585771724684-38269d6639fd?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" 
                             alt="Técnico en refrigeración" 
                             class="relative rounded-3xl shadow-2xl border border-white/10 w-full object-cover h-[500px]">
                        
                        <!-- Floating Stats Card -->
                        <div class="absolute -bottom-6 -left-6 bg-white rounded-2xl p-6 shadow-xl border border-slate-100 animate-bounce" style="animation-duration: 3s;">
                            <div class="flex items-center gap-4">
                                <div class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center text-primary">
                                    <i class="fas fa-tools text-xl"></i>
                                </div>
                                <div>
                                    <p class="text-2xl font-bold text-secondary">15+</p>
                                    <p class="text-sm text-slate-500">Años de experiencia</p>
                                </div>
                            </div>
                        </div>

                        <!-- Emergency Badge -->
                        <div class="absolute -top-4 -right-4 bg-red-500 text-white px-4 py-2 rounded-full font-bold text-sm shadow-lg animate-pulse">
                            <i class="fas fa-bolt mr-1"></i> Urgencias 24/7
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
            <i class="fas fa-chevron-down text-white/50 text-2xl"></i>
        </div>
    </section>

    <!-- Services Section -->
    <section id="servicios" class="py-24 bg-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16 scroll-reveal">
                <span class="text-primary font-semibold tracking-wider uppercase text-sm">Nuestros Servicios</span>
                <h2 class="font-display text-4xl lg:text-5xl font-bold text-secondary mt-4 mb-6">
                    Soluciones Completas en <span class="gradient-text">Refrigeración</span>
                </h2>
                <p class="text-slate-600 text-lg">
                    Ofrecemos servicios especializados tanto para el hogar como para el comercio, garantizando eficiencia energética y prolongando la vida útil de sus equipos.
                </p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Service 1 -->
                <div class="service-card group bg-slate-50 rounded-3xl p-8 border border-slate-100 scroll-reveal">
                    <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center text-primary text-3xl mb-6 group-hover:bg-primary group-hover:text-white transition-all duration-300">
                        <i class="fas fa-home"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-secondary mb-3">Refrigeración Doméstica</h3>
                    <p class="text-slate-600 mb-6 leading-relaxed">
                        Reparación e instalación de refrigeradores, freezers, aires acondicionados split y ventana. Servicio a domicilio garantizado.
                    </p>
                    <ul class="space-y-2 text-sm text-slate-500 mb-6">
                        <li class="flex items-center gap-2"><i class="fas fa-check text-primary text-xs"></i> Refrigeradores y congeladores</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-primary text-xs"></i> Aires acondicionados</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-primary text-xs"></i> Cámaras de frío residenciales</li>
                    </ul>
                    <a href="tel:+56964049510" class="inline-flex items-center text-primary font-semibold hover:gap-2 transition-all">
                        Solicitar servicio <i class="fas fa-arrow-right ml-2"></i>
                    </a>
                </div>

                <!-- Service 2 -->
                <div class="service-card group bg-slate-50 rounded-3xl p-8 border border-slate-100 scroll-reveal">
                    <div class="w-16 h-16 bg-accent/10 rounded-2xl flex items-center justify-center text-accent text-3xl mb-6 group-hover:bg-accent group-hover:text-white transition-all duration-300">
                        <i class="fas fa-store"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-secondary mb-3">Refrigeración Comercial</h3>
                    <p class="text-slate-600 mb-6 leading-relaxed">
                        Instalación y mantenimiento de cámaras frigoríficas, vitrinas, cuartos fríos y sistemas de refrigeración comercial.
                    </p>
                    <ul class="space-y-2 text-sm text-slate-500 mb-6">
                        <li class="flex items-center gap-2"><i class="fas fa-check text-accent text-xs"></i> Cámaras frigoríficas</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-accent text-xs"></i> Vitrinas y exhibidoras</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-accent text-xs"></i> Cuartos fríos comerciales</li>
                    </ul>
                    <a href="tel:+56964049510" class="inline-flex items-center text-accent font-semibold hover:gap-2 transition-all">
                        Solicitar servicio <i class="fas fa-arrow-right ml-2"></i>
                    </a>
                </div>

                <!-- Service 3 -->
                <div class="service-card group bg-slate-50 rounded-3xl p-8 border border-slate-100 scroll-reveal">
                    <div class="w-16 h-16 bg-orange-500/10 rounded-2xl flex items-center justify-center text-orange-500 text-3xl mb-6 group-hover:bg-orange-500 group-hover:text-white transition-all duration-300">
                        <i class="fas fa-tools"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-secondary mb-3">Mantenimiento Preventivo</h3>
                    <p class="text-slate-600 mb-6 leading-relaxed">
                        Programas de mantenimiento periódico para evitar fallas, optimizar el consumo energético y cumplir con normativas sanitarias.
                    </p>
                    <ul class="space-y-2 text-sm text-slate-500 mb-6">
                        <li class="flex items-center gap-2"><i class="fas fa-check text-orange-500 text-xs"></i> Limpieza de circuitos</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-orange-500 text-xs"></i> Recarga de gas refrigerante</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-orange-500 text-xs"></i> Revisión de compresores</li>
                    </ul>
                    <a href="tel:+56964049510" class="inline-flex items-center text-orange-500 font-semibold hover:gap-2 transition-all">
                        Solicitar servicio <i class="fas fa-arrow-right ml-2"></i>
                    </a>
                </div>

                <!-- Service 4 -->
                <div class="service-card group bg-slate-50 rounded-3xl p-8 border border-slate-100 scroll-reveal">
                    <div class="w-16 h-16 bg-red-500/10 rounded-2xl flex items-center justify-center text-red-500 text-3xl mb-6 group-hover:bg-red-500 group-hover:text-white transition-all duration-300">
                        <i class="fas fa-exclamation-triangle"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-secondary mb-3">Reparaciones Urgentes</h3>
                    <p class="text-slate-600 mb-6 leading-relaxed">
                        Servicio de emergencia 24/7 para fallas críticas. Respuesta rápida para minimizar pérdidas en equipos comerciales y domésticos.
                    </p>
                    <ul class="space-y-2 text-sm text-slate-500 mb-6">
                        <li class="flex items-center gap-2"><i class="fas fa-check text-red-500 text-xs"></i> Atención 24 horas</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-red-500 text-xs"></i> Diagnóstico express</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-red-500 text-xs"></i> Repuestos originales</li>
                    </ul>
                    <a href="tel:+56964049510" class="inline-flex items-center text-red-500 font-semibold hover:gap-2 transition-all">
                        Llamar urgencia <i class="fas fa-phone-alt ml-2"></i>
                    </a>
                </div>

                <!-- Service 5 -->
                <div class="service-card group bg-slate-50 rounded-3xl p-8 border border-slate-100 scroll-reveal">
                    <div class="w-16 h-16 bg-purple-500/10 rounded-2xl flex items-center justify-center text-purple-500 text-3xl mb-6 group-hover:bg-purple-500 group-hover:text-white transition-all duration-300">
                        <i class="fas fa-clipboard-check"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-secondary mb-3">Instalación Profesional</h3>
                    <p class="text-slate-600 mb-6 leading-relaxed">
                        Montaje de nuevos equipos con cálculo térmico, diseño de ductos y configuración optimizada para máxima eficiencia.
                    </p>
                    <ul class="space-y-2 text-sm text-slate-500 mb-6">
                        <li class="flex items-center gap-2"><i class="fas fa-check text-purple-500 text-xs"></i> Cálculo de carga térmica</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-purple-500 text-xs"></i> Diseño de instalaciones</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-purple-500 text-xs"></i> Puesta en marcha</li>
                    </ul>
                    <a href="#contacto" class="inline-flex items-center text-purple-500 font-semibold hover:gap-2 transition-all">
                        Cotizar proyecto <i class="fas fa-arrow-right ml-2"></i>
                    </a>
                </div>

                <!-- Service 6 -->
                <div class="service-card group bg-slate-50 rounded-3xl p-8 border border-slate-100 scroll-reveal">
                    <div class="w-16 h-16 bg-green-500/10 rounded-2xl flex items-center justify-center text-green-500 text-3xl mb-6 group-hover:bg-green-500 group-hover:text-white transition-all duration-300">
                        <i class="fas fa-leaf"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-secondary mb-3">Optimización Energética</h3>
                    <p class="text-slate-600 mb-6 leading-relaxed">
                        Auditorías energéticas y modernización de sistemas para reducir costos operativos y cumplir estándares ambientales.
                    </p>
                    <ul class="space-y-2 text-sm text-slate-500 mb-6">
                        <li class="flex items-center gap-2"><i class="fas fa-check text-green-500 text-xs"></i> Auditoría energética</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-green-500 text-xs"></i> Retrofit de equipos</li>
                        <li class="flex items-center gap-2"><i class="fas fa-check text-green-500 text-xs"></i> Gases ecológicos</li>
                    </ul>
                    <a href="#contacto" class="inline-flex items-center text-green-500 font-semibold hover:gap-2 transition-all">
                        Más información <i class="fas fa-arrow-right ml-2"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="py-20 bg-secondary relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
            <div class="absolute inset-0" style="background-image: radial-gradient(circle at 2px 2px, white 1px, transparent 0); background-size: 40px 40px;"></div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 text-center">
                <div class="scroll-reveal">
                    <div class="text-4xl lg:text-5xl font-bold text-white mb-2 counter" data-target="1500">0</div>
                    <div class="text-slate-400 text-sm uppercase tracking-wider">Clientes Satisfechos</div>
                </div>
                <div class="scroll-reveal">
                    <div class="text-4xl lg:text-5xl font-bold text-white mb-2 counter" data-target="15">0</div>
                    <div class="text-slate-400 text-sm uppercase tracking-wider">Años de Experiencia</div>
                </div>
                <div class="scroll-reveal">
                    <div class="text-4xl lg:text-5xl font-bold text-white mb-2 counter" data-target="24">0</div>
                    <div class="text-slate-400 text-sm uppercase tracking-wider">Horas de Servicio</div>
                </div>
                <div class="scroll-reveal">
                    <div class="text-4xl lg:text-5xl font-bold text-white mb-2 counter" data-target="100">0</div>
                    <div class="text-slate-400 text-sm uppercase tracking-wider">% Garantía</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section id="nosotros" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
                <div class="relative scroll-reveal">
                    <div class="absolute -inset-4 bg-gradient-to-r from-primary to-accent rounded-3xl blur-2xl opacity-20"></div>
                    <img src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" 
                         alt="Técnico trabajando" 
                         class="relative rounded-3xl shadow-2xl w-full object-cover h-[600px]">
                    
                    <div class="absolute bottom-8 right-8 bg-white rounded-2xl p-6 shadow-xl max-w-xs">
                        <div class="flex items-center gap-1 text-yellow-400 mb-2">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <p class="text-slate-700 text-sm mb-3">"Excelente servicio, resolvieron la falla de nuestra cámara frigorífica en tiempo récord."</p>
                        <p class="font-bold text-secondary text-sm">— María González, Restaurante Central</p>
                    </div>
                </div>

                <div class="scroll-reveal">
                    <span class="text-primary font-semibold tracking-wider uppercase text-sm">Por Qué Elegirnos</span>
                    <h2 class="font-display text-4xl lg:text-5xl font-bold text-secondary mt-4 mb-6">
                        Tecnología y Experiencia al <span class="gradient-text">Servicio de su Frío</span>
                    </h2>
                    <p class="text-slate-600 text-lg mb-8 leading-relaxed">
                        Contamos con técnicos certificados y equipamiento de última generación para diagnosticar y reparar cualquier sistema de refrigeración, desde un refrigerador doméstico hasta complejos sistemas comerciales.
                    </p>

                    <div class="space-y-6">
                        <div class="flex gap-4">
                            <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center text-primary flex-shrink-0">
                                <i class="fas fa-certificate text-xl"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-secondary text-lg mb-1">Técnicos Certificados</h4>
                                <p class="text-slate-600">Personal capacitado y certificado en las principales marcas del mercado.</p>
                            </div>
                        </div>

                        <div class="flex gap-4">
                            <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center text-primary flex-shrink-0">
                                <i class="fas fa-truck-fast text-xl"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-secondary text-lg mb-1">Respuesta Rápida</h4>
                                <p class="text-slate-600">Atención de emergencias en menos de 2 horas en zona urbana.</p>
                            </div>
                        </div>

                        <div class="flex gap-4">
                            <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center text-primary flex-shrink-0">
                                <i class="fas fa-shield-alt text-xl"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-secondary text-lg mb-1">Garantía Real</h4>
                                <p class="text-slate-600">Todos nuestros trabajos cuentan con garantía escrita de 12 meses.</p>
                            </div>
                        </div>

                        <div class="flex gap-4">
                            <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center text-primary flex-shrink-0">
                                <i class="fas fa-tags text-xl"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-secondary text-lg mb-1">Precios Competitivos</h4>
                                <p class="text-slate-600">Presupuestos transparentes sin costos ocultos ni sorpresas.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contacto" class="py-24 bg-white relative overflow-hidden">
        <div class="absolute top-0 right-0 w-1/2 h-full bg-slate-50 skew-x-12 transform origin-top-right"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
            <div class="grid lg:grid-cols-2 gap-16">
                <div class="scroll-reveal">
                    <span class="text-primary font-semibold tracking-wider uppercase text-sm">Contacto</span>
                    <h2 class="font-display text-4xl lg:text-5xl font-bold text-secondary mt-4 mb-6">
                        Solicite su <span class="gradient-text">Cotización Gratis</span>
                    </h2>
                    <p class="text-slate-600 text-lg mb-8">
                        Estamos disponibles 24/7 para atender sus emergencias. Complete el formulario o contáctenos directamente.
                    </p>

                    <div class="space-y-6">
                        <a href="tel:+56964049510" class="flex items-center gap-4 p-6 bg-slate-50 rounded-2xl hover:bg-primary/5 transition-colors group">
                            <div class="w-14 h-14 bg-primary rounded-2xl flex items-center justify-center text-white text-2xl group-hover:scale-110 transition-transform">
                                <i class="fas fa-phone-alt"></i>
                            </div>
                            <div>
                                <p class="text-sm text-slate-500 mb-1">Teléfono / WhatsApp</p>
                                <p class="text-xl font-bold text-secondary group-hover:text-primary transition-colors">+56 9 6404 9510</p>
                            </div>
                        </a>

                        <a href="mailto:edanchh@gmail.com" class="flex items-center gap-4 p-6 bg-slate-50 rounded-2xl hover:bg-primary/5 transition-colors group">
                            <div class="w-14 h-14 bg-accent rounded-2xl flex items-center justify-center text-white text-2xl group-hover:scale-110 transition-transform">
                                <i class="fas fa-envelope"></i>
                            </div>
                            <div>
                                <p class="text-sm text-slate-500 mb-1">Correo Electrónico</p>
                                <p class="text-xl font-bold text-secondary group-hover:text-accent transition-colors">edanchh@gmail.com</p>
                            </div>
                        </a>

                        <div class="flex items-center gap-4 p-6 bg-slate-50 rounded-2xl">
                            <div class="w-14 h-14 bg-orange-500 rounded-2xl flex items-center justify-center text-white text-2xl">
                                <i class="fas fa-clock"></i>
                            </div>
                            <div>
                                <p class="text-sm text-slate-500 mb-1">Horario de Atención</p>
                                <p class="text-xl font-bold text-secondary">24/7 - Emergencias</p>
                                <p class="text-sm text-slate-500">Lun-Vie: 08:00 - 20:00 (Servicio regular)</p>
                            </div>
                        </div>
                    </div>

                    <div class="mt-8 flex gap-4">
                        <a href="#" class="w-12 h-12 bg-slate-100 rounded-full flex items-center justify-center text-slate-600 hover:bg-primary hover:text-white transition-all">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="w-12 h-12 bg-slate-100 rounded-full flex items-center justify-center text-slate-600 hover:bg-primary hover:text-white transition-all">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="w-12 h-12 bg-slate-100 rounded-full flex items-center justify-center text-slate-600 hover:bg-primary hover:text-white transition-all">
                            <i class="fab fa-whatsapp"></i>
                        </a>
                    </div>
                </div>

                <div class="scroll-reveal">
                    <form id="contactForm" class="bg-white p-8 rounded-3xl shadow-2xl border border-slate-100">
                        <h3 class="font-display text-2xl font-bold text-secondary mb-6">Envíenos un mensaje</h3>
                        
                        <div class="space-y-4">
                            <div>
                                <label class="block text-sm font-medium text-slate-700 mb-2">Nombre completo</label>
                                <input type="text" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all" placeholder="Su nombre">
                            </div>
                            
                            <div class="grid grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-sm font-medium text-slate-700 mb-2">Teléfono</label>
                                    <input type="tel" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all" placeholder="+56 9 1234 5678">
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-slate-700 mb-2">Email</label>
                                    <input type="email" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all" placeholder="correo@ejemplo.com">
                                </div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-slate-700 mb-2">Tipo de servicio</label>
                                <select class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all">
                                    <option>Reparación doméstica</option>
                                    <option>Reparación comercial</option>
                                    <option>Instalación nueva</option>
                                    <option>Mantenimiento</option>
                                    <option>Emergencia 24/7</option>
                                </select>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-slate-700 mb-2">Mensaje</label>
                                <textarea rows="4" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all resize-none" placeholder="Describa su problema o consulta..."></textarea>
                            </div>

                            <button type="submit" class="w-full bg-primary hover:bg-primary/90 text-white font-bold py-4 rounded-xl transition-all transform hover:scale-[1.02] shadow-lg shadow-primary/30 flex items-center justify-center gap-2">
                                <i class="fas fa-paper-plane"></i>
                                Enviar Mensaje
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Floating Action Button -->
    <div class="fixed bottom-6 right-6 z-50 flex flex-col gap-3">
        <a href="tel:+56964049510" class="group flex items-center justify-center w-14 h-14 bg-primary text-white rounded-full shadow-2xl hover:scale-110 transition-transform relative">
            <div class="pulse-ring bg-primary absolute inset-0 rounded-full"></div>
            <i class="fas fa-phone-alt text-xl relative z-10"></i>
            <span class="absolute right-16 bg-secondary text-white px-4 py-2 rounded-lg text-sm font-medium opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap pointer-events-none">
                Llamar urgencia
            </span>
        </a>
        
        <a href="https://wa.me/56964049510" target="_blank" class="group flex items-center justify-center w-14 h-14 bg-green-500 text-white rounded-full shadow-2xl hover:scale-110 transition-transform">
            <i class="fab fa-whatsapp text-2xl"></i>
            <span class="absolute right-16 bg-secondary text-white px-4 py-2 rounded-lg text-sm font-medium opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap pointer-events-none">
                WhatsApp
            </span>
        </a>
    </div>

    <!-- Footer -->
    <footer class="bg-secondary text-white py-16 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-4 gap-12 mb-12">
                <div class="col-span-2">
                    <div class="flex items-center gap-2 mb-6">
                        <i class="fas fa-snowflake text-3xl text-primary"></i>
                        <span class="font-display font-bold text-2xl">FRÍO<span class="text-primary">PRO</span></span>
                    </div>
                    <p class="text-slate-400 mb-6 max-w-sm">
                        Soluciones integrales en refrigeración comercial y doméstica. Más de 15 años de experiencia garantizando el mejor servicio técnico del país.
                    </p>
                    <div class="flex gap-4">
                        <a href="#" class="w-10 h-10 bg-slate-800 rounded-lg flex items-center justify-center hover:bg-primary transition-colors">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-slate-800 rounded-lg flex items-center justify-center hover:bg-primary transition-colors">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-slate-800 rounded-lg flex items-center justify-center hover:bg-primary transition-colors">
                            <i class="fab fa-linkedin-in"></i>
                        </a>
                    </div>
                </div>

                <div>
                    <h4 class="font-bold text-lg mb-6">Servicios</h4>
                    <ul class="space-y-3 text-slate-400">
                        <li><a href="#" class="hover:text-primary transition-colors">Refrigeración Doméstica</a></li>
                        <li><a href="#" class="hover:text-primary transition-colors">Refrigeración Comercial</a></li>
                        <li><a href="#" class="hover:text-primary transition-colors">Mantenimiento</a></li>
                        <li><a href="#" class="hover:text-primary transition-colors">Instalaciones</a></li>
                        <li><a href="#" class="hover:text-primary transition-colors">Emergencias 24/7</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="font-bold text-lg mb-6">Contacto</h4>
                    <ul class="space-y-3 text-slate-400">
                        <li class="flex items-center gap-3">
                            <i class="fas fa-phone text-primary"></i>
                            <a href="tel:+56964049510" class="hover:text-white transition-colors">+56 9 6404 9510</a>
                        </li>
                        <li class="flex items-center gap-3">
                            <i class="fas fa-envelope text-primary"></i>
                            <a href="mailto:edanchh@gmail.com" class="hover:text-white transition-colors">edanchh@gmail.com</a>
                        </li>
                        <li class="flex items-center gap-3">
                            <i class="fas fa-clock text-primary"></i>
                            <span>Atención 24 horas</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="border-t border-slate-800 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
                <p class="text-slate-500 text-sm">
                    © 2024 FríoPro. Todos los derechos reservados.
                </p>
                <div class="flex gap-6 text-sm text-slate-500">
                    <a href="#" class="hover:text-white transition-colors">Política de Privacidad</a>
                    <a href="#" class="hover:text-white transition-colors">Términos de Servicio</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        // Navbar Scroll Effect
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('shadow-lg');
            } else {
                navbar.classList.remove('shadow-lg');
            }
        });

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                    // Close mobile menu if open
                    document.getElementById('mobile-menu').classList.add('hidden');
                }
            });
        });

        // GSAP Animations
        gsap.registerPlugin(ScrollTrigger);

        // Hero Animations
        gsap.from('.hero-content > *', {
            y: 50,
            opacity: 0,
            duration: 1,
            stagger: 0.2,
            ease: 'power3.out'
        });

        gsap.from('.hero-image', {
            x: 50,
            opacity: 0,
            duration: 1.2,
            delay: 0.5,
            ease: 'power3.out'
        });

        // Scroll Reveal
        gsap.utils.toArray('.scroll-reveal').forEach(element => {
            gsap.to(element, {
                scrollTrigger: {
                    trigger: element,
                    start: 'top 85%',
                    toggleActions: 'play none none reverse'
                },
                y: 0,
                opacity: 1,
                duration: 0.8,
                ease: 'power3.out'
            });
        });

        // Counter Animation
        gsap.utils.toArray('.counter').forEach(counter => {
            const target = parseInt(counter.getAttribute('data-target'));
            gsap.to(counter, {
                scrollTrigger: {
                    trigger: counter,
                    start: 'top 85%'
                },
                innerHTML: target,
                duration: 2,
                snap: { innerHTML: 1 },
                ease: 'power2.out',
                onUpdate: function() {
                    counter.innerHTML = Math.ceil(this.targets()[0].innerHTML);
                }
            });
        });

        // Stagger Service Cards
        gsap.from('.service-card', {
            scrollTrigger: {
                trigger: '#servicios',
                start: 'top 70%'
            },
            y: 50,
            opacity: 0,
            duration: 0.8,
            stagger: 0.1,
            ease: 'power3.out'
        });

        // Form Submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Create notification
            const notification = document.createElement('div');
            notification.className = 'fixed top-24 right-4 bg-green-500 text-white px-6 py-4 rounded-xl shadow-2xl z-50 transform translate-x-full transition-transform duration-300 flex items-center gap-3';
            notification.innerHTML = `
                <i class="fas fa-check-circle text-2xl"></i>
                <div>
                    <h4 class="font-bold">¡Mensaje Enviado!</h4>
                    <p class="text-sm">Nos contactaremos con usted pronto.</p>
                </div>
            `;
            document.body.appendChild(notification);
            
            // Animate in
            setTimeout(() => notification.classList.remove('translate-x-full'), 100);
            
            // Animate out and remove
            setTimeout(() => {
                notification.classList.add('translate-x-full');
                setTimeout(() => notification.remove(), 300);
            }, 3000);
            
            this.reset();
        });

        // Create floating particles
        function createParticles() {
            const container = document.getElementById('particles-container');
            const particleCount = 20;
            
            for (let i = 0; i < particleCount; i++) {
                const particle = document.createElement('div');
                particle.className = 'ice-crystal';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.top = Math.random() * 100 + '%';
                particle.style.animationDuration = (Math.random() * 3 + 2) + 's';
                particle.style.animationDelay = Math.random() * 2 + 's';
                
                // Animate particles
                gsap.to(particle, {
                    y: -100,
                    x: Math.random() * 50 - 25,
                    opacity: 0,
                    duration: Math.random() * 3 + 2,
                    repeat: -1,
                    delay: Math.random() * 2,
                    ease: 'none'
                });
                
                container.appendChild(particle);
            }
        }

        createParticles();
    </script>
</body>
</html>

