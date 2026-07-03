# 🎮 Miniguia de Estudos: Estratégias de Progressão e Mecânicas de Crimson Desert no NotebookLM

## 🎯 Contexto e Objetivos

Este repositório contém a documentação completa do Desafio de Projeto da plataforma DIO, utilizando o **NotebookLM** da Google como ferramenta de aprendizagem ativa e estruturação de conhecimento de dados complexos de jogos.

### Escopo Temático
O assunto escolhido para o caderno temático foi o jogo **Crimson Desert**, com foco em **estratégias de progressão acelerada, mecânicas avançadas de combate/exploração e otimização de atributos no continente de Pywel**.

### Objetivos de Estudo
* **Mapeamento de Sistemas Complexos:** Compreender as dinâmicas interconectadas do ecossistema sandbox de Crimson Desert (alquimia, laboratórios de pesquisa, domação e reputação).
* **Engenharia de Prompt Ancorada:** Desenvolver habilidades práticas de extração de dados analíticos a partir de fontes multimídia e transcrições de vídeos.
* **Curadoria Técnica:** Organizar dados dispersos em um guia de referência centralizado para otimização de tempo de jogo.

---

## 📚 Curadoria de Fontes

O ecossistema do NotebookLM foi alimentado com **5 fontes estratégicas** de dados abertos (textos de comunidades e transcrições estruturadas de guias de vídeo):

1. **Como Obter Máscara de Ladrão**
   * *Tipo:* Guia Técnico de Item / Texto
   * *Foco:* Passo a passo para obtenção de equipamentos utilitários essenciais de infiltração.
2. **Crimson Desert: Guia de Combate e Mundo**
   * *Tipo:* Documento de Visão Geral / Análise de Gameplay
   * *Foco:* Detalhamento da física de interação ambiental, uso de tochas e combate tático.
3. **Crimson Desert: As MELHORES dicas para ficar Forte**
   * *Tipo:* Transcrição de Mídia / Guia Prático
   * *Foco:* Rotinas diárias e caminhos ideais para maximização de poder de combate no early/mid game.
4. **Upar Mais Rápido em Crimson Desert: O Guia Definitivo**
   * *Tipo:* Guia de Power-Leveling / Estratégico
   * *Foco:* Rotas eficientes de experiência e gerenciamento de tempo em Pywel.
5. **VIDA, VIGOR E ESPÍRITO !! COMO CONSEGUIR UPAR ATRIBUTOS**
   * *Tipo:* Análise de Sistemas de Atributos
   * *Foco:* Localização e funcionamento dos laboratórios de pesquisa avançada para quebra de limites dos atributos primários.

---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Abaixo estão documentadas as interações com o NotebookLM, demonstrando o raciocínio analítico para refinar o modelo de IA e contornar limitações de fontes baseadas em vídeos de jogos.

### ❌ Prompt Inicial (Abordagem Fraca)
* **Prompt enviado:** *"Me diz como ficar forte no jogo e o que fazer."*
* **Resultado da IA:** Resposta genérica contendo conceitos comuns de jogos de RPG (como "faça missões" ou "mate monstros"), ignorando completamente as particularidades e termos únicos do universo de Crimson Desert presentes nas fontes.
* **Cicatriz / Problema detectado:** Transcrições de vídeos costumam vir carregadas de jargões falados e linguagem informal. O prompt vago permitiu que a IA se apoiasse no seu conhecimento geral de mundo em vez de varrer a base de conhecimento específica.

### 🔄 Prompt Refinado (Abordagem de Alta Performance)
* **Prompt enviado:**
  > "Atue como um analista de dados especialista em guias de RPG. Varra as fontes de vídeo 3, 4 e 5 e extraia estritamente os métodos de otimização de atributos. Explique detalhadamente como o jogador deve interagir com os Laboratórios de Pesquisa em Pywel para expandir Vida, Vigor e Espírito, listando pré-requisitos se houver."
* **Resultado da IA:** Resposta altamente estruturada descrevendo o funcionamento exato dos laboratórios distribuídos pelo mapa, o uso da mecânica de alquimia para resolução de enigmas nos sacrários e as rotas ideais de progressão.
* **Lição Aprendida (Troubleshooting):** Ao forçar a IA a ignorar dados fora da base, citar os números das fontes e exigir termos restritos como *"Laboratórios de Pesquisa"* e *"Pywel"*, o NotebookLM extraiu dados analíticos impecáveis das transcrições de mídia.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📌 Resumos Estruturados do Assunto

#### 1. Sistema de Sobrevivência e Atributos Primários
A progressão em Crimson Desert baseia-se na tríade: **Vida, Vigor e Espírito**. A quebra de limite desses atributos não ocorre apenas por ganho de nível tradicional, mas sim através da exploração ativa de **Laboratórios de Pesquisa específicos** espalhados pelo mapa de Pywel.

#### 2. Automação e Economia de Tempo (QoL)
Uma das mecânicas mais críticas para a sustentabilidade financeira do jogador a longo prazo é a **domesticação de mascotes para saque automático (auto-loot)**. Isso mitiga o tempo gasto coletando espólios manualmente e acelera o acúmulo de recursos para o sistema de alquimia.

#### 3. Interação Ambiental e Combate
O combate do jogo recompensa o improviso. Elementos como **tochas** e o próprio cenário podem ser manipulados para infligir dano ou controle de grupo. Enigmas em sacrários exigem o domínio de **flechas de fogo** combinadas com o **sistema de alquimia** para liberar recompensas exclusivas, como a **Máscara de Ladrão** e espadas de alta raridade.

### 📝 Glossário de Conceitos Aprendidos

* **Pywel:** O continente/mundo aberto onde se passam todos os eventos, facções e dinâmicas de exploração de Crimson Desert.
* **Máscara de Ladrão:** Item utilitário de alta prioridade que concede vantagens de furtividade ou mecânicas de infiltração/estratégia.
* **Laboratórios de Pesquisa:** Estruturas fixas no mapa mundi voltadas exclusivamente para a realização de upgrades permanentes nos status máximos de Vida, Vigor e Espírito do protagonista.
* **Mascotes de Saque:** Criaturas domáveis ao longo do mundo que executam de forma automatizada a coleta de drops (*loot*) de inimigos abatidos.

### 🔄 Prompts Reutilizáveis para Revisões e Consultas Rápidas

Copie e cole estes prompts no seu NotebookLM para realizar consultas imediatas durante a gameplay:

