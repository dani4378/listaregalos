
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Regalos de Dani</title>
    <style>
        :root {
            --bg: #faf7f5;
            --surface: #ffffff;
            --primary: #231f20;
            --accent: #d96b43;
            --accent-hover: #c05832;
            --text: #2c2829;
            --muted: #6e6769;
            --border: #ebe4e0;
            --shadow: 0 10px 28px rgba(35, 31, 32, 0.07);
            --shadow-hover: 0 16px 36px rgba(35, 31, 32, 0.13);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            min-height: 100vh;
            line-height: 1.5;
        }

        /* Hero / Encabezado Principal */
        header.hero {
            background: linear-gradient(135deg, #fff6f1 0%, #f7ebe4 100%);
            border-bottom: 1px solid var(--border);
            padding: 64px 24px 56px;
            text-align: center;
        }

        .hero-tag {
            display: inline-block;
            background-color: #ffffff;
            color: var(--accent);
            border: 1px solid var(--border);
            padding: 6px 16px;
            border-radius: 999px;
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 0.04em;
            margin-bottom: 16px;
        }

        header.hero h1 {
            font-size: clamp(2.4rem, 5vw, 3.6rem);
            color: var(--primary);
            font-weight: 800;
            letter-spacing: -0.02em;
            margin-bottom: 12px;
        }

        header.hero p {
            max-width: 540px;
            margin: 0 auto;
            color: var(--muted);
            font-size: 1.08rem;
        }

        /* Contenedor Principal */
        main.container {
            max-width: 1180px;
            margin: 0 auto;
            padding: 48px 24px 80px;
        }

        .section-heading {
            text-align: center;
            margin-bottom: 36px;
        }

        .section-heading h2 {
            font-size: 1.65rem;
            color: var(--primary);
            margin-bottom: 6px;
        }

        .section-heading p {
            color: var(--muted);
            font-size: 0.98rem;
        }

        /* Cuadrícula de Categorías */
        .categorias-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 26px;
        }

        .categoria-card {
            background: var(--surface);
            border-radius: 18px;
            overflow: hidden;
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            cursor: pointer;
            transition: transform 0.25s ease, box-shadow 0.25s ease;
            display: flex;
            flex-direction: column;
        }

        .categoria-card:hover {
            transform: translateY(-6px);
            box-shadow: var(--shadow-hover);
        }

        .categoria-cover {
            position: relative;
            height: 200px;
            background: #e9e2de;
            overflow: hidden;
        }

        .categoria-cover img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }

        .categoria-card:hover .categoria-cover img {
            transform: scale(1.06);
        }

        .categoria-badge {
            position: absolute;
            top: 14px;
            right: 14px;
            background: rgba(255, 255, 255, 0.94);
            color: var(--primary);
            padding: 5px 12px;
            border-radius: 999px;
            font-size: 0.8rem;
            font-weight: 700;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }

        .categoria-info {
            padding: 22px 24px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .categoria-title-group {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .categoria-icon {
            font-size: 1.65rem;
            line-height: 1;
        }

        .categoria-info h3 {
            font-size: 1.25rem;
            color: var(--primary);
            font-weight: 700;
        }

        .categoria-arrow {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background: #faf5f2;
            color: var(--accent);
            display: grid;
            place-items: center;
            font-weight: 700;
            transition: background 0.2s ease, color 0.2s ease;
        }

        .categoria-card:hover .categoria-arrow {
            background: var(--accent);
            color: #ffffff;
        }

        /* Vista Interna de Productos */
        .vista-productos {
            display: none;
            animation: fadeIn 0.3s ease;
        }

        .vista-productos.activa {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .barra-superior {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            margin-bottom: 32px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--border);
        }

        .btn-volver {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: var(--surface);
            color: var(--primary);
            border: 1.5px solid var(--border);
            padding: 10px 18px;
            border-radius: 999px;
            font-size: 0.95rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-volver:hover {
            border-color: var(--primary);
            background: var(--primary);
            color: #ffffff;
        }

        .titulo-categoria-activa {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.75rem;
            color: var(--primary);
        }

        .productos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
            gap: 26px;
        }

        .producto-card {
            background: var(--surface);
            border-radius: 16px;
            overflow: hidden;
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease;
        }

        .producto-card:hover {
            transform: translateY(-4px);
        }

        .producto-img {
            width: 100%;
            height: 230px;
            object-fit: cover;
            background: #efeae7;
        }

        .producto-body {
            padding: 20px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
            justify-content: space-between;
            gap: 16px;
        }

        .producto-nombre {
            font-size: 1.12rem;
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 8px;
        }

        .producto-precio {
            font-size: 1.32rem;
            font-weight: 800;
            color: var(--accent);
        }

        .btn-tienda {
            display: block;
            width: 100%;
            text-align: center;
            background: var(--primary);
            color: #ffffff;
            text-decoration: none;
            padding: 12px 16px;
            border-radius: 10px;
            font-weight: 600;
            font-size: 0.95rem;
            transition: background 0.2s ease;
        }

        .btn-tienda:hover {
            background: var(--accent);
        }

        footer {
            text-align: center;
            padding: 24px;
            color: var(--muted);
            font-size: 0.9rem;
            border-top: 1px solid var(--border);
        }
    </style>
</head>
<body>

    <header class="hero">
        <span class="hero-tag">Wishlist Oficial</span>
        <h1>Regalos de Dani</h1>
        <p>Elige una categoría para descubrir las ideas de regalos.</p>
    </header>

    <main class="container">
        <!-- VISTA 1: Solo categorías -->
        <section id="vista-categorias">
            <div class="section-heading">
                <h2>Explora por categoría</h2>
                <p>Haz clic en cualquier categoría para ver los artículos disponibles</p>
            </div>
            <div class="categorias-grid" id="grid-categorias"></div>
        </section>

        <!-- VISTA 2: Productos dentro de la categoría elegida -->
        <section id="vista-productos" class="vista-productos">
            <div class="barra-superior">
                <button class="btn-volver" onclick="volverACategorias()">← Volver a categorías</button>
                <h2 class="titulo-categoria-activa" id="titulo-categoria-activa"></h2>
            </div>
            <div class="productos-grid" id="grid-productos"></div>
        </section>
    </main>

    <footer>
        Hecho con cariño • Regalos de Dani
    </footer>

    <script>
        // 1. CONFIGURACIÓN DE CATEGORÍAS Y PRODUCTOS
        // Aquí puedes agregar más productos, cambiar fotos, precios y enlaces
        const catalogo = [
            {
                id: "skincare",
                nombre: "Skincare",
                icono: "✨",
                imagen: "https://bebeautycostarica.com/cdn/shop/files/SK_217657641232259d9ea38eb628.webp?v=1770252440&width=2000",
                productos: [
                    {
                        nombre: "StarFace Kit (Azul o Rosado)",
                        precio: "$19",
                        foto: "https://m.media-amazon.com/images/W/BW_MEDIAX_AVIF_MEASUREMENT_1306696-T4/images/I/61yh4HrKBUL._SL1500_.jpg",
                        url: "https://a.co/d/01Pr3ppU"
                    },
                    {
                        nombre: "StarFace",
                        precio: "$13",
                        foto: "https://m.media-amazon.com/images/I/61CD3nn7jKL._AC_AIweblab1392912,T3_FMavif_SF1358,1358_PQ60_.jpg?aicid=detailPage-mediaBlock",
                        url: "https://a.co/d/0hnoQ72D"
                    },
                    {
                        nombre: "StarFace Nose Patch",
                        precio: "$14",
                        foto: "https://m.media-amazon.com/images/I/61Bb1tbFBHL._AC_AIweblab1392912,T3_FMavif_SF1358,1358_PQ60_.jpg?aicid=detailPage-mediaBlock",
                        url: "https://a.co/d/0fSrT3HS"
                    }
                    ,
                    {
                        nombre: "Light Acne Treatment ",
                        precio: "$89",
                        foto: "https://media.ulta.com/i/ulta/2636483?w=1080&h=1080&fmt=auto ",
                        url: "https://www.ulta.com/p/bye-acne-3-minute-blue-red-light-therapy-acne-treatment-pimprod2050183?sku=2636483 "
                    }
                    ,
                    {
                        nombre: "Queloide bump ",
                        precio: "$13",
                        foto: "https://m.media-amazon.com/images/I/71dgRWtbtUL._AC_AIweblab1392912,T3_FMavif_SF1358,1358_PQ60_.jpg?aicid=detailPage-mediaBlock ",
                        url: "https://a.co/d/0aN8yiIW"
                    }
                    ,
                    {
                        nombre: "Acne tools ",
                        precio: "$9",
                        foto: "https://m.media-amazon.com/images/I/71s-S2LJxkL._AC_AIweblab1392912,T3_FMavif_SF1358,1358_PQ60_.jpg?aicid=detailPage-mediaBlock",
                        url: "https://a.co/d/0554bFLJ"
                    }
                ]
            },
            {
                id: "legos",
                nombre: "Legos",
                icono: "🧱",
                imagen: "https://media.admagazine.com/photos/6a2745a17c591540452003bc/1:1/w_2001,h_2001,c_limit/IMG_5277.jpeg",
                productos: [
                    {
                        nombre: "Cozy plants",
                        precio: "$23 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/blt8195478ea5e53d5d/10371_Prod.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2",
                        url: "https://www.lego.com/en-us/product/cozy-plants-10371"
                    },
                    {
                        nombre: "Rocking plants ",
                        precio: "$23",
                        foto: "https://www.lego.com/cdn/cs/set/assets/bltf94cb9a8908c9cc9/blte47c9a08c6295596-11506_Prod.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2 ",
                        url: "https://www.lego.com/en-us/product/rocking-plants-11506"
                    }
                    ,
                    {
                        nombre: "Pothos ",
                        precio: "$60 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/bltd53974bcfbc52afe/bltc8cac287dd2bee85-11512_Prod.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2 ",
                        url: "https://www.lego.com/en-us/product/hanging-golden-pothos-11512 "
                    }
                    ,
                    {
                        nombre: "Pua ",
                        precio: "$70 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/blta69205b58fe03124/bltbc19e105e483f56b-43292_Prod.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2 ",
                        url: "https://www.lego.com/en-us/product/pua-43292 "
                    }
                    ,
                    {
                        nombre: "Kakamora ",
                        precio: "$40 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/bltb1af20b8aa38867f/blt61ce460cf4bb9a88-43293_Prod.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2 ",
                        url: "https://www.lego.com/en-us/product/kakamora-43293 "
                    }
                    ,
                    {
                        nombre: "Soccer Ball ",
                        precio: "$130 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/blt04675f933d657700/bltec1b6ad847503d45-43019_Prod.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2 ",
                        url: "https://www.lego.com/en-us/product/soccer-ball-43019 "
                    }
                    ,
                    {
                        nombre: "Mineral collection ",
                        precio: "$60 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/blt49598d5e86615a68/21362_Prod_en-gb.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2",
                        url: "https://www.lego.com/en-us/product/mineral-collection-21362 "
                    }
                    ,
                    {
                        nombre: "Mario kart ",
                        precio: "$169 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/blt9b9bd9113f7f11d9/72037_Prod_en-gb.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2 ",
                        url: "https://www.lego.com/en-us/product/mario-kart-mario-standard-kart-72037 "
                    }
                    ,
                    {
                        nombre: "Darth vader ",
                        precio: "$100 ",
                        foto: "https://www.lego.com/cdn/cs/set/assets/bltb34d060f5d70fb4c/blt5dd4a50337c9d86b-75461_Prod.png?format=webply&fit=bounds&quality=60&width=800&height=800&dpr=2 ",
                        url: "http://lego.com/en-us/product/up-scaled-darth-vader-minifigure-75461 "
                    }
                ]
            },
            {
                id: "funkos",
                nombre: "Funkos",
                icono: "👾",
                imagen: "https://funko.com/dw/image/v2/BGTS_PRD/on/demandware.static/-/Sites-funko-master-catalog/default/dw1f7f624b/images/funko/upload/1/95129-POP-StarWars-SWAS2-Gree-FE-Lifestyle-04232026-1x1.jpg?sw=346&sh=346",
                productos: [
                    {
                        nombre: "Ariel book ",
                        precio: "$13 ",
                        foto: "https://funko.com/dw/image/v2/BGTS_PRD/on/demandware.static/-/Sites-funko-master-catalog/default/dw595db4ea/images/funko/upload/1/93219_LittleMermaid_ArielsGrotto_POPNook_GLAM-WEB.png?sw=800&sh=800 ",
                        url: "https://funko.com/pop-nooks-ariel-under-the-sea/93219.html "
                    }
                    ,
                    {
                        nombre: "Moana",
                        precio: "$15 ",
                        foto: "https://funko.com/dw/image/v2/BGTS_PRD/on/demandware.static/-/Sites-funko-master-catalog/default/dw95957ac3/images/funko/upload/1/92026_Moana2_Moana_POP_GLAM-WEB.png?sw=800&sh=800 ",
                        url: "https://funko.com/pop-moana-leaping/92026.html "
                    }
                    ,
                    {
                        nombre: "Ember ",
                        precio: "$8 ",
                        foto: "https://funko.com/dw/image/v2/BGTS_PRD/on/demandware.static/-/Sites-funko-master-catalog/default/dw9200475c/images/funko/upload/1/91798-POP-Disney-Elemental-Ember-wChase-Lifestyle-04022026-1x1.jpg?sw=800&sh=800 ",
                        url: "https://funko.com/pop-ember-lumen/91798.html "
                    }
                    ,
                    {
                        nombre: "Wade ",
                        precio: "$ 15",
                        foto: "https://funko.com/dw/image/v2/BGTS_PRD/on/demandware.static/-/Sites-funko-master-catalog/default/dwfc9fb708/images/funko/upload/1/91799-POP-Disney-Elemental-WadewChase-Lifestyle-04022026-1x1.jpg?sw=800&sh=800 ",
                        url: "https://funko.com/pop-wade-ripple/91799.html "
                    }
                    ,
                    {
                        nombre: "Bitty pop ",
                        precio: "$50 ",
                        foto: "https://funko.com/dw/image/v2/BGTS_PRD/on/demandware.static/-/Sites-funko-master-catalog/default/dwbfe7b126/images/funko/upload/1/spiderman_bundle.png?sw=800&sh=800 ",
                        url: "https://funko.com/bitty-pop-spider-man-bundle/Bitty-Pop-Spider-Man-Bundle.html "
                    }
                ]
            },
            {
                id: "tecnologia",
                nombre: "Tecnología",
                icono: "🎧",
                imagen: "https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=700&q=80",
                productos: [
                    {
                        nombre: "Kirby ",
                        precio: "$80 ",
                        foto: "https://target.scene7.com/is/image/Target/GUEST_8c4d5f17-3a24-4408-ad8a-89d2f76dfe9f?wid=1200&hei=1200&qlt=80",
                        url: "https://www.target.com/p/kirby-and-the-forgotten-land-star-crossed-world-nintendo-switch-2/-/A-1011679960?preselect=94694201#lnk=sametab "
                    }
                    ,
                     {
                        nombre: "Estuche camara ",
                        precio: "$ 30",
                        foto: "https://m.media-amazon.com/images/I/812zdYUkBXL._AC_AIweblab1392912,T3_FMavif_SF1358,1358_PQ60_.jpg?aicid=detailPage-mediaBlock ",
                        url: "https://a.co/d/0ednJPxD "
                    }
                    ,
                     {
                        nombre: "Minecraft ",
                        precio: "$45 ",
                        foto: "https://m.media-amazon.com/images/I/81ezf-Px9AL._AC_AIweblab1392912,T3_FMavif_SF838,1358_PQ60_.jpg?aicid=detailPage-mediaBlock ",
                        url: "https://www.amazon.com/-/es/Minecraft-Switch-2-Nintendo/dp/B0HFSG3HNJ/ref=ast_sto_dp_puis "
                    }
                    ,
                     {
                        nombre: "Proyector ",
                        precio: "$179 ",
                        foto: "https://m.media-amazon.com/images/I/71clXQmEmZL._AC_AIweblab1392912,T3_FMavif_SF1358,1698_PQ60_.jpg?aicid=detailPage-mediaBlock ",
                        url: "https://www.amazon.com/-/es/gp/product/B0HS3R34NZ/ref=ox_sc_act_title_17?smid=ADJESFL9YUAT3&th=1 "
                    }
                ]
            },
            {
                id: "Legami",
                nombre: "Legami",
                icono: "🎨",
                imagen: "https://images.unsplash.com/photo-1513364776144-60967b0f800f?w=700&q=80",
                productos: [
                    
                     {
                        nombre: "Lapicero koala",
                        precio: "$2",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw733c46cf/images_legami/zoom/CPP0032_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-con-animal-decorativo-lovely-friends-koala-VCPP0032.html "
                    }
                    ,
                     {
                        nombre: "Lapicero ladybug",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw62f7fd30/images_legami/zoom/CPP0027_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-con-animal-decorativo-lovely-friends-ladybug-VCPP0027.html "
                    }
                    ,
                     {
                        nombre: "Lapicero oso ",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dwcab62c89/images_legami/zoom/CPP0018_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-con-animal-decorativo-lovely-friends-teddy-bear-VCPP0018.html "
                    }
                    ,
                     {
                        nombre: "Lapicero gorilla ",
                        precio: "$2",
                        foto: " https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dwb52d7896/images_legami/zoom/CPP0030_1.jpg?sw=1024&sh=1024",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-con-animal-decorativo-lovely-friends-gorilla-VCPP0030.html "
                    }
                    ,
                     {
                        nombre: "Lapicero hipopotamo ",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw7b385c74/images_legami/zoom/CPP0015_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-lovely-friends-hippo-VCPP0015.html "
                    }
                    ,
                     {
                        nombre: "Lapicero gatito ",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dwdbee7ee3/images_legami/zoom/CPP0017_1.jpg?sw=1024&sh=1024 ",
                        url: " https://www.legami.com/es-es/boligrafo-de-gel-con-animal-decorativo-lovely-friends-kitty-VCPP0017.html"
                    }
                    ,
                     {
                        nombre: "Lapicero monstro ",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw963708c9/images_legami/zoom/CPP0014_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-lovely-friends-monster-VCPP0014.html "
                    }
                    ,
                     {
                        nombre: "Lapicero león ",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw6390e2ec/images_legami/zoom/CPP0013_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-lovely-friends-lion-VCPP0013.html "
                    }
                    ,
                     {
                        nombre: "Lapicero borrable koala ",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dwb4bbe395/images_legami/zoom/EP0089_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-borrable-erasable-pen-koala-VEP0089.html "
                    }
                    ,
                     {
                        nombre: "Lapicero borrable gorila ",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw11b4227c/images_legami/zoom/EP0085_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-borrable-erasable-pen-gorilla-VEP0085.html "
                    }
                    ,
                     {
                        nombre: " Lapicero borrable gallina",
                        precio: "$2 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw9a370f8d/images_legami/zoom/EP0086_1.jpg?sw=1024&sh=1024 ",
                        url: "https://www.legami.com/es-es/boligrafo-de-gel-borrable-erasable-pen-hen-VEP0086.html "
                    }
                    ,
                     {
                        nombre: "Cartuchera de panda ",
                        precio: "$12 ",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw43c8584e/images_legami/zoom/KA0010_1.jpg?sw=1024&sh=1024",
                        url: "https://www.legami.com/es-es/estuche-de-silicona-2-en-1-kawaii-panda-VKA0010.html "
                    }
                    ,
                     {
                        nombre: "Organizador panda ",
                        precio: "$ 8",
                        foto: "https://www.legami.com/dw/image/v2/BDSQ_PRD/on/demandware.static/-/Sites-legami-master-catalog/default/dw31a6a862/images_legami/zoom/MDR0001_2.jpg?sw=600&sh=600",
                        url: "https://www.legami.com/es-es/organizador-de-escritorio-panda-VMDR0001.html"
                    }
                ]
            },
            {
                id: "otros",
                nombre: "Otros",
                icono: "🎁",
                imagen: "https://images.unsplash.com/photo-1549465220-1a8b9238cd48?w=700&q=80",
                productos: [
                    {
                        nombre: "Corcickle ",
                        precio: "$34",
                        foto: "https://m.media-amazon.com/images/I/61tgNN1IklL._AC_AIweblab1392912,T3_FMavif_SF1358,1358_PQ60_.jpg?aicid=detailPage-mediaBlock ",
                        url: "https://a.co/d/0eeCq04B "
                    }
                    ,
                     {
                        nombre: "Agenda stickers ",
                        precio: "$13 ",
                        foto: "https://thehappyplanner.com/cdn/shop/files/SV005310033664_1080x.jpg?v=1755727436 ",
                        url: "https://thehappyplanner.com/products/dark-garden-value-pack-stickers-big?variant=41776958341182 "
                    }
                    ,
                     {
                        nombre: "Notebook dark garden",
                        precio: "$12 ",
                        foto: "https://thehappyplanner.com/cdn/shop/files/ND0043C001_3003_1080x.jpg?v=1755727433 ",
                        url: "https://thehappyplanner.com/products/dark-garden-dotted-lined-classic-notebook-60-sheets?variant=41776958406718 "
                    }
                    ,
                     {
                        nombre: " Batidora",
                        precio: "$349 ",
                        foto: "https://www.kitchenaid.com/is/image/content/dam/global/shot-lists/2026/260148kpg01/260148KPG01-118_KSM192XDOA_Additional.tif?wid=1000&hei=1000&fit=constrain,1&fmt=jpg&color=ffffff ",
                        url: "https://www.kitchenaid.com/countertop-appliances/stand-mixers/tilt-head-stand-mixers/p.artisan-series-5-quart-tilt-head-stand-mixer-with-premium-touchpoints.KSM192XDOA.html?_gl=1*13iq5lq*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAt6_YBhA7EiwAeGntHKcynx46NRR-4TSicwByVl4rmZoBJcccSD4Hs63377khqsuCIO69yRoCw5AQAvD_BwE&gbraid=0AAAABBQiMWPSM_Xd19sOXc6LrHsDO8QyG "
                    }
                ]
            }
        ];

        const vistaCategorias = document.getElementById("vista-categorias");
        const vistaProductos = document.getElementById("vista-productos");
        const gridCategorias = document.getElementById("grid-categorias");
        const gridProductos = document.getElementById("grid-productos");
        const tituloCategoriaActiva = document.getElementById("titulo-categoria-activa");

        // 2. RENDERIZAR LAS TARJETAS DE CATEGORÍAS
        function renderCategorias() {
            gridCategorias.innerHTML = "";
            catalogo.forEach(cat => {
                const card = document.createElement("article");
                card.className = "categoria-card";
                card.onclick = () => abrirCategoria(cat.id);
                card.innerHTML = `
                    <div class="categoria-cover">
                        <img src="${cat.imagen}" alt="${cat.nombre}">
                        <span class="categoria-badge">${cat.productos.length} ideas</span>
                    </div>
                    <div class="categoria-info">
                        <div class="categoria-title-group">
                            <span class="categoria-icon">${cat.icono}</span>
                            <h3>${cat.nombre}</h3>
                        </div>
                        <span class="categoria-arrow">→</span>
                    </div>
                `;
                gridCategorias.appendChild(card);
            });
        }

        // 3. ABRIR UNA CATEGORÍA Y MOSTRAR SUS PRODUCTOS
        function abrirCategoria(idCategoria) {
            const categoria = catalogo.find(c => c.id === idCategoria);
            if (!categoria) return;

            tituloCategoriaActiva.innerHTML = `<span>${categoria.icono}</span> ${categoria.nombre}`;
            gridProductos.innerHTML = "";

            categoria.productos.forEach(prod => {
                const item = document.createElement("article");
                item.className = "producto-card";
                item.innerHTML = `
                    <img src="${prod.foto}" alt="${prod.nombre}" class="producto-img">
                    <div class="producto-body">
                        <div>
                            <h3 class="producto-nombre">${prod.nombre}</h3>
                            <div class="producto-precio">${prod.precio}</div>
                        </div>
                        <a href="${prod.url}" target="_blank" rel="noopener" class="btn-tienda">Ver producto</a>
                    </div>
                `;
                gridProductos.appendChild(item);
            });

            vistaCategorias.style.display = "none";
            vistaProductos.classList.add("activa");
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        // 4. VOLVER A LA LISTA DE CATEGORÍAS
        function volverACategorias() {
            vistaProductos.classList.remove("activa");
            vistaCategorias.style.display = "block";
        }

        // Inicializar la página mostrando solo las categorías
        renderCategorias();
    </script>

</body>
</html>
