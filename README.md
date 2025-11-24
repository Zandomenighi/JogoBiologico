<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quem Quer Ser um Milionário - Relações Ecológicas</title>
    <style>
        body { 
            font-family: Arial, sans-serif; 
            background-color: #f0f0f0; 
            text-align: center; 
            padding: 10px; 
            margin: 0; 
        }
        #game { 
            max-width: 100%; 
            margin: auto; 
            background: white; 
            padding: 15px; 
            border-radius: 10px; 
            box-shadow: 0 0 10px rgba(0,0,0,0.1); 
        }
        button { 
            margin: 5px; 
            padding: 15px 20px; 
            background: #4CAF50; 
            color: white; 
            border: none; 
            cursor: pointer; 
            font-size: 16px; 
            width: auto; 
            min-width: 80px; 
        }
        button:hover { background: #45a049; }
        .hidden { display: none; }
        #options { 
            display: flex; 
            flex-direction: row; 
            flex-wrap: wrap; 
            justify-content: center; 
            margin: 20px 0; 
        }
        #lifelines { 
            margin-bottom: 20px; 
            display: flex; 
            flex-wrap: wrap; 
            justify-content: center; 
        }
        #question { font-size: 18px; margin: 20px 0; }
    </style>
</head>
<body>
    <div id="game">
        <h1>Quem Quer Ser um Milionário - Relações Ecológicas</h1>
        <p id="prize">Prêmio Atual: R$ 0</p>
        <div id="lifelines">
            Lifelines: 
            <button id="btn50" onclick="useLifeline('50/50')">50/50</button>
            <button id="btnPublico" onclick="useLifeline('Publico')">Público</button>
            <button id="btnAmigo" onclick="useLifeline('Amigo')">Amigo</button>
        </div>
        <div id="questionDiv">
            <p id="question"></p>
            <div id="options">
                <button class="option" onclick="answer('A')">A</button>
                <button class="option" onclick="answer('B')">B</button>
                <button class="option" onclick="answer('C')">C</button>
                <button class="option" onclick="answer('D')">D</button>
            </div>
        </div>
        <div id="result" class="hidden"></div>
        <button id="startBtn" onclick="startGame()">Iniciar Jogo</button>
    </div>


    <script>
        const perguntas = [
            { pergunta: "Qual é o nome da relação ecológica em que dois organismos se beneficiam mutuamente?", opcoes: ["A) Parasitismo", "B) Mutualismo", "C) Competição", "D) Predação"], resposta: "B", premio: 1000 },
            { pergunta: "Em uma relação de comensalismo, um organismo se beneficia e o outro...", opcoes: ["A) Também se beneficia", "B) É prejudicado", "C) Não é afetado", "D) Morre"], resposta: "C", premio: 2000 },
            { pergunta: "O que é predação?", opcoes: ["A) Dois animais vivendo juntos", "B) Um animal caçando outro para se alimentar", "C) Plantas competindo por luz", "D) Bactérias ajudando plantas"], resposta: "B", premio: 5000 },
            { pergunta: "Qual relação ecológica ocorre quando dois organismos disputam o mesmo recurso?", opcoes: ["A) Simbiose", "B) Competição", "C) Parasitismo", "D) Mutualismo"], resposta: "B", premio: 10000 },
            { pergunta: "Um exemplo clássico de parasitismo é...", opcoes: ["A) Abelha e flor", "B) Carrapato e cachorro", "C) Leão e gazela", "D) Árvore e fungo"], resposta: "B", premio: 32000 },
            { pergunta: "Qual é a diferença entre amensalismo e competição?", opcoes: ["A) Amensalismo prejudica um sem benefício ao outro; competição é disputa mútua", "B) Ambos são iguais", "C) Competição é sempre entre plantas", "D) Amensalismo é uma forma de simbiose"], resposta: "A", premio: 125000 },
            { pergunta: "Em uma cadeia alimentar, a relação entre o predador e a presa é um exemplo de...", opcoes: ["A) Mutualismo", "B) Predação", "C) Comensalismo", "D) Parasitismo"], resposta: "B", premio: 500000 },
            { pergunta: "Qual organismo se beneficia em uma relação de comensalismo, como um pássaro que vive em uma árvore?", opcoes: ["A) Apenas a árvore", "B) Apenas o pássaro", "C) Ambos", "D) Nenhum"], resposta: "B", premio: 750000 },
            { pergunta: "O que acontece na competição interespecífica?", opcoes: ["A) Organismos da mesma espécie competem", "B) Organismos de espécies diferentes competem", "C) É sempre por comida", "D) Não afeta o ecossistema"], resposta: "B", premio: 900000 },
            { pergunta: "Um exemplo de mutualismo obrigatório é a relação entre cupins e bactérias em seu intestino, onde...", opcoes: ["A) As bactérias prejudicam os cupins", "B) Ambos dependem um do outro para sobreviver", "C) É uma competição", "D) Os cupins parasitam as bactérias"], resposta: "B", premio: 1000000 }
        ];

        let currentQuestion = 0;
        let prize = 0;
        let lifelines = { "50/50": true, "Publico": true, "Amigo": true };
        let availableOptions = [];

        function startGame() {
            currentQuestion = 0;
            prize = 0;
            lifelines = { "50/50": true, "Publico": true, "Amigo": true };
            document.getElementById('startBtn').classList.add('hidden');
            document.getElementById('result').classList.add('hidden');
            // Toca música de fundo
            document.getElementById('fundoSound').play();
            loadQuestion();
        }

        function loadQuestion() {
            if (currentQuestion >= perguntas.length) {
                endGame(true);
                return;
            }
            const q = perguntas[currentQuestion];
            document.getElementById('question').textContent = q.pergunta;
            availableOptions = q.opcoes.slice();
            updateOptions();
            document.getElementById('prize').textContent = `Prêmio Atual: R$ ${prize}`;
        }

        function updateOptions() {
            const optionsDiv = document.getElementById('options');
            optionsDiv.innerHTML = '';
            availableOptions.forEach((op) => {
                const btn = document.createElement('button');
                btn.textContent = op;
                btn.onclick = () => answer(op[0]);
                optionsDiv.appendChild(btn);
            });
        }

        function useLifeline(type) {
            const q = perguntas[currentQuestion];
            if (!lifelines[type]) {
                alert("Lifeline já usado!");
                return;
            }
            lifelines[type] = false;
            document.getElementById(`btn${type}`).disabled = true;

            if (type === "50/50") {
                const wrongs = availableOptions.filter(op => op[0] !== q.resposta);
                wrongs.splice(0, wrongs.length - 2);
                availableOptions = availableOptions.filter(op => op[0] === q.resposta || wrongs.includes(op));
                updateOptions();
            } else if (type === "Publico") {
                alert("Público votou: 70% na certa, 10% em cada errada.");
            } else if (type === "Amigo") {
                alert(`Amigo diz: 'Acho que é a ${q.resposta}'.`);
            }
        }

        function answer(selected) {
            const q = perguntas[currentQuestion];
            if (selected === q.resposta) {
                prize = q.premio
                alert(`Certo! Você ganhou R$ ${prize}!`);
                currentQuestion++;
                loadQuestion();
            } else {
                endGame(false);
            }
        }

        function endGame(won) {
            const resultDiv = document.getElementById('result');
            resultDiv.classList.remove('hidden');
            if (won) {
                resultDiv.textContent = `Parabéns! Você ganhou R$ ${prize}!`;
            } else {
                resultDiv.textContent = `Errado! A resposta certa era ${perguntas[currentQuestion].resposta}. Você perdeu tudo! Prêmio final: R$ ${prize}`;
            }
            document.getElementById('startBtn').classList.remove('hidden');
            document.getElementById('questionDiv').classList.add('hidden');
            // Para música de fundo
            document.getElementById('fundoSound').pause();
        }
    </script>
</body>
</html>
