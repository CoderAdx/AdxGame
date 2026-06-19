# 🟠 AdxGame // Sistema Gamificado de Rotina

> **Status do Projeto:** 🚀 Produção (Hospedado na Vercel)  
> **Modo de Jogo:** Hardcore / Permadeath 💀

O **AdxGame** é uma aplicação web leve e responsiva projetada para transformar a rotina diária em um RPG de alta fidelidade. O sistema utiliza conceitos de gamificação real (*Loss Aversion* e *Visual Rewards*) para criar um senso de urgência brutal: cada acerto constrói o seu império, mas um único deslize crítico pode arruinar a missão do mês.

---

## 🎮 Mecânicas do Jogo

O sistema opera sob regras rígidas de pontuação divididas em 7 atividades diárias principais (6 aos domingos, onde o treino de força é desabilitado automaticamente):

*   **Atividades Comuns (+1 PT cada):** 🍏 Dieta, 🏋️ Treino de Força, 🏃 Cardio, 📚 Estudos e 💧 Hidratação.
*   **Missões de Proteção (Penalidade Absoluta):** As missões de ❌ *Não Comer Doce* e ❌ *Não Comer Lanche* começam ativas. Se você falhar e desmarcar a proteção, o sistema aplica uma **punição instantânea de -100 pontos**, gerando um efeito visual de alerta (Game Over para a meta do mês).
*   **Métricas Extras:** Ao ativar o Treino ou Cardio, campos adicionais se expandem dinamicamente para registrar o tempo de execução (minutos) e o tempo de pausa (segundos).
*   **Diário de Bordo integrado:** Um bloco de notas persistente acoplado a cada dia para registrar o diário de bordo do seu "personagem".

### 📊 O Calendário de Conquistas (Heatmap)
Inspirado no gráfico de contribuições do GitHub, o calendário pinta a sua jornada em tempo real:
*   🟢 **Verde (Sucesso):** Dias com mais de 5 atividades concluídas.
*   🔴 **Vermelho (Falha):** Dias com menos de 5 atividades ou onde uma penalidade de -100 foi acionada.
*   ⚫ **Cinza:** Dias sem registros ou futuros.
*   🕒 **Viagem no Tempo:** O calendário é totalmente interativo. Você pode clicar em qualquer dia passado para auditar seus registros, preencher lacunas ou ler o diário de bordo daquela data.

---

## 🛠️ Tecnologias Utilizadas

Para garantir um carregamento instantâneo no celular e zero custo de infraestrutura, o projeto foi desenhado de forma minimalista e eficiente:

*   **HTML5** (Estruturação semântica)
*   **Tailwind CSS** (Estilização avançada com tema Dark/Cyberpunk Laranja e Preto)
*   **Vanilla JavaScript** (Toda a engine de dados, cálculo de pontuação e manipulação de DOM)
*   **LocalStorage API** (Banco de dados persistente rodando diretamente no navegador do cliente)

---

## 📱 Como Usar no Celular (Como um App Nativo)

Como o projeto é 100% responsivo, você pode transformá-lo em um "aplicativo" na tela do seu celular:

1. Acesse o link do projeto hospedado na Vercel pelo navegador do celular.
2. Clique no botão de **Compartilhar** (iOS/Safari) ou nos **Três Pontinhos** (Android/Chrome).
3. Selecione **"Adicionar à Tela Inicial"**.
4. O **AdxGame** ganhará um ícone na sua gaveta de aplicativos e abrirá em tela cheia (sem as barras do navegador).

> ⚠️ **Nota sobre os dados:** Como o sistema utiliza `LocalStorage`, seus dados ficam salvos de forma segura no navegador do seu dispositivo específico. Evite limpar o cache do navegador ou usar o modo anônimo para não perder o seu progresso.

---

## 🧑‍💻 Como Executar Localmente

Se quiser clonar e rodar este projeto na sua máquina:

1. Clone o repositório:
```bash
   git clone https://github.com/CoderAdx/AdxGame.git