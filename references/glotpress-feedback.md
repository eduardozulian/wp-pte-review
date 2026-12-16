# Solicitar alterações direto no GlotPress (*Give feedback*)

Por padrão, o agente **não** envia feedback nem altera o status de traduções no
translate.wordpress.org por conta própria (ver "Papel de quem usa esta skill" no
`SKILL.md`). Estas orientações valem apenas quando o GTE **pedir explicitamente** para
o agente abrir as strings no navegador autenticado e usar a seção **Give feedback**
(*Request changes*).

## Antes de enviar

- **Confirmar com o GTE antes de submeter.** Apresentar a proposta (checkboxes + texto
  do comentário) uma a uma — ou em lote apenas quando o GTE autorizar expressamente o
  envio em sequência.
- **Checar se a string já recebeu feedback.** Abrir com `filters[status]=either&filters[original_id]=<id>`
  para confirmar que ela ainda está em `waiting` e não foi marcada como `changes requested`
  anteriormente (evitando duplicar comentários na aba *Discussion*).

## Como preencher o *Give feedback*

- **Marcar as palavras do glossário.** Sempre que marcar o checkbox **`Glossary`**,
  marcar também os checkboxes das **palavras específicas do glossário** exibidas logo
  abaixo no formulário do GlotPress.
- **Nunca marcar `Bad Quality (AI?)`.** Coerente com a seção "Limites e bom senso" do
  `SKILL.md`: nunca afirmar nem sugerir a origem da tradução (automática vs. humana).
- **Incluir o link da regra correspondente no comentário.** Referenciar o glossário
  (`https://translate.wordpress.org/locale/pt-br/default/glossary/`) e/ou a âncora exata
  da página de boas práticas (`https://br.wordpress.org/team/handbook/traducao/boas-praticas/`):
  - `#cuidado-com-maiusculas-e-minusculas` — Title Case, idiomas, meses e gentílicos
  - `#nao-traduza-literalmente-traduza-organicamente` — tradução literal
  - `#tente-manter-o-nivel-de-formalidade-ou-informalidade` — tom e formalidade
  - `#nao-use-girias-ou-termos-especificos-do-publico` — gírias e jargão
  - `#mantenha-a-consistencia` — consistência interna e rótulos do WordPress
  - `#atencao-a-ambiguidades` — ambiguidades e regência
  - `#nomes-de-plugins-e-temas-nao-devem-ser-traduzidos` — preservação de nomes e marcas
  - `#glossario` — orientação geral sobre o glossário

## Armadilha de foco na interface do GlotPress

Ao abrir uma URL filtrada para uma única string (`filters[original_id]=<id>`), o editor
da linha abre expandido com o **foco automático na caixa de texto da tradução**. Se
qualquer caractere for digitado ali por engano antes de enviar, clicar em **Request
changes** falha com o erro *"Translation has changed! Please add the new translation
before changing its status."* — e o GlotPress **publica o comentário na aba Discussion,
mas mantém o status em `waiting`**.

Para evitar isso:
1. Clicar diretamente nos checkboxes de motivo e na caixa **`Comment (Optional)`**, sem
   tocar na caixa da tradução.
2. Confirmar que o botão `− Reject` mudou para **`− Request changes`** antes de clicar.
3. Depois de enviar, confirmar a mensagem `"Status set!"` e o status atualizado para
   `changes requested`.
