<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Tranquerita - Quesos & Fiambres</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Inter:wght@300;400;600;700&family=Bebas+Neue&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['Playfair Display', 'serif'],
                        sans: ['Inter', 'sans-serif'],
                        display: ['Bebas Neue', 'sans-serif'],
                    },
                    colors: {
                        'tranque-black': '#1a1a1a',
                        'tranque-gold': '#D4AF37',
                        'tranque-cream': '#F5F1E8',
                        'tranque-red': '#C41E3A',
                    }
                }
            }
        }
    </script>
    <style>
        .hero-bg { background-image: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.6)), url('/mnt/kimi/upload/1000459571.jpg'); background-size: cover; background-position: center; }
        .product-card { transition: all 0.3s ease; }
        .product-card:hover { transform: translateY(-10px); box-shadow: 0 20px 40px rgba(0,0,0,0.2); }
        .ingredient-list li { position: relative; padding-left: 1.5rem; }
        .ingredient-list li::before { content: '✓'; position: absolute; left: 0; color: #D4AF37; font-weight: bold; }
        .gallery-img { transition: transform 0.3s ease; cursor: pointer; }
        .gallery-img:hover { transform: scale(1.05); }
        .lightbox { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.9); z-index: 100; justify-content: center; align-items: center; }
        .lightbox.active { display: flex; }
    </style>
