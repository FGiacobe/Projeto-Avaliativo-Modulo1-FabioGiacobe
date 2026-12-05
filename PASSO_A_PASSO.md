# Projeto Avaliativo Final: o Cartão Corporativo do Governo Federal

Você participa de uma consultoria de dados contratada para dar mais transparência aos gastos do Cartão de Pagamento do Governo Federal (CPGF, o "cartão corporativo"), ano 2025. A equipe precisa entender quem gasta, quanto, com quem e quanto desse gasto não pode ser fiscalizado pelo cidadão.
É o mesmo caminho do mini projeto, agora com dados reais do Portal da Transparência (160.799 transações):
Google Drive ──(gdown)──▶ CSVs em data/ ──(pandas)──▶ MySQL: RAW ──▶ SILVER ──▶ GOLD (análise)
Onde está o seu trabalho: o pipeline (banco, extração e transformação) já vem pronto: você roda, lê e entende. O peso do projeto está no notebook de análise (notebooks/3_analise.ipynb): 15 perguntas de negócio com gráficos e 5 investigações. Você também entrega o diagrama entidade-relacionamento (DER) e um README bem escrito.

## 1. O que tem na pasta

```bash
projeto_cpgf/
├── PASSO_A_PASSO.docx        <- este arquivo
├── README.md                 <- VOCÊ escreve (já vem o modelo)
├── requirements.txt          <- bibliotecas Python
├── .env.example              <- modelo da senha (vai para o Git)
├── .gitignore                <- o que o Git deve ignorar
├── scripts/                  <- código Python (pronto)
│   ├── config.py
│   ├── banco.py
│   ├── transformacoes.py
│   ├── 0_testar_ambiente.py
│   ├── 1_extrair.py
│   └── 2_transformar.py
├── sql/
│   └── 0_criar_banco.sql     <- cria o banco e as tabelas (pronto)
├── notebooks/
│   └── 3_analise.ipynb       <- VOCÊ responde as perguntas aqui
├── docs/
│   ├── dicionario_de_dados.docx
│   ├── guia_git.docx
│   └── der.png               <- VOCÊ cria (o diagrama)
├── graficos/                 <- os PNGs que o notebook salva (vão para o Git)
├── data/                     <- criada sozinha: dados baixados (NÃO vai para o Git)
├── .env                      <- criado por você: SUA senha (NÃO vai para o Git)
└── .venv/                    <- criado por você: ambiente virtual (NÃO vai para o Git)
```

| Fase                      | Arquivo                   | O que você faz                                                     |
| ------------------------- | ------------------------- | ------------------------------------------------------------------ |
| 0. Banco                  | sql/0_criar_banco.sql     | Rodar e ler (base para o DER)                                      |
| 1. Extração (Raw)         | scripts/1_extrair.py      | Rodar e entender                                                   |
| 2. Transformação (Silver) | scripts/2_transformar.py  | Rodar e entender                                                   |
| 3. Análise (Gold)         | notebooks/3_analise.ipynb | Responder 15 perguntas, 5 investigações, Gold agregada e conclusão |
| Documentação              | docs/der.png e README.md  | Criar o DER e escrever o README                                    |

## 2. Passo a passo

Os comandos abaixo são para o PowerShell (Windows). Rode todos de dentro da pasta do projeto (a que tem este arquivo). No VS Code, use File > Open Folder na pasta do projeto e depois Terminal > New Terminal.

### Passo 1: Conferir os programas instalados

python --version
git --version
Os dois precisam mostrar uma versão (Python 3.10 a 3.13). Você também precisa do MySQL Server (ligado) e do MySQL Workbench.

### Passo 2: Criar o ambiente virtual (.venv)

python -m venv .venv

### Passo 3: Ativar o ambiente virtual

.venv\Scripts\Activate.ps1
Deu certo se aparecer (.venv) no começo da linha. Toda vez que abrir um terminal novo, ative de novo.
Apareceu um erro vermelho dizendo que "a execução de scripts foi desabilitada neste sistema"? Escolha uma saída.
Opção A: liberar só para o seu usuário (rode uma vez, responda S, e ative de novo):
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
Opção B: usar o Prompt de Comando (cmd) e ativar com:
.venv\Scripts\activate.bat
Opção C: não ativar e usar o Python do ambiente direto, no começo de cada comando:
.venv\Scripts\python.exe -m pip install -r requirements.txt

### Passo 4: Instalar as bibliotecas

python -m pip install -r requirements.txt
Demora alguns minutos (o Jupyter é grande). Espere terminar.
Erro [Errno 2] No such file or directory com um aviso sobre "Long Path"? O caminho da pasta do projeto é longo demais para o Windows (comum em pastas dentro do OneDrive). Resolva assim:

1. Feche o VS Code e mova a pasta do projeto para um caminho curto, por exemplo C:\projetos\cpgf.
2. Abra a pasta no novo local (File > Open Folder) e abra um terminal novo.
3. Apague o ambiente que ficou incompleto:
   Remove-Item -Recurse -Force .venv
