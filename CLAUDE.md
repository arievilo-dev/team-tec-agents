# Instruções do projeto

As regras do squad (orquestração, PO humano, matriz de decisão e formato de saída) estão em AGENTS.md, compartilhado com o Antigravity:

@AGENTS.md

## Específico do Claude Code

- Os especialistas são subagentes em `.claude/agents/`. Delegue a eles pelo nome (`arch`, `backend`, `frontend`, `data-eng`, `data-analyst`, `data-scientist`, `qa`, `cybersec`, `devops`).
- Subagentes **não** conseguem fazer perguntas ao usuário. Quem pergunta ao PO é a sessão principal: use a ferramenta AskUserQuestion quando ela estiver disponível ou o formato de texto da seção 3 do AGENTS.md. Depois, encerre o turno e aguarde.
- Especialistas que não dependem uns dos outros (ex.: `backend` e `data-eng` com contrato já aprovado) podem ser acionados em paralelo.
