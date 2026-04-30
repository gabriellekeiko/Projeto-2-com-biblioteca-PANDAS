# Projeto de Análise e Tratamento de Dados: Emendas Parlamentares

Este repositório contém o trabalho prático de manipulação e higienização de dados utilizando a biblioteca **Pandas** em Python. O objetivo foi transformar uma base de dados bruta num formato estruturado, limpo e pronto para exportação.

## Etapas Realizadas

### 1. Limpeza de Dados
- **Colunas Vazias:** Remoção de colunas que não continham qualquer informação (totalmente nulas).
- **Tratamento de Valores Nulos:**
  - Preenchimento da coluna `Código do Autor` com o valor padrão `-1`.
  - Preenchimento da coluna `Nome do Autor da Emenda` com o termo `"desconhecido"`.
  - Verificação final para garantir que não restaram valores nulos nestas colunas.

### 2. Transformação de Tipos
- A coluna `Ano da Emenda` foi convertida de **Inteiro** para **String (Texto)**. Esta etapa é crucial para garantir que os anos sejam tratados como categorias e não como valores numéricos em futuras visualizações.

### 3. Exportação Final
- O DataFrame final foi exportado para o formato **JSON** (`emendas_transformadas.json`), utilizando a orientação por registros (`orient='records'`), facilitando a integração com outras aplicações e sistemas web.

## Tecnologias Utilizadas
- **Python**: Linguagem principal.
- **Pandas**: Biblioteca para manipulação de dados.
- **Google Colab**: Ambiente de desenvolvimento inicial.
- **VS Code & Git Bash**: Ferramentas de versionamento e gestão do código.

## Estrutura do Repositório
- `pandas_intro_ex2.ipynb`: Notebook com todo o código e lógica desenvolvida.
- `emendas_transformadas(1).json`: O resultado final após todo o tratamento.
- `README.md`: Documentação do projeto.

---
Desenvolvido por **gabriellekeiko** como parte das atividades de tratamento de dados com Pandas.