4. Refaça os Passos 2, 3 e 4.

### Passo 5: Criar o arquivo .env com a sua senha

copy .env.example .env
Abra o .env e troque sua_senha_aqui pela senha do seu MySQL. Sem aspas e sem espaços em volta do =. O arquivo deve ficar assim:
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=sua_senha_aqui
MYSQL_DATABASE=cartao_corporativo
⚠️ O .env tem a sua senha. Ele já está no .gitignore. Nunca o envie por WhatsApp, e-mail, print ou GitHub.

### Passo 6: Conferir o caminho dos dados no Drive

O caminho já vem pronto. Abra scripts/config.py e veja:
DRIVE_PASTA_ID = "1zJAPGUq1R5fG7YNHejEEaltxXUDOU4bu"
É a pasta da turma no Drive (o ID é o pedaço do link depois de /folders/):
https://drive.google.com/drive/folders/1zJAPGUq1R5fG7YNHejEEaltxXUDOU4bu
Plano B (se o download não funcionar): peça o arquivo cpgf_2025.zip ao professor, crie a pasta data/ na raiz do projeto e salve o arquivo dentro dela. O script percebe que o arquivo já está lá e pula o download. Mas tente o Drive primeiro.

### Passo 7: Criar o banco de dados

No MySQL Workbench: File > Open SQL Script... → sql/0_criar_banco.sql → clique no raio ⚡ (Execute). No painel de baixo devem aparecer só linhas verdes.

### Passo 8: Testar o ambiente

python scripts/0_testar_ambiente.py
Tudo precisa mostrar [OK]. Se aparecer [ERRO], leia a dica logo abaixo, corrija e rode de novo.

### Passo 9: Extrair os dados (camada Raw)

python scripts/1_extrair.py
Resultado esperado (o fim da saída):
202512_CPGF.csv: 21891 linhas

Pronto! 160799 linhas na camada RAW.
Rode uma segunda vez: o número continua 160.799 (isso se chama idempotência).

### Passo 10: Transformar os dados (camada Silver)

python scripts/2_transformar.py
Resultado esperado:
silver_orgao: 189 linhas
silver_unidade_gestora: 1215 linhas
silver_favorecido: 38482 linhas
silver_transacao: 160799 linhas
Antes de seguir, abra o 2_transformar.py e o transformacoes.py e responda para você mesmo: como o texto 1.500,50 vira número? Por que as tabelas "mãe" são carregadas primeiro? O que acontece com os códigos negativos?

### Passo 11: Desenhar o DER

O DER mostra as tabelas Silver, suas chaves e como se ligam.
Pelo MySQL Workbench (recomendado):

1. Menu Database > Reverse Engineer... (Ctrl+R) e avance com Next (informe a senha se pedir).
2. Marque o banco cartao_corporativo e avance.
3. Na tela de seleção de objetos, clique em Show Filter e deixe só as 4 tabelas silver\_....
4. Finalize. Arrume as caixas para as linhas não se cruzarem.
5. Menu File > Export > Export as PNG... e salve como docs/der.png.
   Você também pode desenhar no draw.io. O DER precisa mostrar:
   as 4 tabelas Silver com suas colunas;
   as PKs e FKs;
   as cardinalidades (1:N) das 3 ligações.
   No README, explique com suas palavras cada relacionamento e por que órgão × favorecido é uma relação N:N resolvida pela tabela de transação.

### Passo 12: Abrir o notebook e analisar (a parte principal)

1. No VS Code, instale as extensões Python e Jupyter (se ainda não tiver).
2. Abra notebooks/3_analise.ipynb.
3. No canto superior direito, clique em Select Kernel > Python Environments e escolha o .venv.
4. Rode as células de cima para baixo com Shift + Enter.
   Alternativa pelo navegador:
   jupyter notebook notebooks/3_analise.ipynb
   Como responder:

| Tipo                           | O que entregar                                                                                                              |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Pergunta de negócio (P1 a P15) | Consulta SQL + tabela + gráfico (título, eixos, legenda quando houver) salvo em PNG + conclusão de 2 a 3 frases com números |
| Investigação (I1 a I5)         | 2 ou mais consultas + 1 parágrafo interpretando + 3 evidências com números + 1 limite do que os dados não permitem afirmar  |
| Gold agregada                  | Consulta + tabela gold_gasto_orgao_mes + VIEW vw_gold_gasto_orgao_mes + explicação da diferença                             |
| Conclusão geral                | 3 principais achados, 1 recomendação e 1 limitação                                                                          |

Dicas para trabalhar: faça um bloco por vez; antes de escrever a conclusão, olhe a tabela e o gráfico; use o "✅ Confira" de cada pergunta para saber se está no caminho. No fim, use Restart e Run All para garantir que o notebook roda do começo ao fim, e salve (Ctrl+S) para os resultados ficarem gravados.

### Passo 13: Escrever o README

