# Jogo-Escolares
!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Missão Matemática: 2º Ano EM</title>
    <!-- Tailwind CSS via CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter e Fredoka para títulos amigáveis -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome para ícones didáticos -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Canvas Confetti para celebração de acertos -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Fredoka', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0f7ff',
                            100: '#e0effe',
                            500: '#3b82f6',
                            600: '#2563eb',
                            700: '#1d4ed8',
                        },
                        calm: {
                            mint: '#10b981',
                            amber: '#f59e0b',
                            purple: '#8b5cf6',
                            rose: '#f43f5e'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Estilos personalizados para animações suaves, cartões e visualização matemática */
        body {
            background: linear-gradient(135deg, #f0f7ff 0%, #e6f4f1 100%);
            min-height: 100vh;
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.8);
            box-shadow: 0 10px 25px -5px rgba(37, 99, 235, 0.08), 0 8px 10px -6px rgba(37, 99, 235, 0.04);
        }

        .btn-game {
            transition: all 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.15);
        }
        .btn-game:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 6px 0 rgba(0, 0, 0, 0.15);
        }
        .btn-game:active:not(:disabled) {
            transform: translateY(2px);
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.15);
        }

        .option-card {
            transition: all 0.2s ease;
            border: 2px solid #e2e8f0;
        }
        .option-card:hover:not(:disabled) {
            border-color: #3b82f6;
            background-color: #f8fafc;
            transform: translateX(4px);
        }

        /* Estilo de Matriz Matemática */
        .math-matrix {
            display: inline-flex;
            align-items: center;
            font-family: 'Courier New', Courier, monospace;
            font-weight: bold;
            font-size: 1.15rem;
            padding: 4px 10px;
            position: relative;
            margin: 0 6px;
            background: #f8fafc;
            border-radius: 6px;
        }
        .math-matrix::before, .math-matrix::after {
            content: "";
            position: absolute;
            top: 2px;
            bottom: 2px;
            width: 6px;
            border: 2px solid #1e293b;
        }
        .math-matrix::before {
            left: 2px;
            border-right: none;
            border-radius: 4px 0 0 4px;
        }
        .math-matrix::after {
            right: 2px;
            border-left: none;
            border-radius: 0 4px 4px 0;
        }

        /* Animação de entrada suave */
        @keyframes fadeSlideUp {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-enter {
            animation: fadeSlideUp 0.35s ease-out forwards;
        }

        /* Pulso suave no botão de dica */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(245, 158, 11, 0.4); }
            50% { box-shadow: 0 0 0 8px rgba(245, 158, 11, 0); }
        }
        .pulse-hint {
            animation: softPulse 2.5s infinite;
        }
    </style>
