<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agrinho 2026 | Conexão Campo-Cidade</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="scroll-progress"></div>

    <div class="app-container">
        
        <header class="hero-header">
            <div class="badge-agrinho">PROJETO AGRINHO 2026</div>
            <h1>A Nova Era da Interação<br><span class="highlight-text">Campo-Cidade</span></h1>
            <p class="hero-subtitle">Descubra como a interdependência e a tecnologia transformaram a relação entre o ecossistema rural e os centros urbanos.</p>
            <div class="stats-bar">
                <div class="stat-item"><strong>100%</strong> <span>Interdependente</span></div>
                <div class="stat-item"><strong>Agritech</strong> <span>Inovação</span></div>
                <div class="stat-item"><strong>Sustentável</strong> <span>Futuro</span></div>
            </div>
        </header>

        <main class="main-content">
            
            <section class="learning-hub">
                <div class="section-title-area">
                    <h2>📚 Masterclass Educacional</h2>
                    <p>Explore os três pilares que conectam esses dois mundos antes de aceitar o desafio final.</p>
                </div>

                <article class="pilar-card row-layout">
                    <div class="pilar-image-box">
                        <img src="https://images.unsplash.com/photo-1605000797499-95a51c5269ae?auto=format&fit=crop&q=80&w=600" alt="Colheita automatizada e fluxo de alimentos">
                    </div>
                    <div class="pilar-content">
                        <div class="pilar-tag tag-verde">Fluxo de Recursos</div>
                        <h3>1. O Motor Biológico: Alimentos e Matérias-Primas</h3>
                        <p>O campo é a base de sustentação das cidades. Bilhões de pessoas nos centros urbanos dependem diretamente do que é produzido na terra todos os dias.</p>
                        <ul class="pilar-list">
                            <li><strong>Segurança Alimentar:</strong> Grãos, hortaliças e proteínas essenciais cruzam as estradas diariamente para abastecer redes de supermercados.</li>
                            <li><strong>Abastecimento Industrial:</strong> O algodão vira a moda dos grandes centros e a celulose das florestas plantadas abastece o mercado editorial e de embalagens.</li>
                        </ul>
                    </div>
                </article>

                <article class="pilar-card row-layout reverse">
                    <div class="pilar-image-box">
                        <img src="https://images.unsplash.com/photo-1560731558-5221df75e117?auto=format&fit=crop&q=80&w=600" alt="Tecnologia e Drones no Campo">
                    </div>
                    <div class="pilar-content">
                        <div class="pilar-tag tag-azul">Tecnologia Avançada</div>
                        <h3>2. O Cérebro Urbano: Ciência e Inovação Agritech</h3>
                        <p>A cidade não apenas consome; ela desenvolve as ferramentas que tornam o campo a potência tecnológica que ele é hoje.</p>
                        <ul class="pilar-list">
                            <li><strong>Inteligência Artificial & IoT:</strong> Softwares criados em polos tecnológicos urbanos analisam dados de satélite e gerenciam a irrigação com precisão cirúrgica.</li>
                            <li><strong>Maquinário Pesado:</strong> Tratores e colheitadeiras autônomas com sensores de solo são projetados por engenheiros nas metrópoles.</li>
                        </ul>
                    </div>
                </article>

                <article class="pilar-card row-layout">
                    <div class="pilar-image-box">
                        <img src="https://images.unsplash.com/photo-1592417817098-8f3d6eb18865?auto=format&fit=crop&q=80&w=600" alt="Conectividade no Campo">
                    </div>
                    <div class="pilar-content">
                        <div class="pilar-tag tag-laranja">Sociedade 5.0</div>
                        <h3>3. Interdependência Socioeconômica</h3>
                        <p>O ciclo fecha em uma troca econômica perfeita que fixa o jovem no campo e gera riqueza para ambos os lados.</p>
                        <ul class="pilar-list">
                            <li><strong>Serviços de Elite:</strong> O produtor rural utiliza o ecossistema financeiro urbano (créditos verdes) e consultorias científicas das grandes universidades.</li>
                            <li><strong>Fim das Fronteiras Digitais:</strong> Com a chegada da internet via satélite de alta velocidade, o campo passa a ter o mesmo acesso cultural, educacional e comercial que a cidade.</li>
                        </ul>
                    </div>
                </article>
            </section>

            <div class="impact-divider">
                <span class="divider-line"></span>
                <div class="divider-badge">⚡ O DESAFIO</div>
                <span class="divider-line"></span>
            </div>

            <section class="quiz-simulator">
                
                <div id="start-screen" class="glass-card text-center">
                    <div class="quiz-icon-header">🎯</div>
                    <h2>Simulador de Conhecimento Agrinho</h2>
                    <p>Você absorveu a essência da interação campo-cidade? Prove respondendo ao nosso quiz interativo de alta performance.</p>
                    <button id="start-btn" class="glow-btn">Iniciar Arena de Perguntas</button>
                </div>

                <div id="quiz-screen" class="glass-card hidden">
                    <div class="quiz-top-bar">
                        <div class="progress-container">
                            <span class="progress-text" id="progress-indicator">Pergunta 1 de 5</span>
                            <div class="progress-bar-bg"><div id="progress-bar-fill" class="progress-bar-fill"></div></div>
                        </div>
                        <div class="live-score-badge">
                            🚀 Score: <span id="live-score">0</span>
                        </div>
                    </div>
                    <div class="question-wrapper">
                        <h3 id="question-text">Buscando pergunta no banco de dados...</h3>
                        <div id="options-box" class="quiz-options-list">
                            </div>
                    </div>
                    <button id="next-btn" class="glow-btn hidden">Próxima Etapa ➔</button>
                </div>

                <div id="result-screen" class="glass-card text-center hidden">
                    <div id="result-emoji" class="result-icon">🏆</div>
                    <h2>Análise de Performance</h2>
                    <p id="feedback-message">Calculando seu nível de conhecimento...</p>
                    <div class="final-score-display">
                        <span id="points-scored" class="big-number">0</span><span class="slash">/</span><span id="points-total" class="small-number">5</span>
                    </div>
                    <button id="restart-btn" class="glow-btn secondary-btn">Refazer Simulação</button>
                </div>
            </section>
        </main>

        <footer class="app-footer">
            <p><strong>Agrinho 2026</strong> - Conectando Saberes, Cultivando o Futuro.</p>
            <p class="sub-footer">Desenvolvido com foco em Educação Tecnológica e Sustentabilidade.</p>
        </footer>
    </div>

    <script src="script.js"></script>