Abra o README.md (já vem o modelo com as seções) e preencha. Um README bem escrito:
é entendido por alguém que nunca viu o projeto;
tem frases claras, sem erros de português, com títulos, listas e blocos de código;
mostra o DER (docs/der.png) e pelo menos 3 gráficos da pasta graficos/;
traz instruções de execução que funcionam (teste seguindo o seu próprio texto);
conta os principais insights com números, não apenas "o gráfico mostra o gasto";
não contém senha nem dados pessoais.
Para ver como vai ficar, no VS Code use Ctrl+Shift+V (pré-visualização).

## 3. Entrega

1. Repositório no GitHub com o nome sugerido Projeto-Avaliativo-Modulo1-SeuNome, com o histórico de branches e commits (veja docs/guia_git.docx).
2. notebooks/3_analise.ipynb respondido e executado (com tabelas e gráficos visíveis).
3. Pasta graficos/ com os PNGs.
4. docs/der.png.
5. README.md completo.
6. Nenhum .env, .zip, .csv, data/ ou .venv no repositório.
7. Link submetido no AVA dentro do prazo informado na tarefa. Vale a data da última atualização do repositório; não altere o código depois da entrega até receber a nota.

## 4. Critérios de avaliação (0 a 10)

| Nº  | Critério                                | Nota | Para tirar a nota máxima                                                        |
| --- | --------------------------------------- | ---- | ------------------------------------------------------------------------------- |
| 1   | Git: branches e commits                 | 1,0  | Branches e commits distintos, com nomes padronizados                            |
| 2   | Pipeline e organização                  | 1,0  | Pipeline roda de ponta a ponta; pastas organizadas; sem senha nem dados no Git  |
| 3   | Diagrama entidade-relacionamento        | 1,0  | 4 tabelas, PK, FK, cardinalidades corretas e explicação no README               |
| 4   | README bem escrito                      | 1,0  | Claro, completo, com DER, gráficos, execução e insights                         |
| 5   | Gold agregada                           | 0,5  | Tabela e VIEW com JOIN + GROUP BY e a diferença explicada                       |
| 6   | Perguntas de negócio P1 a P15           | 2,5  | SQL correto, tabela e conclusão com números nas 15 perguntas                    |
| 7   | Gráficos                                | 1,0  | Tipo pedido, título, eixos nomeados, legenda e PNG exportado                    |
| 8   | Investigações I1 a I5 e conclusão geral | 2,0  | Parágrafo interpretativo, evidências com dados, limites e postura investigativa |
|     | Total                                   | 10,0 |                                                                                 |

Projetos com plágio (da internet ou de colegas) recebem nota 0. Você pode se inspirar em outras soluções, mas não copiar.

## 5. Erros comuns

| Erro                                                                    | Causa provável                                   | Como resolver                                                                                    |
| ----------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| python não é reconhecido                                                | Python instalado sem "Add to PATH"               | Reinstale marcando a caixinha (ou tente py --version)                                            |
| "a execução de scripts foi desabilitada"                                | Política do PowerShell                           | Veja as opções A, B e C do Passo 3                                                               |
| ModuleNotFoundError                                                     | .venv não ativado ou Passo 4 não rodou           | Ative o .venv e rode o Passo 4. No notebook, escolha o kernel .venv                              |
| [Errno 2] No such file or directory com aviso de "Long Path" no Passo 4 | Caminho da pasta do projeto longo demais         | Mova o projeto para C:\\projetos\\cpgf, apague a .venv e refaça os Passos 2 a 4 (veja o Passo 4) |
| 1045 Access denied                                                      | Senha errada no .env                             | Confira a senha no Workbench; sem aspas no .env                                                  |
| 2003 Can't connect to MySQL server                                      | MySQL desligado                                  | Serviços do Windows > MySQL80 > Iniciar                                                          |
| 1049 Unknown database                                                   | Faltou o Passo 7                                 | Rode o sql/0_criar_banco.sql no Workbench                                                        |
| "nao deu para baixar do Drive" ou "esperava 12 CSVs"                    | Sem internet ou problema na pasta do Drive       | Avise o professor e use o Plano B do Passo 6                                                     |
| .zip está corrompido                                                    | Download interrompido                            | Apague a pasta data/ e rode de novo                                                              |
| 1064 ... error in your SQL syntax no notebook                           | SQL incompleto ou vírgula sobrando antes do FROM | Leia a mensagem: ela mostra onde o erro começa                                                   |
| 'NoneType' object is not subscriptable                                  | A consulta daquela pergunta ainda está vazia     | Complete o SQL, rode a célula da consulta e depois a do gráfico                                  |
| name 'p5' is not defined                                                | A célula da consulta não foi rodada              | Rode as células de cima para baixo                                                               |
| Gráfico vazio ou sem salvar                                             | salvar_grafico ficou depois do plt.show()        | Salve antes do plt.show()                                                                        |
| git status mostra o .env                                                | .gitignore ausente ou com nome errado            | O nome precisa ser exatamente .gitignore                                                         |
