<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tropa RNT · Painel</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', 'Exo 2', system-ui, -apple-system, sans-serif;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #0b0b0b;
            padding: 20px;
        }

        /* ─── painel principal ─── */
        .panel {
            max-width: 500px;
            width: 100%;
            background: #121212;
            background-image:
                radial-gradient(circle at 20% 30%, rgba(255, 215, 0, 0.03) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(255, 215, 0, 0.03) 0%, transparent 50%),
                linear-gradient(145deg, #1a1a1a 0%, #0d0d0d 100%);
            border-radius: 40px;
            padding: 28px 24px 32px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(255, 215, 0, 0.15);
            backdrop-filter: blur(2px);
            border: 1px solid rgba(255, 215, 0, 0.08);
            position: relative;
            overflow: hidden;
            transition: box-shadow 0.3s;
        }

        .panel::before {
            content: '';
            position: absolute;
            top: -30%;
            left: -20%;
            width: 160%;
            height: 160%;
            background: radial-gradient(circle at 30% 40%, rgba(255, 215, 0, 0.02) 0%, transparent 60%);
            pointer-events: none;
            z-index: 0;
        }

        /* ─── grade geométrica sutil ─── */
        .panel::after {
            content: '';
            position: absolute;
            inset: 0;
            background-image:
                linear-gradient(rgba(255, 215, 0, 0.02) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255, 215, 0, 0.02) 1px, transparent 1px);
            background-size: 40px 40px;
            pointer-events: none;
            z-index: 0;
            border-radius: 40px;
        }

        /* ─── conteúdo acima do fundo ─── */
        .panel > * {
            position: relative;
            z-index: 2;
        }

        /* ─── cabeçalho ─── */
        .header {
            display: flex;
            align-items: center;
            gap: 14px;
            margin-bottom: 32px;
            padding-bottom: 14px;
            border-bottom: 1px solid rgba(255, 215, 0, 0.15);
            position: relative;
        }

        .header::after {
            content: '';
            position: absolute;
            bottom: -1px;
            left: 0;
            width: 60px;
            height: 2px;
            background: linear-gradient(90deg, #f5c842, #b38f00);
            border-radius: 4px;
            box-shadow: 0 0 12px #f5c84288;
        }

        .icon-wrapper {
            background: #1e1e1e;
            width: 48px;
            height: 48px;
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            color: #f5c842;
            border: 1px solid rgba(255, 215, 0, 0.25);
            box-shadow: 0 0 12px rgba(255, 215, 0, 0.2);
            transition: 0.25s;
        }

        .icon-wrapper i {
            filter: drop-shadow(0 0 6px #f5c84288);
        }

        .title {
            font-size: 28px;
            font-weight: 700;
            letter-spacing: 2px;
            background: linear-gradient(135deg, #f5d042 0%, #d4a800 80%);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.2);
            font-family: 'Exo 2', 'Segoe UI', sans-serif;
            text-transform: uppercase;
            word-spacing: 4px;
        }

        .title small {
            font-weight: 300;
            font-size: 0.5em;
            letter-spacing: 3px;
            opacity: 0.5;
            background: none;
            -webkit-background-clip: unset;
            background-clip: unset;
            color: #aaa;
        }

        /* ─── seções ─── */
        .section {
            background: rgba(20, 20, 20, 0.6);
            backdrop-filter: blur(4px);
            border-radius: 28px;
            padding: 20px 22px;
            margin-bottom: 24px;
            border: 1px solid rgba(255, 215, 0, 0.06);
            box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.4);
            transition: border 0.2s;
        }

        .section:hover {
            border-color: rgba(255, 215, 0, 0.15);
        }

        .section-title {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 15px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: #b0b0b0;
            margin-bottom: 20px;
            border-left: 3px solid #f5c842;
            padding-left: 14px;
            box-shadow: -2px 0 8px rgba(255, 215, 0, 0.1);
        }

        .section-title i {
            color: #f5c842;
            font-size: 14px;
            opacity: 0.8;
        }

        /* ─── linha de controle ─── */
        .control-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 6px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.03);
            margin-bottom: 6px;
        }

        .control-row:last-of-type {
            border-bottom: none;
            margin-bottom: 0;
        }

        .control-label {
            display: flex;
            align-items: center;
            gap: 12px;
            color: #dfdfdf;
            font-weight: 400;
            font-size: 15px;
            letter-spacing: 0.3px;
        }

        .control-label i {
            color: #f5c842;
            width: 20px;
            font-size: 15px;
            opacity: 0.7;
        }

        /* ─── toggle switch (neon) ─── */
        .toggle {
            width: 50px;
            height: 28px;
            background: #2a2a2a;
            border-radius: 40px;
            position: relative;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.6);
            flex-shrink: 0;
            border: 1px solid #2f2f2f;
        }

        .toggle.active {
            background: #1f1a00;
            border-color: #f5c842;
            box-shadow: 0 0 16px rgba(255, 215, 0, 0.3), inset 0 0 12px rgba(255, 215, 0, 0.15);
        }

        .toggle .thumb {
            width: 20px;
            height: 20px;
            background: #5a5a5a;
            border-radius: 50%;
            position: absolute;
            top: 3px;
            left: 3px;
            transition: 0.3s cubic-bezier(0.34, 1.2, 0.64, 1);
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
        }

        .toggle.active .thumb {
            left: 25px;
            background: #f5c842;
            box-shadow: 0 0 20px #f5c842, 0 0 8px #f5c84288;
        }

        /* ─── select (drop) estilizado ─── */
        .custom-select {
            background: #1e1e1e;
            border: 1px solid #3a3a3a;
            border-radius: 40px;
            padding: 6px 18px 6px 20px;
            color: #eee;
            font-size: 14px;
            font-weight: 400;
            outline: none;
            cursor: pointer;
            transition: 0.25s;
            appearance: none;
            -webkit-appearance: none;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%23f5c842' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 14px center;
            padding-right: 40px;
            min-width: 120px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
        }

        .custom-select:hover,
        .custom-select:focus {
            border-color: #f5c842;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.2), 0 0 8px rgba(255, 215, 0, 0.1);
        }

        .custom-select option {
            background: #1a1a1a;
            color: #eee;
        }

        /* ─── grupo de toggles em grade (ESP) ─── */
        .grid-toggles {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px 20px;
            margin-top: 6px;
        }

        .grid-toggles .control-row {
            border-bottom: none;
            padding: 4px 0;
        }

        /* ─── ajustes para mobile ─── */
        @media (max-width: 480px) {
            .panel {
                padding: 20px 16px;
                border-radius: 32px;
            }
            .title {
                font-size: 22px;
            }
            .grid-toggles {
                grid-template-columns: 1fr;
                gap: 4px;
            }
            .custom-select {
                min-width: 100px;
                font-size: 13px;
                padding: 4px 32px 4px 14px;
            }
            .section {
                padding: 16px 14px;
            }
        }

        /* ─── animação de brilho pulsante ─── */
        @keyframes glowPulse {
            0% { opacity: 0.6; }
            50% { opacity: 1; }
            100% { opacity: 0.6; }
        }

        .toggle.active .thumb {
            animation: glowPulse 2s infinite ease-in-out;
        }

        /* ─── ícone + detalhe ─── */
        .icon-wrapper i {
            animation: softFloat 4s infinite alternate;
        }

        @keyframes softFloat {
            0% { transform: translateY(0); }
            100% { transform: translateY(-4px); }
        }

        /* ─── linha extra com brilho ─── */
        .glow-line {
            width: 100%;
            height: 1px;
            background: linear-gradient(90deg, transparent, rgba(255, 215, 0, 0.2), transparent);
            margin: 10px 0 18px;
        }

        /* ─── estado de exemplo para interatividade ─── */
        .toggle {
            transition: 0.3s;
        }

        /* ─── tornar o select mais premium ─── */
        .control-row.select-row {
            padding-bottom: 4px;
        }

        .select-row .control-label {
            gap: 14px;
        }

        /* ─── espaçamento entre seções ─── */
        .esp-section {
            margin-top: 4px;
        }
    </style>