</head>
<body class="bg-tranque-cream font-sans antialiased">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 bg-tranque-black/95 backdrop-blur-md" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 bg-white rounded-full flex items-center justify-center">
                        <span class="font-display text-2xl text-tranque-black">T</span>
                    </div>
                    <span class="font-display text-2xl text-white tracking-wider">LA TRANQUERITA</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#inicio" class="text-gray-300 hover:text-tranque-gold font-medium transition">Inicio</a>
                    <a href="#productos" class="text-gray-300 hover:text-tranque-gold font-medium transition">Productos</a>
                    <a href="#galeria" class="text-gray-300 hover:text-tranque-gold font-medium transition">Galería</a>
                    <a href="#veganas" class="text-gray-300 hover:text-tranque-gold font-medium transition">Veganas</a>
                    <a href="#pedido" class="text-gray-300 hover:text-tranque-gold font-medium transition">Hacer Pedido</a>
                </div>
                <a href="https://wa.me/5491163647783" class="bg-tranque-gold text-tranque-black px-6 py-2 rounded-full font-bold hover:bg-white transition flex items-center space-x-2">
                    <i class="fab fa-whatsapp"></i>
                    <span>Pedir Ahora</span>
                </a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="inicio" class="hero-bg min-h-screen flex items-center justify-center relative">
        <div class="absolute inset-0 bg-gradient-to-b from-transparent via-transparent to-tranque-cream"></div>
        <div class="relative z-10 text-center px-4 max-w-6xl mx-auto">
            <div class="mb-8 inline-block bg-white/10 backdrop-blur-md p-6 rounded-full">
                <img src="/mnt/kimi/upload/1000492728.jpg" alt="La Tranquerita Logo" class="w-32 h-32 object-contain rounded-full border-4 border-tranque-gold shadow-2xl mx-auto">
            </div>
            <h1 class="font-display text-6xl md:text-8xl lg:text-9xl text-white mb-4 tracking-wider drop-shadow-2xl">LA TRANQUERITA</h1>
            <p class="font-serif text-2xl md:text-3xl text-tranque-gold mb-6 italic">Quesos & Fiambres Artesanales</p>
            <p class="text-xl text-gray-200 mb-10 max-w-2xl mx-auto font-light">Picadas premium elaboradas con los mejores productos. Tradición y calidad en cada tabla.</p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
                <a href="#productos" class="bg-tranque-gold text-tranque-black px-8 py-4 rounded-full font-bold text-lg hover:bg-white transition-all shadow-2xl transform hover:-translate-y-1">Ver Productos</a>
                <a href="https://wa.me/5491163647783" class="border-2 border-white text-white px-8 py-4 rounded-full font-bold text-lg hover:bg-white hover:text-tranque-black transition-all flex items-center"><i class="fab fa-whatsapp mr-2"></i> Pedir por WhatsApp</a>
            </div>
        </div>
    </section>

    <!-- Productos Section -->
    <section id="productos" class="py-20 px-4 bg-tranque-cream">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <span class="text-tranque-red font-bold tracking-widest uppercase text-sm">Nuestras Especialidades</span>
                <h2 class="font-display text-5xl md:text-6xl text-tranque-black mt-2 mb-4">NUESTRAS PICADAS</h2>
                <div class="w-24 h-1 bg-tranque-gold mx-auto rounded-full"></div>
            </div>

            <!-- Picada de Quesos -->
            <div class="mb-16">
                <h3 class="font-display text-4xl text-tranque-black mb-8 text-center border-b-2 border-tranque-gold pb-4"><i class="fas fa-cheese text-tranque-gold mr-3"></i>PICADA DE QUESOS</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
                    <div class="product-card bg-white rounded-2xl overflow-hidden shadow-xl">
                        <div class="relative h-80">
                            <img src="/mnt/kimi/upload/1000010193.jpg" alt="Picada de Quesos Chica" class="w-full h-full object-cover">
                            <div class="absolute top-4 right-4 bg-tranque-black text-white px-4 py-2 rounded-full font-bold">8-12 personas</div>
                        </div>
                        <div class="p-6">
                            <div class="flex justify-between items-start mb-4">
                                <div>
                                    <h4 class="font-display text-2xl text-tranque-black">Picada de Quesos</h4>
                                    <p class="text-gray-500 text-sm">Comen 8, pican 12</p>
                                </div>
                                <span class="text-3xl font-bold text-tranque-gold">$60.000</span>
                            </div>
                            <ul class="ingredient-list text-gray-700 space-y-1 text-sm mb-6">
                                <li>Tybo/Danbo</li><li>Queso cheddar</li><li>Queso ahumado</li><li>Queso al pesto</li>
                                <li>Queso Roquefort</li><li>Queso pategrás</li><li>Queso con pimentón</li><li>Aceitunas verdes</li>
                            </ul>
                            <button onclick="addToCart('Picada de Quesos (Chica)', 60000)" class="w-full bg-tranque-black text-white py-3 rounded-lg font-semibold hover:bg-tranque-gold hover:text-tranque-black transition">Agregar al Pedido</button>
                        </div>
                    </div>
                    <div class="product-card bg-white rounded-2xl overflow-hidden shadow-xl">
                        <div class="relative h-80">
                            <img src="/mnt/kimi/upload/1000457523.jpg" alt="Picada de Quesos Grande" class="w-full h-full object-cover">
                            <div class="absolute top-4 right-4 bg-tranque-gold text-tranque-black px-4 py-2 rounded-full font-bold">12-18 personas</div>
                        </div>
                        <div class="p-6">
                            <div class="flex justify-between items-start mb-4">
                                <div>
                                    <h4 class="font-display text-2xl text-tranque-black">Picada de Quesos</h4>
                                    <p class="text-gray-500 text-sm">Comen 12, pican 18</p>
                                </div>
                                <span class="text-3xl font-bold text-tranque-gold">$70.000</span>
                            </div>
                            <ul class="ingredient-list text-gray-700 space-y-1 text-sm mb-6">
                                <li>Tybo/Danbo</li><li>Queso cheddar</li><li>Queso ahumado</li><li>Queso al pesto</li>
                                <li>Queso Roquefort</li><li>Queso pategrás</li><li>Queso con pimentón</li><li>Aceitunas verdes</li>
                            </ul>
                            <button onclick="addToCart('Picada de Quesos (Grande)', 70000)" class="w-full bg-tranque-black text-white py-3 rounded-lg font-semibold hover:bg-tranque-gold hover:text-tranque-black transition">Agregar al Pedido</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Picada Premium -->
            <div class="mb-16">
                <h3 class="font-display text-4xl text-tranque-black mb-8 text-center border-b-2 border-tranque-red pb-4"><i class="fas fa-crown text-tranque-gold mr-3"></i>PICADA PREMIUM</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
                    <div class="product-card bg-white rounded-2xl overflow-hidden shadow-xl border-2 border-tranque-gold/30">
                        <div class="relative h-80">
                            <img src="/mnt/kimi/upload/1000373127.jpg" alt="Picada Premium Chica" class="w-full h-full object-cover">
                            <div class="absolute top-4 right-4 bg-gradient-to-r from-yellow-400 to-yellow-600 text-tranque-black px-4 py-2 rounded-full font-bold shadow-lg"><i class="fas fa-star mr-1"></i> PREMIUM</div>
                            <div class="absolute top-4 left-4 bg-tranque-black text-white px-4 py-2 rounded-full font-bold text-sm">8-12 personas</div>
                        </div>
                        <div class="p-6">
                            <div class="flex justify-between items-start mb-4">
                                <div>
                                    <h4 class="font-display text-2xl text-tranque-black">Picada Premium</h4>
                                    <p class="text-gray-500 text-sm">Comen 8, pican 12</p>
                                </div>
                                <span class="text-3xl font-bold text-tranque-red">$69.000</span>
                            </div>
                            <ul class="ingredient-list text-gray-700 space-y-1 text-sm mb-6">
                                <li>Brie</li><li>Danbo/Tybo</li><li>Patron</li><li>Mortadela con pistacho</li>
                                <li>Jamón natural</li><li>Lomo ahumado</li><li>Crudo Parma</li><li>Salame cagnoli</li>
                                <li>Queso Roquefort</li><li>Queso pategrás</li><li>Aceitunas verdes y negras</li><li>Tomates cherry</li>
                            </ul>
                            <button onclick="addToCart('Picada Premium (Chica)', 69000)" class="w-full bg-gradient-to-r from-tranque-gold to-yellow-600 text-tranque-black py-3 rounded-lg font-bold hover:shadow-lg transition">Agregar al Pedido</button>
                        </div>
                    </div>
                    <div class="product-card bg-white rounded-2xl overflow-hidden shadow-xl border-2 border-tranque-gold/30">
                        <div class="relative h-80">
                            <img src="/mnt/kimi/upload/1000459571.jpg" alt="Picada Premium Grande" class="w-full h-full object-cover">
                            <div class="absolute top-4 right-4 bg-gradient-to-r from-yellow-400 to-yellow-600 text-tranque-black px-4 py-2 rounded-full font-bold shadow-lg"><i class="fas fa-star mr-1"></i> PREMIUM</div>
                            <div class="absolute top-4 left-4 bg-tranque-black text-white px-4 py-2 rounded-full font-bold text-sm">12-18 personas</div>
                        </div>
                        <div class="p-6">
                            <div class="flex justify-between items-start mb-4">
                                <div>
                                    <h4 class="font-display text-2xl text-tranque-black">Picada Premium</h4>
                                    <p class="text-gray-500 text-sm">Comen 12, pican 18</p>
                                </div>
                                <span class="text-3xl font-bold text-tranque-red">$85.000</span>
                            </div>
                            <ul class="ingredient-list text-gray-700 space-y-1 text-sm mb-6">
                                <li>Brie</li><li>Danbo/Tybo</li><li>Patron</li><li>Mortadela con pistacho</li>
                                <li>Jamón natural</li><li>Lomo ahumado</li><li>Crudo Parma</li><li>Salame cagnoli</li>
                                <li>Queso Roquefort</li><li>Queso pategrás</li><li>Aceitunas verdes y negras</li><li>Tomates cherry</li>
                            </ul>
                            <button onclick="addToCart('Picada Premium (Grande)', 85000)" class="w-full bg-gradient-to-r from-tranque-gold to-yellow-600 text-tranque-black py-3 rounded-lg font-bold hover:shadow-lg transition">Agregar al Pedido</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Picada Clásica -->
            <div class="mb-16">
                <h3 class="font-display text-4xl text-tranque-black mb-8 text-center border-b-2 border-gray-400 pb-4"><i class="fas fa-utensils text-gray-600 mr-3"></i>PICADA CLÁSICA</h3>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-6xl mx-auto">
                    <div class="product-card bg-white rounded-2xl overflow-hidden shadow-lg">
                        <div class="relative h-64">
                            <img src="/mnt/kimi/upload/1000459248.jpg" alt="Picada Clásica Chica" class="w-full h-full object-cover">
                            <div class="absolute top-4 right-4 bg-tranque-black text-white px-3 py-1 rounded-full text-sm font-bold">3-6 personas</div>
                        </div>
                        <div class="p-5">
                            <div class="flex justify-between items-start mb-3">
                                <h4 class="font-display text-xl text-tranque-black">Clásica Chica</h4>
                                <span class="text-2xl font-bold text-tranque-gold">$35.000</span>
                            </div>
                            <ul class="ingredient-list text-gray-600 space-y-1 text-xs mb-4">
                                <li>Lomito ahumado</li><li>Mortadela</li><li>Bondiola</li><li>Jamón cocido</li>
                                <li>Salame</li><li>Longaniza</li><li>Queso pategrás</li><li>Queso Roquefort</li>
                                <li>Queso cheddar</li><li>Aceitunas</li><li>Queso tybo/Danbo</li>
                            </ul>
                            <button onclick="addToCart('Picada Clásica (Chica)', 35000)" class="w-full bg-tranque-black text-white py-2 rounded-lg font-semibold hover:bg-gray-800 transition text-sm">Agregar</button>
                        </div>
                    </div>
                    <div class="product-card bg-white rounded-2xl overflow-hidden shadow-lg">
                        <div class="relative h-64">
                            <img src="/mnt/kimi/upload/1000459572.jpg" alt="Picada Clásica Mediana" class="w-full h-full object-cover">
                            <div class="absolute top-4 right-4 bg-tranque-black text-white px-3 py-1 rounded-full text-sm font-bold">8-12 personas</div>
                        </div>
                        <div class="p-5">
                            <div class="flex justify-between items-start mb-3">
                                <h4 class="font-display text-xl text-tranque-black">Clásica Mediana</h4>
                                <span class="text-2xl font-bold text-tranque-gold">$69.000</span>
                            </div>
                            <ul class="ingredient-list text-gray-600 space-y-1 text-xs mb-4">
                                <li>Lomito ahumado</li><li>Mortadela</li><li>Bondiola</li><li>Jamón cocido y crudo</li>
                                <li>Salame</li><li>Longaniza</li><li>Queso pategrás</li><li>Queso Roquefort</li>
                                <li>Queso cheddar</li><li>Aceitunas</li><li>Leberwurst</li><li>Pepinillos agridulces</li>
                            </ul>
                            <button onclick="addToCart('Picada Clásica (Mediana)', 69000)" class="w-full bg-tranque-black text-white py-2 rounded-lg font-semibold hover:bg-gray-800 transition text-sm">Agregar</button>
                        </div>
                    </div>
                    <div class="product-card bg-white rounded-2xl overflow-hidden shadow-lg">
                        <div class="relative h-64">
                            <img src="/mnt/kimi/upload/1000456518.jpg" alt="Picada Clásica Grande" class="w-full h-full object-cover">
                            <div class="absolute top-4 right-4 bg-tranque-gold text-tranque-black px-3 py-1 rounded-full text-sm font-bold">12-18 personas</div>
                        </div>
                        <div class="p-5">
                            <div class="flex justify-between items-start mb-3">
                                <h4 class="font-display text-xl text-tranque-black">Clásica Grande</h4>
                                <span class="text-2xl font-bold text-tranque-gold">$79.000</span>
                            </div>
                            <ul class="ingredient-list text-gray-600 space-y-1 text-xs mb-4">
                                <li>Lomito ahumado</li><li>Mortadela</li><li>Bondiola</li><li>Jamón cocido y crudo</li>
                                <li>Salame</li><li>Longaniza</li><li>Queso pategrás</li><li>Queso Roquefort</li>
                                <li>Queso cheddar</li><li>Aceitunas</li><li>Leberwurst</li><li>Pepinillos agridulces</li>
                            </ul>
                            <button onclick="addToCart('Picada Clásica (Grande)', 79000)" class="w-full bg-tranque-black text-white py-2 rounded-lg font-semibold hover:bg-gray-800 transition text-sm">Agregar</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Galería Section -->
    <section id="galeria" class="py-20 px-4 bg-white">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <span class="text-tranque-gold font-bold tracking-widest uppercase text-sm">Nuestro Trabajo</span>
                <h2 class="font-display text-5xl md:text-6xl text-tranque-black mt-2 mb-4">GALERÍA</h2>
                <div class="w-24 h-1 bg-tranque-gold mx-auto rounded-full"></div>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div class="space-y-4">
                    <img src="/mnt/kimi/upload/1000459572.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-48 object-cover rounded-lg shadow-md" alt="Picada 1">
                    <img src="/mnt/kimi/upload/1000457517.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-64 object-cover rounded-lg shadow-md" alt="Picada 2">
                </div>
                <div class="space-y-4">
                    <img src="/mnt/kimi/upload/1000459549.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-64 object-cover rounded-lg shadow-md" alt="Picada 3">
                    <img src="/mnt/kimi/upload/1000459248.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-48 object-cover rounded-lg shadow-md" alt="Picada 4">
                </div>
                <div class="space-y-4">
                    <img src="/mnt/kimi/upload/1000456510.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-48 object-cover rounded-lg shadow-md" alt="Picada 5">
                    <img src="/mnt/kimi/upload/1000457523.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-64 object-cover rounded-lg shadow-md" alt="Picada 6">
                </div>
                <div class="space-y-4">
                    <img src="/mnt/kimi/upload/1000010193.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-64 object-cover rounded-lg shadow-md" alt="Picada 7">
                    <img src="/mnt/kimi/upload/1000373127.jpg" onclick="openLightbox(this.src)" class="gallery-img w-full h-48 object-cover rounded-lg shadow-md" alt="Picada 8">
                </div>
            </div>
        </div>
    </section>

    <!-- Lightbox -->
    <div id="lightbox" class="lightbox" onclick="closeLightbox()">
        <img id="lightbox-img" src="" alt="Picada ampliada">
        <button class="absolute top-4 right-4 text-white text-4xl hover:text-tranque-gold">&times;</button>
    </div>

    <!-- Veganas Section -->
    <section id="veganas" class="py-20 px-4 bg-gradient-to-br from-green-50 to-emerald-100">
        <div class="max-w-5xl mx-auto">
            <div class="text-center mb-12">
                <span class="bg-gradient-to-r from-green-700 to-green-500 text-white px-4 py-2 rounded-full font-bold text-sm uppercase"><i class="fas fa-leaf mr-2"></i>100% Plant Based</span>
                <h2 class="font-display text-5xl text-tranque-black mt-6 mb-4">OPCIONES VEGANAS</h2>
                <div class="w-24 h-1 bg-green-600 mx-auto rounded-full mb-6"></div>
            </div>
            <div class="bg-white rounded-3xl shadow-2xl p-8 md:p-12 flex flex-col md:flex-row items-center gap-8">
                <div class="flex-1">
                    <h3 class="font-display text-3xl text-green-800 mb-4">Picada Vegana Personalizada</h3>
                    <p class="text-gray-600 mb-6">Armamos tu picada a medida con productos 100% vegetales:</p>
                    <ul class="space-y-3 text-gray-700 mb-8">
                        <li class="flex items-center"><i class="fas fa-check-circle text-green-500 mr-3"></i> Quesos de castaña o almendras</li>
                        <li class="flex items-center"><i class="fas fa-check-circle text-green-500 mr-3"></i> Hummus y dips variados</li>
                        <li class="flex items-center"><i class="fas fa-check-circle text-green-500 mr-3"></i> Vegetales asados y crudos</li>
                        <li class="flex items-center"><i class="fas fa-check-circle text-green-500 mr-3"></i> Frutos secos y semillas</li>
                    </ul>
                    <a href="https://wa.me/5491163647783?text=Hola! Quiero consultar por la picada vegana" class="inline-flex items-center bg-green-600 text-white px-8 py-3 rounded-full font-bold hover:bg-green-700 transition shadow-lg"><i class="fab fa-whatsapp mr-2 text-xl"></i>Consultar por Veganas</a>
                </div>
                <div class="flex-1 relative">
                    <img src="/mnt/kimi/upload/1000457517.jpg" alt="Picada Vegana" class="relative rounded-2xl shadow-2xl w-full object-cover h-80">
                </div>
            </div>
        </div>
    </section>

    <!-- Pedido Section -->
    <section id="pedido" class="py-20 px-4 bg-tranque-black text-white">
        <div class="max-w-4xl mx-auto text-center">
            <h2 class="font-display text-5xl mb-6">¿CÓMO PEDIR?</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
                <div class="p-6">
                    <div class="w-16 h-16 bg-tranque-gold rounded-full flex items-center justify-center mx-auto mb-4 text-tranque-black text-2xl font-bold">1</div>
                    <h3 class="font-bold text-xl mb-2">Elegí</h3>
                    <p class="text-gray-400">Seleccioná tu picada favorita</p>
                </div>
                <div class="p-6">
                    <div class="w-16 h-16 bg-tranque-gold rounded-full flex items-center justify-center mx-auto mb-4 text-tranque-black text-2xl font-bold">2</div>
                    <h3 class="font-bold text-xl mb-2">Escribinos</h3>
                    <p class="text-gray-400">Contactanos por WhatsApp</p>
                </div>
                <div class="p-6">
                    <div class="w-16 h-16 bg-tranque-gold rounded-full flex items-center justify-center mx-auto mb-4 text-tranque-black text-2xl font-bold">3</div>
                    <h3 class="font-bold text-xl mb-2">Recibí</h3>
                    <p class="text-gray-400">Delivery o retiro</p>
                </div>
            </div>
            <div class="bg-white/10 rounded-2xl p-8 backdrop-blur-sm">
                <h3 class="font-display text-3xl mb-4 text-tranque-gold">¡HACÉ TU PEDIDO AHORA!</h3>
                <p class="text-gray-300 mb-6">Lunes a Sábado de 10:00 a 20:00 hs</p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center">
                    <a href="https://wa.me/5491163647783" class="bg-green-500 text-white px-8 py-4 rounded-full font-bold text-lg hover:bg-green-600 transition flex items-center justify-center space-x-2"><i class="fab fa-whatsapp text-2xl"></i><span>WhatsApp: 11-6364-7783</span></a>
                    <a href="tel:+5491163647783" class="bg-tranque-gold text-tranque-black px-8 py-4 rounded-full font-bold text-lg hover:bg-white transition flex items-center justify-center space-x-2"><i class="fas fa-phone"></i><span>Llamar</span></a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-8">
            <div>
                <span class="font-display text-2xl text-white">LA TRANQUERITA</span>
                <p class="text-sm mt-4">Quesos & Fiambres artesanales desde 2018.</p>
            </div>
            <div>
                <h4 class="text-white font-bold mb-4">Productos</h4>
                <ul class="space-y-2 text-sm">
                    <li><a href="#" class="hover:text-tranque-gold transition">Picada de Quesos</a></li>
                    <li><a href="#" class="hover:text-tranque-gold transition">Picada Premium</a></li>
                    <li><a href="#" class="hover:text-tranque-gold transition">Picada Clásica</a></li>
                    <li><a href="#" class="hover:text-tranque-gold transition">Opciones Veganas</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-bold mb-4">Contacto</h4>
                <ul class="space-y-2 text-sm">
                    <li><i class="fab fa-whatsapp mr-2"></i>11-6364-7783</li>
                    <li><i class="fas fa-envelope mr-2"></i>latranquerita@gmail.com</li>
                    <li><i class="fas fa-map-marker-alt mr-2"></i>Buenos Aires, Argentina</li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-bold mb-4">Seguinos</h4>
                <div class="flex space-x-4">
                    <a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-tranque-gold hover:text-tranque-black transition"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-tranque-gold hover:text-tranque-black transition"><i class="fab fa-facebook-f"></i></a>
                </div>
            </div>
        </div>
        <div class="max-w-7xl mx-auto px-4 mt-8 pt-8 border-t border-gray-800 text-center text-sm">
            <p>&copy; 2024 La Tranquerita. Todos los derechos reservados.</p>
        </div>
    </footer>

    <!-- WhatsApp Float -->
    <a href="https://wa.me/5491163647783" class="fixed bottom-6 right-6 bg-green-500 text-white w-16 h-16 rounded-full flex items-center justify-center shadow-2xl hover:scale-110 transition z-50 animate-bounce">
        <i class="fab fa-whatsapp text-3xl"></i>
    </a>

    <!-- Cart Modal -->
    <div id="cartModal" class="fixed inset-0 bg-black/50 hidden z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6">
            <div class="flex justify-between items-center mb-4">
                <h3 class="font-display text-2xl text-tranque-black">Tu Pedido</h3>
                <button onclick="closeCart()" class="text-gray-500 hover:text-red-500"><i class="fas fa-times text-xl"></i></button>
            </div>
            <div id="cartItems" class="space-y-3 mb-4 max-h-60 overflow-y-auto"></div>
            <div class="border-t pt-4 mb-4">
                <div class="flex justify-between text-xl font-bold text-tranque-black">
                    <span>Total:</span>
                    <span id="cartTotal">$0</span>
                </div>
            </div>
            <a href="https://wa.me/5491163647783" id="whatsappLink" class="block w-full bg-green-500 text-white text-center py-3 rounded-lg font-bold hover:bg-green-600 transition"><i class="fab fa-whatsapp mr-2"></i>Enviar Pedido por WhatsApp</a>
        </div>
    </div>

    <script>
        let cart = [];
        
        function addToCart(name, price) {
            cart.push({ name, price });
            updateCart();
            showNotification(`${name} agregado`);
        }
        
        function updateCart() {
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            const whatsappLink = document.getElementById('whatsappLink');
            
            cartItems.innerHTML = cart.map((item, index) => `
                <div class="flex justify-between items-center bg-gray-50 p-3 rounded-lg">
                    <div>
                        <p class="font-semibold text-tranque-black">${item.name}</p>
                        <p class="text-tranque-gold font-bold">$${item.price.toLocaleString()}</p>
                    </div>
                    <button onclick="removeFromCart(${index})" class="text-red-500 hover:text-red-700"><i class="fas fa-trash"></i></button>
                </div>
            `).join('');
            
            const total = cart.reduce((sum, item) => sum + item.price, 0);
            cartTotal.textContent = `$${total.toLocaleString()}`;
            
            const message = `Hola! Quiero hacer un pedido:%0A${cart.map(item => `- ${item.name}: $${item.price.toLocaleString()}`).join('%0A')}%0A%0ATotal: $${total.toLocaleString()}`;
            whatsappLink.href = `https://wa.me/5491163647783?text=${message}`;
            
            document.getElementById('cartModal').classList.remove('hidden');
        }
        
        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCart();
            if (cart.length === 0) closeCart();
        }
        
        function closeCart() {
            document.getElementById('cartModal').classList.add('hidden');
        }
        
        function showNotification(message) {
            const notification = document.createElement('div');
            notification.className = 'fixed top-24 right-4 bg-tranque-black text-white px-6 py-3 rounded-lg shadow-2xl z-50';
            notification.innerHTML = `<i class="fas fa-check-circle text-green-500 mr-2"></i>${message}`;
            document.body.appendChild(notification);
            setTimeout(() => notification.remove(), 3000);
        }

        function openLightbox(src) {
            document.getElementById('lightbox-img').src = src;
            document.getElementById('lightbox').classList.add('active');
        }

        function closeLightbox() {
            document.getElementById('lightbox').classList.remove('active');
        }
    </script>
</body>
</html>
