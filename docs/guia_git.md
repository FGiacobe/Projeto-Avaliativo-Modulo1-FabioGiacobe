# Guia de Git para o projeto
O Git guarda o histórico do projeto: cada commit é uma "foto" do código naquele momento e cada branch é uma linha de trabalho separada. Versionamento vale 1,0 ponto: branches e commits distintos, com nomes padronizados.
## 1. Configuração (uma vez só no computador)
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"
## 2. Começando o repositório (dentro da pasta do projeto)
git init -b main
git status
✅ Antes do primeiro commit: o git status não pode listar .env, .venv/ nem data/. Tira-teima:
git check-ignore -v .env
Deve responder com a linha do .gitignore. Se não responder nada, não faça commit ainda.
Primeiro commit:
git add .
git commit -m "chore: estrutura inicial do projeto"
Crie um repositório vazio no GitHub (sem README e sem .gitignore) e conecte:
git remote add origin https://github.com/SEU_USUARIO/Projeto-Avaliativo-Modulo1-SeuNome.git
git push -u origin main
## 3. Padrão de nomes
### Branches: tipo/o-que-faz
Minúsculas, com hífen, sem espaço e sem acento.

| Prefixo | Quando usar | Exemplo |
| --- | --- | --- |
| feature/ | funcionalidade nova | feature/bloco1-quando-e-quanto |
| fix/ | correção de erro | fix/grafico-do-trimestre |
| docs/ | só documentação | docs/readme-e-der |

### Commits: tipo: descrição curta no presente

| Tipo | Quando usar | Exemplo |
| --- | --- | --- |
| feat | algo novo funcionando | feat: responde p4 top 10 orgaos |
| fix | corrigiu um erro | fix: ajusta filtro das compras nao sigilosas |
| docs | README, DER, comentários | docs: adiciona diagrama entidade-relacionamento |
| chore | arrumação | chore: ignora arquivos temporarios |

Regras de ouro: um commit = uma ideia; descreva o que mudou (nada de "alterações" ou "final2"); faça commits ao longo do trabalho, não tudo no último dia.
## 4. O ciclo de trabalho (repita para cada funcionalidade)
git switch main                          # 1. volte para a main
git switch -c feature/nome-da-tarefa     # 2. crie a branch da tarefa
# ... edite os arquivos e SALVE ...
git status                               # 3. veja o que mudou
git add notebooks/3_analise.ipynb graficos/   # 4. escolha o que entra
git commit -m "feat: descricao curta"    # 5. salve a "foto"
git switch main                          # 6. volte para a main
git merge feature/nome-da-tarefa         # 7. traga o trabalho para a main
git push                                 # 8. envie para o GitHub
git push origin feature/nome-da-tarefa   # 9. envie a branch (para aparecer no GitHub)
Para se localizar:
git status                 # o que mudou e em qual branch estou
git branch                 # lista as branches (* = a atual)
git log --oneline --graph  # historico resumido
## 5. Sugestão de branches deste projeto

| Branch | O que fazer | Commits sugeridos |
| --- | --- | --- |
| feature/pipeline | rodar o pipeline e ajustar o que precisar | chore: configura o ambiente |
| feature/bloco1-quando-e-quanto | P1, P2, P3 e I1 | um commit por pergunta |
| feature/bloco2-quem-gasta | P4, P5, P6 e I2 | um commit por pergunta |
| feature/bloco3-quem-recebe | P7, P8, P9 e I3 | um commit por pergunta |
| feature/bloco4-como-e-quando | P10, P11, P12 e I4 | um commit por pergunta |
| feature/bloco5-transparencia | P13, P14, P15 e I5 | um commit por pergunta |
| feature/gold-e-conclusao | Gold agregada e conclusão geral | feat: cria tabela e view gold |
| docs/readme-e-der | DER e README | docs: adiciona der e docs: escreve o readme |

⚠️ Como todas as perguntas ficam no mesmo notebook, termine uma branch (commit e merge) antes de começar a próxima. Isso evita conflitos.
## 6. O que nunca entra no Git
.env, .venv/, data/, *.zip, *.csv.
## 7. Erros comuns

| Situação | O que fazer |
| --- | --- |
| Commitei o .env sem querer | Avise o professor; troque a senha do MySQL e tire o arquivo do histórico |
| fatal: not a git repository | Você não está na pasta do projeto, ou faltou o git init |
| Please tell me who you are | Faltou a configuração da seção 1 |
| LF will be replaced by CRLF | Aviso do Windows; pode ignorar |
| nothing to commit | Arquivo não salvo, ou já commitado; confira com git status |
| CONFLICT no merge | Peça ajuda ao professor; não apague o notebook |
| Alterei na branch errada | Antes de commitar: git stash, git switch para a branch certa, git stash pop |
