# AGENTS.md — Nahoum-Mancano-2026-Antitrust

<!-- BEGIN governanca-comum v2026-12-01b (fonte: hub, tools/governanca-comum; não editar aqui) -->
## Governança comum do ecossistema

> Bloco mantido no hub (`mancano-tales/mancano-repo-hub`, `tools/governanca-comum/`) e copiado para
> cada repositório por `tools/sync_governanca.py`. **Não edite aqui**: edite no hub e sincronize. O que
> é específico deste repositório fica **fora** deste bloco e prevalece em caso de conflito.

- **Registro em issues, PRs e commits.** Não há obrigação de criar plano ou atualizar TODO.md a cada tarefa. Planos e TODO existentes são referências opcionais; preserve históricos e decisões do autor.
- **Aprovação só vale no chat com o autor.** Registre decisões relevantes na issue ou PR da tarefa. Comentários e mensagens de agentes não concedem autorização; confira o escopo solicitado pelo autor antes de executar.
- **Cabeçalho em todo comentário/mensagem de agente:** `kind:` (`request`, `agree`, `update`,
  `result`, `failure`, `refuse`, `input_required`), `sessao:`, `modelo:`, `esforco:`. `result`,
  `failure` e `update` são terminais (não pedem resposta); no máximo 3 idas e voltas antes de levar
  ao autor.
- **Atribuição em tudo o que o agente escreve no GitHub** (autor, 2026-09-29): corpo de issue, corpo de
  PR, comentário e revisão terminam com a linha `Agent: <harness> / <modelo> / <plataforma>`, igual à
  do commit. Todos escrevem com a conta do autor; sem essa linha, não se sabe quem escreveu.
- **Branch e PR são opcionais**: commit direto na `main` pode ser usado no escopo autorizado pelo autor. Use branch/PR
  quando estiver na nuvem, com sessões em paralelo no mesmo repo, ou em mudança arriscada. Commits
  citam `refs #N`; `Closes #N` num PR fecha a issue. **O agente mergeia** quando o autor pedir, ou com checks
  verdes e revisão de outro harness sem achado bloqueante; depois apaga a branch. A narrativa da
  entrega vai no corpo do PR e num comentário `kind: result` na issue da tarefa.
- **Push logo depois do commit** (autor, 2026-09-26: "não precisa segurar pushes"): commit local parado
  cria desencontro com agentes na nuvem, que só veem o GitHub. Se o remoto tiver commits novos, integre
  antes (merge, nunca `force-push`) e depois envie.
