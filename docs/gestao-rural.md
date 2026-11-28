# Gestão Rural — Estudo de caso técnico

**Sistema web de gestão de estoque, produção, vendas, contatos e informações financeiras, desenvolvido em equipe.**

[Repositório original](https://github.com/SamuelPorcel/gestao-rural) · [Histórico de contribuições](https://github.com/SamuelPorcel/gestao-rural/graphs/contributors)

Este documento apresenta a arquitetura observada no código da branch `master` e minha contribuição individual ao projeto. Não substitui a documentação oficial da equipe nem atribui a mim a autoria integral do sistema.

## Contexto e objetivo

O Gestão Rural foi desenvolvido como projeto colaborativo para organizar informações relacionadas às operações rurais. Um dos desafios era aproveitar os dados de documentos PDF recebidos pelo cliente e evitar a necessidade de redigitar manualmente os registros de produtos e entregas.

A solução reúne interfaces de consulta e cadastro, rotas de API e um banco relacional MySQL. O módulo de planilhas permite extrair informações de um PDF com formato conhecido, apresentar os dados estruturados para conferência e, após confirmação, registrar movimentações de estoque.

## Minha contribuição — Henrique Machado Souza

Assumi a liderança técnica durante o desenvolvimento, após a substituição da liderança anterior. Minhas principais responsabilidades foram:

- Reorganizar e reconstruir o banco de dados do projeto.
- Desenvolver individualmente o importador de PDF, da extração de texto à integração com o banco.
- Estruturar as informações extraídas em JSON, com possibilidade de visualização antes da gravação.
- Implementar a confirmação explícita do usuário antes de enviar os dados ao servidor.
- Integrar o fluxo de importação às operações de estoque.

O restante do sistema foi desenvolvido em colaboração com a equipe. A descrição da liderança e da reconstrução do banco corresponde ao meu relato de participação; o código disponível permite verificar a implementação do importador e a integração com as tabelas utilizadas, mas não contém necessariamente todos os artefatos originais de modelagem.

## Funcionalidades

| Módulo | Responsabilidade |
| --- | --- |
| Estoque | Cadastro, consulta e atualização de produtos e quantidades |
| Produção e vendas | Consulta de registros de entrada e saída |
| Planilhas | Extração de dados de PDFs, visualização JSON e gravação após confirmação |
| Financeiro | Consultas de movimentações e valores por data, semana e período mensal |
| Meus clientes | Cadastro e consulta de contatos |
| Registro | Consulta de produtos associados a movimentações |

## Tecnologias

| Tecnologia | Responsabilidade |
| --- | --- |
| JavaScript | Lógica da interface, processamento de dados e rotas do servidor |
| React | Interface e gerenciamento de estado |
| Next.js 15 | Aplicação web e Route Handlers |
| MySQL | Persistência relacional |
| mysql2/promise | Acesso assíncrono ao banco |
| PDF.js (pdfjs-dist) | Leitura e extração de texto de PDF no navegador |
| SweetAlert2 | Confirmações e mensagens de processamento |
| Axios e Fetch | Comunicação HTTP |
| CSS, Bootstrap e Tailwind CSS | Recursos de interface presentes no projeto |
| Chart.js e ApexCharts | Dependências de visualização de dados |

## Arquitetura

A aplicação utiliza o App Router do Next.js. As páginas React interagem com rotas HTTP no mesmo projeto; os Route Handlers acessam o MySQL por meio do módulo de conexão compartilhado.

```mermaid
flowchart TD
    U["Usuário"] --> UI["Páginas React / Next.js"]
    UI --> P["Importador PDF no navegador"]
    P --> J["JSON e prévia"]
    J --> C{"Confirmação do usuário"}
    C -->|Sim| API["Route Handlers /api"]
    C -->|Cancelar| UI
    UI <-->|Consultas e cadastros| API
    API --> DB[("MySQL")]
    DB --> API
    API --> UI
```

O diagrama representa a arquitetura lógica observada; não pressupõe serviços independentes, autenticação ou infraestrutura de produção não demonstrados pelo código.

### Organização do código

| Caminho no repositório original | Responsabilidade |
| --- | --- |
| [app/planilhas/page.js](https://github.com/SamuelPorcel/gestao-rural/blob/master/app/planilhas/page.js) | Leitura do PDF, transformação em JSON, prévia e confirmação |
| [app/api/planilhas/route.js](https://github.com/SamuelPorcel/gestao-rural/blob/master/app/api/planilhas/route.js) | Recebimento do JSON, atualização de estoque e consulta de movimentações |
| [app/api/estoque/route.js](https://github.com/SamuelPorcel/gestao-rural/blob/master/app/api/estoque/route.js) | Cadastro, consulta e alteração de produtos |
| [app/api/financeiro](https://github.com/SamuelPorcel/gestao-rural/tree/master/app/api/financeiro) | Consultas financeiras |
| [app/api/producao_e_vendas](https://github.com/SamuelPorcel/gestao-rural/tree/master/app/api/producao_e_vendas) | Consultas de produção e vendas |
| [app/api/meus_clientes](https://github.com/SamuelPorcel/gestao-rural/tree/master/app/api/meus_clientes) | Operações relacionadas a contatos |
| [app/lib/conexao.js](https://github.com/SamuelPorcel/gestao-rural/blob/master/app/lib/conexao.js) | Módulo de conexão MySQL |
| [package.json](https://github.com/SamuelPorcel/gestao-rural/blob/master/package.json) | Dependências e comandos de execução |

## Modelagem de dados

As consultas do código permitem identificar três entidades principais:

| Entidade | Campos observados | Responsabilidade |
| --- | --- | --- |
| produtos | id, nome, preco, quantidade | Identificação de produtos, preços e saldo |
| estoque | id, id_produto, quantidade, data, entrada | Registro das movimentações |
| contatos | nome, contato | Informações de contato |

```mermaid
erDiagram
    PRODUTOS ||--o{ ESTOQUE : referencia
    PRODUTOS {
        int id
        string nome
        decimal preco
        int quantidade
    }
    ESTOQUE {
        int id
        int id_produto
        int quantidade
        datetime data
        int entrada
    }
    CONTATOS {
        string nome
        string contato
    }
```

Diagrama conceitual reconstruído a partir das consultas SQL. Os tipos são ilustrativos e a relação lógica por `id_produto` é observável nas consultas; não afirma que o banco original tenha exatamente esses tipos, índices ou restrições de chave estrangeira. O DDL completo não foi localizado na revisão.

## Importação especializada de PDF

O diferencial técnico da minha contribuição foi converter um documento semiestruturado, destinado à leitura humana, em dados utilizáveis pelo sistema.

### Etapas implementadas

1. Seleção do arquivo PDF no navegador.
2. Leitura binária com FileReader e Uint8Array.
3. Extração dos itens textuais da primeira página com PDF.js.
4. Transformação do texto com expressões regulares e normalização de campos, conforme o formato esperado.
5. Construção de um objeto JSON com data de entrega, produtos, preços, quantidades e valores.
6. Disponibilização de uma prévia JSON para conferência.
7. Confirmação explícita antes da requisição POST.
8. Busca dos produtos por nome, atualização de saldo e registro de saída no banco.
9. Retorno de sucesso ou erro à interface.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant C as Importador no navegador
    participant A as API de planilhas
    participant B as MySQL
    U->>C: Selecionar PDF
    C->>C: Extrair texto e converter em JSON
    C-->>U: Disponibilizar prévia
    U->>C: Confirmar gravação
    C->>A: POST /api/planilhas
    A->>B: Consultar produto por nome
    A->>B: Atualizar saldo e registrar saída
    B-->>A: Resultado
    A-->>C: Resposta HTTP
    C-->>U: Mensagem de sucesso ou erro
```

### Exemplo de estrutura JSON

Dados fictícios, apenas para demonstrar o formato; nenhum documento real do cliente é reproduzido.

```json
{
  "data_entrega": "2025-04-15",
  "produtos": [
    {
      "nome": "Tomate",
      "preco_unitario": 5.5,
      "quantidade_total": 10,
      "valor_total": 55
    }
  ],
  "valor_total_geral": 55
}
```

O objeto contém os valores extraídos, mas a rota de importação utiliza principalmente a data, o nome e a quantidade do produto para atualizar o estoque. Não se deve confundir os valores extraídos do PDF com uma atualização automática dos preços cadastrados.

### Regras observadas na persistência

- Produtos são localizados pelo nome.
- Produtos não reconhecidos são ignorados; se nenhum for reconhecido, a API retorna erro.
- O saldo é reduzido com limite inferior zero.
- A movimentação é registrada com `entrada = 0`, utilizada pelo sistema para saídas.
- A atualização do saldo e a inserção do registro são operações SQL distintas.

## API e integração

| Método e rota | Finalidade observada |
| --- | --- |
| GET /api/estoque | Listar produtos |
| POST /api/estoque | Cadastrar produto e registrar entrada |
| PUT /api/estoque | Atualizar produto e estoque |
| POST /api/planilhas | Processar dados estruturados e registrar saídas |
| GET /api/planilhas | Consultar movimentações associadas aos produtos |
| GET /api/producao_e_vendas | Consultar produção |
| GET /api/producao_e_vendas/vendas | Consultar vendas |
| GET /api/financeiro/semana | Consultar período semanal |
| GET /api/financeiro/mes | Consultar últimos 30 dias |
| GET /api/financeiro/[data] | Consultar por data |
| GET /api/meus_clientes | Listar contatos |
| POST /api/meus_clientes | Cadastrar contato |
| GET /api/registro | Consultar produtos e movimentações |

A tabela descreve rotas identificadas no código, sem afirmar cobertura completa de métodos ou validação funcional atual.

## Execução local

O projeto original possui comandos de desenvolvimento Next.js, mas depende de um banco MySQL previamente configurado e do esquema original.

```bash
git clone https://github.com/SamuelPorcel/gestao-rural.git
cd gestao-rural
npm install
npm run dev
```

Antes de executar, obtenha o esquema correto com a equipe e configure o banco e os endereços de API para seu ambiente. Use dados fictícios durante os testes. O projeto possui configurações históricas específicas de rede local; não há garantia de execução imediata apenas com esses comandos.

Comandos declarados no package.json: `npm run dev`, `npm run build`, `npm run start` e `npm run lint`.

## Limitações e oportunidades de evolução

Esta análise descreve uma versão histórica do projeto, não uma auditoria de segurança ou uma homologação de produção.

- O extrator lê a primeira página e depende do layout textual esperado; não é um leitor universal de PDFs nem realiza OCR.
- A conferência é disponibilizada ao usuário, mas não equivale a validação automática completa dos dados.
- Melhorar validações do payload, tratamento de produtos não reconhecidos e consistência das movimentações.
- Utilizar transações e controles contra importações duplicadas.
- Revisar configuração, controle de acesso e segurança antes de qualquer exposição pública.
- Versionar o esquema do banco e suas migrações, sem incluir dados reais do cliente.
- Criar testes unitários do parser e testes de integração com um banco isolado.

Não executei novos testes nem modifiquei o sistema durante a produção deste estudo de caso.

## Aprendizados

O projeto proporcionou experiência prática com liderança técnica, colaboração em Git, modelagem relacional, SQL, APIs HTTP, integração de frontend e backend e transformação de dados semiestruturados. A construção do importador foi particularmente relevante para meu interesse em Back-end, pois exigiu compreender o formato de entrada, representar os dados em um contrato intermediário e integrá-los às regras de negócio.

## Créditos e autoria

Gestão Rural é um projeto colaborativo mantido no [repositório original](https://github.com/SamuelPorcel/gestao-rural). Consulte o histórico de commits e a lista de contribuidores para conhecer o trabalho coletivo.

**Autor deste estudo de caso:** Henrique Machado Souza — Desenvolvedor Full Stack com ênfase em Back-end.

[GitHub](https://github.com/Rickmachado05) · [LinkedIn](https://www.linkedin.com/in/henrique-machado-782146297/)

Nenhuma licença foi atribuída ao código do projeto original neste documento.