</head>
<body>
    <div class="panel">

        <!-- cabeçalho -->
        <div class="header">
            <div class="icon-wrapper">
                <i class="fas fa-crosshairs"></i>
            </div>
            <div class="title">
                Tropa RNT
                <small>· v2.0</small>
            </div>
        </div>

        <!-- SEÇÃO AIMBOT -->
        <div class="section">
            <div class="section-title">
                <i class="fas fa-bullseye"></i> Aimbot
            </div>

            <!-- Aimbot ON/OFF -->
            <div class="control-row">
                <span class="control-label">
                    <i class="fas fa-power-off"></i> Ativar
                </span>
                <div class="toggle active" onclick="this.classList.toggle('active')">
                    <div class="thumb"></div>
                </div>
            </div>

            <!-- Select alvo -->
            <div class="control-row select-row">
                <span class="control-label">
                    <i class="fas fa-crosshairs"></i> Alvo
                </span>
                <select class="custom-select">
                    <option value="cabeça" selected>🎯 Cabeça</option>
                    <option value="pescoço">🎯 Pescoço</option>
                </select>
            </div>
        </div>

        <!-- SEÇÃO ESP -->
        <div class="section esp-section">
            <div class="section-title">
                <i class="fas fa-eye"></i> ESP
            </div>

            <div class="grid-toggles">
                <!-- Mostrar Vida -->
                <div class="control-row">
                    <span class="control-label">
                        <i class="fas fa-heart"></i> Vida
                    </span>
                    <div class="toggle active" onclick="this.classList.toggle('active')">
                        <div class="thumb"></div>
                    </div>
                </div>
                <!-- Mostrar Nome -->
                <div class="control-row">
                    <span class="control-label">
                        <i class="fas fa-tag"></i> Nome
                    </span>
                    <div class="toggle" onclick="this.classList.toggle('active')">
                        <div class="thumb"></div>
                    </div>
                </div>
                <!-- Box -->
                <div class="control-row">
                    <span class="control-label">
                        <i class="fas fa-vector-square"></i> Box
                    </span>
                    <div class="toggle active" onclick="this.classList.toggle('active')">
                        <div class="thumb"></div>
                    </div>
                </div>
                <!-- Esqueleto -->
                <div class="control-row">
                    <span class="control-label">
                        <i class="fas fa-bone"></i> Esqueleto
                    </span>
                    <div class="toggle" onclick="this.classList.toggle('active')">
                        <div class="thumb"></div>
                    </div>
                </div>
            </div>

            <!-- linha decorativa -->
            <div class="glow-line"></div>

            <!-- pequeno detalhe extra: ícone de status -->
            <div style="display: flex; justify-content: flex-end; opacity: 0.3; font-size: 11px; color: #888; gap: 12px; margin-top: 2px;">
                <span><i class="fas fa-circle" style="color: #f5c842; font-size: 8px;"></i> ativo</span>
                <span><i class="far fa-circle" style="color: #555; font-size: 8px;"></i> inativo</span>
            </div>
        </div>

        <!-- rodapé minimalista (somente estético) -->
        <div style="display: flex; justify-content: flex-end; margin-top: 8px; gap: 10px; font-size: 11px; color: #3a3a3a; letter-spacing: 1px; border-top: 1px solid #1f1f1f; padding-top: 16px;">
            <span><i class="fas fa-shield-alt" style="color: #f5c842; opacity: 0.3;"></i> RNT · secure</span>
            <span><i class="fas fa-bolt" style="color: #f5c842; opacity: 0.3;"></i> 0.1ms</span>
        </div>

    </div>

    <!-- pequeno script para simular interação (opcional, apenas para demonstração) -->
    <script>
        // Os toggles já possuem classe .active por padrão, o onclick alterna.
        // Para manter consistência, todos os toggles com .active iniciam ligados.
        // O usuário pode clicar para alternar.
        console.log('Painel Tropa RNT carregado.');
    </script>
</body>
</html>