</body>
</html>
/* Variáveis de Cores Premium (Cyber Agro Minimalista) */
:root {
    --bg-gradient: linear-gradient(135deg, #f4f7f5 0%, #e9eff1 100%);
    --agro-green: #004d40;
    --agro-mid: #00796b;
    --agro-neon: #00bfa5;
    --urban-dark: #1a237e;
    --accent-orange: #ff6d00;
    --text-primary: #1c2833;
    --text-secondary: #566573;
    --glass-bg: rgba(255, 255, 255, 0.85);
    --shadow-premium: 0 15px 35px rgba(0,0,0,0.06), 0 5px 15px rgba(0,0,0,0.04);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

body {
    background: var(--bg-gradient);
    color: var(--text-primary);
    overflow-x: hidden;
    padding: 0;
}

.app-container {
    max-width: 1000px;
    margin: 0 auto;
    padding: 20px;
}

/* Hero Header Extraordinário */
.hero-header {
    text-align: center;
    padding: 80px 20px;
    background: linear-gradient(135deg, #002d24 0%, #0d1b2a 100%);
    color: #ffffff;
    border-radius: 24px;
    margin-bottom: 50px;
    box-shadow: 0 20px 40px rgba(0,45,36,0.15);
    position: relative;
}

.badge-agrinho {
    display: inline-block;
    padding: 6px 16px;
    background: var(--agro-neon);
    color: #002d24;
    font-weight: 800;
    font-size: 0.8rem;
    border-radius: 30px;
    letter-spacing: 2px;
    margin-bottom: 25px;
}

.hero-header h1 {
    font-size: 3rem;
    font-weight: 900;
    line-height: 1.2;
    margin-bottom: 20px;
}

.highlight-text {
    background: linear-gradient(90deg, #00bfa5, #00e5ff);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.hero-subtitle {
    font-size: 1.2rem;
    max-width: 700px;
    margin: 0 auto 40px auto;
    opacity: 0.85;
    line-height: 1.6;
}

.stats-bar {
    display: flex;
    justify-content: center;
    gap: 40px;
    border-top: 1px solid rgba(255,255,255,0.1);
    padding-top: 30px;
}

.stat-item strong {
    display: block;
    font-size: 1.5rem;
    color: var(--agro-neon);
}

.stat-item span {
    font-size: 0.85rem;
    opacity: 0.7;
}

/* Layout das Seções e Cards de Conteúdo */
.section-title-area {
    text-align: center;
    margin-bottom: 40px;
}

.section-title-area h2 {
    font-size: 2rem;
    color: var(--agro-green);
}

.pilar-card {
    background: var(--glass-bg);
    backdrop-filter: blur(10px);
    border-radius: 20px;
    overflow: hidden;
    margin-bottom: 30px;
    box-shadow: var(--shadow-premium);
    display: flex;
    align-items: center;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    border: 1px solid rgba(255,255,255,0.5);
}

.pilar-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.1);
}

.row-layout {
    flex-direction: row;
}

.row-layout.reverse {
    flex-direction: row-reverse;
}

.pilar-image-box {
    width: 45%;
    height: 350px;
    overflow: hidden;
}

.pilar-image-box img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
}

.pilar-card:hover .pilar-image-box img {
    transform: scale(1.05);
}

.pilar-content {
    width: 55%;
    padding: 40px;
}

.pilar-tag {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 6px;
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    margin-bottom: 15px;
}

.tag-verde { background: #e0f2f1; color: #004d40; }
.tag-azul { background: #e8eaf6; color: #1a237e; }
.tag-laranja { background: #fff3e0; color: #e65100; }

.pilar-content h3 {
    font-size: 1.5rem;
    margin-bottom: 15px;
    color: #0d1b2a;
}

.pilar-content p {
    color: var(--text-secondary);
    margin-bottom: 20px;
}

.pilar-list {
    list-style: none;
}

.pilar-list li {
    margin-bottom: 12px;
    font-size: 0.95rem;
    padding-left: 20px;
    position: relative;
    color: var(--text-primary);
}

.pilar-list li::before {
    content: "✓";
    position: absolute;
    left: 0;
    color: var(--agro-neon);
    font-weight: bold;
}

/* Divisor de Impacto */
.impact-divider {
    display: flex;
    align-items: center;
    margin: 60px 0;
}

.divider-line {
    flex: 1;
    height: 1px;
    background: #cbd5e1;
}

.divider-badge {
    padding: 8px 20px;
    background: #0d1b2a;
    color: white;
    font-weight: 800;
    font-size: 0.85rem;
    border-radius: 30px;
    letter-spacing: 1px;
}

/* Gamificação / Quiz */
.glass-card {
    background: var(--glass-bg);
    border-radius: 24px;
    padding: 45px;
    box-shadow: var(--shadow-premium);
    border: 1px solid rgba(255,255,255,0.6);
    max-width: 750px;
    margin: 0 auto;
}

.text-center { text-align: center; }
.hidden { display: none !important; }

.quiz-icon-header { font-size: 3.5rem; margin-bottom: 20px; }

/* Barra de progresso interna do Quiz */
.quiz-top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 35px;
}

.progress-container { width: 70%; text-align: left; }
.progress-text { font-size: 0.85rem; font-weight: 700; color: var(--text-secondary); }
.progress-bar-bg { background: #e2e8f0; height: 6px; border-radius: 10px; margin-top: 6px; overflow: hidden; }
.progress-bar-fill { background: var(--agro-mid); height: 100%; width: 20%; transition: width 0.4s ease; }

.live-score-badge {
    background: #e0f2f1;
    color: #004d40;
    padding: 8px 16px;
    border-radius: 30px;
    font-weight: 700;
    font-size: 0.9rem;
}

.question-wrapper h3 {
    font-size: 1.4rem;
    text-align: left;
    margin-bottom: 30px;
    color: #0d1b2a;
    line-height: 1.4;
}

.quiz-options-list {
    display: flex;
    flex-direction: column;
    gap: 14px;
    margin-bottom: 35px;
}

/* Botões de Opção Premium */
.option-btn {
    background: #ffffff;
    border: 2px solid #e2e8f0;
    padding: 18px 24px;
    border-radius: 14px;
    text-align: left;
    font-size: 1rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    color: var(--text-primary);
    box-shadow: 0 2px 4px rgba(0,0,0,0.01);
}

.option-btn:hover:not([disabled]) {
    border-color: var(--agro-mid);
    background: #f0fdfa;
    transform: translateX(4px);
}

.correct-glow {
    background: #e6fffa !important;
    border-color: #34d399 !important;
    color: #065f46 !important;
    font-weight: 700;
}

.wrong-glow {
    background: #fef2f2 !important;
    border-color: #f87171 !important;
    color: #991b1b !important;
}

/* Botão de Ação Brilhante */
.glow-btn {
    background: linear-gradient(135deg, var(--agro-mid) 0%, var(--agro-green) 100%);
    color: white;
    border: none;
    padding: 16px 32px;
    font-size: 1.1rem;
    font-weight: 700;
    border-radius: 12px;
    cursor: pointer;
    width: 100%;
    transition: all 0.2s;
    box-shadow: 0 4px 14px rgba(0,77,64,0.2);
}

.glow-btn:hover {
    transfo// Base Avançada de Dados do Quiz
const questionsDatabase = [
    {
        question: "Considerando a interação de recursos em 2026, de onde provém a maior parte da matéria-prima (como celulose e fibras orgânicas) usada nas grandes indústrias urbanas?",
        options: [
            "De polos de reciclagem sintética localizados nas capitais",
            "Do cultivo e manejo sustentável no espaço rural (campo)",
            "De importações exclusivas de insumos químicos laboratoriais",
            "As indústrias modernas já aboliram o uso de matéria-prima natural"
        ],
        answer: 1
    },
    {
        question: "Como a ciência aplicada produzida nos grandes centros universitários urbanos impacta positivamente a vida de quem trabalha no campo?",
        options: [
            "Através do desenvolvimento de maquinários com IA, previsões meteorológicas precisas e sementes melhoradas",
            "Forçando os produtores rurais a migrarem para as cidades em busca de novos empregos",
            "Substituindo a agricultura tradicional por plantações 100% artificiais em prédios urbanos",
            "A ciência urbana foca apenas nos problemas das indústrias metropolitanas"
        ],
        answer: 0
    },
    {
        question: "O conceito socioeconômico de 'Interdependência' entre o espaço agrário e o urbano preconiza que:",
        options: [
            "O campo tornou-se autossuficiente e rompeu relações comerciais com a cidade",
            "A cidade exerce controle e dominância absoluta sobre a economia do interior",
            "Ambos os espaços operam de forma integrada, onde a evolução de um acelera o progresso do outro",
            "O campo e a cidade competem para decidir qual setor arrecada mais impostos"
        ],
        answer: 2
    },
    {
        question: "Qual das seguintes infraestruturas digitais representa a consolidação da tecnologia urbana fixando as novas gerações no meio rural em 2026?",
        options: [
            "A criação de shoppings centers nas estradas vicinais",
            "A implementação de internet via satélite de alta velocidade e aplicativos de gestão em nuvem",
            "A expansão de rodovias de concreto exclusivas para carros elétricos urbanos",
            "A eliminação do uso de eletricidade nas fazendas para reduzir custos"
        ],
        answer: 1
    },
    {
        question: "Se o fluxo logístico campo-cidade fosse interrompido por desastres logísticos, qual seria o reflexo imediato nos centros urbanos?",
        options: [
            "Nenhum, pois as metrópoles já sintetizam seus alimentos em larga escala",
            "Aumento imediato de poluição nas avenidas urbanas",
            "Desabastecimento severo de alimentos de feira, alta de preços inflacionária e paralisação das indústrias têxteis",
            "Migração em massa da população urbana para as praias fluviais"
        ],
        answer: 2
    }
];

// Elementos de Controle do DOM
const startScreen = document.getElementById('start-screen');
const quizScreen = document.getElementById('quiz-screen');
const resultScreen = document.getElementById('result-screen');
const startBtn = document.getElementById('start-btn');
const nextBtn = document.getElementById('next-btn');
const restartBtn = document.getElementById('restart-btn');

const questionText = document.getElementById('question-text');
const optionsBox = document.getElementById('options-box');
const progressIndicator = document.getElementById('progress-indicator');
const progressBarFill = document.getElementById('progress-bar-fill');
const liveScoreDisplay = document.getElementById('live-score');

const pointsScored = document.getElementById('points-scored');
const pointsTotal = document.getElementById('points-total');
const feedbackMessage = document.getElementById('feedback-message');
const resultEmoji = document.getElementById('result-emoji');

let currentIdx = 0;
let userScore = 0;

// Listeners
startBtn.addEventListener('click', runQuizEngine);
nextBtn.addEventListener('click', moveToNextQuestion);
restartBtn.addEventListener('click', runQuizEngine);

function runQuizEngine() {
    currentIdx = 0;
    userScore = 0;
    startScreen.classList.add('hidden');
    resultScreen.classList.add('hidden');
    quizScreen.classList.remove('hidden');
    loadQuestionCard();
}

function loadQuestionCard() {
    clearQuestionContext();
    const currentQuestionObj = questionsDatabase[currentIdx];
    
    // Atualização Teórica
    questionText.innerText = currentQuestionObj.question;
    progressIndicator.innerText = `Pergunta ${currentIdx + 1} de ${questionsDatabase.length}`;
    liveScoreDisplay.innerText = userScore;
    
    // Barra de Progresso Animada
    const percentage = ((currentIdx + 1) / questionsDatabase.length) * 100;
    progressBarFill.style.width = `${percentage}%`;

    // Renderização das Opções Premium
    currentQuestionObj.options.forEach((text, i) => {
        const btn = document.createElement('button');
        btn.innerText = text;
        btn.classList.add('option-btn');
        btn.addEventListener('click', () => checkUserSelection(i, btn));
        optionsBox.appendChild(btn);
    });
}

function clearQuestionContext() {
    nextBtn.classList.add('hidden');
    while(o// Base Avançada de Dados do Quiz
const questionsDatabase = [
    {
        question: "Considerando a interação de recursos em 2026, de onde provém a maior parte da matéria-prima (como celulose e fibras orgânicas) usada nas grandes indústrias urbanas?",
        options: [
            "De polos de reciclagem sintética localizados nas capitais",
            "Do cultivo e manejo sustentável no espaço rural (campo)",
            "De importações exclusivas de insumos químicos laboratoriais",
            "As indústrias modernas já aboliram o uso de matéria-prima natural"
        ],
        answer: 1
    },
    {
        question: "Como a ciência aplicada produzida nos grandes centros universitários urbanos impacta positivamente a vida de quem trabalha no campo?",
        options: [
            "Através do desenvolvimento de maquinários com IA, previsões meteorológicas precisas e sementes melhoradas",
            "Forçando os produtores rurais a migrarem para as cidades em busca de novos empregos",
            "Substituindo a agricultura tradicional por plantações 100% artificiais em prédios urbanos",
            "A ciência urbana foca apenas nos problemas das indústrias metropolitanas"
        ],
        answer: 0
    },
    {
        question: "O conceito socioeconômico de 'Interdependência' entre o espaço agrário e o urbano preconiza que:",
        options: [
            "O campo tornou-se autossuficiente e rompeu relações comerciais com a cidade",
            "A cidade exerce controle e dominância absoluta sobre a economia do interior",
            "Ambos os espaços operam de forma integrada, onde a evolução de um acelera o progresso do outro",
            "O campo e a cidade competem para decidir qual setor arrecada mais impostos"
        ],
        answer: 2
    },
    {
        question: "Qual das seguintes infraestruturas digitais representa a consolidação da tecnologia urbana fixando as novas gerações no meio rural em 2026?",
        options: [
            "A criação de shoppings centers nas estradas vicinais",
            "A implementação de internet via satélite de alta velocidade e aplicativos de gestão em nuvem",
            "A expansão de rodovias de concreto exclusivas para carros elétricos urbanos",
            "A eliminação do uso de eletricidade nas fazendas para reduzir custos"
        ],
        answer: 1
    },
    {
        question: "Se o fluxo logístico campo-cidade fosse interrompido por desastres logísticos, qual seria o reflexo imediato nos centros urbanos?",
        options: [
            "Nenhum, pois as metrópoles já sintetizam seus alimentos em larga escala",
            "Aumento imediato de poluição nas avenidas urbanas",
            "Desabastecimento severo de alimentos de feira, alta de preços inflacionária e paralisação das indústrias têxteis",
            "Migração em massa da população urbana para as praias fluviais"
        ],
        answer: 2
    }
];

// Elementos de Controle do DOM
const startScreen = document.getElementById('start-screen');
const quizScreen = document.getElementById('quiz-screen');
const resultScreen = document.getElementById('result-screen');
const startBtn = document.getElementById('start-btn');
const nextBtn = document.getElementById('next-btn');
const restartBtn = document.getElementById('restart-btn');

const questionText = document.getElementById('question-text');
const optionsBox = document.getElementById('options-box');
const progressIndicator = document.getElementById('progress-indicator');
const progressBarFill = document.getElementById('progress-bar-fill');
const liveScoreDisplay = document.getElementById('live-score');

const pointsScored = document.getElementById('points-scored');
const pointsTotal = document.getElementById('points-total');
const feedbackMessage = document.getElementById('feedback-message');
const resultEmoji = document.getElementById('result-emoji');

let currentIdx = 0;
let userScore = 0;

// Listeners
startBtn.addEventListener('click', runQuizEngine);
nextBtn.addEventListener('click', moveToNextQuestion);
restartBtn.addEventListener('click', runQuizEngine);

function runQuizEngine() {
    currentIdx = 0;
    userScore = 0;
    startScreen.classList.add('hidden');
    resultScreen.classList.add('hidden');
    quizScreen.classList.remove('hidden');
    loadQuestionCard();
}

function loadQuestionCard() {
    clearQuestionContext();
    const currentQuestionObj = questionsDatabase[currentIdx];
    
    // Atualização Teórica
    questionText.innerText = currentQuestionObj.question;
    progressIndicator.innerText = `Pergunta ${currentIdx + 1} de ${questionsDatabase.length}`;
    liveScoreDisplay.innerText = userScore;
    
    // Barra de Progresso Animada
    const percentage = ((currentIdx + 1) / questionsDatabase.length) * 100;
    progressBarFill.style.width = `${percentage}%`;

    // Renderização das Opções Premium
    currentQuestionObj.options.forEach((text, i) => {
        const btn = document.createElement('button');
        btn.innerText = text;
        btn.classList.add('option-btn');
        btn.addEventListener('click', () => checkUserSelection(i, btn));
        optionsBox.appendChild(btn);
    });
}

function clearQuestionContext() {
    nextBtn.classList.add('hidden');
    while(optionsBox.firstChild) {
        optionsBox.removeChild(optionsBox.firstChild);
    }
}

function checkUserSelection(selectedIdx, elementRef) {
    const activeQuestion = questionsDatabase[currentIdx];
    const allButtons = optionsBox.querySelectorAll('.option-btn');

    // Desativa múltiplos cliques indesejados
    allButtons.forEach(b => b.disabled = true);

    if (selectedIdx === activeQuestion.answer) {
        elementRef.classList.add('correct-glow');
        userScore++;
        liveScoreDisplay.innerText = userScore;
    } else {
        elementRef.classList.add('wrong-glow');
        // Revela a resposta correta de forma inteligente
        allButtons[activeQuestion.answer].classList.add('correct-glow');
    }

    nextBtn.classList.remove('hidden');
}

function moveToNextQuestion() {
    currentIdx++;
    if (currentIdx < questionsDatabase.length) {
        loadQuestionCard();
    } else {
        triggerMetricsSummary();
    }
}

function triggerMetricsSummary() {
    quizScreen.classList.add('hidden');
    resultScreen.classList.remove('hidden');
    
    pointsScored.innerText = userScore;
    pointsTotal.innerText = questionsDatabase.length;

    // Lógica Avançada de Feedback Emocional
    if (userScore === questionsDatabase.length) {
        resultEmoji.innerText = "🏆";
        feedbackMessage.innerText = "Sensacional! Você possui visão holística e estratégica digna de um líder Agrinho 2026. Você compreende perfeitamente a interdependência!";
    } else if (userScore >= 3) {
        resultEmoji.innerText = "🥈";
        feedbackMessage.innerText = "Excelente desempenho! Você captou perfeitamente os fluxos logísticos e tecnológicos de apoio mútuo.";
    } else {
        resultEmoji.innerText = "📚";
        feedbackMessage.innerText = "Bons projetos exigem revisão. Leia as lições estruturadas na parte superior do Dashboard e tente novamente para gabaritar!";
    }
}ptionsBox.firstChild) {
        optionsBox.removeChild(optionsBox.firstChild);
    }
}

function checkUserSelection(selectedIdx, elementRef) {
    const activeQuestion = questionsDatabase[currentIdx];
    const allButtons = optionsBox.querySelectorAll('.option-btn');

    // Desativa múltiplos cliques indesejados
    allButtons.forEach(b => b.disabled = true);

    if (selectedIdx === activeQuestion.answer) {
        elementRef.classList.add('correct-glow');
        userScore++;
        liveScoreDisplay.innerText = userScore;
    } else {
        elementRef.classList.add('wrong-glow');
        // Revela a resposta correta de forma inteligente
        allButtons[activeQuestion.answer].classList.add('correct-glow');
    }

    nextBtn.classList.remove('hidden');
}

function moveToNextQuestion() {
    currentIdx++;
    if (currentIdx < questionsDatabase.length) {
        loadQuestionCard();
    } else {
        triggerMetricsSummary();
    }
}

function triggerMetricsSummary() {
    quizScreen.classList.add('hidden');
    resultScreen.classList.remove('hidden');
    
    pointsScored.innerText = userScore;
    pointsTotal.innerText = questionsDatabase.length;

    // Lógica Avançada de Feedback Emocional
    if (userScore === questionsDatabase.length) {
        resultEmoji.innerText = "🏆";
        feedbackMessage.innerText = "Sensacional! Você possui visão holística e estratégica digna de um líder Agrinho 2026. Você compreende perfeitamente a interdependência!";
    } else if (userScore >= 3) {
        resultEmoji.innerText = "🥈";
        feedbackMessage.innerText = "Excelente desempenho! Você captou perfeitamente os fluxos logísticos e tecnológicos de apoio mútuo.";
    } else {
        resultEmoji.innerText = "📚";
        feedbackMessage.innerText = "Bons projetos exigem revisão. Leia as lições estruturadas na parte superior do Dashboard e tente novamente para gabaritar!";
    }
}rm: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0,77,64,0.3);
    background: linear-gradient(135deg, var(--agro-green) 0%, #002d24 100%);
}

.secondary-btn {
    background: #475569;
}
.secondary-btn:hover {
    background: #334155;
    box-shadow: 0 6px 20px rgba(51,65,85,0.3);
}

/* Score Final */
.final-score-display {
    margin: 30px 0;
}
.big-number { font-size: 5rem; font-weight: 900; color: var(--agro-green); }
.slash { font-size: 3rem; color: #cbd5e1; margin: 0 10px; }
.small-number { font-size: 2.5rem; font-weight: 700; color: var(--text-secondary); }

.result-icon { font-size: 4.5rem; margin-bottom: 15px; }

/* Rodapé */
.app-footer {
    text-align: center;
    margin-top: 80px;
    padding: 30px 0;
    border-top: 1px solid #cbd5e1;
    color: var(--text-secondary);
}
.sub-footer { font-size: 0.85rem; margin-top: 6px; opacity: 0.8; }

/* Responsividade Responsável */
@media (max-width: 850px) {
    .row-layout, .row-layout.reverse { flex-direction: column; }
    .pilar-image-box, .pilar-content { width: 100%; }
    .pilar-image-box { height: 220px; }
    .hero-header h1 { font-size: 2.2rem; }
    .stats-bar { gap: 15px; }
}
// Base Avançada de Dados do Quiz
const questionsDatabase = [
    {
        question: "Considerando a interação de recursos em 2026, de onde provém a maior parte da matéria-prima (como celulose e fibras orgânicas) usada nas grandes indústrias urbanas?",
        options: [
            "De polos de reciclagem sintética localizados nas capitais",
            "Do cultivo e manejo sustentável no espaço rural (campo)",
            "De importações exclusivas de insumos químicos laboratoriais",
            "As indústrias modernas já aboliram o uso de matéria-prima natural"
        ],
        answer: 1
    },
    {
        question: "Como a ciência aplicada produzida nos grandes centros universitários urbanos impacta positivamente a vida de quem trabalha no campo?",
        options: [
            "Através do desenvolvimento de maquinários com IA, previsões meteorológicas precisas e sementes melhoradas",
            "Forçando os produtores rurais a migrarem para as cidades em busca de novos empregos",
            "Substituindo a agricultura tradicional por plantações 100% artificiais em prédios urbanos",
            "A ciência urbana foca apenas nos problemas das indústrias metropolitanas"
        ],
        answer: 0
    },
    {
        question: "O conceito socioeconômico de 'Interdependência' entre o espaço agrário e o urbano preconiza que:",
        options: [
            "O campo tornou-se autossuficiente e rompeu relações comerciais com a cidade",
            "A cidade exerce controle e dominância absoluta sobre a economia do interior",
            "Ambos os espaços operam de forma integrada, onde a evolução de um acelera o progresso do outro",
            "O campo e a cidade competem para decidir qual setor arrecada mais impostos"
        ],
        answer: 2
    },
    {
        question: "Qual das seguintes infraestruturas digitais representa a consolidação da tecnologia urbana fixando as novas gerações no meio rural em 2026?",
        options: [
            "A criação de shoppings centers nas estradas vicinais",
            "A implementação de internet via satélite de alta velocidade e aplicativos de gestão em nuvem",
            "A expansão de rodovias de concreto exclusivas para carros elétricos urbanos",
            "A eliminação do uso de eletricidade nas fazendas para reduzir custos"
        ],
        answer: 1
    },
    {
        question: "Se o fluxo logístico campo-cidade fosse interrompido por desastres logísticos, qual seria o reflexo imediato nos centros urbanos?",
        options: [
            "Nenhum, pois as metrópoles já sintetizam seus alimentos em larga escala",
            "Aumento imediato de poluição nas avenidas urbanas",
            "Desabastecimento severo de alimentos de feira, alta de preços inflacionária e paralisação das indústrias têxteis",
            "Migração em massa da população urbana para as praias fluviais"
        ],
        answer: 2
    }
];

// Elementos de Controle do DOM
const startScreen = document.getElementById('start-screen');
const quizScreen = document.getElementById('quiz-screen');
const resultScreen = document.getElementById('result-screen');
const startBtn = document.getElementById('start-btn');
const nextBtn = document.getElementById('next-btn');
const restartBtn = document.getElementById('restart-btn');

const questionText = document.getElementById('question-text');
const optionsBox = document.getElementById('options-box');
const progressIndicator = document.getElementById('progress-indicator');
const progressBarFill = document.getElementById('progress-bar-fill');
const liveScoreDisplay = document.getElementById('live-score');

const pointsScored = document.getElementById('points-scored');
const pointsTotal = document.getElementById('points-total');
const feedbackMessage = document.getElementById('feedback-message');
const resultEmoji = document.getElementById('result-emoji');

let currentIdx = 0;
let userScore = 0;

// Listeners
startBtn.addEventListener('click', runQuizEngine);
nextBtn.addEventListener('click', moveToNextQuestion);
restartBtn.addEventListener('click', runQuizEngine);

function runQuizEngine() {
    currentIdx = 0;
    userScore = 0;
    startScreen.classList.add('hidden');
    resultScreen.classList.add('hidden');
    quizScreen.classList.remove('hidden');
    loadQuestionCard();
}

function loadQuestionCard() {
    clearQuestionContext();
    const currentQuestionObj = questionsDatabase[currentIdx];
    
    // Atualização Teórica
    questionText.innerText = currentQuestionObj.question;
    progressIndicator.innerText = `Pergunta ${currentIdx + 1} de ${questionsDatabase.length}`;
    liveScoreDisplay.innerText = userScore;
    
    // Barra de Progresso Animada
    const percentage = ((currentIdx + 1) / questionsDatabase.length) * 100;
    progressBarFill.style.width = `${percentage}%`;

    // Renderização das Opções Premium
    currentQuestionObj.options.forEach((text, i) => {
        const btn = document.createElement('button');
        btn.innerText = text;
        btn.classList.add('option-btn');
        btn.addEventListener('click', () => checkUserSelection(i, btn));
        optionsBox.appendChild(btn);
    });
}

function clearQuestionContext() {
    nextBtn.classList.add('hidden');
    while(optionsBox.firstChild) {
        optionsBox.removeChild(optionsBox.firstChild);
    }
}

function checkUserSelection(selectedIdx, elementRef) {
    const activeQuestion = questionsDatabase[currentIdx];
    const allButtons = optionsBox.querySelectorAll('.option-btn');

    // Desativa múltiplos cliques indesejados
    allButtons.forEach(b => b.disabled = true);

    if (selectedIdx === activeQuestion.answer) {
        elementRef.classList.add('correct-glow');
        userScore++;
        liveScoreDisplay.innerText = userScore;
    } else {
        elementRef.classList.add('wrong-glow');
        // Revela a resposta correta de forma inteligente
        allButtons[activeQuestion.answer].classList.add('correct-glow');
    }

    nextBtn.classList.remove('hidden');// Base Avançada de Dados do Quiz
const questionsDatabase = [
    {
        question: "Considerando a interação de recursos em 2026, de onde provém a maior parte da matéria-prima (como celulose e fibras orgânicas) usada nas grandes indústrias urbanas?",
        options: [
            "De polos de reciclagem sintética localizados nas capitais",
            "Do cultivo e manejo sustentável no espaço rural (campo)",
            "De importações exclusivas de insumos químicos laboratoriais",
            "As indústrias modernas já aboliram o uso de matéria-prima natural"
        ],
        answer: 1
    },
    {
        question: "Como a ciência aplicada produzida nos grandes centros universitários urbanos impacta positivamente a vida de quem trabalha no campo?",
        options: [
            "Através do desenvolvimento de maquinários com IA, previsões meteorológicas precisas e sementes melhoradas",
            "Forçando os produtores rurais a migrarem para as cidades em busca de novos empregos",
            "Substituindo a agricultura tradicional por plantações 100% artificiais em prédios urbanos",
            "A ciência urbana foca apenas nos problemas das indústrias metropolitanas"
        ],
        answer: 0
    },
    {
        question: "O conceito socioeconômico de 'Interdependência' entre o espaço agrário e o urbano preconiza que:",
        options: [
            "O campo tornou-se autossuficiente e rompeu relações comerciais com a cidade",
            "A cidade exerce controle e dominância absoluta sobre a economia do interior",
            "Ambos os espaços operam de forma integrada, onde a evolução de um acelera o progresso do outro",
            "O campo e a cidade competem para decidir qual setor arrecada mais impostos"
        ],
        answer: 2
    },
    {
        question: "Qual das seguintes infraestruturas digitais representa a consolidação da tecnologia urbana fixando as novas gerações no meio rural em 2026?",
        options: [
            "A criação de shoppings centers nas estradas vicinais",
            "A implementação de internet via satélite de alta velocidade e aplicativos de gestão em nuvem",
            "A expansão de rodovias de concreto exclusivas para carros elétricos urbanos",
            "A eliminação do uso de eletricidade nas fazendas para reduzir custos"
        ],
        answer: 1
    },
    {
        question: "Se o fluxo logístico campo-cidade fosse interrompido por desastres logísticos, qual seria o reflexo imediato nos centros urbanos?",
        options: [
            "Nenhum, pois as metrópoles já sintetizam seus alimentos em larga escala",
            "Aumento imediato de poluição nas avenidas urbanas",
            "Desabastecimento severo de alimentos de feira, alta de preços inflacionária e paralisação das indústrias têxteis",
            "Migração em massa da população urbana para as praias fluviais"
        ],
        answer: 2
    }
];

// Elementos de Controle do DOM
const startScreen = document.getElementById('start-screen');
const quizScreen = document.getElementById('quiz-screen');
const resultScreen = document.getElementById('result-screen');
const startBtn = document.getElementById('start-btn');
const nextBtn = document.getElementById('next-btn');
const restartBtn = document.getElementById('restart-btn');

const questionText = document.getElementById('question-text');
const optionsBox = document.getElementById('options-box');
const progressIndicator = document.getElementById('progress-indicator');
const progressBarFill = document.getElementById('progress-bar-fill');
const liveScoreDisplay = document.getElementById('live-score');

const pointsScored = document.getElementById('points-scored');
const pointsTotal = document.getElementById('points-total');
const feedbackMessage = document.getElementById('feedback-message');
const resultEmoji = document.getElementById('result-emoji');

let currentIdx = 0;
let userScore = 0;

// Listeners
startBtn.addEventListener('click', runQuizEngine);
nextBtn.addEventListener('click', moveToNextQuestion);
restartBtn.addEventListener('click', runQuizEngine);

function runQuizEngine() {
    currentIdx = 0;
    userScore = 0;
    startScreen.classList.add('hidden');
    resultScreen.classList.add('hidden');
    quizScreen.classList.remove('hidden');
    loadQuestionCard();
}

function loadQuestionCard() {
    clearQuestionContext();
    const currentQuestionObj = questionsDatabase[currentIdx];
    
    // Atualização Teórica
    questionText.innerText = currentQuestionObj.question;
    progressIndicator.innerText = `Pergunta ${currentIdx + 1} de ${questionsDatabase.length}`;
    liveScoreDisplay.innerText = userScore;
    
    // Barra de Progresso Animada
    const percentage = ((currentIdx + 1) / questionsDatabase.length) * 100;
    progressBarFill.style.width = `${percentage}%`;

    // Renderização das Opções Premium
    currentQuestionObj.options.forEach((text, i) => {
        const btn = document.createElement('button');
        btn.innerText = text;
        btn.classList.add('option-btn');
        btn.addEventListener('click', () => checkUserSelection(i, btn));
        optionsBox.appendChild(btn);
    });
}

function clearQuestionContext() {
    nextBtn.classList.add('hidden');
    while(optionsBox.firstChild) {
        optionsBox.removeChild(optionsBox.firstChild);
    }
}

function checkUserSelection(selectedIdx, elementRef) {
    const activeQuestion = questionsDatabase[currentIdx];
    const allButtons = optionsBox.querySelectorAll('.option-btn');

    // Desativa múltiplos cliques indesejados
    allButtons.forEach(b => b.disabled = true);

    if (selectedIdx === activeQuestion// Base Avançada de Dados do Quiz
const questionsDatabase = [
    {
        question: "Considerando a interação de recursos em 2026, de onde provém a maior parte da matéria-prima (como celulose e fibras orgânicas) usada nas grandes indústrias urbanas?",
        options: [
            "De polos de reciclagem sintética localizados nas capitais",
            "Do cultivo e manejo sustentável no espaço rural (campo)",
            "De importações exclusivas de insumos químicos laboratoriais",
            "As indústrias modernas já aboliram o uso de matéria-prima natural"
        ],
        answer: 1
    },
    {
        question: "Como a ciência aplicada produzida nos grandes centros universitários urbanos impacta positivamente a vida de quem trabalha no campo?",
        options: [
            "Através do desenvolvimento de maquinários com IA, previsões meteorológicas precisas e sementes melhoradas",
            "Forçando os produtores rurais a migrarem para as cidades em busca de novos empregos",
            "Substituindo a agricultura tradicional por plantações 100% artificiais em prédios urbanos",
            "A ciência urbana foca apenas nos problemas das indústrias metropolitanas"
        ],
        answer: 0
    },
    {
        question: "O conceito socioeconômico de 'Interdependência' entre o espaço agrário e o urbano preconiza que:",
        options: [
            "O campo tornou-se autossuficiente e rompeu relações comerciais com a cidade",
            "A cidade exerce controle e dominância absoluta sobre a economia do interior",
            "Ambos os espaços operam de forma integrada, onde a evolução de um acelera o progresso do outro",
            "O campo e a cidade competem para decidir qual setor arrecada mais impostos"
        ],
        answer: 2
    },
    {
        question: "Qual das seguintes infraestruturas digitais representa a consolidação da tecnologia urbana fixando as novas gerações no meio rural em 2026?",
        options: [
            "A criação de shoppings centers nas estradas vicinais",
            "A implementação de internet via satélite de alta velocidade e aplicativos de gestão em nuvem",
            "A expansão de rodovias de concreto exclusivas para carros elétricos urbanos",
            "A eliminação do uso de eletricidade nas fazendas para reduzir custos"
        ],
        answer: 1
    },
    {
        question: "Se o fluxo logístico campo-cidade fosse interrompido por desastres logísticos, qual seria o reflexo imediato nos centros urbanos?",
        options: [
            "Nenhum, pois as metrópoles já sintetizam seus alimentos em larga escala",
            "Aumento imediato de poluição nas avenidas urbanas",
            "Desabastecimento severo de alimentos de feira, alta de preços inflacionária e paralisação das indústrias têxteis",
            "Migração em massa da população urbana para as praias fluviais"
        ],
        answer: 2
    }
];

// Elementos de Controle do DOM
const startScreen = document.getElementById('start-screen');
const quizScreen = document.getElementById('quiz-screen');
const resultScreen = document.getElementById('result-screen');
const startBtn = document.getElementById('start-btn');
const nextBtn = document.getElementById('next-btn');
const restartBtn = document.getElementById('restart-btn');

const questionText = document.getElementById('question-text');
const optionsBox = document.getElementById('options-box');
const progressIndicator = document.getElementById('progress-indicator');
const progressBarFill = document.getElementById('progress-bar-fill');
const liveScoreDisplay = document.getElementById('live-score');

const pointsScored = document.getElementById('points-scored');
const pointsTotal = document.getElementById('points-total');
const feedbackMessage = document.getElementById('feedback-message');
const resultEmoji = document.getElementById('result-emoji');

let currentIdx = 0;
let userScore = 0;

// Listeners
startBtn.addEventListener('click', runQuizEngine);
nextBtn.addEventListener('click', moveToNextQuestion);
restartBtn.addEventListener('click', runQuizEngine);

function runQuizEngine() {
    currentIdx = 0;
    userScore = 0;
    startScreen.classList.add('hidden');
    resultScreen.classList.add('hidden');
    quizScreen.classList.remove('hidden');
    loadQuestionCard();
}

function loadQuestionCard() {
    clearQuestionContext();
    const currentQuestionObj = questionsDatabase[currentIdx];
    
    // Atualização Teórica
    questionText.innerText = currentQuestionObj.question;
    progressIndicator.innerText = `Pergunta ${currentIdx + 1} de ${questionsDatabase.length}`;
    liveScoreDisplay.innerText = userScore;
    
    // Barra de Progresso Animada
    const percentage = ((currentIdx + 1) / questionsDatabase.length) * 100;
    progressBarFill.style.width = `${percentage}%`;

    // Renderização das Opções Premium
    currentQuestionObj.options.forEach((text, i) => {
        const btn = document.createElement('button');
        btn.innerText = text;
        btn.classList.add('option-btn');
        btn.addEventListener('click', () => checkUserSelection(i, btn));
        optionsBox.appendChild(btn);
    });
}

function clearQuestionContext() {
    nextBtn.classList.add('hidden');
    while(optionsBox.firstChild) {
        optionsBox.removeChild(optionsBox.firstChild);
    }
}

function checkUserSelection(selectedIdx, elementRef) {
    const activeQuestion = questionsDatabase[currentIdx];
    const allButtons = optionsBox.querySelectorAll('.option-btn');

    // Desativa múltiplos cliques indesejados
    allButtons.forEach(b => b.disabled = true);

    if (selectedIdx === activeQuestion.answer) {
        elementRef.classList.add('correct-glow');
        userScore++;
        liveScoreDisplay.innerText = userScore;
    } else {
        elementRef.classList.add('wrong-glow');
        // Revela a resposta correta de forma inteligente
        allButtons[activeQuestion.answer].classList.add('correct-glow');
    }

    nextBtn.classList.remove('hidden');
}

function moveToNextQuestion() {
    currentIdx++;
    if (currentIdx < questionsDatabase.length) {
        loadQuestionCard();
    } else {
        triggerMetricsSummary();
    }
}

function triggerMetricsSummary() {
    quizScreen.classList.add('hidden');
    resultScreen.classList.remove('hidden');
    
    pointsScored.innerText = userScore;
    pointsTotal.innerText = questionsDatabase.length;

    // Lógica Avançada de Feedback Emocional
    if (userScore === questionsDatabase.length) {
        resultEmoji.innerText = "🏆";
        feedbackMessage.innerText = "Sensacional! Você possui visão holística e estratégica digna de um líder Agrinho 2026. Você compreende perfeitamente a interdependência!";
    } else if (userScore >= 3) {
        resultEmoji.innerText = "🥈";
        feedbackMessage.innerText = "Excelente desempenho! Você captou perfeitamente os fluxos logísticos e tecnológicos de apoio mútuo.";
    } else {
        resultEmoji.innerText = "📚";
        feedbackMessage.innerText = "Bons projetos exigem revisão. Leia as lições estruturadas na parte superior do Dashboard e tente novamente para gabaritar!";
    }
}.answer) {
        elementRef.classList.add('correct-glow');
        userScore++;
        liveScoreDisplay.innerText = userScore;
    } else {
        elementRef.classList.add('wrong-glow');
        // Revela a resposta correta de forma inteligente
        allButtons[activeQuestion.answer].classList.add('correct-glow');
    }

    nextBtn.classList.remove('hidden');
}

function moveToNextQuestion() {
    currentIdx++;
    if (currentIdx < questionsDatabase.length) {
        loadQuestionCard();
    } else {
        triggerMetricsSummary();
    }
}

function triggerMetricsSummary() {
    quizScreen.classList.add('hidden');
    resultScreen.classList.remove('hidden');
    
    pointsScored.innerText = userScore;
    pointsTotal.innerText = questionsDatabase.length;

    // Lógica Avançada de Feedback Emocional
    if (userScore === questionsDatabase.length) {
        resultEmoji.innerText = "🏆";
        feedbackMessage.innerText = "Sensacional! Você possui visão holística e estratégica digna de um líder Agrinho 2026. Você compreende perfeitamente a interdependência!";
    } else if (userScore >= 3) {
        resultEmoji.innerText = "🥈";
        feedbackMessage.innerText = "Excelente desempenho! Você captou perfeitamente os fluxos logísticos e tecnológicos de apoio mútuo.";
    } else {
        resultEmoji.innerText = "📚";
        feedbackMessage.innerText = "Bons projetos exigem revisão. Leia as lições estruturadas na parte superior do Dashboard e tente novamente para gabaritar!";
    }
}
}

function moveToNextQuestion() {
    currentIdx++;
    if (currentIdx < questionsDatabase.length) {
        loadQuestionCard();
    } else {
        triggerMetricsSummary();
    }
}

function triggerMetricsSummary() {
    quizScreen.classList.add('hidden');
    resultScreen.classList.remove('hidden');
    
    pointsScored.innerText = userScore;
    pointsTotal.innerText = questionsDatabase.length;

    // Lógica Avançada de Feedback Emocional
    if (userScore === questionsDatabase.length) {
        resultEmoji.innerText = "🏆";
        feedbackMessage.innerText = "Sensacional! Você possui visão holística e estratégica digna de um líder Agrinho 2026. Você compreende perfeitamente a interdependência!";
    } else if (userScore >= 3) {
        resultEmoji.innerText = "🥈";
        feedbackMessage.innerText = "Excelente desempenho! Você captou perfeitamente os fluxos logísticos e tecnológicos de apoio mútuo.";
    } else {
        resultEmoji.innerText = "📚";
        feedbackMessage.innerText = "Bons projetos exigem revisão. Leia as lições estruturadas na parte superior do Dashboard e tente novamente para gabaritar!";
    }
}
