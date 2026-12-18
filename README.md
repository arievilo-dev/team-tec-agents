# Dev & Data Squad — kit de agentes para Claude Code e Antigravity

**PO/PM:** Davidson Oliveira (humano — não é um agente)

## O que tem aqui

```
dev-data-squad/
├── AGENTS.md            ← regras do squad (fonte única, lida pelo Antigravity)
├── CLAUDE.md            ← importa o AGENTS.md (@AGENTS.md) + ajustes do Claude Code
├── .claude/
│   ├── agents/          ← 9 especialistas (subagentes do Claude Code)
│   └── skills/          ← 6 modos: /squad-plan, /squad-build, /squad-fix, /squad-data, /squad-review, /squad-pentest
└── .agents/
    ├── agents/          ← os mesmos 9 especialistas (formato Antigravity)
    └── skills/          ← os mesmos 6 modos (formato Antigravity)
```

Ao ser usado em um projeto, o squad cria e lê a pasta `docs/` do projeto: `docs/plans/` (planos aprovados), `docs/adr/` (decisões de arquitetura), `docs/metrics/` (métricas aprovadas), `docs/api/` (contratos) e `docs/security/` (relatórios de pentest). As provas de conceito do `cybersec` ficam em `security/poc/`.

## Instalação em um projeto

Copie **o conteúdo** da pasta `dev-data-squad/` para a raiz do seu projeto (as pastas `.claude` e `.agents` começam com ponto e podem ficar ocultas: no Windows, ative "Itens ocultos" na aba Exibir do Explorador de Arquivos; no macOS, use `Cmd+Shift+.` no Finder). Depois, faça commit no git para versionar junto com o código.

Se o projeto já tiver um `CLAUDE.md` ou `AGENTS.md`, não sobrescreva: acrescente o conteúdo ao final do arquivo existente.

Para usar **só uma das ferramentas**, copie apenas a pasta dela:
- Claude Code: `AGENTS.md`, `CLAUDE.md` e `.claude/`
- Antigravity: `AGENTS.md` e `.agents/`

### Instalação global (todos os projetos)
No Windows, `~` é a sua pasta de usuário (ex.: `C:\Users\<você>\.claude\`).

- **Claude Code:** copie `.claude/agents/*` para `~/.claude/agents/` e `.claude/skills/*` para `~/.claude/skills/`.
- **Antigravity:** copie `.agents/skills/*` para `~/.gemini/antigravity/skills/`, `.agents/agents/*` para `~/.gemini/config/agents/` e o `AGENTS.md` para `~/.gemini/AGENTS.md`.

As regras (`AGENTS.md`) têm uma seção 9 com o contexto do projeto. Por isso, o ideal é deixá-las **por projeto**, mesmo que os agentes fiquem globais.

## Como usar

| Você quer… | Claude Code | Antigravity |
|---|---|---|
| Planejar algo novo | `/squad-plan criar módulo de assinaturas` | "use a skill squad-plan para criar o módulo de assinaturas" |
| Executar o plano aprovado | `/squad-build docs/plans/<arquivo>.md` | "rode o squad-build com o plano docs/plans/…" |
| Corrigir um bug | `/squad-fix erro 500 ao salvar pedido sem endereço` | "squad-fix: erro 500 ao salvar…" |
| Pergunta de dados / ML | `/squad-data por que o churn subiu em novembro?` | "squad-data: por que o churn subiu…" |
| Revisar algo existente | `/squad-review src/api/` | "squad-review em src/api/" |
| Pentest com correção e reteste | `/squad-pentest módulo de autenticação` | "squad-pentest no módulo de autenticação" |

Também dá para chamar um especialista direto: "peça ao **data-analyst** para definir a métrica de cliente ativo".

### Pen-tester pessoal (`cybersec`)
Use `/squad-pentest <alvo>` para o ciclo completo (escopo → sua autorização → ataque → triagem com você → correção → reteste), `/squad-review` para só um relatório, ou chame direto: "peça ao **cybersec** um pentest do módulo de autenticação". Por padrão ele só ataca **o repositório e o ambiente local** do projeto, sem testes destrutivos. Para staging, domínios, IPs ou produção, ele devolve uma proposta de escopo e espera a sua autorização. Ele não corrige o código: entrega achados com CWE/CVSS, PoC e plano de remediação, e faz o reteste depois da correção.

### Como funcionam as perguntas para você
1. Os especialistas rodam em contexto isolado e **não falam com você diretamente**. Eles devolvem as dúvidas no campo **❓ PENDÊNCIAS PARA O PO**.
2. O orquestrador (sessão principal) junta as pendências e pergunta no formato **❓ DECISÃO NECESSÁRIA — @Davidson**, com opções e recomendação.
3. O fluxo para (⏸️) até você responder. Na volta, ele retoma de onde parou.

## Permissões por papel

| Papel | Edita arquivos | Roda comandos | Observação |
|---|---|---|---|
| arch | ✅ (docs, ADRs, contratos) | ❌ | pesquisa na web |
| backend / frontend / data-eng / devops | ✅ | ✅ | |
| data-analyst | ✅ (docs, SQL) | ✅ (queries) | instruído a não mexer em código da aplicação |
| data-scientist | ✅ | ✅ | pesquisa na web |
| qa | só cria arquivos novos (testes) | ✅ | **não edita** o código do autor; reporta e veta |
| cybersec | só cria arquivos novos (relatórios, PoCs, testes de segurança) | ✅ | **não edita** o código do autor; pesquisa CVEs na web (Claude Code); ataca só o escopo autorizado e veta |

Os limites de "o que cada um pode alterar" dependem em parte das instruções: quem tem acesso ao terminal tecnicamente consegue escrever arquivos por ele. Para travas rígidas, use as permissões da própria ferramenta (ex.: `permissions` no `.claude/settings.json`).

## Personalização rápida
- **Modelo por agente (Claude Code):** adicione `model: opus` (ou `sonnet`, `haiku`) no frontmatter. Ex.: `opus` para `arch`, `qa` e `data-scientist`.
- **Modelo por agente (Antigravity):** `model: pro` ou `model: flash`.
- **Que os modos também disparem sozinhos (Claude Code):** remova `disable-model-invocation: true` do `SKILL.md`. Hoje eles só rodam quando você chama.
- **Novo especialista:** crie `<nome>.md` em `.claude/agents/` e `.agents/agents/` seguindo o mesmo modelo e adicione-o na tabela da seção 5 do `AGENTS.md`.

## Observações sobre o Antigravity
- Os nomes de ferramenta usados (`read_file`, `write_file`, `edit_file`, `run_command`, `send_message`) são os da documentação de subagentes de dez/2026. A documentação avisa que um nome de ferramenta errado pode travar o subagente. Se o Antigravity atualizar os nomes, ajuste o campo `tools`.
- Não coloque `.agents/` no `.gitignore`: isso impede o Antigravity de descobrir os arquivos. Se quiser mantê-los só locais, use `.git/info/exclude`.
