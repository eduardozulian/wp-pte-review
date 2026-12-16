# Skill para revisão de solicitações de PTE no WordPress (pt-BR)

Skill de referência para revisão de solicitações de PTE (Project Translation Editor) das traduções pt-BR do WordPress.org.

Documento operacional pra GTEs (Editores de Tradução Geral) da locale pt-BR que precisam avaliar se um candidato deve virar PTE de um plugin ou tema.

## Uso

O conteúdo operacional está em [`SKILL.md`](./SKILL.md), que cobre:

1. O que se espera na revisão, incluindo o checklist oficial do guia de GTE
2. Princípio de linguagem humana em qualquer output, sem jargão do formato `.po`
3. Fluxo de trabalho, incluindo as checagens automatizadas via grep
4. Formato de saída (resumo executivo + mensagem pronta ao candidato)
5. Limites e bom senso, incluindo nunca afirmar a origem de uma tradução

O detalhamento fica em [`references/`](./references/), lido sob demanda:

- [`po-export.md`](./references/po-export.md) — como localizar e exportar o `.po` do projeto em translate.wordpress.org
- [`review-checklist.md`](./references/review-checklist.md) — critérios de defeito técnico (bloqueantes), fluência, consistência terminológica, comportamento do código e convenções formais
- [`non-english-source-strings.md`](./references/non-english-source-strings.md) — o que fazer quando o texto original não está em inglês
- [`message-templates.md`](./references/message-templates.md) — tom da mensagem ao candidato e estilo por canal (Slack, fórum interno, fórum internacional, incluindo compatibilidade com o editor O2)
- [`glotpress-feedback.md`](./references/glotpress-feedback.md) — como usar o *Give feedback* (*Request changes*) direto no translate.wordpress.org quando autorizado pelo GTE

## Estrutura

```text
wp-pte-review/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── glotpress-feedback.md
│   ├── message-templates.md
│   ├── non-english-source-strings.md
│   ├── po-export.md
│   └── review-checklist.md
└── scripts/
    ├── glossary-check.py
    └── placeholder-check.py
```

## Requisitos

- `python3` (só biblioteca padrão) para os scripts em `scripts/`.
- `gettext` (`msgfmt`, `msgattrib`) para as contagens do `.po`: `brew install gettext`
  no macOS, `apt install gettext` no Debian/Ubuntu.

## Instalação no Claude Code

Clonar direto no diretório de skills:

```bash
git clone https://github.com/eduardozulian/wp-pte-review.git ~/.claude/skills/wp-pte-review
```

Esse é o único passo. O `git clone` cria os diretórios que faltarem, então funciona mesmo em uma instalação do Claude Code que nunca teve nenhuma skill. Pra atualizar depois, rodar `git pull` dentro de `~/.claude/skills/wp-pte-review`.

O clone precisa ser do repositório inteiro, não só do `SKILL.md`, porque o `SKILL.md` referencia os arquivos em `references/` e `scripts/`. O `SKILL.md` chama os scripts por `~/.claude/skills/wp-pte-review/scripts/`; se o clone for para outro lugar, o agente precisa ajustar esse caminho.

### Codex

O Codex lê skills de `~/.agents/skills/`. Para usar a mesma cópia nas duas ferramentas, criar um link simbólico depois do clone:

```bash
mkdir -p ~/.agents/skills && ln -s ~/.claude/skills/wp-pte-review ~/.agents/skills/wp-pte-review
```

### Antigravity

O Antigravity descobre skills globais em `~/.gemini/config/skills/` ou em pastas registradas em `~/.gemini/config/skills.json`. Para reaproveitar o mesmo clone de `~/.claude/skills/`, criar um link simbólico:

```bash
mkdir -p ~/.gemini/config/skills && ln -s ~/.claude/skills/wp-pte-review ~/.gemini/config/skills/wp-pte-review
```

Ou registrar a pasta inteira `~/.claude/skills` em `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    { "path": "~/.claude/skills" }
  ]
}
```

Depois disso, o Claude Code aciona a skill quando o pedido do usuário se encaixar no `description` (revisão de PTE pt-BR), ou por invocação direta com `/wp-pte-review`. Pode ser necessário reiniciar o Claude Code pra skill aparecer.

## Como referência humana

O `SKILL.md` e os arquivos em `references/` também funcionam como documento de leitura direta, sem necessidade de ferramenta. Toda a lógica de decisão está em prosa.

## Base

Handbook oficial da Equipe Brasileira de Tradução do WordPress: https://br.wordpress.org/team/handbook/traducao/

Guia de GTE: https://br.wordpress.org/team/handbook/traducao/equipe/gte/

Glossário pt-BR: https://translate.wordpress.org/locale/pt-br/default/glossary/

## Licença

GPL-2.0, seguindo o padrão do ecossistema WordPress.