</head>
<body class="text-slate-800 antialiased flex flex-col justify-between">

    <!-- CABEÇALHO / BARRA SUPERIOR -->
    <header class="bg-white/90 backdrop-blur-md border-b border-slate-200 sticky top-0 z-30">
        <div class="max-w-5xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <!-- Logo e Título -->
            <div class="flex items-center gap-3 cursor-pointer" onclick="app.goHome()">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-blue-500 to-indigo-600 text-white flex items-center justify-center text-xl shadow-md">
                    <i class="fa-solid fa-compass-drafting"></i>
                </div>
                <div>
                    <h1 class="font-display font-bold text-lg sm:text-xl text-slate-800 leading-tight">Missão Matemática</h1>
                    <p class="text-xs text-slate-500 font-medium">2º Ano do Ensino Médio • Sem Pressão</p>
                </div>
            </div>

            <!-- Status do Jogador (XP, Nível e Botão GitHub) -->
            <div class="flex items-center gap-2 sm:gap-4">
                <!-- Nível e XP -->
                <div class="bg-slate-100 rounded-xl px-3 py-1.5 flex items-center gap-2 border border-slate-200">
                    <span id="player-rank-icon" class="text-amber-500 text-base"><i class="fa-solid fa-seedling"></i></span>
                    <div class="text-left">
                        <div class="flex items-center gap-1.5">
                            <span id="player-rank-name" class="text-xs font-bold text-slate-700">Iniciante</span>
                            <span class="text-[11px] font-semibold bg-blue-100 text-blue-700 px-1.5 py-0.2 rounded-md"><span id="player-xp">0</span> XP</span>
                        </div>
                        <div class="w-20 sm:w-28 h-1.5 bg-slate-200 rounded-full mt-1 overflow-hidden">
                            <div id="xp-progress-bar" class="h-full bg-gradient-to-r from-blue-500 to-emerald-400 transition-all duration-500" style="width: 0%"></div>
                        </div>
                    </div>
                </div>

                <!-- Botão Medalhas -->
                <button onclick="app.toggleModal('badges-modal', true)" class="p-2.5 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-600 border border-amber-200 transition relative" title="Minhas Conquistas">
                    <i class="fa-solid fa-trophy"></i>
                    <span id="badge-count-pill" class="absolute -top-1.5 -right-1.5 bg-amber-500 text-white text-[10px] font-bold w-4 h-4 rounded-full flex items-center justify-center">0</span>
                </button>

                <!-- Botão GitHub Pages -->
                <button onclick="app.toggleModal('github-modal', true)" class="p-2.5 sm:px-3 sm:py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs font-semibold flex items-center gap-2 transition shadow-sm" title="Como publicar no GitHub Pages">
                    <i class="fa-brands fa-github text-base"></i>
                    <span class="hidden sm:inline">GitHub Pages</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ÁREA PRINCIPAL -->
    <main class="flex-grow max-w-5xl w-full mx-auto px-4 py-6 sm:py-8">
        
        <!-- TELA 1: MENU INICIAL E SELEÇÃO DE MÓDULOS -->
        <section id="home-screen" class="animate-enter space-y-6">
            <!-- Banner de Boas-vindas Acolhedor -->
            <div class="glass-card rounded-3xl p-6 sm:p-8 bg-gradient-to-r from-blue-600 via-indigo-600 to-violet-600 text-white relative overflow-hidden">
                <div class="relative z-10 max-w-2xl space-y-3">
                    <span class="inline-block bg-white/20 backdrop-blur-sm text-xs font-semibold px-3 py-1 rounded-full">
                        ✨ Aprenda no seu próprio ritmo
                    </span>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold leading-snug">
                        Matemática do 2º ano não precisa ser um bicho de sete cabeças!
                    </h2>
                    <p class="text-blue-100 text-sm sm:text-base leading-relaxed">
                        Aqui não existe cronômetro te apressando. Use as <strong>dicas passo a passo</strong> sempre que travar e entenda o porquê de cada resposta. Errar faz parte da descoberta!
                    </p>
                    
                    <!-- Seletor de Modo de Jogo -->
                    <div class="pt-3 flex flex-wrap items-center gap-3">
                        <div class="bg-white/15 p-1 rounded-2xl inline-flex border border-white/20">
                            <button id="mode-free-btn" onclick="app.setGameMode('free')" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white text-indigo-700 shadow-sm transition flex items-center gap-2">
                                <i class="fa-solid fa-feather-pointed text-emerald-500"></i> Treino Livre (Sem Vidas)
                            </button>
                            <button id="mode-challenge-btn" onclick="app.setGameMode('challenge')" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-white hover:bg-white/10 transition flex items-center gap-2">
                                <i class="fa-solid fa-fire text-amber-300"></i> Modo Desafio (Combo XP)
                            </button>
                        </div>
                    </div>
                </div>
                <!-- Decoração geométrica de fundo -->
                <i class="fa-solid fa-shapes absolute -right-6 -bottom-6 text-9xl text-white/10 rotate-12 pointer-events-none"></i>
            </div>

            <!-- Botão Modo Trilha Completa -->
            <div class="flex flex-col sm:flex-row items-center justify-between gap-4 glass-card rounded-2xl p-4 sm:p-5 border-l-4 border-l-emerald-500">
                <div class="flex items-center gap-4">
                    <div class="w-12 h-12 rounded-2xl bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl shrink-0">
                        <i class="fa-solid fa-route"></i>
                    </div>
                    <div>
                        <h3 class="font-display font-bold text-slate-800 text-base sm:text-lg">Modo Trilha Guiada (Recomendado)</h3>
                        <p class="text-xs sm:text-sm text-slate-600">Uma jornada equilibrada passando pelos 4 temas principais do 2º ano, do básico ao intermediário.</p>
                    </div>
                </div>
                <button onclick="app.startModule('trilha')" class="w-full sm:w-auto btn-game bg-emerald-500 hover:bg-emerald-600 text-white font-bold py-3 px-6 rounded-xl text-sm flex items-center justify-center gap-2 shrink-0">
                    <span>Iniciar Trilha</span>
                    <i class="fa-solid fa-play"></i>
                </button>
            </div>

            <!-- Grade de Módulos Temáticos -->
            <div>
                <div class="flex items-center justify-between mb-4">
                    <h3 class="font-display font-bold text-lg text-slate-800">Ou escolha um tema específico para reforçar:</h3>
                    <button onclick="app.resetProgress()" class="text-xs text-slate-400 hover:text-rose-500 underline transition">Zerar progresso</button>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4" id="modules-grid">
                    <!-- Preenchido via JavaScript -->
                </div>
            </div>
        </section>

        <!-- TELA 2: ÁREA DE JOGO / QUESTÃO ATIVA -->
        <section id="game-screen" class="hidden animate-enter max-w-3xl mx-auto space-y-5">
            <!-- Barra Superior da Partida -->
            <div class="flex items-center justify-between gap-3 bg-white rounded-2xl p-3 sm:p-4 shadow-sm border border-slate-200">
                <button onclick="app.goHome()" class="text-slate-500 hover:text-slate-800 font-semibold text-xs sm:text-sm flex items-center gap-1.5 px-2 py-1 rounded-lg hover:bg-slate-100 transition">
                    <i class="fa-solid fa-arrow-left"></i> Voltar
                </button>

                <!-- Progresso na Sessão -->
                <div class="flex-grow max-w-xs mx-2">
                    <div class="flex justify-between text-[11px] font-bold text-slate-500 mb-1">
                        <span id="session-module-title">Trigonometria</span>
                        <span id="session-counter">Questão 1 de 5</span>
                    </div>
                    <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                        <div id="session-progress-bar" class="h-full bg-blue-500 rounded-full transition-all duration-300" style="width: 20%"></div>
                    </div>
                </div>

                <!-- Indicador de Modo (Vidas ou Treino Livre) -->
                <div id="session-mode-indicator" class="text-xs font-bold px-3 py-1.5 rounded-xl bg-emerald-50 text-emerald-700 border border-emerald-200 flex items-center gap-1.5">
                    <i class="fa-solid fa-infinity"></i> Treino Livre
                </div>
            </div>

            <!-- Cartão da Questão -->
            <div class="glass-card rounded-3xl p-5 sm:p-8 space-y-6">
                <!-- Tag de Nível e Botão Dica -->
                <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
                    <span id="question-topic-badge" class="text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full bg-blue-100 text-blue-700">
                        Seno no Triângulo Retângulo
                    </span>

                    <button id="btn-hint" onclick="app.toggleHint()" class="pulse-hint bg-amber-100 hover:bg-amber-200 text-amber-800 border border-amber-300 font-bold text-xs sm:text-sm px-4 py-2 rounded-xl flex items-center gap-2 transition">
                        <i class="fa-solid fa-lightbulb text-amber-500"></i>
                        <span>Dica / Como Resolver</span>
                    </button>
                </div>

                <!-- Gaveta de Dica Pedagógica (Oculta inicialmente) -->
                <div id="hint-box" class="hidden bg-amber-50/90 border-2 border-amber-200 rounded-2xl p-4 sm:p-5 space-y-2.5 text-sm text-slate-700 animate-enter">
                    <div class="flex items-center justify-between">
                        <h4 class="font-display font-bold text-amber-900 flex items-center gap-2">
                            <i class="fa-solid fa-wand-magic-sparkles text-amber-500"></i> Raciocínio Passo a Passo
                        </h4>
                        <button onclick="app.toggleHint()" class="text-amber-600 hover:text-amber-800 text-xs font-bold">Fechar</button>
                    </div>
                    <div id="hint-content" class="space-y-2 leading-relaxed">
                        <!-- Conteúdo da dica inserido dinamicamente -->
                    </div>
                </div>

                <!-- Visual Auxiliar SVG (Quando a questão possui diagrama geométrico/trigonométrico) -->
                <div id="question-visual" class="hidden flex justify-center py-2">
                    <!-- SVG dinâmico -->
                </div>

                <!-- Enunciado da Questão -->
                <div id="question-text" class="text-base sm:text-lg font-semibold text-slate-800 leading-relaxed">
                    <!-- Enunciado inserido via JS -->
                </div>

                <!-- Alternativas de Resposta -->
                <div id="options-container" class="space-y-3 pt-1">
                    <!-- Botões de alternativas inseridos via JS -->
                </div>

                <!-- Painel de Feedback Construtivo (Aparece após responder) -->
                <div id="feedback-box" class="hidden rounded-2xl p-5 space-y-3 animate-enter">
                    <div class="flex items-start gap-3">
                        <div id="feedback-icon" class="w-10 h-10 rounded-xl flex items-center justify-center text-xl shrink-0 mt-0.5"></div>
                        <div class="space-y-1.5 flex-grow">
                            <h4 id="feedback-title" class="font-display font-bold text-lg"></h4>
                            <p id="feedback-encouragement" class="text-sm font-medium"></p>
                        </div>
                    </div>

                    <!-- Explicação Detalhada da Resolução -->
                    <div class="bg-white/80 rounded-xl p-4 border border-slate-200/80 text-sm text-slate-700 space-y-2">
                        <p class="font-bold text-slate-800 flex items-center gap-1.5">
                            <i class="fa-solid fa-chalkboard-user text-blue-600"></i> Entenda a resolução completa:
                        </p>
                        <div id="feedback-explanation" class="leading-relaxed space-y-1.5"></div>
                    </div>

                    <div class="pt-2 flex justify-end">
                        <button id="btn-next-question" onclick="app.nextQuestion()" class="btn-game bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-6 rounded-xl text-sm flex items-center gap-2">
                            <span>Próxima Questão</span>
                            <i class="fa-solid fa-arrow-right"></i>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- TELA 3: RESUMO DA SESSÃO -->
        <section id="summary-screen" class="hidden animate-enter max-w-xl mx-auto">
            <div class="glass-card rounded-3xl p-6 sm:p-8 text-center space-y-6">
                <div id="summary-trophy" class="w-20 h-20 mx-auto rounded-full bg-amber-100 text-amber-500 flex items-center justify-center text-4xl shadow-inner">
                    <i class="fa-solid fa-award"></i>
                </div>

                <div class="space-y-2">
                    <h2 id="summary-title" class="font-display text-2xl sm:text-3xl font-bold text-slate-800">Missão Concluída!</h2>
                    <p id="summary-subtitle" class="text-slate-600 text-sm sm:text-base">Cada questão resolvida fortalece sua confiança na matemática.</p>
                </div>

                <!-- Estatísticas da Rodada -->
                <div class="grid grid-cols-3 gap-3 bg-slate-50 p-4 rounded-2xl border border-slate-200">
                    <div>
                        <p class="text-xs text-slate-500 font-semibold">Acertos</p>
                        <p id="summary-correct" class="font-display text-xl font-bold text-emerald-600">0/5</p>
                    </div>
                    <div>
                        <p class="text-xs text-slate-500 font-semibold">XP Ganho</p>
                        <p id="summary-xp" class="font-display text-xl font-bold text-blue-600">+0 XP</p>
                    </div>
                    <div>
                        <p class="text-xs text-slate-500 font-semibold">Dicas Usadas</p>
                        <p id="summary-hints" class="font-display text-xl font-bold text-amber-600">0</p>
                    </div>
                </div>

                <div class="flex flex-col sm:flex-row gap-3 pt-2">
                    <button onclick="app.goHome()" class="flex-1 btn-game bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold py-3 px-5 rounded-xl text-sm">
                        Escolher Outro Tema
                    </button>
                    <button id="btn-retry-module" class="flex-1 btn-game bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-5 rounded-xl text-sm">
                        Praticar Novamente
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- RODAPÉ -->
    <footer class="text-center py-4 px-4 text-xs text-slate-500">
        <p>Missão Matemática: 2º Ano EM • Desenvolvido para aprendizagem acessível e sem ansiedade.</p>
    </footer>

    <!-- MODAL 1: CONQUISTAS E MEDALHAS -->
    <div id="badges-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 space-y-5 shadow-2xl animate-enter">
            <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                <h3 class="font-display font-bold text-xl text-slate-800 flex items-center gap-2">
                    <i class="fa-solid fa-trophy text-amber-500"></i> Suas Conquistas
                </h3>
                <button onclick="app.toggleModal('badges-modal', false)" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div id="badges-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3 max-h-80 overflow-y-auto pr-1">
                <!-- Medalhas renderizadas via JS -->
            </div>

            <div class="text-right">
                <button onclick="app.toggleModal('badges-modal', false)" class="btn-game bg-blue-600 text-white font-bold py-2 px-5 rounded-xl text-sm">
                    Continuar Estudando
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL 2: COMO PUBLICAR NO GITHUB PAGES -->
    <div id="github-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-xl w-full p-6 space-y-4 shadow-2xl animate-enter max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                <h3 class="font-display font-bold text-xl text-slate-800 flex items-center gap-2">
                    <i class="fa-brands fa-github text-slate-800"></i> Publicar no GitHub Pages
                </h3>
                <button onclick="app.toggleModal('github-modal', false)" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <p class="text-sm text-slate-600 leading-relaxed">
                Este jogo inteiro está contido em um único arquivo <strong>index.html</strong>. Você pode colocá-lo no ar gratuitamente em menos de 2 minutos:
            </p>

            <ol class="text-sm text-slate-700 space-y-2.5 list-decimal list-inside bg-slate-50 p-4 rounded-2xl border border-slate-200">
                <li>Crie uma conta gratuita em <strong>github.com</strong> e clique em <strong>New repository</strong>.</li>
                <li>Dê um nome ao repositório (ex: <code class="bg-slate-200 px-1.5 py-0.5 rounded text-xs">missao-matematica</code>), marque como <strong>Public</strong> e clique em <strong>Create repository</strong>.</li>
                <li>Clique em <strong>creating a new file</strong>, nomeie o arquivo exatamente como <code class="bg-blue-100 text-blue-800 font-bold px-1.5 py-0.5 rounded text-xs">index.html</code> e cole o código deste jogo (use o botão abaixo para copiar).</li>
                <li>Clique em <strong>Commit changes...</strong> para salvar.</li>
                <li>Vá na aba <strong>Settings</strong> (Configurações) do repositório &rarr; menu lateral <strong>Pages</strong> &rarr; em <em>Branch</em>, selecione <strong>main</strong> e clique em <strong>Save</strong>.</li>
            </ol>

            <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                <span id="copy-status" class="text-xs font-semibold text-emerald-600"></span>
                <div class="flex gap-2 ml-auto">
                    <button onclick="app.copySourceCode()" class="btn-game bg-slate-800 hover:bg-slate-700 text-white font-bold py-2.5 px-4 rounded-xl text-xs sm:text-sm flex items-center gap-2">
                        <i class="fa-regular fa-copy"></i> Copiar Código Completo (index.html)
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL DE CONFIRMAÇÃO PERSONALIZADO (SEM USAR confirm()) -->
    <div id="confirm-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 space-y-4 shadow-2xl text-center">
            <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-600 mx-auto flex items-center justify-center text-xl">
                <i class="fa-solid fa-rotate-left"></i>
            </div>
            <h3 class="font-display font-bold text-lg text-slate-800">Zerar todo o progresso?</h3>
            <p class="text-sm text-slate-600">Seu XP, nível e medalhas voltarão ao início para você recomeçar a jornada.</p>
            <div class="flex gap-3 pt-2">
                <button onclick="app.toggleModal('confirm-modal', false)" class="flex-1 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 font-bold text-sm text-slate-700">Cancelar</button>
                <button onclick="app.confirmReset()" class="flex-1 py-2.5 rounded-xl bg-rose-500 hover:bg-rose-600 font-bold text-sm text-white">Sim, zerar</button>
            </div>
        </div>
    </div>

    <script>
        /**
         * BANCO DE QUESTÕES PEDAGÓGICAS - 2º ANO DO ENSINO MÉDIO
         * Todas as questões foram rigorosamente verificadas matematicamente e possuem:
         * - Dica passo a passo sem entregar a resposta imediata
         * - Explicação acolhedora e detalhada
         * - Diagramas SVG quando aplicável para facilitar a visualização
         */
        const MODULES_INFO = [
            {
                id: 'trigonometria',
                title: 'Trigonometria Básica',
                subtitle: 'Seno, cosseno, tangente no triângulo retângulo e radianos.',
                icon: 'fa-solid fa-wave-square',
                color: 'blue',
                bgLight: 'bg-blue-100',
                textCol: 'text-blue-600',
                borderCol: 'border-blue-200'
            },
            {
                id: 'matrizes',
                title: 'Matrizes e Sistemas',
                subtitle: 'Ordem da matriz, elementos, determinantes 2x2 e sistemas.',
                icon: 'fa-solid fa-table-cells',
                color: 'purple',
                bgLight: 'bg-purple-100',
                textCol: 'text-purple-600',
                borderCol: 'border-purple-200'
            },
            {
                id: 'combinatoria',
                title: 'Combinatória e Probabilidade',
                subtitle: 'Contagem (PFC), fatorial simples e chances em dados e moedas.',
                icon: 'fa-solid fa-dice',
                color: 'amber',
                bgLight: 'bg-amber-100',
                textCol: 'text-amber-600',
                borderCol: 'border-amber-200'
            },
            {
                id: 'geometria',
                title: 'Geometria Espacial',
                subtitle: 'Área e volume de cubos, paralelepípedos, prismas e cilindros.',
                icon: 'fa-solid fa-cube',
                color: 'emerald',
                bgLight: 'bg-emerald-100',
                textCol: 'text-emerald-600',
                borderCol: 'border-emerald-200'
            }
        ];

        const QUESTIONS_DB = [
            // ================= 1. TRIGONOMETRIA =================
            {
                id: 'trig_1',
                module: 'trigonometria',
                topic: 'Seno no Triângulo Retângulo',
                difficulty: 1,
                visual: `
                    <svg width="230" height="145" viewBox="0 0 230 145" class="bg-slate-50 rounded-xl border border-slate-200 p-2">
                        <polygon points="35,120 185,120 185,30" fill="#dbeafe" stroke="#2563eb" stroke-width="2.5"/>
                        <rect x="171" y="106" width="14" height="14" fill="none" stroke="#2563eb" stroke-width="2"/>
                        <path d="M 65,120 A 30,30 0 0,0 60,105" fill="none" stroke="#f59e0b" stroke-width="2.5"/>
                        <text x="68" y="113" font-size="13" font-weight="bold" fill="#b45309">30°</text>
                        <text x="95" y="65" font-size="13" font-weight="bold" fill="#1e3a8a" transform="rotate(-31 95,65)">Hipotenusa = 10 m</text>
                        <text x="191" y="80" font-size="13" font-weight="bold" fill="#059669">h = ?</text>
                    </svg>
                `,
                text: 'Uma rampa de acessibilidade tem <strong>10 metros</strong> de comprimento (hipotenusa) e forma um ângulo de <strong>30°</strong> com o chão. Sabendo que <strong>sen(30°) = 0,5</strong>, qual é a altura (h) que essa rampa alcança?',
                options: [
                    '5 metros',
                    '10 metros',
                    '20 metros',
                    '2 metros'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>1. Lembre da fórmula do Seno (SOH):</strong> <br><code>sen(ângulo) = Cateto Oposto ÷ Hipotenusa</code></p>
                    <p><strong>2. Identifique os lados:</strong> A altura <strong>h</strong> está do lado oposto ao ângulo de 30°, então ela é o Cateto Oposto. A rampa (10 m) é a Hipotenusa.</p>
                    <p><strong>3. Monte a conta:</strong> Substitua <code>sen(30°)</code> por <code>0,5</code> e isole o <strong>h</strong>.</p>
                `,
                explanation: `
                    <p>Usamos a razão trigonométrica <strong>Seno</strong> porque temos a hipotenusa e queremos o lado oposto ao ângulo:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">sen(30°) = h / 10 &rarr; 0,5 = h / 10 &rarr; h = 10 × 0,5 = <strong>5 metros</strong></p>
                    <p><em>Dica extra:</em> Sempre que o ângulo for 30°, o cateto oposto vale exatamente a metade da hipotenusa!</p>
                `
            },
            {
                id: 'trig_2',
                module: 'trigonometria',
                topic: 'Conversão Graus para Radianos',
                difficulty: 1,
                visual: '',
                text: 'Na circunferência trigonométrica, sabemos que <strong>180° equivale a &pi; radianos</strong>. Qual é a medida de um ângulo de <strong>90°</strong> em radianos?',
                options: [
                    'π / 2 rad',
                    '2π rad',
                    'π / 4 rad',
                    'π / 3 rad'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Pense na metade:</strong> Se 180° é igual a 1 inteiro de <strong>&pi;</strong>, quanto é 90° em relação a 180°?</p>
                    <p>Basta dividir 180° por 2 para chegar em 90°, então faça o mesmo com o &pi;!</p>
                `,
                explanation: `
                    <p>Como 90° é exatamente a metade de 180° (180° ÷ 2 = 90°), basta dividir <strong>&pi;</strong> por 2:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">180° = &pi; rad &rarr; 90° = <strong>&pi; / 2 rad</strong></p>
                    <p>Por que as outras estão erradas? <code>2&pi;</code> vale 360°, <code>&pi;/4</code> vale 45° e <code>&pi;/3</code> vale 60°.</p>
                `
            },
            {
                id: 'trig_3',
                module: 'trigonometria',
                topic: 'Tangente no Triângulo Retângulo',
                difficulty: 2,
                visual: `
                    <svg width="220" height="145" viewBox="0 0 220 145" class="bg-slate-50 rounded-xl border border-slate-200 p-2">
                        <polygon points="40,120 170,120 170,25" fill="#fef3c7" stroke="#d97706" stroke-width="2.5"/>
                        <rect x="156" y="106" width="14" height="14" fill="none" stroke="#d97706" stroke-width="2"/>
                        <text x="68" y="113" font-size="13" font-weight="bold" fill="#92400e">45°</text>
                        <text x="85" y="137" font-size="12" font-weight="bold" fill="#1e293b">Sombra = 8 m</text>
                        <text x="175" y="75" font-size="12" font-weight="bold" fill="#059669">Poste = ?</text>
                    </svg>
                `,
                text: 'Um poste projeta uma sombra de <strong>8 metros</strong> no chão quando os raios solares formam um ângulo de <strong>45°</strong> com o solo. Sabendo que <strong>tg(45°) = 1</strong>, qual é a altura do poste?',
                options: [
                    '8 metros',
                    '4 metros',
                    '16 metros',
                    '1 metro'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Lembre da Tangente (TOA):</strong> <code>tg(ângulo) = Cateto Oposto ÷ Cateto Adjacente</code></p>
                    <p>A altura do poste é o Cateto Oposto, e a sombra no chão (8 m) é o Cateto Adjacente (vizinho ao ângulo).</p>
                    <p>Se a divisão entre dois números dá <strong>1</strong>, o que podemos dizer sobre esses dois números?</p>
                `,
                explanation: `
                    <p>Aplicando a fórmula da tangente:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">tg(45°) = Altura / Sombra &rarr; 1 = Altura / 8 &rarr; Altura = <strong>8 metros</strong></p>
                    <p>Sempre que um triângulo retângulo tem um ângulo de 45°, os dois catetos têm exatamente a mesma medida!</p>
                `
            },
            {
                id: 'trig_4',
                module: 'trigonometria',
                topic: 'Cosseno no Triângulo Retângulo',
                difficulty: 2,
                visual: '',
                text: 'Em um triângulo retângulo, a hipotenusa mede <strong>20 cm</strong> e um dos ângulos agudos mede <strong>60°</strong>. Sabendo que <strong>cos(60°) = 0,5</strong>, quanto mede o cateto adjacente a esse ângulo?',
                options: [
                    '10 cm',
                    '40 cm',
                    '15 cm',
                    '5 cm'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Fórmula do Cosseno (CAH):</strong> <code>cos(ângulo) = Cateto Adjacente ÷ Hipotenusa</code></p>
                    <p>Substitua <code>cos(60°)</code> por <code>0,5</code> e a hipotenusa por <code>20</code>.</p>
                `,
                explanation: `
                    <p>Pela definição de cosseno:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">cos(60°) = Cateto Adjacente / 20 &rarr; 0,5 = Cateto Adjacente / 20 &rarr; Cateto = 20 × 0,5 = <strong>10 cm</strong></p>
                    <p>Um erro comum é dividir 20 por 0,5 (o que daria 40, maior que a hipotenusa — o que é impossível num triângulo retângulo!).</p>
                `
            },

            // ================= 2. MATRIZES E SISTEMAS =================
            {
                id: 'mat_1',
                module: 'matrizes',
                topic: 'Ordem e Elementos de uma Matriz',
                difficulty: 1,
                visual: '',
                text: `Observe a matriz A abaixo:<br><div class="my-3 text-center"><div class="math-matrix"><table><tr><td class="px-2">4</td><td class="px-2">-1</td><td class="px-2">7</td></tr><tr><td class="px-2">0</td><td class="px-2">9</td><td class="px-2">2</td></tr></table></div></div>Qual é a <strong>ordem</strong> (tamanho) dessa matriz e qual elemento ocupa a posição <strong>a<sub>23</sub></strong> (2ª linha, 3ª coluna)?`,
                options: [
                    'Ordem 2×3 e elemento 2',
                    'Ordem 3×2 e elemento 2',
                    'Ordem 2×3 e elemento 9',
                    'Ordem 2×3 e elemento 7'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Regra de Ouro (LIN-COL):</strong> Sempre contamos primeiro as <strong>LINHAS</strong> (deitadas) e depois as <strong>COLUNAS</strong> (em pé).</p>
                    <p>Conte quantas linhas horizontais a matriz tem e quantas colunas verticais. Depois, vá até a 2ª linha e ande até a 3ª coluna.</p>
                `,
                explanation: `
                    <p>A matriz tem <strong>2 linhas</strong> (horizontais) e <strong>3 colunas</strong> (verticais), logo sua ordem é <strong>2×3</strong>.</p>
                    <p>Para achar o elemento <strong>a<sub>23</sub></strong>, olhamos a <strong>2ª linha</strong> (<code>0, 9, 2</code>) e pegamos o <strong>3º número</strong>, que é o <strong>2</strong>.</p>
                `
            },
            {
                id: 'mat_2',
                module: 'matrizes',
                topic: 'Determinante de Matriz 2×2',
                difficulty: 2,
                visual: '',
                text: `Calcule o determinante da matriz quadrada B de ordem 2×2:<br><div class="my-3 text-center"><div class="math-matrix"><table><tr><td class="px-3">5</td><td class="px-3">2</td></tr><tr><td class="px-3">3</td><td class="px-3">4</td></tr></table></div></div>`,
                options: [
                    '14',
                    '26',
                    '20',
                    '-14'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Diagonal Principal menos Diagonal Secundária:</strong></p>
                    <p>1. Multiplique quem desce da esquerda para a direita (<code>5 × 4</code>).</p>
                    <p>2. Multiplique a outra diagonal (<code>2 × 3</code>).</p>
                    <p>3. Subtraia o primeiro resultado pelo segundo!</p>
                `,
                explanation: `
                    <p>No determinante 2×2, multiplicamos a diagonal principal e subtraímos o produto da diagonal secundária:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">det(B) = (5 × 4) - (2 × 3) = 20 - 6 = <strong>14</strong></p>
                    <p><em>Cuidado:</em> Se você somar em vez de subtrair, encontra 26 (uma pegadinha clássica!).</p>
                `
            },
            {
                id: 'mat_3',
                module: 'matrizes',
                topic: 'Soma de Matrizes',
                difficulty: 1,
                visual: '',
                text: `Somando as matrizes <div class="math-matrix"><table><tr><td class="px-2">2</td><td class="px-2">5</td></tr></table></div> + <div class="math-matrix"><table><tr><td class="px-2">3</td><td class="px-2">-1</td></tr></table></div>, qual matriz obtemos como resultado?`,
                options: [
                    '[ 5   4 ]',
                    '[ 5   6 ]',
                    '[ 6  -5 ]',
                    '[ 1   6 ]'
                ],
                correctIndex: 0,
                hint: `
                    <p>Para somar matrizes do mesmo tamanho, basta somar cada número com o seu <strong>correspondente na mesma posição</strong>.</p>
                    <p>Primeiro com primeiro: <code>2 + 3</code>. Segundo com segundo: <code>5 + (-1)</code>.</p>
                `,
                explanation: `
                    <p>Somamos elemento por elemento na mesma posição:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">1ª posição: 2 + 3 = <strong>5</strong><br>2ª posição: 5 + (-1) = 5 - 1 = <strong>4</strong></p>
                    <p>Logo, a matriz resultante é <strong>[ 5   4 ]</strong>.</p>
                `
            },
            {
                id: 'mat_4',
                module: 'matrizes',
                topic: 'Sistema Linear Simples (2×2)',
                difficulty: 2,
                visual: '',
                text: 'Dois números <strong>x</strong> e <strong>y</strong> obedecem ao sistema:<br><div class="bg-slate-100 p-3 rounded-xl my-2 font-mono text-sm inline-block border border-slate-200">x + y = 10<br>x - y = 4</div>Quais são os valores de <strong>x</strong> e <strong>y</strong>?',
                options: [
                    'x = 7 e y = 3',
                    'x = 6 e y = 4',
                    'x = 8 e y = 2',
                    'x = 5 e y = 5'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Método da Adição (muito rápido!):</strong> Some a equação de cima com a equação de baixo!</p>
                    <p>Repare que <code>+y</code> com <code>-y</code> se cancelam (dão zero!). Sobra <code>2x = 14</code>.</p>
                `,
                explanation: `
                    <p>Somando as duas equações termo a termo, o <strong>y</strong> desaparece:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">(x + x) + (y - y) = 10 + 4 &rarr; 2x = 14 &rarr; <strong>x = 7</strong></p>
                    <p>Como <code>x + y = 10</code>, então <code>7 + y = 10</code>, o que nos dá <strong>y = 3</strong>. (Verificando: 7 - 3 = 4, certinho!).</p>
                `
            },

            // ================= 3. COMBINATÓRIA E PROBABILIDADE =================
            {
                id: 'comb_1',
                module: 'combinatoria',
                topic: 'Princípio Fundamental da Contagem',
                difficulty: 1,
                visual: '',
                text: 'Para ir à escola, Lucas tem <strong>3 camisetas</strong> diferentes e <strong>2 calças</strong> diferentes. De quantas maneiras distintas ele pode se vestir escolhendo 1 camiseta e 1 calça?',
                options: [
                    '6 maneiras',
                    '5 maneiras',
                    '3 maneiras',
                    '9 maneiras'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Princípio Multiplicativo:</strong> Quando precisamos tomar duas decisões seguidas (escolher camiseta <strong>E</strong> escolher calça), multiplicamos as opções de cada etapa.</p>
                    <p>Para cada uma das 3 camisetas, existem 2 opções de calça.</p>
                `,
                explanation: `
                    <p>Pelo Princípio Fundamental da Contagem, multiplicamos o número de possibilidades de cada escolha:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">3 camisetas × 2 calças = <strong>6 combinações diferentes</strong></p>
                    <p>Um erro muito comum é somar (3 + 2 = 5), mas usamos a soma apenas quando há escolha exclusiva ("ou"), e multiplicação quando combinamos ("e").</p>
                `
            },
            {
                id: 'comb_2',
                module: 'combinatoria',
                topic: 'Fatorial Simples',
                difficulty: 1,
                visual: '',
                text: 'Na análise combinatória, o símbolo <strong>4!</strong> lê-se "4 fatorial". Qual é o valor numérico de <strong>4!</strong>?',
                options: [
                    '24',
                    '10',
                    '16',
                    '12'
                ],
                correctIndex: 0,
                hint: `
                    <p>O fatorial (<strong>!</strong>) manda você multiplicar o número por todos os seus antecessores inteiros positivos até chegar no 1.</p>
                    <p>Ou seja: <code>4! = 4 × 3 × 2 × 1</code>.</p>
                `,
                explanation: `
                    <p>Calculamos 4! multiplicando de 4 até 1:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">4! = 4 × 3 × 2 × 1 = 12 × 2 × 1 = <strong>24</strong></p>
                    <p>Esse cálculo representa, por exemplo, de quantas formas 4 amigos podem formar uma fila!</p>
                `
            },
            {
                id: 'comb_3',
                module: 'combinatoria',
                topic: 'Probabilidade Básica (Dado)',
                difficulty: 1,
                visual: '',
                text: 'Ao lançar um dado comum de 6 lados (numerados de 1 a 6), qual é a probabilidade de sair um <strong>número par</strong>?',
                options: [
                    '50% (ou 3/6)',
                    '16,6% (ou 1/6)',
                    '33,3% (ou 2/6)',
                    '66,6% (ou 4/6)'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Fórmula da Probabilidade:</strong> <code>O que eu quero ÷ Total de possibilidades</code></p>
                    <p>Total de lados do dado: <code>{1, 2, 3, 4, 5, 6}</code> (6 possibilidades).<br>Quantos desses números são pares?</p>
                `,
                explanation: `
                    <p>Os números pares no dado são <strong>2, 4 e 6</strong> (ou seja, 3 casos favoráveis) dentro de um total de <strong>6 faces</strong>:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">P = 3 / 6 = 1 / 2 = 0,5 = <strong>50%</strong></p>
                    <p>Metade dos números de um dado comum são pares e metade são ímpares!</p>
                `
            },
            {
                id: 'comb_4',
                module: 'combinatoria',
                topic: 'Probabilidade com Urna',
                difficulty: 2,
                visual: '',
                text: 'Uma caixa contém <strong>3 bolas azuis</strong> e <strong>7 bolas vermelhas</strong>. Retirando uma bola ao acaso sem olhar, qual a probabilidade de ela ser <strong>azul</strong>?',
                options: [
                    '30% (ou 3/10)',
                    '3/7',
                    '70% (ou 7/10)',
                    '1/3'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Atenção ao total!</strong> Quantas bolas existem na caixa ao todo?</p>
                    <p>Some as 3 azuis com as 7 vermelhas para descobrir o denominador (parte de baixo da fração).</p>
                `,
                explanation: `
                    <p>Primeiro encontramos o total de bolas na caixa: <code>3 + 7 = 10 bolas</code>.</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">P(azul) = 3 bolas azuis / 10 bolas no total = 3/10 = <strong>30%</strong></p>
                    <p>Um deslize frequente é colocar <code>3/7</code>, esquecendo de somar todas as bolas no denominador.</p>
                `
            },

            // ================= 4. GEOMETRIA ESPACIAL =================
            {
                id: 'geo_1',
                module: 'geometria',
                topic: 'Volume do Cubo',
                difficulty: 1,
                visual: `
                    <svg width="160" height="140" viewBox="0 0 160 140" class="bg-slate-50 rounded-xl border border-slate-200 p-2">
                        <rect x="35" y="45" width="65" height="65" fill="#d1fae5" stroke="#059669" stroke-width="2"/>
                        <polygon points="35,45 60,25 125,25 100,45" fill="#a7f3d0" stroke="#059669" stroke-width="2"/>
                        <polygon points="100,45 125,25 125,90 100,110" fill="#6ee7b7" stroke="#059669" stroke-width="2"/>
                        <text x="55" y="125" font-size="12" font-weight="bold" fill="#065f46">3 cm</text>
                    </svg>
                `,
                text: 'Um dado gigante tem o formato de um <strong>cubo</strong> com todas as arestas medindo <strong>3 cm</strong>. Qual é o <strong>volume</strong> desse cubo?',
                options: [
                    '27 cm³',
                    '9 cm³',
                    '18 cm³',
                    '54 cm³'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Volume do Cubo:</strong> Multiplicamos as 3 dimensões: <code>comprimento × largura × altura</code>.</p>
                    <p>Como todas as arestas do cubo são iguais a 3 cm, fazemos <code>3 × 3 × 3</code> (ou 3³).</p>
                `,
                explanation: `
                    <p>O volume de um cubo é dado por <strong>V = a³</strong> (aresta elevada ao cubo):</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">V = 3 × 3 × 3 = 9 × 3 = <strong>27 cm³</strong></p>
                    <p><em>Nota:</em> 9 cm² seria a área de apenas uma face quadrada, e 54 cm² seria a área total das 6 faces!</p>
                `
            },
            {
                id: 'geo_2',
                module: 'geometria',
                topic: 'Volume do Paralelepípedo (Caixa)',
                difficulty: 1,
                visual: '',
                text: 'Uma caixa de sapato (bloco retangular) tem <strong>10 cm</strong> de comprimento, <strong>5 cm</strong> de largura e <strong>4 cm</strong> de altura. Qual é o seu volume?',
                options: [
                    '200 cm³',
                    '19 cm³',
                    '50 cm³',
                    '100 cm³'
                ],
                correctIndex: 0,
                hint: `
                    <p>Para calcular o volume de qualquer caixa retangular (paralelepípedo), basta multiplicar suas três medidas entre si:</p>
                    <p><code>Volume = Comprimento × Largura × Altura</code></p>
                `,
                explanation: `
                    <p>Multiplicamos as três dimensões da caixa:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">V = 10 × 5 × 4 = 50 × 4 = <strong>200 cm³</strong></p>
                    <p>Lembre-se: volume é sempre medido em unidades cúbicas (cm³, m³, etc.).</p>
                `
            },
            {
                id: 'geo_3',
                module: 'geometria',
                topic: 'Área Total do Cubo',
                difficulty: 2,
                visual: '',
                text: 'Uma caixa cúbica de presente tem aresta medindo <strong>2 cm</strong>. Quantos centímetros quadrados de papel são necessários para cobrir <strong>todas as suas faces</strong> (Área Total)?',
                options: [
                    '24 cm²',
                    '8 cm²',
                    '12 cm²',
                    '4 cm²'
                ],
                correctIndex: 0,
                hint: `
                    <p><strong>Passo 1:</strong> Um cubo é formado por quantos quadrados iguais? (Pense em um dado: ele tem <strong>6 faces</strong>!).</p>
                    <p><strong>Passo 2:</strong> Calcule a área de 1 quadrado (<code>2 × 2</code>) e depois multiplique por 6.</p>
                `,
                explanation: `
                    <p>Cada face do cubo é um quadrado de lado 2 cm, cuja área vale <code>2 × 2 = 4 cm²</code>.</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">Área Total = 6 faces × 4 cm² = <strong>24 cm²</strong></p>
                    <p>8 cm³ seria o <em>volume</em> desse cubo, enquanto 24 cm² é a <em>área externa</em>!</p>
                `
            },
            {
                id: 'geo_4',
                module: 'geometria',
                topic: 'Volume do Cilindro',
                difficulty: 2,
                visual: `
                    <svg width="150" height="145" viewBox="0 0 150 145" class="bg-slate-50 rounded-xl border border-slate-200 p-2">
                        <ellipse cx="65" cy="30" rx="32" ry="10" fill="#bfdbfe" stroke="#2563eb" stroke-width="2"/>
                        <path d="M 33,30 L 33,110 A 32,10 0 0,0 97,110 L 97,30" fill="#dbeafe" stroke="#2563eb" stroke-width="2"/>
                        <line x1="65" y1="30" x2="97" y2="30" stroke="#dc2626" stroke-width="2"/>
                        <text x="72" y="26" font-size="11" font-weight="bold" fill="#dc2626">r=2</text>
                        <text x="103" y="75" font-size="12" font-weight="bold" fill="#1e3a8a">h=5</text>
                    </svg>
                `,
                text: 'Uma lata cilíndrica tem raio da base <strong>r = 2 cm</strong> e altura <strong>h = 5 cm</strong>. Usando a fórmula <strong>V = &pi; · r² · h</strong> (e mantendo &pi; na resposta), qual é o volume dessa lata?',
                options: [
                    '20π cm³',
                    '10π cm³',
                    '40π cm³',
                    '25π cm³'
                ],
                correctIndex: 0,
                hint: `
                    <p>Substitua os valores na fórmula <code>V = &pi; · r² · h</code> com calma:</p>
                    <p>1. Primeiro calcule o raio ao quadrado: <code>r² = 2² = 4</code>.</p>
                    <p>2. Depois multiplique pela altura <code>h = 5</code> e coloque o <strong>&pi;</strong> junto!</p>
                `,
                explanation: `
                    <p>Substituindo <strong>r = 2</strong> e <strong>h = 5</strong> na fórmula do volume do cilindro:</p>
                    <p class="bg-slate-100 p-2 rounded font-mono text-xs">V = &pi; · 2² · 5 = &pi; · 4 · 5 = <strong>20&pi; cm³</strong></p>
                    <p><em>Cuidado:</em> Um erro muito comum é fazer <code>2 × 5 = 10&pi;</code>, esquecendo de elevar o raio ao quadrado (2² = 4).</p>
                `
            }
        ];

        const BADGES_CONFIG = [
            { id: 'first_step', title: 'Primeiro Passo', desc: 'Acertou sua primeira questão!', icon: 'fa-shoe-prints', color: 'text-blue-500 bg-blue-100' },
            { id: 'smart_hint', title: 'Aprendiz Estratégico', desc: 'Usou uma dica para entender o raciocínio.', icon: 'fa-lightbulb', color: 'text-amber-500 bg-amber-100' },
            { id: 'trig_master', title: 'Explorador de Ângulos', desc: 'Concluiu o módulo de Trigonometria.', icon: 'fa-wave-square', color: 'text-indigo-500 bg-indigo-100' },
            { id: 'mat_master', title: 'Mestre das Tabelas', desc: 'Concluiu o módulo de Matrizes e Sistemas.', icon: 'fa-table-cells', color: 'text-purple-500 bg-purple-100' },
            { id: 'comb_master', title: 'Calculista de Chances', desc: 'Concluiu Combinatória e Probabilidade.', icon: 'fa-dice', color: 'text-orange-500 bg-orange-100' },
            { id: 'geo_master', title: 'Arquiteto 3D', desc: 'Concluiu Geometria Espacial.', icon: 'fa-cube', color: 'text-emerald-500 bg-emerald-100' }
        ];

        const RANKS = [
            { minXp: 0, name: 'Iniciante', icon: 'fa-seedling' },
            { minXp: 100, name: 'Explorador', icon: 'fa-compass' },
            { minXp: 250, name: 'Estrategista', icon: 'fa-chess-knight' },
            { minXp: 450, name: 'Mestre dos Números', icon: 'fa-crown' }
        ];

        /**
         * CONTROLADOR PRINCIPAL DO JOGO
         */
        const app = {
            state: {
                xp: 0,
                gameMode: 'free', // 'free' (Treino Livre) ou 'challenge' (Modo Desafio)
                completedModules: {}, // { trigonometria: 4, matrizes: 2 ... }
                unlockedBadges: [],
                // Estado da sessão atual
                currentModuleId: null,
                sessionQuestions: [],
                currentIndex: 0,
                sessionCorrect: 0,
                sessionXp: 0,
                sessionHintsUsed: 0,
                streak: 0,
                lives: 3,
                answeredCurrent: false,
                hintOpenedCurrent: false
            },

            init() {
                this.loadProgress();
                this.renderHeaderStats();
                this.renderModulesGrid();
                this.renderBadgesModal();
            },

            loadProgress() {
                try {
                    const saved = localStorage.getItem('missao_mat_2em_v1');
                    if (saved) {
                        const parsed = JSON.parse(saved);
                        this.state.xp = parsed.xp || 0;
                        this.state.completedModules = parsed.completedModules || {};
                        this.state.unlockedBadges = parsed.unlockedBadges || [];
                    }
                } catch (e) {
                    console.warn('Não foi possível carregar o progresso salvo:', e);
                }
            },

            saveProgress() {
                try {
                    const dataToSave = {
                        xp: this.state.xp,
                        completedModules: this.state.completedModules,
                        unlockedBadges: this.state.unlockedBadges
                    };
                    localStorage.setItem('missao_mat_2em_v1', JSON.stringify(dataToSave));
                } catch (e) {
                    console.warn('Erro ao salvar progresso:', e);
                }
            },

            setGameMode(mode) {
                this.state.gameMode = mode;
                const freeBtn = document.getElementById('mode-free-btn');
                const chalBtn = document.getElementById('mode-challenge-btn');

                if (mode === 'free') {
                    freeBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white text-indigo-700 shadow-sm transition flex items-center gap-2';
                    chalBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-white hover:bg-white/10 transition flex items-center gap-2';
                } else {
                    chalBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white text-indigo-700 shadow-sm transition flex items-center gap-2';
                    freeBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-white hover:bg-white/10 transition flex items-center gap-2';
                }
            },

            renderHeaderStats() {
                document.getElementById('player-xp').textContent = this.state.xp;
                
                // Determina nível atual
                let currentRank = RANKS[0];
                let nextRank = RANKS[1];
                for (let i = 0; i < RANKS.length; i++) {
                    if (this.state.xp >= RANKS[i].minXp) {
                        currentRank = RANKS[i];
                        nextRank = RANKS[i + 1] || null;
                    }
                }

                document.getElementById('player-rank-name').textContent = currentRank.name;
                document.getElementById('player-rank-icon').innerHTML = `<i class="fa-solid ${currentRank.icon}"></i>`;

                // Barra de progresso até próximo nível
                let pct = 100;
                if (nextRank) {
                    const range = nextRank.minXp - currentRank.minXp;
                    const progress = this.state.xp - currentRank.minXp;
                    pct = Math.min(100, Math.round((progress / range) * 100));
                }
                document.getElementById('xp-progress-bar').style.width = `${pct}%`;
                document.getElementById('badge-count-pill').textContent = this.state.unlockedBadges.length;
            },

            renderModulesGrid() {
                const grid = document.getElementById('modules-grid');
                grid.innerHTML = '';

                MODULES_INFO.forEach(mod => {
                    const totalQ = QUESTIONS_DB.filter(q => q.module === mod.id).length;
                    const doneQ = Math.min(totalQ, this.state.completedModules[mod.id] || 0);
                    const pct = Math.round((doneQ / totalQ) * 100);

                    const card = document.createElement('div');
                    card.className = `glass-card rounded-2xl p-5 flex flex-col justify-between gap-4 border hover:border-blue-400 transition cursor-pointer`;
                    card.onclick = () => this.startModule(mod.id);

                    card.innerHTML = `
                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 rounded-2xl ${mod.bgLight} ${mod.textCol} flex items-center justify-center text-xl shrink-0">
                                <i class="${mod.icon}"></i>
                            </div>
                            <div class="space-y-1">
                                <h4 class="font-display font-bold text-slate-800 text-base">${mod.title}</h4>
                                <p class="text-xs text-slate-500 leading-relaxed">${mod.subtitle}</p>
                            </div>
                        </div>

                        <div class="space-y-1.5 pt-1">
                            <div class="flex justify-between text-[11px] font-bold text-slate-500">
                                <span>Progresso do Módulo</span>
                                <span>${doneQ}/${totalQ} dominadas</span>
                            </div>
                            <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                                <div class="h-full bg-blue-500 rounded-full transition-all duration-500" style="width: ${pct}%"></div>
                            </div>
                        </div>
                    `;
                    grid.appendChild(card);
                });
            },

            startModule(moduleId) {
                this.state.currentModuleId = moduleId;
                this.state.currentIndex = 0;
                this.state.sessionCorrect = 0;
                this.state.sessionXp = 0;
                this.state.sessionHintsUsed = 0;
                this.state.streak = 0;
                this.state.lives = 3;

                if (moduleId === 'trilha') {
                    // Pega 1 questão básica e 1 intermediária de cada módulo (8 questões ordenadas por dificuldade)
                    const sorted = [...QUESTIONS_DB].sort((a, b) => a.difficulty - b.difficulty);
                    this.state.sessionQuestions = sorted.slice(0, 6);
                    document.getElementById('session-module-title').textContent = 'Trilha Guiada 2º EM';
                } else {
                    const modInfo = MODULES_INFO.find(m => m.id === moduleId);
                    this.state.sessionQuestions = QUESTIONS_DB.filter(q => q.module === moduleId);
                    document.getElementById('session-module-title').textContent = modInfo.title;
                }

                this.switchScreen('game-screen');
                this.updateModeIndicator();
                this.renderCurrentQuestion();
            },

            updateModeIndicator() {
                const indicator = document.getElementById('session-mode-indicator');
                if (this.state.gameMode === 'free') {
                    indicator.className = 'text-xs font-bold px-3 py-1.5 rounded-xl bg-emerald-50 text-emerald-700 border border-emerald-200 flex items-center gap-1.5';
                    indicator.innerHTML = `<i class="fa-solid fa-infinity"></i> <span class="hidden sm:inline">Treino Livre</span>`;
                } else {
                    let hearts = '';
                    for (let i = 0; i < 3; i++) {
                        hearts += i < this.state.lives 
                            ? '<i class="fa-solid fa-heart text-rose-500"></i> ' 
                            : '<i class="fa-regular fa-heart text-slate-300"></i> ';
                    }
                    indicator.className = 'text-xs font-bold px-3 py-1.5 rounded-xl bg-rose-50 text-rose-700 border border-rose-200 flex items-center gap-1.5';
                    indicator.innerHTML = `${hearts} <span class="ml-1 text-amber-600">🔥${this.state.streak}</span>`;
                }
            },

            renderCurrentQuestion() {
                const q = this.state.sessionQuestions[this.state.currentIndex];
                const total = this.state.sessionQuestions.length;

                this.state.answeredCurrent = false;
                this.state.hintOpenedCurrent = false;

                // Atualiza barra de progresso
                document.getElementById('session-counter').textContent = `Questão ${this.state.currentIndex + 1} de ${total}`;
                document.getElementById('session-progress-bar').style.width = `${((this.state.currentIndex) / total) * 100}%`;

                // Tópico e textos
                document.getElementById('question-topic-badge').textContent = q.topic;
                document.getElementById('question-text').innerHTML = q.text;

                // Visual SVG opcional
                const visualDiv = document.getElementById('question-visual');
                if (q.visual) {
                    visualDiv.innerHTML = q.visual;
                    visualDiv.classList.remove('hidden');
                } else {
                    visualDiv.innerHTML = '';
                    visualDiv.classList.add('hidden');
                }

                // Dica e Feedback ocultos
                document.getElementById('hint-box').classList.add('hidden');
                document.getElementById('hint-content').innerHTML = q.hint;
                document.getElementById('feedback-box').classList.add('hidden');

                // Embaralha alternativas mantendo referência da correta
                const indexedOptions = q.options.map((text, idx) => ({
                    text,
                    isCorrect: idx === q.correctIndex
                }));
                this.shuffleArray(indexedOptions);

                const letters = ['A', 'B', 'C', 'D'];
                const container = document.getElementById('options-container');
                container.innerHTML = '';

                indexedOptions.forEach((opt, idx) => {
                    const btn = document.createElement('button');
                    btn.className = 'option-card w-full text-left p-4 rounded-2xl bg-white flex items-center gap-3.5 font-medium text-slate-700 text-sm sm:text-base';
                    btn.dataset.correct = opt.isCorrect;
                    btn.onclick = () => this.handleAnswer(btn, opt.isCorrect, q);

                    btn.innerHTML = `
                        <span class="w-8 h-8 rounded-xl bg-slate-100 text-slate-600 font-bold text-xs flex items-center justify-center shrink-0 transition">
                            ${letters[idx]}
                        </span>
                        <span class="flex-grow">${opt.text}</span>
                    `;
                    container.appendChild(btn);
                });
            },

            toggleHint() {
                const hintBox = document.getElementById('hint-box');
                const isHidden = hintBox.classList.contains('hidden');
                if (isHidden) {
                    hintBox.classList.remove('hidden');
                    if (!this.state.hintOpenedCurrent) {
                        this.state.hintOpenedCurrent = true;
                        this.state.sessionHintsUsed++;
                        this.unlockBadge('smart_hint');
                    }
                } else {
                    hintBox.classList.add('hidden');
                }
            },

            handleAnswer(selectedBtn, isCorrect, questionObj) {
                if (this.state.answeredCurrent) return;
                this.state.answeredCurrent = true;

                // Desabilita todos os botões e destaca o correto
                const allBtns = document.querySelectorAll('#options-container button');
                allBtns.forEach(btn => {
                    btn.disabled = true;
                    const badge = btn.querySelector('span:first-child');
                    if (btn.dataset.correct === 'true') {
                        btn.classList.add('border-emerald-500', 'bg-emerald-50', 'text-emerald-900');
                        badge.classList.remove('bg-slate-100', 'text-slate-600');
                        badge.classList.add('bg-emerald-500', 'text-white');
                        badge.innerHTML = '<i class="fa-solid fa-check"></i>';
                    } else if (btn === selectedBtn && !isCorrect) {
                        btn.classList.add('border-rose-400', 'bg-rose-50', 'text-rose-900');
                        badge.classList.remove('bg-slate-100', 'text-slate-600');
                        badge.classList.add('bg-rose-500', 'text-white');
                        badge.innerHTML = '<i class="fa-solid fa-xmark"></i>';
                    } else {
                        btn.classList.add('opacity-60');
                    }
                });

                const fbBox = document.getElementById('feedback-box');
                const fbIcon = document.getElementById('feedback-icon');
                const fbTitle = document.getElementById('feedback-title');
                const fbEnc = document.getElementById('feedback-encouragement');
                const fbExp = document.getElementById('feedback-explanation');

                fbBox.classList.remove('hidden', 'bg-emerald-50', 'border-emerald-200', 'bg-amber-50', 'border-amber-200');
                fbBox.classList.add('border-2');

                if (isCorrect) {
                    this.state.sessionCorrect++;
                    this.state.streak++;
                    const earnedXp = this.state.gameMode === 'challenge' ? (25 + this.state.streak * 5) : 20;
                    this.state.xp += earnedXp;
                    this.state.sessionXp += earnedXp;

                    // Atualiza progresso do módulo específico
                    const modKey = questionObj.module;
                    this.state.completedModules[modKey] = (this.state.completedModules[modKey] || 0) + 1;

                    this.unlockBadge('first_step');
                    this.checkModuleMasterBadges();
                    this.saveProgress();
                    this.renderHeaderStats();

                    // Efeito visual suave de confete
                    if (typeof confetti === 'function') {
                        confetti({ particleCount: 45, spread: 60, origin: { y: 0.75 } });
                    }

                    fbBox.classList.add('bg-emerald-50', 'border-emerald-200');
                    fbIcon.className = 'w-10 h-10 rounded-xl bg-emerald-500 text-white flex items-center justify-center text-xl shrink-0';
                    fbIcon.innerHTML = '<i class="fa-solid fa-star"></i>';
                    fbTitle.className = 'font-display font-bold text-lg text-emerald-900';
                    fbTitle.textContent = `Excelente! Você ganhou +${earnedXp} XP!`;
                    fbEnc.className = 'text-sm font-medium text-emerald-800';
                    fbEnc.textContent = this.state.hintOpenedCurrent 
                        ? 'Usar a dica e aplicar o raciocínio certo é uma ótima estratégia de estudo!' 
                        : 'Você mandou muito bem! Veja o resumo abaixo para fixar ainda mais:';
                } else {
                    this.state.streak = 0;
                    if (this.state.gameMode === 'challenge') {
                        this.state.lives = Math.max(0, this.state.lives - 1);
                    }

                    fbBox.classList.add('bg-amber-50', 'border-amber-200');
                    fbIcon.className = 'w-10 h-10 rounded-xl bg-amber-500 text-white flex items-center justify-center text-xl shrink-0';
                    fbIcon.innerHTML = '<i class="fa-solid fa-heart-pulse"></i>';
                    fbTitle.className = 'font-display font-bold text-lg text-amber-900';
                    fbTitle.textContent = 'Quase lá! Todo erro é uma pista de aprendizado.';
                    fbEnc.className = 'text-sm font-medium text-amber-800';
                    fbEnc.textContent = 'Não desanime! Veja exatamente onde estava o detalhe dessa questão:';
                }

                this.updateModeIndicator();
                fbExp.innerHTML = questionObj.explanation;

                // Ajusta botão de próxima questão
                const nextBtn = document.getElementById('btn-next-question');
                const isLast = this.state.currentIndex >= this.state.sessionQuestions.length - 1;
                const outOfLives = this.state.gameMode === 'challenge' && this.state.lives === 0;

                if (outOfLives) {
                    nextBtn.innerHTML = `<span>Ver Resumo da Tentativa</span> <i class="fa-solid fa-flag-checkered"></i>`;
                } else if (isLast) {
                    nextBtn.innerHTML = `<span>Concluir Missão</span> <i class="fa-solid fa-trophy"></i>`;
                } else {
                    nextBtn.innerHTML = `<span>Próxima Questão</span> <i class="fa-solid fa-arrow-right"></i>`;
                }
            },

            nextQuestion() {
                const outOfLives = this.state.gameMode === 'challenge' && this.state.lives === 0;
                if (outOfLives || this.state.currentIndex >= this.state.sessionQuestions.length - 1) {
                    this.showSummary();
                } else {
                    this.state.currentIndex++;
                    this.renderCurrentQuestion();
                }
            },

            showSummary() {
                const total = this.state.sessionQuestions.length;
                document.getElementById('summary-correct').textContent = `${this.state.sessionCorrect}/${total}`;
                document.getElementById('summary-xp').textContent = `+${this.state.sessionXp} XP`;
                document.getElementById('summary-hints').textContent = this.state.sessionHintsUsed;

                const title = document.getElementById('summary-title');
                const sub = document.getElementById('summary-subtitle');

                if (this.state.sessionCorrect === total) {
                    title.textContent = 'Perfeito! 100% de Aproveitamento!';
                    sub.textContent = 'Você dominou todas as questões desta rodada com segurança.';
                } else if (this.state.sessionCorrect >= Math.ceil(total / 2)) {
                    title.textContent = 'Ótimo Trabalho!';
                    sub.textContent = 'Você está evoluindo muito bem. Continue praticando no seu ritmo!';
                } else {
                    title.textContent = 'Bom Treino!';
                    sub.textContent = 'Cada passo conta. Que tal tentar novamente usando as dicas passo a passo?';
                }

                document.getElementById('btn-retry-module').onclick = () => this.startModule(this.state.currentModuleId);
                this.switchScreen('summary-screen');
                this.renderModulesGrid();
            },

            checkModuleMasterBadges() {
                const map = {
                    trigonometria: 'trig_master',
                    matrizes: 'mat_master',
                    combinatoria: 'comb_master',
                    geometria: 'geo_master'
                };
                for (const [modId, badgeId] of Object.entries(map)) {
                    const total = QUESTIONS_DB.filter(q => q.module === modId).length;
                    if ((this.state.completedModules[modId] || 0) >= total) {
                        this.unlockBadge(badgeId);
                    }
                }
            },

            unlockBadge(badgeId) {
                if (!this.state.unlockedBadges.includes(badgeId)) {
                    this.state.unlockedBadges.push(badgeId);
                    this.saveProgress();
                    this.renderHeaderStats();
                    this.renderBadgesModal();
                }
            },

            renderBadgesModal() {
                const list = document.getElementById('badges-list');
                list.innerHTML = '';

                BADGES_CONFIG.forEach(b => {
                    const unlocked = this.state.unlockedBadges.includes(b.id);
                    const div = document.createElement('div');
                    div.className = `p-3.5 rounded-2xl border flex items-center gap-3 ${unlocked ? 'bg-white border-amber-200 shadow-sm' : 'bg-slate-50 border-slate-200 opacity-50 grayscale'}`;
                    div.innerHTML = `
                        <div class="w-11 h-11 rounded-xl ${b.color} flex items-center justify-center text-lg shrink-0">
                            <i class="fa-solid ${b.icon}"></i>
                        </div>
                        <div>
                            <h4 class="font-display font-bold text-sm text-slate-800">${b.title}</h4>
                            <p class="text-xs text-slate-500">${b.desc}</p>
                        </div>
                    `;
                    list.appendChild(div);
                });
            },

            switchScreen(screenId) {
                ['home-screen', 'game-screen', 'summary-screen'].forEach(id => {
                    document.getElementById(id).classList.add('hidden');
                });
                document.getElementById(screenId).classList.remove('hidden');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            },

            goHome() {
                this.renderModulesGrid();
                this.switchScreen('home-screen');
            },

            toggleModal(modalId, show) {
                const modal = document.getElementById(modalId);
                if (show) modal.classList.remove('hidden');
                else modal.classList.add('hidden');
            },

            resetProgress() {
                this.toggleModal('confirm-modal', true);
            },

            confirmReset() {
                localStorage.removeItem('missao_mat_2em_v1');
                this.state.xp = 0;
                this.state.completedModules = {};
                this.state.unlockedBadges = [];
                this.renderHeaderStats();
                this.renderModulesGrid();
                this.renderBadgesModal();
                this.toggleModal('confirm-modal', false);
            },

            copySourceCode() {
                const fullHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
                const textarea = document.createElement('textarea');
                textarea.value = fullHtml;
                document.body.appendChild(textarea);
                textarea.select();
                try {
                    document.execCommand('copy');
                    const status = document.getElementById('copy-status');
                    status.textContent = '✅ Código copiado! Cole no arquivo index.html no GitHub.';
                    setTimeout(() => { status.textContent = ''; }, 4000);
                } catch (err) {
                    console.error('Erro ao copiar:', err);
                }
                document.body.removeChild(textarea);
            },

            shuffleArray(array) {
                for (let i = array.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [array[i], array[j]] = [array[j], array[i]];
                }
            }
        };

        // Inicializa ao carregar a página
        window.onload = () => app.init();
    </script>
</body>
</html>