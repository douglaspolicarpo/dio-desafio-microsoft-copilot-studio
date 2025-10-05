# Desafio: Copiloto com Fluxo de Conversa Personalizado

Este repositório documenta a execução do desafio da DIO sobre a criação de um copiloto personalizado no Microsoft Copilot Studio. O objetivo foi explorar a criação de um bot do zero, customização de tópicos e o uso de IA Generativa.

## Etapas e Aprendizados

### 1. Criação do Copiloto em Branco
O processo de iniciar um copiloto do zero é bastante direto. A interface é limpa e permite uma configuração inicial rápida, definindo apenas o nome e o idioma.

### 2. Customização de Tópico
Esta foi a parte principal do desafio. Criei um novo tópico para simular a verificação de status de um pedido. Os principais aprendizados foram:
- **Frases de Gatilho:** Entendi como mapear diferentes formas que um usuário pode perguntar a mesma coisa para iniciar um fluxo de conversa.
- **Variáveis:** Aprendi a usar o nó de "Pergunta" para capturar uma informação do usuário (o número do pedido) e armazená-la em uma variável.
- **Personalização de Mensagens:** Utilizei a variável criada para dar uma resposta personalizada, confirmando o dado que o usuário informou.

### 3. Personalização da Mensagem de Erro (Fallback)
Aprendi que é possível tornar o bot mais útil mesmo quando ele não entende o usuário. Ao editar o tópico de sistema "Fallback", pude substituir a mensagem de erro padrão por uma instrução mais clara, sugerindo ao usuário os assuntos que eu realmente posso ajudar.

### 4. Ajuste da Qualidade da Resposta com GenAI
Explorei as configurações de IA e entendi como o nível de moderação de conteúdo pode ser ajustado. Isso permite controlar se as respostas geradas pela IA serão mais diretas e concisas ou mais detalhadas e completas, adequando o "tom" do copiloto ao objetivo do negócio.

## Conclusão
Este desafio foi uma excelente introdução prática ao Copilot Studio, cobrindo desde a lógica de um fluxo de conversa estruturado até as novas capacidades de IA Generativa.
