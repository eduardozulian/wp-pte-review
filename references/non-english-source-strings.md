# Texto original (`msgid`) em idioma não-inglês

Em alguns projetos o autor do plugin/tema escreveu o texto original em português (ou
outro idioma que não inglês) em vez de en_US. Isso é uma decisão/problema de i18n do
autor, não do tradutor — mas vale duas situações distintas, que mudam a resposta ao
candidato:

- **Se o autor não pretende disponibilizar o plugin em outros idiomas**: PTE não é
  necessário nesse cenário. O WordPress trata o texto original como se fosse en_US: ele
  é exibido em sites em inglês e em qualquer idioma que não tenha tradução. Um plugin
  escrito em português já aparece em português sem tradução nenhuma, então um PTE pt-BR
  não teria o que fazer enquanto o texto original não estiver em inglês.
- **Se o autor quer o plugin disponível em múltiplos idiomas**: é necessário primeiro
  corrigir o texto original no código para en_US. O pedido de PTE fica pendente disso —
  aprovar PTE num projeto cujo texto-fonte ainda não é traduzível não resolve nada na
  prática.

Em ambos os casos, ao comunicar ao candidato, enquadrar como **opções pra ele escolher**,
não como bloqueio arbitrário. Referência de precedente real da comunidade (thread do
Slack #polyglots, onde um pedido foi negado pelo mesmo motivo, com explicação técnica
detalhada): https://wordpress.slack.com/archives/C02RP50LK/p1783626440167259

Isso não invalida a revisão do restante do arquivo: mesmo com o texto original em
português, ainda avaliamos se a tradução manteve ou degradou a gramática, o tempo verbal e
o sentido do original. Mudanças de "Adiciona" para "Adicionado", por exemplo, são erro do
tradutor mesmo que a string já estivesse em PT.

## Cenários híbridos comuns em plugins de autores brasileiros

- **Interface já passada para inglês, mas com tradução embutida no pacote do plugin:**
  acontece de o autor internacionalizar o código para en_US depois do pedido inicial (ou
  desde o início) e empacotar os arquivos de tradução `pt_BR` dentro do próprio `.zip` do
  plugin, deixando o subprojeto `Stable` em 0% no GlotPress enquanto envia sugestões só no
  `Stable Readme`. Nesse caso, vale orientar o autor a importar a tradução do `Stable`
  também no GlotPress: assim o WordPress.org gera e entrega os pacotes de idioma oficiais
  automaticamente, sem precisar embutir traduções no plugin.
- **Seção em português misturada dentro de um `readme.txt` em inglês:** quando o readme
  original traz blocos inteiros em português no meio do texto em inglês, essas strings
  acabam duplicadas na tabela de tradução. Orientar o autor a manter o `readme.txt`
  original inteiramente em inglês e gerenciar a versão em português pelo GlotPress.
