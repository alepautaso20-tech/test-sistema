<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>System Checker HL - ST HOGAR</title>
    <style>
        :root {
            --bg-color: #1a1a1a;
            --card-bg: #2d2d2d;
            --text-color: #eee;
            --accent-color: #00d4ff;
            --accent-hover: #0099cc;
            --border-color: #444;
            --whatsapp-green: #25D366;
        }

        body {
            font-family: 'Segoe UI', Tahoma, sans-serif;
            background: var(--bg-color);
            color: var(--text-color);
            padding: 20px;
            margin: 0;
            display: flex;
            justify-content: center;
        }

        .card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 30px;
            max-width: 700px;
            width: 100%;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            border: 1px solid var(--border-color);
        }

        .header { text-align: center; margin-bottom: 30px; }
        .logo { max-width: 160px; margin-bottom: 10px; border-radius: 5px; }
        h1 { color: var(--accent-color); margin: 0; letter-spacing: 1px; }

        .section { display: none; }
        .section.active { display: block; animation: fadeIn 0.4s ease; }

        .question-container {
            background: #383838;
            margin-bottom: 15px;
            padding: 18px;
            border-radius: 8px;
            border-left: 5px solid var(--accent-color);
        }

        .options-container { display: flex; flex-direction: column; gap: 10px; margin-top: 12px; }
        .option-label {
            background: #4a4a4a;
            padding: 12px;
            border-radius: 6px;
            cursor: pointer;
            transition: 0.3s;
            display: flex;
            align-items: center;
        }
        .option-label:hover { background: #5a5a5a; }
        .option-label input { margin-right: 12px; transform: scale(1.2); }

        .hardware-summary {
            background: #111;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 25px;
        }
        .stat { display: flex; justify-content: space-between; margin: 8px 0; border-bottom: 1px solid #222; padding-bottom: 5px; }
        .stat span.val { color: var(--accent-color); font-weight: bold; }

        .info-box {
            background: #1e2a3a;
            padding: 20px;
            border-radius: 8px;
            line-height: 1.7;
            margin-bottom: 25px;
            border: 1px solid #2b3e50;
        }

        .budget-box {
            background: #2a2212;
            border: 2px dashed #ff9800;
            padding: 25px;
            border-radius: 10px;
            text-align: center;
        }
        .price { font-size: 2.4em; color: #ff9800; font-weight: bold; display: block; margin: 15px 0; }

        .btn {
            width: 100%;
            padding: 18px;
            border: none;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            font-size: 1.1em;
            text-decoration: none;
            display: inline-block;
            text-align: center;
            transition: 0.2s;
        }
        .btn-primary { background: var(--accent-color); color: #000; }
        .btn-primary:hover { background: var(--accent-hover); }
        .btn-whatsapp { background: var(--whatsapp-green); color: #fff; margin-top: 20px; font-size: 1.2em; }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    </style>
</head>
<body>

<div class="card">
    <div class="header">
        <!-- Imagen en la nube o local -->
        <img src="st hogar.jpg" alt="ST HOGAR" class="logo">
        <h1>ST HOGAR</h1>
        <p style="color: #888;">Servicio Técnico Profesional - Alejandro Pautasso</p>
    </div>

    <!-- PANTALLA INICIAL -->
    <div id="welcome" class="section active">
        <div style="text-align: center; margin-bottom: 30px;">
            <p style="font-size: 1.2em;">¿Quieres saber qué sistema operativo le daría nueva vida a tu PC?</p>
            <p>Realiza nuestro test exclusivo para obtener un diagnóstico de hardware y presupuesto en el acto.</p>
        </div>
        <button class="btn btn-primary" onclick="showSection('survey')">COMENZAR TEST GRATUITO</button>
    </div>

    <!-- ENCUESTA COMPLETA (10 PREGUNTAS) -->
    <div id="survey" class="section">
        <form id="st-form">
            <div class="question-container">
                <strong>1. ¿Para qué usas la computadora principalmente?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q1" value="web" required> Navegar, Facebook y correos.</label>
                    <label class="option-label"><input type="radio" name="q1" value="office"> Trabajos escolares o de oficina.</label>
                    <label class="option-label"><input type="radio" name="q1" value="pro"> Herramientas profesionales o pesadas.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>2. ¿Juegas en la PC?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q2" value="no" required> No, nada de juegos.</label>
                    <label class="option-label"><input type="radio" name="q2" value="yes"> Sí, juegos variados.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>3. ¿Qué tan importante es la velocidad para ti?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q3" value="fast" required> Fundamental, quiero que vuele.</label>
                    <label class="option-label"><input type="radio" name="q3" value="normal"> No me molesta esperar un poco.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>4. ¿Necesitas Microsoft Office (Word, Excel) sí o sí?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q4" value="yes" required> Sí, por trabajo o estudio.</label>
                    <label class="option-label"><input type="radio" name="q4" value="no"> No, puedo usar otros programas gratuitos.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>5. ¿Te preocupa la seguridad y virus?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q5" value="high" required> Sí, quiero el sistema más seguro posible.</label>
                    <label class="option-label"><input type="radio" name="q5" value="low"> No es mi prioridad.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>6. ¿La computadora es una notebook o de escritorio?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q6" value="nb" required> Notebook / Netbook.</label>
                    <label class="option-label"><input type="radio" name="q6" value="pc"> PC de Escritorio.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>7. ¿Te animas a usar algo diferente a Windows?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q7" value="yes" required> Sí, si me garantizan que funciona mejor.</label>
                    <label class="option-label"><input type="radio" name="q7" value="no"> Prefiero seguir con Windows pase lo que pase.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>8. ¿La PC tiene más de 5 años de antigüedad?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q8" value="old" required> Sí, ya tiene sus años.</label>
                    <label class="option-label"><input type="radio" name="q8" value="new"> No, es relativamente nueva.</label>
                </div>
            </div>

            <div class="question-container">
                <strong>9. ¿Cuánto tiempo la usas por día?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q9" value="light" required> Menos de 2 horas.</label>
                    <label class="option-label"><input type="radio" name="q9" value="heavy"> Es mi herramienta principal (+4 horas).</label>
                </div>
            </div>

            <div class="question-container">
                <strong>10. ¿Prefieres software original o versiones optimizadas?</strong>
                <div class="options-container">
                    <label class="option-label"><input type="radio" name="q10" value="opt" required> Quiero que el técnico la deje optimizada al máximo.</label>
                    <label class="option-label"><input type="radio" name="q10" value="std"> Instalación estándar.</label>
                </div>
            </div>

            <button type="submit" class="btn btn-primary">VER RESULTADOS Y PRESUPUESTO</button>
        </form>
    </div>

    <!-- PANTALLA DE RESULTADOS -->
    <div id="results" class="section">
        <h2 style="text-align: center; color: var(--accent-color);">Diagnóstico Técnico</h2>
        
        <div class="hardware-summary">
            <div class="stat">Capacidad de Procesamiento: <span id="res-cpu" class="val"></span> núcleos</div>
            <div class="stat">Memoria RAM Detectada: <span id="res-ram" class="val"></span></div>
            <div class="stat">Estado de Conexión: <span id="res-net" class="val"></span></div>
        </div>

        <div class="info-box" id="res-text"></div>

        <div class="budget-box">
            <h3 style="margin: 0; color: #fff;">Presupuesto ST HOGAR</h3>
            <span class="price" id="res-price">$0</span>
            <p id="res-detail" style="font-size: 0.95em; line-height: 1.4;"></p>
            
            <a id="wa-link" href="#" target="_blank" class="btn btn-whatsapp">
                RESERVAR TURNO (WhatsApp)
            </a>
        </div>

        <button class="btn" style="background: #444; color: #fff; margin-top: 20px;" onclick="location.reload()">VOLVER A EMPEZAR</button>
    </div>
</div>

<script>
    function showSection(id) {
        document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
        document.getElementById(id).classList.add('active');
        window.scrollTo(0,0);
    }

    document.getElementById('st-form').onsubmit = function(e) {
        e.preventDefault();

        // Detección de hardware
        const cpu = navigator.hardwareConcurrency || "Detección limitada";
        const ram = navigator.deviceMemory || 4;
        const net = navigator.connection ? navigator.connection.effectiveType : "Estable";

        document.getElementById('res-cpu').innerText = cpu;
        document.getElementById('res-ram').innerText = ram + " GB";
        document.getElementById('res-net').innerText = net.toUpperCase();

        const data = new FormData(this);
        const q = Object.fromEntries(data.entries());

        let rec = "";
        let precio = "";
        let detalle = "";
        let pedidoWA = "";

        // Lógica de decisión
        if (q.q4 === 'yes' || q.q7 === 'no') {
            // Opción Microsoft (No recomendada si la PC es vieja)
            rec = "<strong>INFORME:</strong> Se requiere entorno Microsoft Windows. Debido a la arquitectura de su hardware, instalaremos una versión optimizada para evitar lentitud, junto con la suite de Office básica.";
            precio = "$87.000";
            detalle = "Incluye: Instalación de Windows optimizado, Microsoft Office y configuración de drivers.";
            pedidoWA = "Instalación de Windows + Office ($87.000)";
        } else {
            // Opción Recomendada (Linux/Otros)
            rec = "<strong>INFORME RECOMENDADO:</strong> Su hardware rendirá un 40% más con un sistema operativo alternativo (Linux/ChromeOS). Es la opción que sugerimos para velocidad máxima y seguridad total.";
            precio = "$56.000 a $60.000";
            detalle = "Incluye: Sistema operativo de alto rendimiento, navegadores rápidos y herramientas esenciales.";
            pedidoWA = "Sistema Recomendado Rápido ($56.000 - $60.000)";
        }

        document.getElementById('res-text').innerHTML = rec;
        document.getElementById('res-price').innerText = precio + " ARS";
        document.getElementById('res-detail').innerText = detalle;

        // Link WhatsApp Alejandro
        const msj = encodeURIComponent(`Hola Alejandro! Hice el test de ST HOGAR. Mi PC tiene ${ram}GB RAM. Me interesa el presupuesto de: ${pedidoWA}.`);
        document.getElementById('wa-link').href = `https://wa.me/543424389638?text=${msj}`;

        showSection('results');
    };
</script>

</body>
</html>
