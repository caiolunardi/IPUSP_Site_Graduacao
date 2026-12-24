# Ficha editorial — A08 Portal GRADIP e sistemas USP

**Não publicar esta ficha no site.** Texto: [A08_PORTAL_GRADIP_E_SISTEMAS_USP.md](../textos/A08_PORTAL_GRADIP_E_SISTEMAS_USP.md).

| Campo | Informação |
| --- | --- |
| Destino proposto | `/graduacao/vida-academica/portal-e-sistemas/` (endereço definitivo a confirmar) |
| Origem | P15, P18, P24, links externos do menu |
| Público | Estudantes e ingressantes |
| Responsável editorial sugerido | Serviço de Graduação / TI |
| Situação | Proposta para validação institucional |
| Conferência | 23/12/2026, horário de São Paulo |

## Fontes e verificação

Júpiter público e telas de autenticação acessíveis; PRG primeiro acesso explica Número USP/Senha Única, e-Disciplinas é ambiente virtual institucional. id.usp.br apresenta primeiro acesso/recuperação. Na revisão de 24/12/2026, o Serviço de Graduação confirmou o endereço oficial do Portal de Serviços dos Alunos; o novo portal tem entrada em produção prevista para o início de 2027. Acesso HTTP público direto retornou 200 e título GRADIP — Plataforma Beta. Não foi testado acesso autenticado nem confirmada a lista de módulos ativos.

- [Portal de Serviços dos Alunos — GRADIP](https://gradip-plataforma-beta.gradip-usp.workers.dev/)

- [Grade horária visual](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/grade-aluno)
- [Contagem de créditos](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/contagem-creditos)

Em 24/12/2026, os endereços específicos foram indicados pelo Serviço de Graduação. As rotas de aluno são coerentes com o [catálogo de módulos do GRADIP](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/catalog.js) e as [seções do portal discente](https://github.com/caiolunardi/GRADIP_Plataforma/blob/a22d536116571743d51ebff84fbb50b2895fdcae/src/modules/aluno-secoes.js) (revisão documental, não teste da versão implantada). O fragmento `#/aluno/…` é necessário à navegação no cliente. Os links públicos usam a mesma rota indicada, sem o parâmetro de rastreamento `utm_source=chatgpt.com`, que não integra o identificador da ferramenta. Confirmar as páginas renderizadas e funcionalidades no ambiente de produção.

- [JúpiterWeb](https://uspdigital.usp.br/jupiterweb/)
- [PRG primeiro acesso](https://prg.usp.br/jupiterweb-primeiro-acesso/)
- [Senha Única USP](https://id.usp.br/)
- [e-Disciplinas](https://edisciplinas.usp.br/)

## Links internos a resolver na entrega

| Rótulo no texto | Destino |
| --- | --- |
| Requerimentos acadêmicos | A06 |
| Grade horária | A02 |
| Créditos e acompanhamento curricular | A07 |
| Serviço de Graduação e documentos | S01 |
| Serviço de Graduação | S01 |

Resolver no índice final; não criar hiperlinks fictícios ou publicar conteúdo enquanto a informação e os destinos estiverem pendentes. Links a fontes e serviços externos não equivalem a teste autenticado nem a aprovação institucional.

## Pendências antes de aprovar

Endereço discente confirmado pelo Serviço de Graduação. Antes de publicar a página institucional, Serviço/TI devem confirmar implantação em produção, acesso por perfil, canais efetivos e lista de serviços disponíveis. Não anunciar funcionalidade não homologada. Acesso restrito de servidores não deve ser anunciado como serviço discente.

## Inserção e manutenção

Usar o título como título nativo WordPress, subtítulos hierárquicos, listas e links descritivos. O texto não inclui esta ficha. Manter somente a página canônica do assunto; revisar quando houver mudança na regra, fluxo, oferta ou canal, e antes do semestre pertinente. Designar titular e substituto para manutenção.
