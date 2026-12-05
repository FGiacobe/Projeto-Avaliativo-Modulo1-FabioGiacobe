# Transparência no Cartão Corporativo do Governo Federal (2025)

<!--
Este é o SEU README. Substitua os textos entre colchetes [ ] pelos seus.
Os comentários como este não aparecem no GitHub, mas apague-os antes de entregar.
Dica: Ctrl+Shift+V no VS Code mostra como a página vai ficar.
-->

**Autor:** Fábio Giacobe · **Turma:** 09 · **Módulo 1:** Análise de Dados com Python

## 1. O problema

O projeto busca analisar a transparência no uso do cartão corporativo do Governo Federal, fornecendo informações detalhadas sobre as transações realizadas, com o objetivo de facilitar a fiscalização e o acompanhamento por parte da sociedade.

## 2. Tecnologias e técnicas

| Tecnologia | Para que usei                                                                       |
| ---------- | ----------------------------------------------------------------------------------- |
| Python     | Linguagem de programação utilizada para análise de dados e manipulação de bases.    |
| pandas     | Biblioteca para manipulação e análise de dados em DataFrames.                       |
| gdown      | Utilizado para baixar arquivos do Google Drive.                                     |
| MySQL      | Sistema de gerenciamento de banco de dados relacional utilizado para consultas SQL. |
| SQL        | Linguagem de consulta utilizada para extrair e manipular dados no banco.            |
| matplotlib | Biblioteca para criação de gráficos e visualizações.                                |
| seaborn    | Biblioteca para visualizações estatísticas mais avançadas.                          |
| Git        | Sistema de controle de versão utilizado para gerenciar o código do projeto.         |

## 3. Arquitetura do pipeline

O pipeline de dados segue a arquitetura tradicional de camadas:

- **Drive:** Local onde os arquivos brutos são armazenados inicialmente.
- **Raw:** Camada onde os dados brutos são armazenados sem qualquer transformação, preservando os dados originais.
- **Silver:** Camada intermediária onde os dados passam por limpeza, normalização e integração, tornando-os consistentes e prontos para análise.
- **Gold:** Camada final onde os dados são agregados e estruturados para geração de insights e visualizações.

## 4. Diagrama Entidade-Relacionamento (DER)

![DER da camada Silver](docs/der.png)

<!-- Explique, com as suas palavras: as 4 tabelas, as chaves (PK e FK), cada relacionamento 1:N
     e por que órgão x favorecido é uma relação N:N. -->

- Tabela **órgão**: contém informações sobre os órgãos do governo federal.
- Tabela **favorecido**: contém informações sobre os favorecidos pelas transações.
- Tabela **transação**: contém os registros das transações realizadas com o cartão corporativo.
- Tabela **categoria**: contém as categorias das despesas realizadas.
- Relacionamentos:
  - **órgão x transação**: 1:N, um órgão pode ter várias transações.
  - **favorecido x transação**: 1:N, um favorecido pode receber várias transações.
  - **categoria x transação**: 1:N, uma categoria pode estar associada a várias transações.
  - **órgão x favorecido**: N:N, um órgão pode ter vários favorecidos e um favorecido pode estar associado a vários órgãos através da tabela associativa **transacao**.

## 5. Como executar

<!-- Passos numerados, com os comandos em blocos de código. Teste seguindo o seu próprio texto. -->

1. Clone o repositório do projeto:

```bash
git clone <URL_DO_REPOSITORIO>
cd Projeto_Final_M1
```
2. Instale as dependências do projeto:

```bash
pip install -r requirements.txt
```
3. Execute os notebooks para gerar os gráficos e análises:

```bash
jupyter notebook
```


## 6. Principais insights

<!-- Escolha os achados mais importantes (pelo menos 5), SEMPRE com números.
     Mostre pelo menos 3 gráficos, assim:
     ![Descrição do gráfico](graficos/nome_do_arquivo.png) -->

### [Título do achado 1]

[...]

## 7. Transparência: o que dá e o que não dá para fiscalizar

<!-- 1 parágrafo com o seu parecer, apoiado em dados (investigação I5). -->

[...]

## 8. Limitações e melhorias futuras

<!-- O que a base não permite saber? O que você faria com mais tempo? -->

- [...]
