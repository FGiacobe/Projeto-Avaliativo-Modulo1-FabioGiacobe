# Dicionário de Dados: CPGF 2025
Consulte este documento enquanto escreve as consultas e desenha o DER.
## 1. A fonte
Base do Cartão de Pagamento do Governo Federal, do Portal da Transparência (portaldatransparencia.gov.br/download-de-dados/cpgf), ano 2025. São 12 CSVs mensais (202501_CPGF.csv a 202512_CPGF.csv) com as mesmas 15 colunas, separador ;, codificação latin-1, vírgula como decimal (1272,97) e datas DD/MM/AAAA.
## 2. Camadas (arquitetura Medallion)

| Camada | O que é | Onde fica |
| --- | --- | --- |
| Raw | Cópia fiel dos CSVs, tudo VARCHAR, sem constraints | raw_cpgf |
| Silver | Dados limpos, tipados e normalizados em 4 tabelas com PK e FK | silver_orgao, silver_unidade_gestora, silver_favorecido, silver_transacao |
| Gold | VIEWs, tabela agregada, respostas e gráficos | 3_analise.ipynb, vw_*, gold_* |

## 3. Modelo de dados
Cada linha do CSV mistura 4 "coisas": órgão, unidade gestora, favorecido e transação. A normalização separa cada uma em sua tabela.
Um órgão tem várias unidades gestoras (1:N).
Uma unidade gestora faz várias transações (1:N).
Um favorecido recebe várias transações (1:N), e uma transação pode não ter favorecido.
Órgão × favorecido é N:N: um órgão compra de várias empresas e uma empresa vende para vários órgãos. Quem resolve isso é a tabela de transação.
## 4. Tabelas Silver
### silver_orgao

| Coluna | Tipo | Restrições | Significado |
| --- | --- | --- | --- |
| cod_orgao | VARCHAR(10) | PRIMARY KEY | Código do órgão |
| nome_orgao | VARCHAR(150) | NOT NULL | Nome do órgão (ex.: Polícia Federal) |
| cod_orgao_superior | VARCHAR(10) |  | Código do órgão superior |
| nome_orgao_superior | VARCHAR(150) | NOT NULL | Ministério ou Presidência a que pertence |

### silver_unidade_gestora

| Coluna | Tipo | Restrições | Significado |
| --- | --- | --- | --- |
| cod_ug | VARCHAR(10) | PRIMARY KEY | Código da unidade gestora |
| nome_ug | VARCHAR(150) | NOT NULL | Nome da unidade que usa o cartão |
| cod_orgao | VARCHAR(10) | NOT NULL, FOREIGN KEY → silver_orgao | Órgão da unidade |

### silver_favorecido

| Coluna | Tipo | Restrições | Significado |
| --- | --- | --- | --- |
| cod_favorecido | VARCHAR(20) | PRIMARY KEY | CNPJ ou CPF mascarado de quem recebeu |
| nome_favorecido | VARCHAR(255) | NOT NULL | Nome da empresa ou pessoa |
| tipo_favorecido | CHAR(2) | NOT NULL, CHECK PJ ou PF | Empresa ou pessoa física |

### silver_transacao

| Coluna | Tipo | Restrições | Significado |
| --- | --- | --- | --- |
| id_transacao | INT | PRIMARY KEY, AUTO_INCREMENT | Número gerado pelo banco |
| cod_ug | VARCHAR(10) | NOT NULL, FOREIGN KEY → silver_unidade_gestora | Quem gastou |
| cod_favorecido | VARCHAR(20) | FOREIGN KEY → silver_favorecido, aceita NULL | Quem recebeu |
| nome_portador | VARCHAR(150) | aceita NULL | Servidor responsável pelo cartão |
| tipo_transacao | VARCHAR(60) | NOT NULL | Compra, saque, sigilosa etc. |
| data_extrato | DATE | NOT NULL | Mês da fatura (sempre dia 1) |
| data_transacao | DATE | aceita NULL | Dia da compra |
| valor | DECIMAL(12,2) | NOT NULL, CHECK maior que 0 | Valor em reais |
| sigilosa | TINYINT | NOT NULL, DEFAULT 0, CHECK 0 ou 1 | 1 = informação protegida por sigilo |

## 5. A VIEW do notebook: vw_transacao_completa
Junta as 4 tabelas para facilitar as consultas. Colunas: id_transacao, data_extrato, mes, data_transacao, tipo_transacao, valor, sigilosa, nome_portador, cod_ug, nome_ug, cod_orgao, nome_orgao, nome_orgao_superior, cod_favorecido, nome_favorecido, tipo_favorecido.
## 6. Tipos de transação

| Valor em tipo_transacao | O que é |
| --- | --- |
| COMPRA A/V - R$ - APRES | Compra à vista em reais |
| COMPRA A/V - INT$ - APRES | Compra em moeda estrangeira |
| SAQUE CASH/ATM BB | Saque em dinheiro |
| SAQUE - INT$ - APRES | Saque em moeda estrangeira |
| CPP LOJISTA TRF P/FATURA - REAL | Tipo raro (transferência de lojista para a fatura) |
| Informações protegidas por sigilo | Transação sigilosa |

## 7. Armadilhas do dado (leia antes de analisar)
1. Códigos falsos de favorecido. Sem favorecido de verdade, o CSV traz -1 (sem informação), -2 (não se aplica) ou -11 (sigiloso). Na Silver viram NULL. Use IS NULL, nunca = NULL.
2. INNER JOIN apaga linhas. Com favorecido use LEFT JOIN (a VIEW já usa).
3. Transações sigilosas não têm data, favorecido nem portador.
4. Data do extrato é diferente da data da compra. O extrato de janeiro/2025 traz compras de 2024. Para análises por mês, use data_extrato.
5. CPF mascarado (***.123.456-**) é proteção de dados pessoais (LGPD), não erro.
6. Filiais. A mesma empresa tem vários CNPJs; os 8 primeiros dígitos identificam a empresa.
7. Valores são gasto, não irregularidade. Um valor alto ou estranho pede investigação, não acusação.
