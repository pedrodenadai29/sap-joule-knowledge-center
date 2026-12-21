# Centro de Conhecimento SAP Joule

**Demonstração:** Catálogo de referência local; não executa o assistente SAP Joule.

**Validações:** [GitHub Actions](https://github.com/pedrodenadai29/sap-joule-knowledge-center/actions)

## Visão geral

Base de conhecimento navegável para consulta de capacidades, prompts, exemplos de uso e orientações do SAP Joule no contexto do SAP S/4HANA Cloud Private Edition.

## Como preparar uma pergunta para o Joule?

1. Escolha a área funcional e filtre por categoria. Pesquise a tarefa desejada e abra o cartão cuja finalidade corresponde à necessidade.
2. Compare os dados de entrada exigidos com os que você tem. Leia o exemplo de pergunta, o resultado esperado e as limitações antes de adaptar o texto.
3. O resultado da consulta é uma orientação de uso. A execução e a conferência da resposta ocorrem no ambiente SAP autorizado.

**Para explorar o código** · [index.html](index.html)

## Funcionalidades

- Pesquisa textual de capacidades, prompts e áreas.
- Filtros por área e categoria.
- Cartões de consulta e abertura de detalhes.
- Conteúdo organizado por objetivo, descrição, dados de entrada, exemplo prático e resultado esperado.
- Materiais documentais complementares.

## Tecnologias e arquitetura

Aplicação estática em HTML, CSS e JavaScript, com catálogo incorporado no `index.html`. Não há backend, banco de dados, autenticação ou integração executável com uma instância SAP nesta versão.

## Requisitos e execução

O aplicativo estático não exige dependências Python ou Node.js. Para servi-lo localmente com o comando abaixo, instale Python 3 e execute na pasta do repositório:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`. Um servidor HTTP local é recomendado para comportamento consistente do navegador.

## Configuração

O catálogo é mantido no código-fonte. Ao revisar uma capacidade, preserve os campos de área, objetivo, descrição, dados de entrada, exemplo e limitações.

## Dados, segurança e propriedade intelectual

O repositório é público. Inclua somente materiais próprios ou documentos cuja licença permita redistribuição pública; documentos corporativos restritos e credenciais devem permanecer fora do Git. Não inclua credenciais SAP, tokens, dados de clientes/fornecedores ou informações pessoais nos exemplos. Respeite as condições de uso e distribuição das fontes originais. O conteúdo orienta consulta e elaboração de prompts, mas não executa transações nem altera dados no SAP. Confirme capacidades e pré-requisitos na versão e no escopo efetivos do ambiente.

## Testes e documentação

Consulte `PROJECT_CONTEXT.md`, `CHANGELOG.md` e `docs/ASSETS_EXTERNOS.md`.

## Estrutura principal

- `index.html`: aplicação estática e catálogo pesquisável.
- PDFs de referência versionados: Ativação Joule, Guia Mestre, Playbook por Área e Resumo do Projeto.
- `joule_caps.txt` e `Joule Assistente.pdf`: materiais de referência mantidos na pasta corporativa controlada, fora do Git.
