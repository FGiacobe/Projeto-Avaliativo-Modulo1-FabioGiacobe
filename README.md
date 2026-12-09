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
git clone git@github.com:FGiacobe/Projeto-Avaliativo-Modulo1-FabioGiacobe.git
cd Projeto-Avaliativo-Modulo1-FabioGiacobe
```

2. Instale as dependências do projeto:

```bash
python -m pip install -r requirements.txt
```

3. Crie o arquivo `.env` a partir do modelo, preencha os dados do MySQL e execute `sql/0_criar_banco.sql` no Workbench para criar o schema:

```bash
cp .env.example .env
```

4. Verifique o ambiente e carregue as camadas Raw e Silver:

```bash
python scripts/0_testar_ambiente.py
python scripts/1_extrair.py
python scripts/2_transformar.py
```

5. Abra o notebook e execute as células em ordem para gerar as tabelas, conclusões e gráficos:

Se estiver usando Jupyter Notebook, execute o comando abaixo para abrir o notebook de análise:

```bash
jupyter notebook notebooks/3_analise.ipynb
```

Se estiver usando o VS Code instale a extensão do Jupyter, abra o notebook diretamente no editor para executar as células.

Extensão do Jupyter Notebook: `ms-toolsai.jupyter`

## 6. Principais insights

<!-- Escolha os achados mais importantes (pelo menos 5), SEMPRE com números.
     Mostre pelo menos 3 gráficos, assim:
     ![Descrição do gráfico](graficos/nome_do_arquivo.png) -->

### 1. O sigilo representa mais de 40% do gasto

Em 2025, as 160.799 transações totalizaram R$ 122,25 milhões. Desse valor, R$ 50,60 milhões, ou 41,4%, vieram de 38.663 transações sigilosas (P13). A Polícia Federal concentrou R$ 26,31 milhões desse gasto, seguida pela Presidência da República, com R$ 22,44 milhões.

![Participação e concentração do gasto sigiloso](graficos/p13_gasto_sigiloso.png)

### 2. Mais da metade do valor não identifica o destino final

As transações sem favorecido identificado somaram R$ 66,79 milhões em 59.915 registros, equivalentes a 54,6% do gasto anual (P7). As empresas apareceram como favorecidas em R$ 50,46 milhões e as pessoas físicas em R$ 5,00 milhões.

![Gastos por tipo de favorecido](graficos/p07_tipo_favorecido.png)

### 3. A Polícia Federal lidera o gasto entre os órgãos

A Polícia Federal registrou R$ 33,44 milhões em 31.819 transações, à frente da Presidência da República, que totalizou R$ 22,57 milhões em 11.541 transações (P4). A diferença de gasto médio também é relevante: o ticket médio da Presidência foi de R$ 1.956,05, contra R$ 1.051,00 na Polícia Federal.

![Órgãos com os maiores gastos](graficos/p04_top10_orgaos.png)

### 4. Saques têm peso muito diferente entre os órgãos

O IBGE liderou os saques identificados com R$ 5,57 milhões, valor correspondente a 63,0% de seu gasto total. A Polícia Federal sacou R$ 2,21 milhões, mas esse montante representou apenas 6,6% do que o órgão gastou (P10).

![Valor e participação dos saques por órgão](graficos/p10_saques_por_orgao.png)

### 5. O volume de compras se concentra nos dias úteis

A quarta-feira teve o maior número de compras, com 21.991 transações e R$ 12,69 milhões mas no geral, de segunda a sexta-feira se mantêm relativamente constantes. No fim de semana, foram registradas apenas 4.884 compras: 3.457 no sábado e 1.427 no domingo (P11).

![Compras por dia da semana](graficos/p11_dia_da_semana.png)

As análises também mostraram que 38 empresas com nomes relacionados a pagamentos foram usadas em 136 órgãos e receberam R$ 1,76 milhão, ou 3,50% dos R$ 50,46 milhões pagos a pessoas jurídicas. Esse resultado é uma aproximação baseada no nome das empresas e reforça a necessidade de identificar o fornecedor final em pagamentos feitos por intermediadoras (I3).

## 7. Transparência: o que dá e o que não dá para fiscalizar

<!-- 1 parágrafo com o seu parecer, apoiado em dados (investigação I5). -->

A base permite comparar órgãos, períodos, tipos de transação, favorecidos declarados e evolução do sigilo, mas a identificação detalhada de quem recebe fica limitada. Todas as 38.663 transações sigilosas, que somaram R$ 50.600.997,00, estão sem data, favorecido e portador. Ao considerar também saques e compras sem favorecido, R$ 66.789.491,95, ou 54,63% do gasto total, não permitem rastrear o destinatário final. Esses números mostram uma limitação de transparência, mas não demonstram, isoladamente, irregularidade.

## 8. Limitações e melhorias futuras

<!-- O que a base não permite saber? O que você faria com mais tempo? -->

- A base não contém justificativa da despesa, nota fiscal, finalidade, contrato ou documento que permita confirmar em que o dinheiro foi gasto.
- Transações sigilosas, saques e registros sem favorecido não revelam o destinatário final; pagamentos intermediados mostram apenas a plataforma financeira, não o estabelecimento fornecedor.
- Como melhoria futura, seria útil cruzar os dados com notas fiscais e contratos, criar categorias de despesa e identificar o fornecedor final de cada operação.
- Seria possível automatizar alertas para valores repetidos, alta concentração de sigilo, saques elevados e compras sem favorecido, sempre mantendo-os como pontos de verificação, não como acusação.
