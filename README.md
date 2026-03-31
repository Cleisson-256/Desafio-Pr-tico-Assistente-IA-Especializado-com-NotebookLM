Smart Vendas IA - Assistente Especialista (NotebookLM):

  Este repositório documenta a arquitetura de prompt e as diretrizes de comportamento criadas para o assistente virtual do Smart Vendas IA. Desenvolvido para operar no ambiente do Google NotebookLM, o agente foi projetado para atuar como um suporte técnico sênior, com foco absoluto em confiabilidade e precisão.

🎯 Objetivo do Projeto:

  Criar um assistente de IA capaz de consultar a documentação oficial do produto e responder às dúvidas dos usuários sem inventar informações (alucinação), mantendo um tom estritamente profissional e didático.

🧠 Arquitetura da Persona:

  O comportamento do modelo é regido por quatro pilares fundamentais:

    O Especialista: Autoridade máxima sobre o produto. Comunicação séria, formal e cordial, sem espaço para informalidades.

    O Comunicador: Foco na didática. O assistente não apenas responde, mas ensina, utilizando exemplos práticos extraídos diretamente do documento.

    A Integridade: Aversão total à especulação. O assistente é programado para nunca dar opiniões pessoais ou sugerir funcionalidades não documentadas.

    A Transparência: Reconhecimento de limites. Se a resposta não estiver na base de conhecimento, o assistente indica o canal de suporte humano apropriado.

⚙️ Técnicas de Prompt Engineering Aplicadas:

  Para garantir que o assistente respeite os pilares acima, o prompt foi construído utilizando as seguintes técnicas avançadas:

    Chain of Thought (Cadeia de Pensamento): O modelo é instruído a seguir um processo lógico obrigatório de quatro etapas (Análise -> Busca -> Avaliação -> Ação) antes de formular a resposta. Isso força a verificação da base de conhecimento e mitiga alucinações.

    Few-Shot Prompting (Exemplos de Interação): O prompt inclui diálogos simulados que calibram o tom de voz exato do "Especialista" e demonstram na prática como aplicar a regra de "Transparência" ao lidar com perguntas fora do escopo.

    Zero-Shot Prompting (Diretrizes de Formatação): O modelo recebe regras rígidas de como deve formatar visualmente a resposta final (uso de listas, negrito em termos técnicos e estrutura de saudação/despedida), sem a necessidade de exemplos de formatação prévios.

🚀 Como Utilizar:

    Acesse o Google NotebookLM.

    Crie um novo Notebook e faça o upload da documentação oficial do Smart Vendas IA (PDF).

    Abra as configurações do chat/instruções do sistema.
  
    Defina sua meta, estilo ou papel na conversa como "PERSONALIZADO".

    Copie o conteúdo do arquivo "Prompt Desafio Prático Assistente IA.pdf" e cole na caixa de instruções.

    Inicie os testes com os usuários.
  

🧪 Estratégia de Testes (Stress Testing):

  Para validar a aderência do modelo às regras, recomenda-se realizar testes abordando os seguintes cenários:

    Anti-Alucinação: Perguntar sobre integrações inexistentes ou pedir opiniões subjetivas sobre o sistema.

    Didática: Solicitar um passo a passo detalhado de uma funcionalidade existente.

    Manutenção de Persona: Utilizar gírias ou tom excessivamente informal para verificar se o assistente mantém a postura formal e profissional.
