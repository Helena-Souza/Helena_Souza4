 ### 🗄️ Modelagem de Dados: 

 

## 📖 Sobre o Projeto
Este repositório contém a modelagem conceitual e lógica de um banco de dados para um sistema de **venda online**. 
O objetivo foi estruturar os dados para suportar processos de cadastro de clientes, pedidos e controle de estoque, garantindo integridade e performance nas consultas.

## 🎯 Problema de Negócio
> A empresa necessitava de um controle centralizado para evitar duplicidade de cadastros de clientes e garantir o histórico completo de compras para geração de relatórios gerenciais.

## 📐 Diagrama Entidade-Relacionamento (DER)

### Principais Entidades
- **Clientes:** Dados cadastrais e contato;
- **Pedidos:** Cabeçalho e itens da venda;
- **Produtos:** Catálogo e preços;
- **Pagamentos:** Histórico de transações.

## 🛠️ Tecnologias e Ferramentas
- **Exemplos de modelagem:** BRModelo, Draw.io, Visual Paradigm;
- **Linguagem:** SQL.

## 🚀 Como Utilizar
O repositório contém os scripts para criação e popularização do banco.

1. **Criação das Tabelas (DDL):**
   Execute o arquivo `script_creacao.sql` para gerar a estrutura.
   ```sql
   CREATE TABLE clientes (
       id INT PRIMARY KEY,
       nome VARCHAR(100) NOT NULL
       -- ...
   );

  2. **Inserção de Dados:**
   Execute o arquivo `script_populacao.sql` para inserir dados de teste.

  3. **Exemplo de consulta:**
    No arquivo `consultas_exemplo.sql`, há queries prontas para relatórios.

     ## 📄 Licença
     
#### 1. Badges: As "badges" (aqueles selos coloridos) dão um visual técnico imediato.

#### 2. Sobre o Projeto & Problema de Negócio:
*   Pondo em prática não apenas a "criação de tabelas", ademais **para que** o sistema serve.
*   Não escrever apenas "Banco de dados de loja". Escrever "Sistema para suportar a operação de vendas...". Usar termos de negócio (vendas, estoque, clientes).

#### 3. Diagrama (DER)
*   É o **coração** do projeto. Nós analistas devemos saber visualizar dados.

#### 4. Tecnologias
*   Deixar claro quais ferramentas foram usadas.
*   Se foi utilizado o **BRModelo** ou **Draw.io**, mencione a observação. Se usou algum sistemas de gerenciamento de banco de dados específico (Postgres, Oracle), mencione a versão.

#### 5. Como Utilizar
*   Mostrar usabilidade. Qualquer pessoa deve conseguir rodar seu script.
*   Usar blocos de código (```sql) para destacar comandos. Isso demonstra conhecimento de formatação de documentação técnica.

#### 6. Decisões de Modelagem ⚠️
*   É aqui que se explica e executa **por que** você escolheu normalizar, ou **por que** usou `DECIMAL` ao invés de `FLOAT`.
*   Falar sobre Integridade Referencial, Performance ou Normas de Normalização (1FN, 2FN, 3FN).

---

### 💡 Dicas de Formatação Markdown

Para deixar o README com visual clean, utilize esses comandos:

*   **Títulos:** `#` (H1), `##` (H2), `###` (H3).
*   **Negrito:** `**texto**` -> **texto**.
*   **Lista:** `- item` ou `1. item`.
*   **Código:** `` `comando` `` para inline ou ` ```sql ` para blocos.
*   **Imagem:** `![Texto Alternativo](caminho/da/imagem.png)`.
*   **Citação:** `> Texto em destaque` (ótimo para o Problema de Negócio).

---
