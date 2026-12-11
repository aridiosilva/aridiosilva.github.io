# Homepage de Aridio Silva

[English — padrão](README.md) | **Português**

Repositório-fonte de [aridiosilva.com](https://aridiosilva.com), homepage pessoal de pesquisa e arquivo público de Aridio Silva. O site documenta trabalhos sobre arquitetura de sistemas de IA, IA autônoma e distribuída, sistemas multiagentes, segurança de IA, Zero Trust, GRC contínuo e o projeto de pesquisa SGAEIA.

## Escopo do repositório

O site reúne:

- as páginas iniciais pessoal e da SGAEIA;
- a SGAEIA Research Series e as páginas de leitura integral das publicações;
- edições bilíngues de infográficos, com inglês como padrão e português como edição localizada;
- o catálogo de Challenges e as páginas dos projetos;
- perfis do pesquisador e do projeto, identificadores persistentes e canais de distribuição;
- acessibilidade, navegação responsiva, metadados estruturados, Analytics e arquivos de descoberta para robôs e LLMs.

## Estado atual registrado

A atualização consolidada mais recente é de **11 de dezembro de 2026**. O repositório registra:

- **91 páginas HTML públicas** usando o sistema compartilhado de navegação e rodapé;
- publicações da SGAEIA Research Series até o **Artigo 25**;
- infográficos bilíngues até o **Info_021**;
- o relatório de defeitos do harness Gemma 4 em [inglês](https://aridiosilva.com/publications/gemma-4-harness-defect-report/) e [português](https://aridiosilva.com/publications/gemma-4-harness-defect-report/pt/);
- o índice **Challenges** e quatro desafios bilíngues, até [**Generalist Gaming Agent (Challenge 004)**](https://aridiosilva.com/challenges/challenge004/pt/);
- inglês como edição padrão e `x-default` dos conteúdos bilíngues;
- `hreflang` recíproco entre as edições em inglês e português;
- carregador GA4 compartilhado, com configurações padrão de armazenamento voltadas à privacidade;
- descoberta coordenada por `sitemap.xml`, `robots.txt` e `llms.txt`;
- o perfil Academia.edu em todos os rodapés HTML, depois de Medium e antes de DEV Community.

## Arquitetura e convenções de publicação

### Idiomas e URLs

- Inglês é a edição padrão.
- As edições em português usam um caminho `/pt/` quando há página localizada.
- Páginas bilíngues fornecem URLs canônicas, declarações `hreflang` recíprocas e `x-default` em inglês.
- A navegação visível de idiomas deve permanecer disponível no conteúdo localizado.

### Analytics, segurança e privacidade

- As páginas HTML públicas carregam exatamente uma vez o script compartilhado `/assets/analytics-consent.js?v=20261011`.
- A propriedade GA4 registrada é `G-MXMJ7Z3LS7`.
- O armazenamento de Analytics e publicidade é negado por padrão; a implementação evita carregadores `gtag.js` duplicados.
- As regras da Content Security Policy permanecem restritivas e autorizam explicitamente apenas os serviços necessários ao site.
- Links externos abertos em nova aba usam a proteção apropriada `noopener`/`noreferrer`.

### Acessibilidade e responsividade

- Cabeçalhos, menus, cards, carrosséis, controles de leitura e rodapés compartilhados oferecem acesso por teclado e foco visível.
- Imagens e figuras editoriais usam texto alternativo e dimensões responsivas.
- Tabelas e mídias largas usam overflow controlado, sem forçar rolagem horizontal no nível da página.
- Preferências de movimento reduzido e layouts móveis são preservados pelo sistema compartilhado de estilos.

### Requisitos de descoberta

Cada nova página pública ou tradução deve ser refletida, quando aplicável, em:

- metadados canônicos e de idioma;
- dados estruturados e metadados de citação;
- índice público correspondente;
- `sitemap.xml`;
- `llms.txt`;
- `robots.txt`;
- log operacional de alterações.

## Log consolidado de alterações

Esta seção resume os registros detalhados existentes em [`docs/logs/`](docs/logs/). Esses arquivos continuam sendo a fonte oficial para evidências de implementação, hashes, inventários individuais de arquivos, resultados de validação e estado histórico do repositório.

### Setembro de 2026

- **22 de setembro — baseline de descoberta acadêmica, segurança e Analytics.** Foram adicionados reforços de segurança e recursos de comunicação de vulnerabilidades, descoberta para robôs, buscadores e LLMs, links do Artigo 3, medição GA4 orientada à privacidade e um catálogo voltado ao Google Scholar com doze páginas de publicação endereçáveis individualmente. O baseline de implantação registrado foi o commit `e1ff892c369489bc35004df36cdc0a19ca11bdde` no branch `main`.
- **25 de setembro — atualizações de descoberta dos Artigos 13 e 14.** Foram ampliados a homepage, a página SGAEIA, o índice de publicações, as páginas individuais de leitura, o sitemap e os registros de descoberta para LLMs; os links externos de leitura foram padronizados para abrir em nova aba.
- **28 de setembro — Artigo 15.** A publicação foi adicionada às superfícies da homepage e aos arquivos de descoberta, preservando o layout estabelecido, a identidade do projeto e os links do pesquisador.
- **30 de setembro — leitura integral e acessibilidade dos Artigos 1 e 2.** Foram criadas páginas acessíveis de leitura integral, estrutura responsiva, metadados e a preferência final pelo link de leitura em inglês; também foi registrado o primeiro ciclo de integração do Artigo 2.

### Outubro de 2026

- **1º de outubro — revisão Master Version 2.0 do Artigo 2 e prompt reutilizável de integração.** O Artigo 2 foi reconciliado com a Master Version 2.0 e o fluxo repetível de inclusão de artigos integrais foi documentado.
- **2–3 de outubro — Artigos 3–16 e navegação editorial.** Foram concluídas as páginas acessíveis de leitura integral do Artigo 3 e dos Artigos 5–16, integradas capas e imagens editoriais e atualizadas a navegação e a descoberta. Foram adicionados cabeçalho fixo, menu responsivo e link DEV Community no rodapé. O Artigo 4 foi registrado separadamente no log da versão mestre.
- **6 de outubro — Artigo 17.** Foi adicionada a publicação bilíngue sobre jailbreak e concluídos seus registros de descoberta.
- **10 de outubro — Artigo 18.** A publicação sobre rastreamento de agentes de IA foi adicionada dentro dos limites já estabelecidos da homepage.
- **11 de outubro — Artigo 19 e Homepage Versão 2.0.** Foi adicionada a publicação sobre LoRA e agentes de IA e consolidado o sistema visual da homepage e da página SGAEIA: cabeçalhos, heroes, cards, capas, canais de publicação, rodapés, responsividade, acessibilidade e cache-busting. A versão visível no rodapé permaneceu Versão 2.0, enquanto foi preparado o baseline de continuidade da Versão 2.1.
- **12 de outubro — sistema de infográficos e Info_001–Info_007.** Foram criados a arquitetura bilíngue de infográficos, o padrão de carrossel acessível, a integração ao índice, o fluxo de preservação dos PDFs, os metadados de idioma, os requisitos de descoberta e os cabeçalhos padronizados. Os logs detalhados cobrem modelagem de ameaças, rastreamento de agentes, LoRA, treinamento de modelos, o programa de verificação cibernética e as entradas seguintes incorporadas ao registro de continuidade.
- **14–15 de outubro — Info_008–Info_015 e Artigo 20.** Foram adicionadas as edições sobre revisão por pares, agentes de IA versus IA agêntica, Gartner, jailbreak, sociedades de agentes, mente alienígena, IA construindo a si mesma e IA/cibersegurança. O Artigo 20 foi publicado com registros canônicos, acessibilidade, Analytics, segurança e links de distribuição. Os blocos de título e cabeçalhos bilíngues dos infográficos foram padronizados em todo o catálogo.
- **16–17 de outubro — Artigo 21 e padrões editoriais compartilhados.** O Artigo 21 foi adicionado em inglês e português; foram formalizadas as regras para artigos, infográficos, índices e integração à homepage e à SGAEIA; rodapés compartilhados, blocos iniciais centralizados, cards de plataformas, canais de publicação e aberturas dos índices foram padronizados.
- **21 de outubro — Artigo 22 e Info_016.** Foram adicionadas as edições bilíngues integrais do Artigo 22 e a edição bilíngue de 50 slides do Info_016. A atualização reforçou os requisitos obrigatórios de GA4, CSP, canonical, `hreflang`, `x-default`, dados estruturados, sitemap, LLMs e robots para cada nova página pública.
- **26 de outubro — Challenges e SlothGuard Challenge 001.** Foram adicionados o índice público de Challenges e as páginas bilíngues do desafio, links do projeto, mídias responsivas, tabelas, vídeo com privacidade aprimorada, metadados de citação, registros DOI e um item Challenges nos cabeçalhos de todas as páginas então existentes. Posteriormente foram corrigidos o carregamento das imagens publicadas e a apresentação do vídeo do desafio.
- **28 de outubro — Info_017.** Foi incluído *Cutting LLM Cost by 70% Without Losing Quality* / *Reduzir 70% do Custo com LLMs sem Perder Qualidade* como edição bilíngue com 41 slides por idioma, PDFs originais, carrosséis acessíveis, texto de publicação no LinkedIn, card no índice, Analytics, metadados de segurança e descoberta coordenada. Os SHA-256 preservados dos PDFs são `D934B1AA2485082E524E12CB8A9A469146523281208D9C0A52220FD05C8F4A61` (EN) e `8A8EBDD1E8AFFC676B53407106F3F313475B63DDE2E8E2ED49355C2C2137C868` (PT).
- **28 de outubro — Artigo 23.** Foram adicionadas as edições integrais em inglês — padrão — e português de *How to Reduce the Cost of AI Systems with LLMs Without Sacrificing Quality*, incluindo os dois PDFs de 26 páginas, capas e 13 figuras por idioma em PNG/SVG, 56 referências auditadas, GA4, CSP, metadados de citação, JSON-LD, navegação recíproca de idiomas, cards na homepage e no índice de publicações e descoberta coordenada em sitemap, robots e LLMs.
- **28 de outubro — integração do Academia.edu nos rodapés.** `Academia.edu` foi adicionado à navegação compartilhada de perfis das 69 páginas HTML públicas, apontando para `https://independent.academia.edu/AridioSilva`. O item herda os comportamentos aprovados de hover, foco, contraste, quebra responsiva e movimento reduzido. Os registros de descoberta e as datas de modificação do sitemap foram atualizados.

- **30 de outubro — Info_018.** Incluído *LLM Routers* / *Roteadores de LLMs*, com 41 slides por idioma, PDFs originais, os textos fornecidos do LinkedIn, carrosséis acessíveis e estilo editorial compartilhados, EN como destino padrão do índice, metadados recíprocos de idioma, GA4 e descoberta coordenada. O inventário público passa a conter 75 páginas HTML. Alterações preparadas localmente; comandos de stage, commit e push fornecidos ao proprietário.

### Novembro de 2026

- **29 de novembro — atualização do placar Gemma 4.** Atualizados os gráficos e as tabelas de marcos em inglês e português com o CSV público e os registros históricos. O envio de 24/11 obteve 0,18, registrado pela primeira vez no placar de 25/11 na posição 2.134. O CSV de 29/11 confirma a posição 2.167 entre 7.057 equipes.
- **29 de novembro — relatório de defeitos do harness Gemma 4.** Adicionado um card em inglês à seção de publicações selecionadas da página inicial e ao índice de publicações, com a imagem da competição e links para o Zenodo, a discussão no Kaggle e a competição. As edições HTML em inglês (padrão) e português incluem 34 achados, duas tabelas acessíveis, apêndices, referências e PDFs para download gerados a partir das edições web. Os detalhes de reprodução do travamento do parser foram adaptados para orientar a correção. Foi reutilizado o carregador GA4 do site e atualizados o sitemap, o arquivo de robôs e o índice para LLMs. Publicado no GitHub Pages nos commits `e22039d` e `2e30e63`. [Edição em inglês](https://aridiosilva.com/publications/gemma-4-harness-defect-report/) · [Edição em português](https://aridiosilva.com/publications/gemma-4-harness-defect-report/pt/).
- **20 de novembro — registro do paper Gemma 4 e evolução no leaderboard.** Completados os PDFs EN/PT com Links do projeto, Licença e Citação e incluído gráfico bilíngue datado de score e posição ao final das páginas e PDFs. Preservadas as sete páginas originais do manuscrito. O card identifica a competição de 2026. Veja o [registro da correção](docs/logs/2026-11-20-GEMMA4-PDF-CLOSING-LEADERBOARD.md).
- **20 de novembro — Gemma 4, Challenge 002.** Incluídos cards de dimensões iguais, imagem oficial da competição e edições integrais EN (padrão) e PT do paper da Paper Track. Incluídas a capa EN original e a capa PT localizada, três figuras por idioma, PDFs REV4 com o DOI Kaggle acrescentado, DOI no card, links conferidos para paper/competição/classificação, metadados de citação, GA4 e registros de descoberta. Inventário público: 85 páginas HTML. Validado localmente e autorizado para publicação em origin/main. Veja o [registro do Gemma 4](docs/logs/2026-11-20-CHALLENGE-002-GEMMA4-PAPER.md).
- **20 de novembro — continuidade da série.** Atualizadas as 34 páginas de artigos (25 EN e 9 PT) com o catálogo completo de 25 links do Medium fornecidos pelo autor, incluindo o Artigo 25. Preservados o número, os DOI e as notas próprios de cada edição, assim como estilo, conteúdo científico e recursos existentes. Quatro páginas passaram a incluir o bloco de continuidade. Veja o [registro da atualização](docs/logs/2026-11-20-SERIES-CONTINUITY-MEDIUM-LINKS.md).
- **20 de novembro — cabeçalho responsivo da homepage.** Impedido o encolhimento da identidade em uma coluna estreita. Menu e controles de leitura passam a quebrar naturalmente, preservando cores, tipografia, idiomas e regras móveis compactas. A homepage carrega uma folha de estilo específica e versionada; as demais páginas mantêm seus estilos compartilhados. Veja o [log da correção](docs/logs/2026-11-20-HOMEPAGE-RESPONSIVE-HEADER.md).
- **19 de novembro — Info_021.** Incluídos *US Airspace Chaos: AI at the Center of the Crisis* e *Caos Aéreo nos EUA: a IA no Centro da Crise*, com 18 slides por idioma, PDFs originais, textos fornecidos do LinkedIn, capas localizadas e carrosséis acessíveis compartilhados. O novo card abre EN por padrão. Preservados o estilo editorial e GA4 compartilhados; atualizados metadados recíprocos de idioma, sitemap, llms e robots. O inventário público contém 83 páginas HTML. Consulte o [log do Info_021](docs/logs/2026-11-19-INFO-021-US-AIRSPACE-CHAOS.md).
- **3 de novembro — Info_020.** Incluído *AI THREATS NOV-2026* em inglês (padrão) e português: 20 slides por idioma, PDFs originais sem alteração, textos fornecidos do LinkedIn e miniaturas das capas localizadas. Adicionados o card mais recente no índice, GA4 compartilhado, metadados linguísticos recíprocos, dados estruturados e registros de descoberta. O inventário público contém 81 páginas HTML. Preparado localmente; stage, commit e push ficam a cargo do proprietário. Veja o [log do Info_020](docs/logs/2026-11-03-INFO-020-AI-THREATS-NOV-2026.md).
- **1º de novembro — Info_019.** Incluído o infográfico bilíngue sobre interações de turno único e múltiplos turnos com LLMs, conforme o log detalhado existente.
- **2 de novembro — Artigo 25.** Incluídas as edições integrais EN — padrão — e PT de *Single-Turn and Multi-Turn Interactions in Frontier Generative AI Models (LLMs)*, com capas localizadas, seis equações, sete figuras incluindo a cronologia, dezessete tabelas em imagem, 56 referências e os PDFs originais de 30 páginas em cada idioma. Adicionados cards de publicações e textos na homepage e um card no índice de publicações, com todos os canais fornecidos. Preservados Analytics, segurança, acessibilidade e estilo editorial compartilhados; atualizados sitemap, robots, llms, log de continuidade e ambos os READMEs. O inventário público passa a conter 79 HTMLs e 79 URLs únicas no sitemap. Stage, commit e push em `origin/main` concluídos no commit de implementação `c3d12f7`; a execução está registrada no [log do Artigo 25](docs/logs/2026-11-02-ARTICLE25-HOMEPAGE-PUBLICATION.md).

## Índice dos logs detalhados

### Fundação, publicações e continuidade

- [Publicação do Artigo 25](docs/logs/2026-11-02-ARTICLE25-HOMEPAGE-PUBLICATION.md)

- [Registro de versão e changelog completo — 22 de setembro de 2026](docs/logs/2026-09-22-1922-HOMEPAGE-VERSION-AND-CHANGELOG.md)
- [Inclusão do Artigo 15](docs/logs/2026-09-28-1800-HOMEPAGE-ARTICLE-15-INCLUSION.md)
- [Leitura integral e acessibilidade do Artigo 1](docs/logs/2026-09-30-1800-HOMEPAGE-ARTICLE-1-FULL-READING-ACCESSIBILITY.md)
- [Leitura integral e acessibilidade do Artigo 2](docs/logs/2026-09-30-1800-HOMEPAGE-ARTICLE-2-FULL-READING-ACCESSIBILITY.md)
- [Revisão Master Version 2.0 do Artigo 2](docs/logs/2026-10-01-1750-HOMEPAGE-ARTICLE-2-MASTER-V2-REVISION.md)
- [Revisão do prompt de artigo integral](docs/logs/2026-10-01-1814-HOMEPAGE-ARTICLE-INTEGRAL-PROMPT-REVISION.md)
- [Leitura integral e acessibilidade do Artigo 3](docs/logs/2026-10-03-1127-HOMEPAGE-ARTICLE-3-FULL-READING-ACCESSIBILITY.md)
- [Leitura integral e imagens dos Artigos 5–8](docs/logs/2026-10-03-1204-HOMEPAGE-ARTICLES-5-8-FULL-READING-IMAGES.md)
- [Cabeçalho fixo, navegação responsiva e link DEV no rodapé](docs/logs/2026-10-03-1213-HOMEPAGE-FIXED-HEADER-DEV-FOOTER.md)
- [Leitura integral e imagens dos Artigos 9–12](docs/logs/2026-10-03-1221-HOMEPAGE-ARTICLES-9-12-FULL-READING-IMAGES.md)
- [Leitura integral e imagens dos Artigos 13–16](docs/logs/2026-10-03-1237-HOMEPAGE-ARTICLES-13-16-FULL-READING-IMAGES.md)
- [Artigo 17 — Jailbreak](docs/logs/2026-10-06-ARTICLE17-JAILBREAK-HOMEPAGE.md)
- [Artigo 18 — rastreamento de agentes de IA](docs/logs/2026-10-10-ARTICLE18-AI-AGENT-TRACING-HOMEPAGE.md)
- [Artigo 19 — LoRA e agentes de IA](docs/logs/2026-10-11-ARTICLE19-LORA-AI-AGENTS-HOMEPAGE.md)
- [Continuidade visual e operacional da homepage](docs/logs/2026-10-11-HOMEPAGE-STYLE-CONTINUITY.md)
- [Publicação do Artigo 20](docs/logs/2026-10-14-1537-ARTICLE20-HOMEPAGE-PUBLICATION.md)
- [Publicação do Artigo 21](docs/logs/2026-10-17-ARTICLE21-HOMEPAGE-PUBLICATION.md)
- [Publicação do Artigo 23](docs/logs/2026-10-28-ARTICLE23-HOMEPAGE-PUBLICATION.md)

### Infográficos

- [Info_021 — Caos Aéreo nos EUA](docs/logs/2026-11-19-INFO-021-US-AIRSPACE-CHAOS.md)
- [Info_020 — AI THREATS NOV-2026](docs/logs/2026-11-03-INFO-020-AI-THREATS-NOV-2026.md)
- [Info_019 — Turno único e múltiplos turnos com LLMs](docs/logs/2026-11-01-INFO-019-SINGLE-TURN-MULTI-TURN-LLMS.md)

- [Log operacional de inclusão de novos infográficos](docs/logs/2026-10-12-HOMEPAGE-INCLUSAO-NOVOS-INFOGRAFICOS.md)
- [Padronização dos cabeçalhos da homepage](docs/logs/2026-10-12-HOMEPAGE-PADRONIZACAO-HEADERS.md)
- [Info_002 — Modelagem de ameaças em IA](docs/logs/2026-10-12-INFO-002-MODELAGEM-DE-AMEACAS-IA.md)
- [Info_003 — Rastreamento de execução de agentes de IA](docs/logs/2026-10-12-INFO-003-RASTREAMENTO-AGENTES-IA.md)
- [Info_004 — LoRA](docs/logs/2026-10-12-INFO-004-LORA.md)
- [Info_005 — Do Zero aos Pesos](docs/logs/2026-10-12-INFO-005-DO-ZERO-AOS-PESOS.md)
- [Info_006 — Cyber Verification Program](docs/logs/2026-10-12-INFO-006-CYBER-VERIFICATION-PROGRAM.md)
- [Info_009 — Agentes de IA vs. IA Agêntica](docs/logs/2026-10-14-INFO-009-AGENTES-IA-VS-IA-AGENTICA.md)
- [Info_010 — Gartner e cancelamento de projetos de IA agêntica](docs/logs/2026-10-14-INFO-010-GARTNER-CANCELAMENTO-PROJETOS-IA-AGENTICA.md)
- [Info_011 — Jailbreak de IA](docs/logs/2026-10-14-INFO-011-JAILBREAK-IA.md)
- [Info_012 — Quando Agentes de IA Formam Sociedades](docs/logs/2026-10-14-INFO-012-AGENTES-FORMANDO-SOCIEDADES.md)
- [Info_013 — An Alien Mind](docs/logs/2026-10-14-INFO-013-AN-ALIEN-MIND.md)
- [Info_014 — Quando a IA Começa a Construir a Si Mesma](docs/logs/2026-10-14-INFO-014-WHEN-AI-STARTS-BUILDING-ITSELF.md)
- [Info_017 — Reduzir 70% do Custo com LLMs](docs/logs/2026-10-28-INFO-017-LLM-COST-REDUCTION.md)
- [Info_018 — Roteadores de LLMs](docs/logs/2026-10-30-INFO-018-LLM-ROUTERS.md)

## Perfis de pesquisa e distribuição

- [Repositório SGAEIA](https://github.com/aridiosilva/SGAEIA)
- [ORCID](https://orcid.org/0009-0008-2411-6995)
- [Google Scholar](https://scholar.google.com/citations?user=rPn5O48AAAAJ)
- [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Silva%2C%20Aridio%22)
- [Comunidade SGAEIA no Zenodo](https://zenodo.org/communities/sgaeia)
- [Academia.edu](https://independent.academia.edu/AridioSilva)
- [Medium](https://medium.com/@aridiosilva)
- [DEV Community](https://dev.to/aridiosilva)
- [LinkedIn](https://www.linkedin.com/in/aridio-silva-74997111/)

## Manutenção do registro

Quando a homepage for alterada, atualize primeiro o log detalhado correspondente e, em seguida, reconcilie este README consolidado quando a mudança afetar materialmente a estrutura pública, o fluxo de publicação, a descoberta, a segurança, a acessibilidade ou o estado atual registrado.
