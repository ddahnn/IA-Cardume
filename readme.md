🐟 Projeto: Teste IA com CrewAI e LangChain

Este projeto demonstra o uso de agentes inteligentes (via CrewAI
 e LangChain Google GenAI
) para simular um comportamento inspirado em cardume de peixes, onde cada agente desempenha um papel específico para processar e organizar listas de números.

📌 Descrição

O código cria um fluxo de agentes que colaboram entre si, dividindo tarefas inspiradas em um cardume. O processo acontece da seguinte forma:

Peixe 1

Procura o número 2 na lista.

Coleta todos os números ímpares.

Compartilha essa lista de ímpares com o Peixe 2.

Peixe 2

Procura todos os números pares.

Junta sua lista de pares com a lista de ímpares recebida do Peixe 1.

Peixe 3

Organiza a lista resultante em ordem crescente.

Peixe 4

Confere se a lista final está correta, completa e ordenada.

No fim, o resultado é exibido no console.

⚙️ Tecnologias Utilizadas

Python 3

LangChain Google GenAI

CrewAI

Bibliotecas padrão:

os (variáveis de ambiente)

random (embaralhamento de listas)

📂 Estrutura do Código

Configuração da API
Define a chave de API do Google (necessária para rodar os modelos do Gemini).

Lista inicial
Uma lista de números de 1 a 300 é criada e embaralhada.

Agentes (Peixes)
Cada agente é configurado com:

role → papel do agente.

goal → objetivo principal.

backstory → narrativa explicativa.

llm → modelo de linguagem utilizado.

Tarefas (Tasks)
Cada tarefa descreve:

description → o que deve ser feito.

expected_output → o que se espera da execução.

agent → qual peixe é responsável.

Execução
Os agentes são organizados em uma Crew e executam as tarefas em sequência (Process.sequential).

▶️ Como Executar

Clone ou copie o código para seu ambiente local.

Instale as dependências necessárias:

pip install langchain_google_genai crewai crewai[tools]


Defina sua chave de API do Google:

export GOOGLE_API="SUA_CHAVE_AQUI"


(No Windows, use set GOOGLE_API="SUA_CHAVE_AQUI")

Execute o script:

python teste_ia_py.py

📊 Exemplo de Saída

Lista inicial embaralhada (10 primeiros números exibidos).

Execução dos agentes em sequência, mostrando logs verbosos (verbose=True).

Lista final confirmada, contendo todos os números de 1 a 300 em ordem crescente.

🚀 Objetivo Educacional

Este projeto foi criado para explorar computação bioinspirada (neste caso, comportamento de cardume) utilizando agentes de IA. É útil como exercício prático para:

Programação multiagente.

Integração de LLMs em fluxos colaborativos.

Simulação de sistemas naturais em algoritmos.

📄 Licença

Este projeto é de uso livre para fins educacionais e experimentais.