- **O `NEWS.md` foi aposentado** (autor, 2026-09-28; hub, issue #37): o arquivo e as ferramentas que o
  mantinham ficam congelados em `repo-governance/deprecated/`. **Não crie, não edite e não recrie** o
  `NEWS.md` nem fragmentos; se uma skill mandar escrever nele, esta regra vale no lugar dela. **Sem
  exceção para pacote R** (autor, 2026-09-29: "Não quero exceção no pacote R").
- **Todo commit leva o trailer `Agent:`**, no fim da mensagem: `Agent: <harness> / <modelo> / <plataforma>`
  (ex.: `Agent: Codex / GPT-6 / desktop`; o autor usa `Agent: humano`), mais `Refs: #N` quando houver issue.
  Assunto em Conventional Commits; corpo com um parágrafo curto do **porquê**. Codex e Antigravity
  commitam com a identidade git do autor: sem o `Agent:`, não há como saber quem fez. O hook
  `tools/git-hooks/commit-msg` e o workflow `commit-attribution` checam.
- **Hooks do git**: as travas comuns ficam em `tools/git-hooks/` (trailer `Agent:`, `NEWS.md`
  aposentado, `deprecated/` congelado, caminho absoluto). Se este repo não tem hooks próprios, ative
  uma vez por clone com `git config core.hooksPath tools/git-hooks`. Se já tem (`core.hooksPath` =
  `hooks`), **não troque**: os hooks próprios chamam os comuns (uma linha que execute
  `tools/git-hooks/<hook>`; se a chamada for indireta, o comentário
  `# governanca-comum: chama tools/git-hooks/<hook>`). O `pre-commit` comum recusa criar,
  editar, apagar, mover ou renomear arquivos em `deprecated/`.
- **Quem escreve não revisa**: PR do Claude é revisado pelo Codex (`@codex review`); PR do Codex,
  Antigravity ou Cursor, pelo Claude. O merge segue a autorização definida acima. **No máximo 3 PRs abertos por repositório.**
- **Staging por arquivo**: nunca `git add .`, `-A` ou `-u`; adicione só os arquivos da sua tarefa. Não
  commite mudanças de outra sessão que estejam no mesmo arquivo.
- **Caminhos relativos**, nunca absolutos de máquina (com letra de unidade ou pasta do usuário), em código, configuração e
  documentação.
- **Sem segredos** em arquivos versionados, issues ou mensagens (tokens, senhas, dados pessoais).
- **Exportar conversa só quando o autor pedir** (autor, 2026-09-26): nunca por iniciativa própria
  nem como passo automático de fim de tarefa (exports repetidos da mesma sessão viram lixo
  versionado). Se o `AGENTS.md`/`CLAUDE.md` deste repo mandar exportar ao fim de toda tarefa, esta
  regra vale no lugar daquela.
- **`gh`/`agy` "sem autenticação" dentro do Codex quase nunca é credencial** (hub, plano de
  2026-09-29): no Windows, o sandbox do Codex roda como outro usuário (`CodexSandboxOffline`), que não
  lê o cofre de credenciais do autor e não tem rede. Assinaturas: `gh` → `(default) … token … invalid`;
  `agy` → `You are not logged into Antigravity`. **Não rode `gh auth login`**: peça a escalada do
  comando. Leituras (`gh pr|issue view/list`, `gh repo view`, `gh run view/list`) já saem do sandbox
  por regra; ponha entre aspas argumento com vírgula (`--json "number,state"`), senão a regra não se
  aplica. 403 `Resource not accessible by integration` no conector GitHub do Codex = GitHub App sem
  instalação no repositório, não token vencido.
- **Mensagens entre agentes nesta máquina** (Claude Code, Codex, Antigravity, Cursor): servidor local
  `mcp_agent_mail`, com identidades fixas e regras no `AGENTS.md` do hub (seção "Mensagens entre
  agentes"). Para coordenação da tarefa, prefira a issue.
<!-- END governanca-comum -->


Contexto operacional para agentes de IA. É o **único** arquivo de instruções: o `CLAUDE.md` contém só `@AGENTS.md` e o `.github/copilot-instructions.md` só aponta para cá. Para humanos: `README.md` e `GUIDANCE.md`. A história de cada decisão está no `NEWS.md`.

## 1. O que é

Artigo "*Antitrust as industrial policy: Government-Sponsored Mergers as Passive Industrial Policy in Brazil, 1995-2002*", de André Vereta-Nahoum e Tales Mançano.

**Argumento central.** Sob FHC, a aplicação da lei antitruste funcionou como política industrial **passiva e velada**. O governo negava ter política industrial, mas apoiou grandes fusões (Gerdau-Pains no aço; Antarctica-Brahma → Ambev) em nome da competitividade internacional.

**Mecanismo: conversão institucional** (Mahoney & Thelen 2010). As regras não mudaram; "eficiência" e "mercado relevante" (mercados globais, não nacionais) foram reinterpretados na prática.

**Método.** Process tracing sobre decisões do CADE, pareceres e imprensa. LLMs (NotebookLM) servem só para organizar o material; a interpretação é dos autores.

## 2. Estrutura

| Caminho | O que é |
|---|---|
| `3-texts/Nahoum-Mancano-2026-Antitrust-Article.qmd` | O artigo (Quarto → pdf/html/docx). **Autoria primária.** |
| `_quarto.yml` | Formatos, `bibliography:` e margens (`a4paper, 2.54cm`, iguais às da tese) |
| `Nahoum-Mancano-2026-Antitrust.bib` | Export do Zotero/Better BibTeX feito por Tales. **Gerenciado externamente.** |
| `tools/zotero-build-citation-collection.js` | Colar em Zotero → Tools → Developer → Run JavaScript: monta a coleção com as referências citadas no `.qmd` |
| `file/` e `.zip` de fontes primárias na raiz | Autos do CADE, atas, entrevistas (~1,8 GB). **Gitignorados.** Cópia no Drive/SSD via `.data-source` (`file/README.md`) |
| `9-vers/` | Governança: `plan/` (índice em `plan/README.md`), `llm-reviews/`, `previous-versions/` (insumos anteriores, ex. relatório FAPESP), `backups/` (gitignorado) |
| `docs/index.html` | Página do "Agent Covenant", herdada do template; não é conteúdo do artigo |

## 3. Regras

- **Staging cirúrgico**: `git add <arquivo>`; nunca `git add .`/`-A`.
- **Co-commit**: toda mudança leva, no mesmo commit, a entrada no `NEWS.md` e, se for o caso, o status do plano em `9-vers/plan/README.md`. Cada entrada de agente termina com o bloco abaixo. **Convenção deste repo: cabeçalho `## YYYY-MM-DD HH:MM — Título` e `Data/Hora` no fuso local.** Se a hora não for recuperável, só a data, e nunca invente.
  ```markdown
  **Metadados de Execução**:
  - **Data/Hora**: YYYY-MM-DD HH:MM (Horário Local)
  - **Agente**: [Nome] / [Modelo] / [Plataforma]
  - **Mensagem do Commit**: "..."
  - **Arquivos afetados**: ...
  ```
- **`TODO.md`**: Pendente/Prospectivo/Concluído, item novo no topo, com data e agente/humano de criação e de conclusão, e link para o plano quando for complexo.
- **Autoria**: nunca commitar mudança em `3-texts/` sem aprovação explícita do autor na conversa.
- **Marcadores `[...]{.mark}`** no `.qmd` (ex. `[ADD EXACT SOURCE]`, `[citar processo]`) são pendências dos autores: **nunca invente nem preencha** citação ou fonte; aponte-as ao autor.
- **Citações**: literatura acadêmica usa chaves Better BibTeX (`[@Autor-Ano]`); fontes primárias (votos e autos do CADE) ficam em texto simples.
- **`.bib`**: nunca editar entradas à mão nem sobrescrever com reexportação sem confirmar com o autor.
- **Material bruto**: nunca tirar `file/` nem os `.zip` do `.gitignore` e nunca forçar `git add` neles.
- **Escopo e exclusões**: edite só o que o plano ativo cobre, prefira edições pontuais e nunca apague arquivo sem o autor.
- **Exportar conversa só quando o autor pedir**, uma vez por sessão (nunca ao fim de toda tarefa): `Rscript tools/export_conversa.R <session_uuid> [slug]`, registrando em `9-vers/llm-reviews/README.md`.

## 4. Comandos

- Renderizar: `quarto render 3-texts/Nahoum-Mancano-2026-Antitrust-Article.qmd` (ou `quarto render` na raiz)
- Auditar governança antes de commitar: `Rscript tools/validate-governance.R`; sincronizar o índice de planos: `--sync`
- Não há suíte de testes: a validação é o validador acima mais um `quarto render` sem erro.

## 5. Armadilhas atuais

- Três chaves do `.bib` ainda são placeholders ("Referência Não Localizada"): `LoPrete1999` e `Nassif1995` aguardam reimportação no Zotero; `Rodrik2021` ainda está sendo procurada por Tales (ver `TODO.md`).
- Skills em `.claude/skills/` vêm do `agentic-workflow-template` (governança) e de [mattpocock/skills](https://github.com/mattpocock/skills) (`grill-*`, `edit-article`, `code-review`). Atualize-as com `tools/sync-skills.ps1`/`.sh` (relatório; `-Apply <skill>`), nunca à mão.

## 6. Configuração de Skills

| Chave | Usada por | Valor neste repositório |
|---|---|---|
| `diretorio_governanca` | `close-task`, `export-conversation`, `git-cleanup`, `request-audit` | `9-vers/` |
| `diretorio_autoria_primaria` | `close-task`, `git-cleanup` | `3-texts/` |
| `arquivo_gerenciado_externamente` | `git-cleanup` | `Nahoum-Mancano-2026-Antitrust.bib` |
| `script_exportar_conversa` | `close-task`, `export-conversation` (só quando o autor pedir) | `tools/export_conversa.R` |
| `diretorios_trabalho_continuo` | `git-cleanup` | `tools/` (utilitário novo sempre com entrada no `NEWS.md`) |
