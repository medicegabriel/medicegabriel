# Gabriel Medice

Trabalho com Odoo na [Escodoo](https://github.com/Escodoo) e estudo Análise e Desenvolvimento de Sistemas na PUC Minas. Também crio e mantenho o Grimório F&M, um site para jogar RPG de mesa.

## Grimório F&M

[![Mesa virtual do Grimório F&M, com o mapa iluminado só onde um personagem enxerga e a ordem de combate ao lado](https://raw.githubusercontent.com/medicegabriel/grimorio-fm/main/docs/imagens/mesa-virtual.webp)](https://github.com/medicegabriel/grimorio-fm)

O site calcula as fichas, conduz o combate e tem um mapa em que cada jogador vê só o que o seu personagem enxerga. A interface é em React, o mapa em PixiJS, e as Salas online rodam no Supabase. Arthur Kyldare e Marcus Paulo trabalham comigo nele.

Dois arquivos mostram bem como ele funciona:

- [`afty-derive.js`](https://github.com/medicegabriel/grimorio-fm/blob/main/src/systems/afty/afty-derive.js) calcula os números da ficha e devolve cada um com as parcelas que o formam.
- [`salas.sql`](https://github.com/medicegabriel/grimorio-fm/blob/main/supabase/salas.sql) começa pelo modelo de ameaça da Sala e define, no banco, o que cada conta pode ler e gravar.

Dá para usar em [fichafm.com.br](https://fichafm.com.br), e o código está em [grimorio-fm](https://github.com/medicegabriel/grimorio-fm).

## Código Aberto em Odoo

Contribuo com a [OCA](https://github.com/OCA), a comunidade que mantém módulos livres para o Odoo. Até dezembro de 2026 foram [22 pull requests aceitos](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Amedicegabriel+org%3AOCA&type=pullrequests), 15 deles na [localização brasileira](https://github.com/OCA/l10n-brazil). Alguns:

- [Monitor de NF-e no Odoo 17](https://github.com/OCA/l10n-brazil/pull/5341): migração do módulo que baixa da SEFAZ as notas emitidas contra a empresa.
- [Loja virtual brasileira no Odoo 16](https://github.com/OCA/l10n-brazil/pull/5673): migração a partir da versão 14, com um nome novo para não colidir com o módulo da própria Odoo.
- [Download do DANFE](https://github.com/OCA/l10n-brazil/pull/5350): o anexo apontava para um registro que não existia, e o download dava erro 404.
- [Manifestação de documento sem chave de acesso](https://github.com/OCA/l10n-brazil/pull/5351): a chave vazia gerava uma consulta SQL inválida.

Na Escodoo, fiz [61 migrações](https://github.com/Escodoo/boardkit-addons/pulls?q=is%3Apr+is%3Amerged+author%3Amedicegabriel) de módulos do [BoardKit](https://github.com/Escodoo/boardkit-addons), um framework aberto de painéis para o Odoo, para as versões 16 e 19.

## Tecnologias

| Onde | Ferramentas |
|---|---|
| Odoo | Python, PostgreSQL, XML |
| Grimório F&M | JavaScript, React, PixiJS, Supabase, Cloudflare Workers |
