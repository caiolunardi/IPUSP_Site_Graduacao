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

## Links internos

| Rótulo no texto | Destino |
| --- | --- |
| Serviço de Graduação | S01 |
| Exclusão e trancamentos | A04 |
| Intercâmbio e mobilidade | O06 |
| Requerimentos acadêmicos | A06 |
| Conclusão e colação de grau | D01 |
| Cartão USP e BUSP | V03 |
| Serviço de Graduação e documentos | S01 |
| como consultar a grade | A02 |
| como fazer a contagem | A07 |

## Pendências antes de aprovar

Endereço discente confirmado pelo Serviço de Graduação. Antes de publicar a página institucional, Serviço/TI devem confirmar implantação em produção, acesso por perfil, canais efetivos e lista de serviços disponíveis. Não anunciar funcionalidade não homologada. Acesso restrito de servidores não deve ser anunciado como serviço discente.

## Inserção e manutenção

Usar o título como título nativo WordPress, subtítulos hierárquicos, listas e links descritivos. O texto não inclui esta ficha. Manter somente a página canônica do assunto; revisar quando houver mudança na regra, fluxo, oferta ou canal, e antes do semestre pertinente. Designar titular e substituto para manutenção.

**Revisão editorial de 24/12/2026:** as alterações e condições de aceite estão na [matriz de tratamento da auditoria](../../../entrega/TRATAMENTO_AUDITORIA.md). A página continua sendo proposta, sujeita à validação institucional.

### Condição específica desta revisão

Caio confirmou que a estreia do novo site deve ocorrer com o novo Portal GRADIP em produção. API /api/catalogo/formularios não apresentava serviços discentes abertos na consulta de 24/12/2026. Validar todos os serviços anunciados, autenticação, submissão/consulta, tratamento de protocolos anteriores e URLs. Não migrar pedidos antigos automaticamente nem descrever Apps Script como canal principal.

**Revisão editorial AUD-02 (24/12/2026):** Orientação de acesso com e-mail USP via Google e acompanhamento em Meus pedidos, conforme código analisado na AUD-02; confirmar em produção, incluindo ingressantes, antes de publicar. Tabela deve conter somente serviços efetivamente disponíveis conforme janelas. A página permanece em revisão; nenhuma liberação de produção ocorreu.

**Complemento de 24/12/2026:** inclusão e exclusão de disciplinas para intercambistas consta na relação de pedidos autorizada pelo responsável; validar o formulário, perfil, acesso e janela na versão publicada antes de divulgar.

**Complemento de 26/12/2026 — transição de atendimento:** o responsável definiu o Portal GRADIP como destino das solicitações diversas, inclusive pedidos de documentos sem formulário próprio. A redação desta página antecipa a implantação do módulo de chamados; o endereço usado é a página de entrada já indicada pelo responsável, não uma rota específica verificada. As orientações anteriores por e-mail registram o canal vigente antes da transição. A substituição fica condicionada à homologação do serviço e do público correspondente; preservar o e-mail institucional como alternativa de atendimento quando o portal não puder receber o pedido. Não alterar regras, documentos, prazos ou decisões acadêmicas. Conferir autenticação e acesso de egressos e pessoas sem vínculo ativo antes de anunciar o novo canal a esses públicos; validar protocolo, retorno e entrega de documentos quando aplicável.
