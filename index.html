<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="mobile-web-app-capable" content="yes">
    <title>INFERNAL PANEL v1.0</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            user-select: none;
        }

        body {
            background: transparent;
            height: 100vh;
            overflow: hidden;
            margin: 0;
            padding: 0;
        }

        /* Janela principal - estilo demoníaco */
        .infernal-panel {
            position: fixed;
            top: 20px;
            left: 20px;
            width: 580px;
            height: 420px;
            min-width: 320px;
            min-height: 260px;
            max-width: 95vw;
            max-height: 90vh;
            background: #0a0505;
            border: 2px solid #8b0000;
            border-radius: 6px;
            box-shadow: 0 0 20px rgba(255, 0, 0, 0.4), inset 0 0 10px rgba(100, 0, 0, 0.3);
            display: flex;
            flex-direction: column;
            z-index: 999999;
            overflow: hidden;
            resize: both;
        }

        .resize-handle {
            position: absolute;
            bottom: 0;
            right: 0;
            width: 18px;
            height: 18px;
            cursor: se-resize;
            background: linear-gradient(135deg, transparent 50%, #220000 50%, #ff2222 70%);
            border-top-left-radius: 4px;
        }

        /* Cabeçalho */
        .panel-header {
            background: #120404;
            padding: 12px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid #8b0000;
            cursor: move;
        }

        .panel-title {
            color: #ff2222;
            font-size: 13px;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            text-shadow: 0 0 8px rgba(255, 0, 0, 0.6);
        }

        .panel-status {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 11px;
            color: #999;
        }

        .net-bar {
            width: 42px;
            height: 9px;
            border-radius: 5px;
            background: #1a0808;
            overflow: hidden;
            border: 1px solid #440000;
        }

        .net-level {
            width: 100%;
            height: 100%;
            transition: 0.3s;
        }
        .net-red { background: #ff2222; }
        .net-yellow { background: #ffaa00; }
        .net-white { background: #ffffff; }

        /* Corpo e abas */
        .panel-body {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        .panel-tabs {
            width: 145px;
            background: #0f0303;
            border-right: 2px solid #8b0000;
            display: flex;
            flex-direction: column;
            padding-top: 12px;
        }

        .tab-btn {
            background: none;
            border: none;
            color: #999;
            padding: 12px 14px;
            text-align: left;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
            border-left: 3px solid transparent;
            outline: none;
        }

        .tab-btn:hover {
            color: #ff6666;
            background: #1a0505;
        }

        .tab-btn.active {
            color: #ff2222;
            background: #1a0505;
            border-left-color: #ff2222;
            text-shadow: 0 0 6px rgba(255, 0, 0, 0.5);
        }

        /* Conteúdo */
        .panel-content {
            flex: 1;
            background: #0a0505;
            position: relative;
            overflow: hidden;
        }

        .panel-section {
            display: none;
            padding: 20px;
            height: 100%;
            overflow-y: auto;
            flex-direction: column;
            gap: 18px;
        }

        .panel-section.active {
            display: flex;
        }

        /* Opções */
        .cheat-option {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
        }

        .option-label {
            color: #ddcccc;
            font-size: 13px;
        }

        /* Switch */
        .switch {
            position: relative;
            display: inline-block;
            width: 38px;
            height: 21px;
        }

        .switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            top: 0; left: 0; right: 0; bottom: 0;
            background: #220808;
            transition: 0.2s;
            border-radius: 12px;
            border: 1px solid #440000;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 15px;
            width: 15px;
            left: 2px;
            bottom: 2px;
            background: #772222;
            transition: 0.2s;
            border-radius: 50%;
        }

        input:checked + .slider {
            background: rgba(255, 0, 0, 0.15);
            border-color: #ff2222;
            box-shadow: 0 0 8px rgba(255, 0, 0, 0.4);
        }

        input:checked + .slider:before {
            transform: translateX(17px);
            background: #ff2222;
        }

        /* Sliders */
        .range-container {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .range-info {
            display: flex;
            justify-content: space-between;
            color: #ddcccc;
            font-size: 13px;
        }

        .range-value {
            color: #ff4444;
            font-weight: 600;
        }

        .cheat-range {
            -webkit-appearance: none;
            width: 100%;
            height: 6px;
            background: #220808;
            border-radius: 4px;
            outline: none;
            border: 1px solid #440000;
        }

        .cheat-range::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 14px;
            height: 14px;
            border-radius: 50%;
            background: #ff2222;
            cursor: pointer;
            box-shadow: 0 0 8px rgba(255, 0, 0, 0.6);
        }

        /* Campos e botões */
        .cmd-input {
            background: #120404;
            border: 1px solid #8b0000;
            color: #ffcccc;
            padding: 7px 10px;
            border-radius: 4px;
            font-size: 12px;
            outline: none;
            width: 100%;
        }

        .cmd-btn {
            background: #1a0505;
            border: 1px solid #ff2222;
            color: #ff6666;
            padding: 6px 12px;
            border-radius: 4px;
            font-size: 12px;
            cursor: pointer;
            transition: 0.2s;
        }

        .cmd-btn:hover {
            background: rgba(255, 0, 0, 0.1);
            box-shadow: 0 0 6px rgba(255, 0, 0, 0.3);
        }

        .alert-box {
            padding: 10px;
            border-radius: 4px;
            font-size: 12px;
            text-align: center;
            margin-bottom: 12px;
            border: 1px solid;
        }

        .alert-offline {
            background: #220808;
            border-color: #ff2222;
            color: #ff9999;
        }

        .disabled {
            opacity: 0.35;
            pointer-events: none;
        }

        .panel-footer {
            background: #120404;
            padding: 8px 14px;
            font-size: 10px;
            color: #662222;
            border-top: 2px solid #8b0000;
            text-align: right;
        }
    </style>
</head>
<body>

    <div class="infernal-panel" id="mainPanel">
        <div class="resize-handle"></div>

        <div class="panel-header" id="dragArea">
            <div class="panel-title">INFERNAL PANEL v1.0</div>
            <div class="panel-status">
                <span id="netStatus">Verificando...</span>
                <div class="net-bar"><div class="net-level" id="netQuality"></div></div>
            </div>
        </div>

        <div class="panel-body" id="panelContent">
            <div class="panel-tabs">
                <button class="tab-btn active" onclick="openTab(event, 'aimbot')">AIMBOT</button>
                <button class="tab-btn" onclick="openTab(event, 'visuals')">VISUAIS</button>
                <button class="tab-btn" onclick="openTab(event, 'stats')">ATRIBUTOS</button>
                <button class="tab-btn" onclick="openTab(event, 'commands')">COMANDOS</button>
                <button class="tab-btn" onclick="openTab(event, 'games')">JOGOS</button>
            </div>

            <div class="panel-content">
                <!-- Aba Aimbot -->
                <div id="aimbot" class="panel-section active">
                    <div id="offlineAlert" class="alert-box alert-offline" style="display: none;">
                        Sem conexão — funções bloqueadas
                    </div>

                    <div class="cheat-option">
                        <span class="option-label">Ativar Mira Automática</span>
                        <label class="switch"><input type="checkbox" id="aimEnable"><span class="slider"></span></label>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Mira Silenciosa</span>
                        <label class="switch"><input type="checkbox" id="aimSilent"><span class="slider"></span></label>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Travar Mira</span>
                        <label class="switch"><input type="checkbox" id="aimLock"><span class="slider"></span></label>
                    </div>
                    <div class="range-container">
                        <div class="range-info"><span>Campo de Visão (FOV)</span><span class="range-value" id="fovVal">120°</span></div>
                        <input type="range" class="cheat-range" min="10" max="360" value="120" oninput="updateVal('fovVal', this.value + '°')">
                    </div>
                    <div class="range-container">
                        <div class="range-info"><span>Suavidade</span><span class="range-value" id="smoothVal">5.0</span></div>
                        <input type="range" class="cheat-range" min="1" max="10" step="0.1" value="5" oninput="updateVal('smoothVal', this.value)">
                    </div>
                </div>

                <!-- Aba Visuais -->
                <div id="visuals" class="panel-section">
                    <div class="cheat-option">
                        <span class="option-label">ESP Inimigos</span>
                        <label class="switch"><input type="checkbox" id="espEnable"><span class="slider"></span></label>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Caixa de Alvo</span>
                        <label class="switch"><input type="checkbox" id="espBox"><span class="slider"></span></label>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Linha de Mira</span>
                        <label class="switch"><input type="checkbox" id="espLine"><span class="slider"></span></label>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Mostrar Distância</span>
                        <label class="switch"><input type="checkbox" id="espDist"><span class="slider"></span></label>
                    </div>
                </div>

                <!-- Aba Atributos -->
                <div id="stats" class="panel-section">
                    <div class="cheat-option">
                        <span class="option-label">Vida Máxima</span>
                        <label class="switch"><input type="checkbox" id="maxHp"><span class="slider"></span></label>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Sem Recuo</span>
                        <label class="switch"><input type="checkbox" id="noRecoil"><span class="slider"></span></label>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Velocidade Aumentada</span>
                        <label class="switch"><input type="checkbox" id="speed"><span class="slider"></span></label>
                    </div>
                    <div class="range-container">
                        <div class="range-info"><span>Multiplicador de Vida</span><span class="range-value" id="hpVal">100%</span></div>
                        <input type="range" class="cheat-range" min="100" max="999" step="10" value="100" oninput="updateVal('hpVal', this.value + '%')">
                    </div>
                </div>

                <!-- Aba Comandos -->
                <div id="commands" class="panel-section">
                    <div style="color:#ddcccc; font-size:12px; margin-bottom:10px;">
                        Digite comandos ou endereços para executar:
                    </div>
                    <input type="text" class="cmd-input" id="cmdInput" placeholder="Ex: pacote://com.dts.freefireth">
                    <button class="cmd-btn" onclick="runCommand()">Executar Comando</button>
                </div>

                <!-- Aba Jogos -->
                <div id="games" class="panel-section">
                    <div style="color:#ddcccc; font-size:12px; margin-bottom:10px;">
                        Jogos e aplicativos instalados (acesso por pacote):
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Free Fire</span>
                        <button class="cmd-btn" onclick="openApp('pacote://com.dts.freefireth')">Abrir</button>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Free Fire Max</span>
                        <button class="cmd-btn" onclick="openApp('pacote://com.dts.freefiremax')">Abrir</button>
                    </div>
                    <div class="cheat-option">
                        <span class="option-label">Configurações do Sistema</span>
                        <button class="cmd-btn" onclick="openApp('android-settings://')">Abrir</button>
                    </div>
                    <div style="margin-top:15px; color:#995555; font-size:11px;">
                        Adicione novos pacotes na aba "Comandos"
                    </div>
                </div>
            </div>
        </div>

        <div class="panel-footer">
            Arraste pela barra superior | Redimensione no canto inferior
        </div>
    </div>

    <script>
        let isOnline = navigator.onLine;

        // Trocar abas
        function openTab(evt, sectionId) {
            document.querySelectorAll('.panel-section').forEach(s => s.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(sectionId).classList.add('active');
            evt.currentTarget.classList.add('active');
        }

        // Atualizar valores
        function updateVal(id, val) {
            document.getElementById(id).textContent = val;
        }

        // Verificar conexão
        function checkConnection() {
            isOnline = navigator.onLine;
            const statusEl = document.getElementById('netStatus');
            const qualityEl = document.getElementById('netQuality');
            const alertOff = document.getElementById('offlineAlert');
            const panel = document.getElementById('panelContent');

            if (!isOnline) {
                statusEl.textContent = 'Offline';
                qualityEl.className = 'net-level net-red';
                alertOff.style.display = 'block';
                panel.classList.add('disabled');
                return;
            }

            alertOff.style.display = 'none';
            panel.classList.remove('disabled');

            fetch('https://www.google.com/favicon.ico', { mode: 'no-cors', cache: 'no-store' })
                .then(() => {
                    const ping = Date.now() - performance.now();
                    statusEl.textContent = 'Online';
                    if (ping < 160) qualityEl.className = 'net-level net-white';
                    else if (ping < 400) qualityEl.className = 'net-level net-yellow';
                    else qualityEl.className = 'net-level net-red';
                })
                .catch(() => {
                    statusEl.textContent = 'Instável';
                    qualityEl.className = 'net-level net-red';
                });
        }

        window.addEventListener('online', checkConnection);
        window.addEventListener('offline', checkConnection);
        checkConnection();
        setInterval(checkConnection, 3000);

        // Abrir aplicativo
        function openApp(uri) {
            if (!isOnline) { alert('Conecte-se à internet primeiro'); return; }
            try { window.location.href = uri; }
            catch { alert('Não foi possível abrir. Verifique o pacote.'); }
        }

        // Executar comando
        function runCommand() {
            const cmd = document.getElementById('cmdInput').value.trim();
            if (!cmd) { alert('Digite um comando válido'); return; }
            openApp(cmd);
        }

        // Arrastar janela
        const panel = document.getElementById('mainPanel');
        const dragHandle = document.getElementById('dragArea');
        let offsetX, offsetY, dragging = false;

        dragHandle.addEventListener('mousedown', e => {
            dragging = true;
            offsetX = e.clientX - panel.getBoundingClientRect().left;
            offsetY = e.clientY - panel.getBoundingClientRect().top;
        });

        document.addEventListener('mousemove', e => {
            if (!dragging) return;
            panel.style.left = (e.clientX - offsetX) + 'px';
            panel.style.top = (e.clientY - offsetY) + 'px';
        });

        document.addEventListener('mouseup', () => dragging = false);
    </script>

</body>
</html>
