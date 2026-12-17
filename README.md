# Lmoran77.github.io
Pagina oficial de cuentas y reservaciones MoranEnsambleᶜ
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Música en Vivo | Jazz, Pop y Baladas</title>

    <!-- Tipografías de Google Fonts: Playfair Display (elegante) e Inter (moderna y legible) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">

    <style>
        /* =========================================================
           VARIABLES DE DISEÑO Y PALETA DE COLORES
           ========================================================= */
        :root {
            --bg-dark: #0f0e0d;
            --bg-warm: #1c1814;
            --card-bg: rgba(255, 250, 240, 0.04);
            --card-border: rgba(212, 175, 55, 0.22);
            --card-border-hover: rgba(212, 175, 55, 0.55);

            --gold: #d4af37;
            --gold-light: #f0d78c;
            --gold-soft: rgba(212, 175, 55, 0.14);

            --whatsapp: #25d366;
            --whatsapp-bg: rgba(37, 211, 102, 0.12);
            --whatsapp-border: rgba(37, 211, 102, 0.45);

            --text-primary: #f7f3eb;
            --text-secondary: #b8afa0;
            --text-muted: #7d7569;

            --radius-btn: 16px;
            --transition: all 0.28s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        /* =========================================================
           RESETEO Y ESTRUCTURA BASE (MOBILE-FIRST)
           ========================================================= */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            background-color: var(--bg-dark);
            background-image:
                radial-gradient(circle at 50% 0%, rgba(212, 175, 55, 0.14) 0%, transparent 55%),
                radial-gradient(circle at 80% 90%, rgba(180, 120, 40, 0.08) 0%, transparent 45%),
                linear-gradient(180deg, var(--bg-warm) 0%, var(--bg-dark) 100%);
            color: var(--text-primary);
            min-height: 100dvh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 28px 20px;
            overflow-x: hidden;
        }

        /* Contenedor principal centrado */
        .container {
            width: 100%;
            max-width: 420px;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            animation: fadeIn 0.8s ease-out forwards;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(14px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* =========================================================
           ENCABEZADO: LOGO, NOMBRE Y SUBTÍTULO
           ========================================================= */
        .logo-wrapper {
            position: relative;
            width: 124px;
            height: 124px;
            border-radius: 50%;
            padding: 4px;
            background: linear-gradient(135deg, var(--gold-light), rgba(212, 175, 55, 0.2), var(--gold));
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5), 0 0 24px rgba(212, 175, 55, 0.18);
            margin-bottom: 22px;
        }

        .logo-inner {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 25%, #2a241d, #12100e);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .logo-inner img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .logo-placeholder-svg {
            width: 60px;
            height: 60px;
            color: var(--gold-light);
        }

        .group-name {
            font-family: 'Playfair Display', Georgia, serif;
            font-size: 2rem;
            font-weight: 600;
            letter-spacing: 0.02em;
            line-height: 1.2;
            color: var(--text-primary);
            margin-bottom: 8px;
        }

        .group-subtitle {
            font-size: 0.92rem;
            font-weight: 400;
            color: var(--gold-light);
            letter-spacing: 0.04em;
            margin-bottom: 12px;
            opacity: 0.92;
        }

        /* Línea decorativa sutil */
        .divider {
            width: 56px;
            height: 1px;
            background: linear-gradient(90deg, transparent, var(--gold), transparent);
            margin: 10px auto 30px;
        }

        /* =========================================================
           BOTONES DE ENLACES PRINCIPALES
           ========================================================= */
        .links-list {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .link-btn {
            position: relative;
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 16px 20px;
            border-radius: var(--radius-btn);
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            color: var(--text-primary);
            text-decoration: none;
            font-size: 1rem;
            font-weight: 500;
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
            transition: var(--transition);
            cursor: pointer;
        }

        .link-btn:hover {
            transform: translateY(-2px);
            border-color: var(--card-border-hover);
            background: rgba(212, 175, 55, 0.09);
            box-shadow: 0 10px 26px rgba(0, 0, 0, 0.38), 0 0 18px rgba(212, 175, 55, 0.12);
        }

        .link-btn:active {
            transform: scale(0.98);
        }

        /* Botón destacado para WhatsApp */
        .link-btn.whatsapp {
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.2), rgba(37, 211, 102, 0.14));
            border-color: rgba(212, 175, 55, 0.55);
        }

        .link-btn.whatsapp:hover {
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.28), rgba(37, 211, 102, 0.22));
            border-color: var(--gold-light);
            box-shadow: 0 10px 28px rgba(0, 0, 0, 0.4), 0 0 22px rgba(212, 175, 55, 0.2);
        }

        .btn-left {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .btn-icon {
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            color: var(--gold-light);
        }

        .link-btn.whatsapp .btn-icon {
            color: #4be384;
        }

        .btn-arrow {
            width: 18px;
            height: 18px;
            color: var(--text-muted);
            transition: transform 0.25s ease, color 0.25s ease;
        }

        .link-btn:hover .btn-arrow {
            transform: translateX(3px);
            color: var(--gold-light);
        }

        /* =========================================================
           ACCIONES SECUNDARIAS (COPIAR / COMPARTIR)
           ========================================================= */
        .utility-actions {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            margin-top: 28px;
            flex-wrap: wrap;
        }

        .utility-btn {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            background: transparent;
            border: 1px solid rgba(255, 250, 240, 0.12);
            color: var(--text-secondary);
            font-family: 'Inter', sans-serif;
            font-size: 0.8rem;
            padding: 8px 14px;
            border-radius: 999px;
            cursor: pointer;
            transition: var(--transition);
        }

        .utility-btn:hover {
            border-color: var(--card-border-hover);
            color: var(--gold-light);
            background: var(--gold-soft);
        }

        .utility-btn:active {
            transform: scale(0.96);
        }

        /* =========================================================
           PIE DE PÁGINA
           ========================================================= */
        footer {
            margin-top: 24px;
            font-size: 0.78rem;
            color: var(--text-muted);
            line-height: 1.5;
        }

        /* =========================================================
           MENSAJE FLOTANTE (TOAST) EN LUGAR DE alert()
           ========================================================= */
        .toast {
            position: fixed;
            bottom: 24px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            background: #231f1a;
            color: var(--gold-light);
            border: 1px solid rgba(212, 175, 55, 0.4);
            padding: 10px 20px;
            border-radius: 999px;
            font-size: 0.85rem;
            font-weight: 500;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.25s ease, transform 0.25s ease;
            z-index: 100;
            white-space: nowrap;
        }

        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        /* Ajustes sutiles para pantallas muy pequeñas */
        @media (max-width: 360px) {
            .group-name {
                font-size: 1.7rem;
            }
            .link-btn {
                padding: 14px 16px;
                font-size: 0.95rem;
            }
        }
    </style>
</head>
<body>

    <main class="container">
        <!-- 1. Espacio circular para el logo -->
        <div class="logo-wrapper">
            <div class="logo-inner" id="logoContainer">
                <!--
                    PLACEHOLDER ELEGANTE:
                    Si prefieres poner tu logo directamente en HTML en lugar de usar CONFIG.logoUrl,
                    reemplaza este <svg> por:
                    <img src="logo.png" alt="Logo del grupo">
                -->
                <svg class="logo-placeholder-svg" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo musical">
                    <!-- Nota musical minimalista con detalle dorado -->
                    <path d="M26 45V16L48 11V39" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M26 24L48 19" stroke="currentColor" stroke-width="2" stroke-linecap="round" opacity="0.65"/>
                    <ellipse cx="20.5" cy="45.5" rx="6" ry="4.5" transform="rotate(-15 20.5 45.5)" fill="currentColor"/>
                    <ellipse cx="42.5" cy="39.5" rx="6" ry="4.5" transform="rotate(-15 42.5 39.5)" fill="currentColor"/>
                    <!-- Pequeño destello decorativo -->
                    <path d="M13 18L14.5 14L16 18L20 19.5L16 21L14.5 25L13 21L9 19.5L13 18Z" fill="currentColor" opacity="0.7"/>
                </svg>
            </div>
        </div>

        <!-- 2. Nombre del grupo y subtítulo -->
        <h1 class="group-name" id="groupName">Nombre de tu Grupo</h1>
        <p class="group-subtitle" id="groupSubtitle">Música en vivo · Jazz, Pop y Baladas</p>
        <div class="divider" aria-hidden="true"></div>

        <!-- 3. Botones principales de contacto y redes -->
        <nav class="links-list" aria-label="Enlaces del grupo">
            <!-- WhatsApp -->
            <a href="#" id="whatsappBtn" class="link-btn whatsapp" target="_blank" rel="noopener noreferrer">
                <span class="btn-left">
                    <span class="btn-icon" aria-hidden="true">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12.03 2C6.5 2 2 6.5 2 12.03c0 1.77.46 3.5 1.34 5.02L2 22l5.09-1.33a10 10 0 0 0 4.94 1.3h.01c5.53 0 10.03-4.5 10.03-10.03A10.02 10.02 0 0 0 12.03 2zm5.86 14.15c-.25.7-1.45 1.34-2 1.42-.51.08-1.16.11-1.87-.12-.43-.14-.99-.32-1.7-.63-3-1.29-4.95-4.32-5.1-4.52-.15-.2-1.22-1.62-1.22-3.09 0-1.47.77-2.19 1.04-2.49.27-.3.6-.37.8-.37.2 0 .4 0 .57.01.18.01.43-.07.67.51.25.6.84 2.06.91 2.21.08.15.13.32.03.52-.1.2-.15.32-.3.5-.15.17-.31.39-.45.52-.15.15-.3.31-.13.6.17.3.77 1.27 1.65 2.06 1.13 1.01 2.09 1.32 2.38 1.47.3.15.47.13.65-.08.17-.2.74-.86.94-1.16.2-.3.4-.25.67-.15.27.1 1.74.82 2.04.97.3.15.5.22.57.35.08.13.08.73-.17 1.43z"/>
                        </svg>
                    </span>
                    <span>Cotizar por WhatsApp</span>
                </span>
                <svg class="btn-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M9 18l6-6-6-6"/>
                </svg>
            </a>

            <!-- Instagram -->
            <a href="#" id="instagramBtn" class="link-btn" target="_blank" rel="noopener noreferrer">
                <span class="btn-left">
                    <span class="btn-icon" aria-hidden="true">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
                            <rect x="2" y="2" width="20" height="20" rx="5" ry="5"/>
                            <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/>
                            <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/>
                        </svg>
                    </span>
                    <span>Síguenos en Instagram</span>
                </span>
                <svg class="btn-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M9 18l6-6-6-6"/>
                </svg>
            </a>

            <!-- Facebook -->
            <a href="#" id="facebookBtn" class="link-btn" target="_blank" rel="noopener noreferrer">
                <span class="btn-left">
                    <span class="btn-icon" aria-hidden="true">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.99 3.66 9.12 8.44 9.88v-6.99H7.9V12h2.54V9.8c0-2.51 1.49-3.89 3.78-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99C18.34 21.12 22 16.99 22 12z"/>
                        </svg>
                    </span>
                    <span>Encuéntranos en Facebook</span>
                </span>
                <svg class="btn-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M9 18l6-6-6-6"/>
                </svg>
            </a>
        </nav>

        <!-- 4. Acciones opcionales discretas: copiar número y compartir -->
        <div class="utility-actions">
            <button type="button" class="utility-btn" id="copyPhoneBtn">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <rect x="9" y="9" width="13" height="13" rx="2" ry="2"/>
                    <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/>
                </svg>
                Copiar número
            </button>
            <button type="button" class="utility-btn" id="shareBtn">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <circle cx="18" cy="5" r="3"/>
                    <circle cx="6" cy="12" r="3"/>
                    <circle cx="18" cy="19" r="3"/>
                    <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/>
                    <line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/>
                </svg>
                Compartir
            </button>
        </div>

        <!-- Pie de página -->
        <footer>
            <p>© 2026 · Disponible para eventos privados y sociales</p>
        </footer>
    </main>

    <!-- Notificación discreta en pantalla -->
    <div class="toast" id="toast" role="status" aria-live="polite"></div>

    <script>
        /* =========================================================
           CONFIGURACIÓN PRINCIPAL (EDITA SOLO ESTA SECCIÓN)
           ========================================================= */
        const CONFIG = {
            // Nombre que aparece en grande y en la pestaña del navegador
            nombre: "Moran Ensamble",

            // Subtítulo debajo del nombre
            subtitulo: "Música en vivo · Adecuación a tu evento",

            // Número de WhatsApp con código de país (52 para México) y 10 dígitos, SIN espacios ni símbolos
            whatsappNumero: "528127587289",

            // Mensaje que aparecerá listo para enviar en WhatsApp
            whatsappMensaje: "Hola, me interesa cotizar música en vivo para un evento",

            // Enlaces completos a tus redes sociales
            instagramUrl: "https://instagram.com/tu_usuario",
            facebookUrl: "https://facebook.com/tu_pagina",

            // Ruta opcional de tu logo (ejemplo: "logo.png"). Déjalo vacío ("") para mostrar el ícono SVG elegante
            logoUrl: "Logo.svg"
        };

        /* =========================================================
           APLICAR CONFIGURACIÓN AL CARGAR LA PÁGINA
           ========================================================= */
        (function initPage() {
            // Título de la pestaña y textos principales
            document.title = `${CONFIG.nombre} | ${CONFIG.subtitulo}`;
            document.getElementById("groupName").textContent = CONFIG.nombre;
            document.getElementById("groupSubtitle").textContent = CONFIG.subtitulo;

            // Si el usuario definió una ruta de logo en CONFIG, reemplazar el SVG placeholder
            if (CONFIG.logoUrl && CONFIG.logoUrl.trim() !== "") {
                const logoContainer = document.getElementById("logoContainer");
                const img = document.createElement("img");
                img.src = CONFIG.logoUrl;
                img.alt = `Logo de ${CONFIG.nombre}`;
                img.onerror = function () {
                    // Si la imagen no carga, se mantiene el SVG original
                    console.warn("No se pudo cargar la imagen del logo:", CONFIG.logoUrl);
                };
                img.onload = function () {
                    logoContainer.innerHTML = "";
                    logoContainer.appendChild(img);
                };
            }

            // Construir enlace oficial de WhatsApp con mensaje codificado
            const numeroLimpio = CONFIG.whatsappNumero.replace(/\D/g, "");
            const mensajeCodificado = encodeURIComponent(CONFIG.whatsappMensaje);
            const whatsappUrl = `https://wa.me/${numeroLimpio}?text=${mensajeCodificado}`;

            document.getElementById("whatsappBtn").href = whatsappUrl;
            document.getElementById("instagramBtn").href = CONFIG.instagramUrl;
            document.getElementById("facebookBtn").href = CONFIG.facebookUrl;
        })();

        /* =========================================================
           UTILIDADES: NOTIFICACIÓN, COPIAR Y COMPARTIR
           ========================================================= */
        let toastTimer;
        function showToast(message) {
            const toast = document.getElementById("toast");
            toast.textContent = message;
            toast.classList.add("show");
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.remove("show");
            }, 2400);
        }

        // Copia texto de forma compatible incluso en iframes o navegadores móviles
        function copyToClipboard(text, successMessage) {
            const tempInput = document.createElement("textarea");
            tempInput.value = text;
            tempInput.setAttribute("readonly", "");
            tempInput.style.position = "absolute";
            tempInput.style.left = "-9999px";
            document.body.appendChild(tempInput);
            tempInput.select();

            try {
                document.execCommand("copy");
                showToast(successMessage);
            } catch (err) {
                showToast("No se pudo copiar");
            } finally {
                document.body.removeChild(tempInput);
            }
        }

        // Evento: Copiar número de WhatsApp
        document.getElementById("copyPhoneBtn").addEventListener("click", () => {
            copyToClipboard(CONFIG.whatsappNumero, "Número copiado al portapapeles");
        });

        // Evento: Compartir enlace de la página
        document.getElementById("shareBtn").addEventListener("click", async () => {
            if (navigator.share) {
                try {
                    await navigator.share({
                        title: CONFIG.nombre,
                        text: `${CONFIG.nombre} — ${CONFIG.subtitulo}`,
                        url: window.location.href
                    });
                } catch (err) {
                    // El usuario canceló el menú de compartir; no mostramos error
                }
            } else {
                copyToClipboard(window.location.href, "Enlace copiado para compartir");
            }
        });
    </script>
</body>
</html>
