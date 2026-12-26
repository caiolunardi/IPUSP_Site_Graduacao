# Conferência de links da versão candidata

**Data:** 24/12/2026. **Objeto de partida:** `e07680cbe05bacdbc6db06c8cac2cb5af53df2ea`. Conferência dos destinos efetivamente presentes nas 37 páginas, incluindo as mudanças deste lote. Relatórios anteriores permanecem históricos; não se presume homologação do portal ou do tema WordPress.

## Resultado

- **101 endereços HTTPS da versão de partida.** Na primeira consulta HTTP GET com Range, 84 retornaram 200, 7 retornaram 206, 9 retornaram 503 e 1 retornou 403. Uma segunda tentativa sem Range recuperou quatro destinos (Jornal da USP, Alumni, autenticidade e segunda via de diploma); resultado acumulado: **95/101 com HTTP 200 ou 206**. Cinco páginas oficiais da FUVEST e o PDF oficial do MEC continuaram retornando 503 na consulta direta, inclusive tentativa do domínio FUVEST sem `www`. Os seis destinos exatos foram localizados na pesquisa de fontes oficiais, com conteúdo correspondente. Manter os links canônicos, mas reconfirmar acesso de rede institucional; não classificá-los como 200 nem como inexistentes.
- **11 endereços HTTPS acrescentados**: seis links de vídeos com metadados oficiais do YouTube (C01/V02) e cinco destinos oficiais de serviços/orientações de egressos (D02/D03). As páginas do Portal de Serviços retornaram a estrutura JavaScript em consultas web aos endereços indicados pelo NetunoWeb e pelo Alumni, sem teste autenticado; a página pública do NetunoWeb foi aberta e respondeu 200. As consultas diretas iniciais a alguns dos novos destinos expiraram, registradas abaixo. Não foi realizada nenhuma submissão de documentos.
- **112 endereços HTTPS na candidata**, separados por tipo de evidência na tabela. Os 202 links relativos das páginas e os três destinos `mailto:` distintos foram preservados; os caminhos internos são de revisão, não as URLs WordPress públicas. Nenhum e-mail foi enviado para testar destinatários.
- Os quatro PDFs vigentes já vinculados (transferência interna, calendário, monitoria e tutorial Pró-Aluno) foram baixados integralmente para conferência privada com HTTP 200; a abertura por leitor de PDF, número de páginas e identificação da primeira página foram verificados. Não há cópias anexas nesta entrega. O PDF da Resolução CNE/CES 1/2023 foi localizado por indexação oficial, mas não abriu na consulta direta. Os PPPs e modelos antigos ainda dependem de confirmação institucional de versão para serem inseridos.
- As três URLs operacionais do GRADIP permanecem as indicadas pelo Serviço de Graduação, com os fragmentos das duas ferramentas intactos. HTTP 200 confirma o documento de entrada, não a existência de grade ratificada, o cálculo correto ou o funcionamento autenticado. A divergência da matriz 47013-100 no Júpiter e os demais pontos de regra acadêmica continuam na matriz da auditoria.

## Destinos por página

A coluna "resposta" descreve a evidência obtida, não uma avaliação de vigência normativa ou promessa de funcionamento em produção. Para mídias não selecionadas e arquivos históricos, consultar o [inventário de mídias e documentos](INVENTARIO_MIDIAS_E_DOCUMENTOS.md).

| Página(s) | URL | Resposta | Observação |
| --- | --- | --- | --- |
| C01 | [Destino](https://www.youtube.com/watch?v=HenXvhA_oeY) | 200 oEmbed | PSICOLOGIA   SÃO PAULO   IP; Pró-Reitoria de Graduação USP; conteúdo não reproduzido. |
| C01 | [Destino](https://www.youtube.com/watch?v=NvyQioqUOLo) | 200 oEmbed | O Curso de Psicologia da USP - Fernanda Parra; Instituto de Psicologia da USP; conteúdo não reproduzido. |
| C01 | [Destino](https://www.youtube.com/watch?v=WeafAHoQoOI) | 200 oEmbed | Por que Psicologia? - Matheus Lima; Instituto de Psicologia da USP; conteúdo não reproduzido. |
| C01 | [Destino](https://www.youtube.com/watch?v=oo9hCo0z9ng) | 200 oEmbed | Minhas experiências no Instituto de Psicologia - Mariana Stefani e Andréa Coutinho; Instituto de Psicologia da USP; conteúdo não reproduzido. |
| C01 | [Destino](https://www.youtube.com/watch?v=JgWNRwQD06g) | 200 oEmbed | A Vida no Instituto de Psicologia - Brenda e Julia; Instituto de Psicologia da USP; conteúdo não reproduzido. |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47013&codhab=0&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47013&codhab=100&tipo=V) | 200 | Jupiterweb; divergência de título registrada em PEND-05, não homologada. |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47013&codhab=200&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47012&codhab=0&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47012&codhab=100&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47012&codhab=200&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47011&codhab=0&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47011&codhab=100&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=47&codcur=47011&codhab=300&tipo=V) | 200 | Jupiterweb |
| C03 | [Destino](https://uspdigital.usp.br/jupiterweb/jupColegiadoMenu.jsp?codcg=47&tipo=D&nomclg=Instituto+de+Psicologia) | 200 | Jupiterweb |
| I01 | [Destino](https://www.fuvest.br/vestibular-da-usp/) | 503 (repetido) | Fonte oficial indexada: Vestibular USP 2027; conferir em navegador institucional antes de publicar. |
| I01 | [Destino](https://www.fuvest.br/enem-usp/) | 503 (repetido) | Fonte oficial indexada: ENEM-USP 2027; conferir em navegador institucional antes de publicar. |
| I01 | [Destino](https://www.fuvest.br/acervo-provao-paulista/) | 503 (repetido) | Fonte oficial indexada: Acervo Provão Paulista; conferir em navegador institucional antes de publicar. |
| I01, I04 | [Destino](https://prg.usp.br/instrucoes-para-matricula-2027/) | 200 | Instruções para Matrícula 2027 – Pró-Reitoria de Graduação |
| I01 | [Destino](https://prg.usp.br/programa-de-estudantes-convenio-de-graduacao-pec-g/) | 200 | PEC-G – Pró-Reitoria de Graduação |
| I02 | [Destino](https://www.fuvest.br/transferencia-ipusp/) | 503 (repetido) | Fonte oficial indexada: Transferência interna IPUSP 2027; conferir em navegador institucional antes de publicar. |
| I02 | [Destino](https://www.ip.usp.br/site/wp-content/uploads/2026/12/Edital-Transferencia-Interna-IP.pdf) | 206 | PDF completo recebido e aberto (HTTP 200; 10 páginas; identificação conferida). |
| I02 | [Destino](https://prg.usp.br/transferencia-externa-usp/) | 200 | Transferência Externa USP – Pró-Reitoria de Graduação |
| I02 | [Destino](https://www.fuvest.br/transferencia/) | 503 (repetido) | Fonte oficial indexada: Transferência Externa 2026/2027; conferir em navegador institucional antes de publicar. |
| I03 | [Destino](https://uspdigital.usp.br/jupiterweb/jupDisciplinaBusca?tipo=D) | 200 | Jupiterweb |
| I03, S02 | [Destino](https://leginf.usp.br/?resolucao=resolucao-cog-no-3757-de-13-de-dezembro-de1990) | 200 | RESOLUÇÃO CoG Nº 3757, DE 13 DE DEZEMBRO DE 1990 \| – Normas USP – |
| I04, A08 | [Destino](https://prg.usp.br/jupiterweb-primeiro-acesso/) | 200 | Júpiter é o sistema responsável pelo gerenciamento da Graduação na USP – Pró-Reitoria de Graduação |
| I04, A02, A03, A07, A08, S01, O01, O02, V03, D01, G00, S04 | [Destino](https://uspdigital.usp.br/jupiterweb/) | 200 | Jupiterweb |
| A01 | [Destino](https://prg.usp.br/wp-content/uploads/Calendario-Escolar-2027.pdf) | 206 | PDF completo recebido e aberto (HTTP 200; 8 páginas; identificação conferida). |
| A01 | [Destino](https://uspdigital.usp.br/jupiterweb/jupArquivosPublicos.jsp?anoprg=2027&codmnu=6863&tiparq=9) | 200 | Jupiterweb |
| A01 | [Destino](https://uspdigital.usp.br/jupiterweb/jupArquivosPublicos.jsp?anoprg=2026&codmnu=7920&tiparq=8) | 200 | Jupiterweb |
| A02, A08, G00 | [Destino](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/grade-aluno) | 200 | HTML do GRADIP retornou 200; fragmento preservado, rota funcional não testada |
| A02 | [Destino](https://salas.sistemas.ip.usp.br/) | 200 | Salas IP |
| A03 | [Destino](https://prg.usp.br/alunos-2/jupiter-web-em-videos/matricula-interativa/) | 200 | Matrícula Interativa – Pró-Reitoria de Graduação |
| A03 | [Destino](https://prg.usp.br/alunos-2/jupiter-web-em-videos/requerimento-de-matricula-online/) | 200 | Requerimento de Matrícula Online – Pró-Reitoria de Graduação |
| A04, A05, A06, A08, D01, G00 | [Destino](https://gradip-plataforma-beta.gradip-usp.workers.dev/) | 200 | GRADIP — Plataforma Beta |
| A04, S02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-cog-no-3761-de-17-de-dezembro-de1990-copy/) | 200 | [CONSOLIDADA] RESOLUÇÃO CoG Nº 3761, DE 17 DE DEZEMBRO DE 1990 \| – Normas USP – |
| A04, S02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-cog-no-4811-de-26-de-dezembro-de-2000/) | 200 | RESOLUÇÃO CoG Nº 4811, DE 26 DE DEZEMBRO DE 2000 \| – Normas USP – |
| A05, S02 | [Destino](https://leginf.usp.br/resolucoes/consolidada-resolucao-no-3745-de-19-de-outubro-de-1990/) | 200 | [CONSOLIDADA] RESOLUÇÃO Nº 3745, DE 19 DE OUTUBRO DE 1990 \| – Normas USP – |
| A07, A08, G00 | [Destino](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/contagem-creditos) | 200 | HTML do GRADIP retornou 200; fragmento preservado, rota funcional não testada |
| A07 | [Destino](https://prg.usp.br/alunos-2/jupiter-web-em-videos/como-consultar-seu-periodo-ideal-pm/) | 200 | Como consultar seu período ideal (PM) – Pró-Reitoria de Graduação |
| A08 | [Destino](https://id.usp.br/) | 200 | Universidade de São Paulo |
| A08 | [Destino](https://edisciplinas.usp.br/) | 200 | Moodle USP: e-Disciplinas; destino após redirecionamento: https://edisciplinas.usp.br/acessar/ |
| S02 | [Destino](https://leginf.usp.br/resolucoes/consolidada-resolucao-no-3461-de-7-de-outubro-de-1988/) | 200 | [CONSOLIDADA] RESOLUÇÃO Nº 3461, DE 7 DE OUTUBRO DE 1988 \| – Normas USP – |
| S02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-no-4089-de-21-de-junho-de-1994-2-2/) | 200 | [CONSOLIDADA] RESOLUÇÃO Nº 4089, DE 21 DE JUNHO DE 1994 \| – Normas USP – |
| S02 | [Destino](https://leginf.usp.br/category/normas-das-pro-reitorias/graduacao/) | 200 | Graduação \| – Normas USP – |
| S02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-cog-no-8752-de-26-de-fevereiro-de-2025/) | 200 | RESOLUÇÃO CoG Nº 8752, DE 26 DE FEVEREIRO DE 2025 \| – Normas USP – |
| S02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-cog-cocex-e-copi-no-8899-de-15-de-dezembro-de-2025/) | 200 | RESOLUÇÃO CoG, CoCEx e CoPI Nº 8899, DE 15 DE DEZEMBRO DE 2025 \| – Normas USP – |
| S02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-cocex-e-cog-no-8711-de-18-de-outubro-de-2024/) | 200 | RESOLUÇÃO CoCEx e CoG Nº 8711, DE 18 DE OUTUBRO DE 2024 \| – Normas USP – |
| S02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-cog-no-8855-de-17-de-setembro-de-2025/) | 200 | RESOLUÇÃO CoG Nº 8855, DE 17 DE SETEMBRO DE 2025 \| – Normas USP – |
| S02, O02 | [Destino](https://leginf.usp.br/resolucoes/consolidada-resolucao-no-5528-de-18-de-marco-de-2009/) | 200 | [CONSOLIDADA] RESOLUÇÃO Nº 5528, DE 18 DE MARÇO DE 2009 \| – Normas USP – |
| S02, D01 | [Destino](https://leginf.usp.br/portarias/portaria-gr-no-8737-de-25-de-marco-de-2025/) | 200 | PORTARIA GR Nº 8737, DE 25 DE MARÇO DE 2025 \| – Normas USP – |
| S02, D02 | [Destino](https://leginf.usp.br/resolucoes/resolucao-no-8766-de-19-de-marco-de-2025-2/) | 200 | RESOLUÇÃO Nº 8766, DE 19 DE MARÇO DE 2025 \| – Normas USP – |
| S02 | [Destino](https://portal.mec.gov.br/docman/outubro-2023-pdf/252621-rces001-23/file) | 503 (repetido) | Fonte oficial indexada: Resolução CNE/CES 1/2023, PDF indexado; conferir em navegador institucional antes de publicar. |
| S03 | [Destino](https://www.ip.usp.br/site/comissao-de-coordenacao-do-curso-de-licenciatura-em-psicologia-coc-licenciatura/) | 200 | Comissão de Coordenação do Curso de Licenciatura em Psicologia – CoC-Licenciatura – Instituto de Psicologia – USP |
| S03 | [Destino](https://www.ip.usp.br/site/conselho-academico/) | 200 | Conselho Acadêmico – Instituto de Psicologia – USP |
| S03 | [Destino](https://prg.usp.br/) | 200 | Pró-Reitoria de Graduação – Universidade de São Paulo |
| O02 | [Destino](https://www2.camara.leg.br/legin/fed/lei/2008/lei-11788-25-setembro-2008-581200-normaatualizada-pl.html) | 206 | Lei de Estágio consultada também no site oficial da Câmara; HTTP 206 |
| O03 | [Destino](https://www.ip.usp.br/site/pesquisa-3/) | 200 | Comissão de Pesquisa e Inovação – Instituto de Psicologia – USP |
| O03 | [Destino](https://prpi.usp.br/programas/iniciacao-cientifica-e-tecnologica/) | 200 | Iniciação Científica e Tecnológica – Pesquisa e Inovação |
| O03 | [Destino](https://prpi.usp.br/programas/pre-iniciacao-cientifica/) | 200 | Pré-Iniciação Científica – Pesquisa e Inovação |
| O04 | [Destino](https://www.ip.usp.br/site/aex/) | 200 | AEX – Atividade Extensionista Curricular – Instituto de Psicologia – USP |
| O04 | [Destino](https://www.ip.usp.br/site/comissao-de-cultura-e-extensao-universitaria-ccex/) | 200 | Comissão de Cultura e Extensão Universitária (CCEx) – Instituto de Psicologia – USP |
| O04 | [Destino](https://prceu.usp.br/curricularizacao) | 200 | Curricularização \| PRCEU |
| O04 | [Destino](https://prceu.usp.br/) | 200 | PRCEU — Pró-Reitoria de Cultura e Extensão Universitária |
| O05 | [Destino](https://www.ip.usp.br/site/wp-content/uploads/2026/11/Edital-Monitoria-IP-2027-1.pdf) | 206 | PDF completo recebido e aberto (HTTP 200; 7 páginas; identificação conferida). |
| O05 | [Destino](https://prg.usp.br/alunos-2/programas-especiais-2/programa-de-estimulo-ao-ensino-de-graduacao-peeg/) | 200 | Programa de Estímulo ao Ensino de Graduação (PEEG) – Pró-Reitoria de Graduação |
| O05 | [Destino](https://prg.usp.br/programa-de-apoio-pedagogico-pap-tutoria-2/) | 200 | PROGRAMA DE APOIO PEDAGÓGICO (PAP) – TUTORIA – Pró-Reitoria de Graduação |
| O06 | [Destino](https://www.ip.usp.br/site/graduacao/) | 200 | Graduação – Instituto de Psicologia – USP |
| O06 | [Destino](https://internationaloffice.usp.br/new/intercambio/estudantes-da-usp/graduandos/) | 200 | Graduandos - USP International Office |
| O06 | [Destino](https://internationaloffice.usp.br/new/cooperacoes/instituicoes-conveniadas/) | 200 | Instituições Conveniadas - USP International Office |
| O06 | [Destino](https://uspdigital.usp.br/mundus/) | 200 | Mundus |
| O06 | [Destino](https://www.ip.usp.br/site/programa-de-intercambio-academico-entre-as-universidades-estaduais-paulistas/) | 200 | Programa de Intercâmbio Acadêmico entre as Universidades Estaduais Paulistas – Instituto de Psicologia – USP |
| O06 | [Destino](https://internationaloffice.usp.br/new/intercambio/comunidade-estrangeira/graduacao/) | 200 | Graduação - USP International Office |
| O06 | [Destino](https://www.ip.usp.br/site/ccint/) | 200 | CCINT – Instituto de Psicologia – USP |
| O07 | [Destino](https://prip.usp.br/pub/) | 200 | PUB – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V01, S05 | [Destino](https://prip.usp.br/papfe/) | 200 | PAPFE – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V01 | [Destino](https://prip.usp.br/servicos/servico-social/) | 200 | Serviço Social – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V01 | [Destino](https://prip.usp.br/servicos/alimentacao/) | 200 | Alimentação – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V01 | [Destino](https://prip.usp.br/areas/vida-no-campus/) | 200 | Vida no Campus - PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V01 | [Destino](https://www.ip.usp.br/site/comissao-de-inclusao-e-pertencimento-cip-contato/) | 200 | Comissão de Inclusão e Pertencimento (CIP) – Contato – Instituto de Psicologia – USP |
| V01 | [Destino](https://prip.usp.br/areas/diversidades/pessoas-com-deficiencia/) | 200 | Pessoas com Deficiência – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V01 | [Destino](https://prip.usp.br/areas/saude-mental/programa-ecos/) | 200 | Programa ECOS – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V01 | [Destino](https://prip.usp.br/servicos/sistema-usp-de-acolhimento-sua/) | 200 | Sistema USP de Acolhimento (SUA) – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V02 | [Destino](https://www.youtube.com/watch?v=y9_huaf3McA) | 200 oEmbed | A Vida Estudantil no IPUSP; Instituto de Psicologia da USP; conteúdo não reproduzido. |
| V02 | [Destino](https://www.ip.usp.br/site/centro-academico-iara-iavelberg/) | 200 | Centro Acadêmico Iara Iavelberg – Instituto de Psicologia – USP |
| V02 | [Destino](https://www.ip.usp.br/site/atletica-psico-usp/) | 200 | Atlética Psico USP – Instituto de Psicologia – USP |
| V02 | [Destino](https://www.ip.usp.br/site/bateria-histeria/) | 200 | Bateria – Histeria Psico USP – Instituto de Psicologia – USP |
| V02 | [Destino](https://www.ip.usp.br/site/cursinho-da-psico/) | 200 | Cursinho da Psico – Instituto de Psicologia – USP |
| V02 | [Destino](https://cepe.usp.br/) | 200 | CEPEUSP – Centro de Práticas Esportivas da Universidade de São Paulo – Portal com Cursos, Eventos, Notícias e Dicas de Especialistas |
| V03 | [Destino](https://sti.usp.br/gestao-e-governanca/apps-usp/e-card-usp/) | 200 | e-Card USP - Superintendência de TI - USP |
| V03 | [Destino](https://prg.usp.br/alunos-2/jupiter-web-em-videos/como-solicitar-seu-cartao-usp/) | 200 | Como solicitar seu Cartão USP – Pró-Reitoria de Graduação |
| V03 | [Destino](https://puspc.usp.br/mobilidade/busp/) | 200 | BUSP – Prefeitura do Campus USP Capital-Butantã |
| V03 | [Destino](https://prip.usp.br/servicos/transporte/) | 200 | Transporte – PRIP – Pró-Reitoria de Inclusão e Pertencimento – USP |
| V04 | [Destino](https://www.ip.usp.br/site/biblioteca/localizacao-contato-e-horario/) | 200 | Localização, Horário e Contatos – Instituto de Psicologia – USP |
| V04 | [Destino](https://www.abcd.usp.br/bibliotecas/digitais-sistemicas/portal-busca-integrada/) | 200 | Portal de Busca Integrada - ABCD - Agência de Bibliotecas e Coleções Digitais |
| V04 | [Destino](https://proaluno.sistemas.ip.usp.br/) | 200 | Pró-Aluno IP |
| V04 | [Destino](https://www.ip.usp.br/site/wp-content/uploads/2025/03/Tutorial-Sistema-ProAluno-IP.pdf) | 206 | PDF completo recebido e aberto (HTTP 200; 3 páginas; identificação conferida). |
| D01 | [Destino](https://www.gov.br/inep/pt-br/acesso-a-informacao/perguntas-frequentes/exame-nacional-de-desempenho-dos-estudantes-enade) | 206 | Exame Nacional de Desempenho dos Estudantes (Enade) — Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira \| Inep |
| D02 | [Destino](https://jornal.usp.br/institucional/diplomas-de-graduacao-da-usp-passam-a-ser-emitidos-apenas-em-formato-digital/) | 200 (repetição) | Diplomas de graduação da USP passam a ser emitidos apenas em formato digital – Jornal da USP |
| D02 | [Destino](https://portalservicos.usp.br/alumni/diploma-virtual?codmnu=12930) | Fonte oficial aberta | Portal de Serviços USP; vínculo direto encontrado no NetunoWeb público. Requer JS/possível autenticação; não testado por perfil. |
| D02, D03 | [Destino](https://alumni.usp.br/como-se-cadastrar-ou-recadastrar-no-novo-servico-alumni-usp/) | Fonte oficial aberta | Guia oficial Alumni, aberto na pesquisa de fonte primária; descreve integração ao Portal desde novembro de 2025. GET direto nesta rodada expirou; abertura pela consulta web confirmada. |
| D02, D03 | [Destino](https://alumni.usp.br/faq/) | 200 | FAQ – Alumni USP |
| D02 | [Destino](https://portalservicos.usp.br/iddigital?codmnu=11255) | Fonte oficial aberta | Portal de Serviços USP; vínculo de autenticação digital indicado pelo NetunoWeb. Requer JS; não submetido documento. |
| D02 | [Destino](https://sites.usp.br/secretariageral/registro-de-diplomas/confirmacao-de-autenticidade-de-diploma/) | 200 (repetição) | Confirmação de autenticidade de diploma – Secretaria Geral |
| D02 | [Destino](https://uspdigital.usp.br/netunoweb/ntwPublicoRlConfirmaDiploma.jsp?codmnu=7071) | 200 / web | Consulta pública de confirmação do registro; página aberta por consulta web, GET sem Range retornou 200. Não foram enviados dados ou resolvido desafio. |
| D02 | [Destino](https://sites.usp.br/secretariageral/registro-de-diplomas/2%C2%AA-via-de-diploma/) | 200 (repetição) | 2ª via de diploma da USP – Secretaria Geral |
| D02 | [Destino](https://sites.usp.br/secretariageral/diplomas/tempo-medio-de-liberacao/) | 206 | Revalidação de Diplomas – Secretaria Geral |
| D03 | [Destino](https://alumni.usp.br/) | 200 (repetição) | Alumni USP – Boas-vindas de volta à Universidade de São Paulo |
| D03 | [Destino](https://portalservicos.usp.br/) | Fonte oficial aberta | Portal de Serviços USP; página pública consultada e linkado pelo guia Alumni. Não houve login. GET direto nesta rodada expirou; abertura pela consulta web confirmada. |
| D03 | [Destino](https://alumni.usp.br/vantagem/) | 200 | Vantagens – Alumni USP |
| D03 | [Destino](https://www.ip.usp.br/site/) | 200 | Instituto de Psicologia – USP – IP USP |

## Pendência específica do verificador MEC

O endereço [verificador do diploma digital — referência do Inep](https://verificadordiplomadigital.mec.gov.br/diploma), indicado na [apresentação institucional do Inep de 2024, p. 7](https://download.inep.gov.br/educacao_superior/censo_superior/documentos/2024/dialogando_com_o_mec_diploma_digital.pdf#page=7), não respondeu na consulta direta nem na abertura web. A ficha D02 também registra endereço anterior `/visualizar`, não confirmado. O texto D02 não acrescenta um link direto a um serviço inacessível: mantém a distinção entre conformidade do XML e autenticidade do diploma e adiciona os destinos de autenticação da própria USP. Reconfirmar o serviço do MEC com a área responsável, sem usar documentos de estudantes em testes.

## Conferência na entrega institucional

1. Após aprovação dos textos, consolidá-los sem histórico no repositório institucional, preservando o encadeamento entre páginas.
2. Conferir os seis endereços com 503 a partir da rede disponível à Informática, o verificador MEC e os serviços que dependem de perfil autenticado; validar a grade, a contagem de créditos e os requerimentos do GRADIP em produção.
3. Substituir os links relativos pelos endereços finais do WordPress, testar os destinos no material efetivamente inserido e conferir novamente editais, documentos e links externos no lançamento. Não copiar notas de auditoria para as páginas públicas.

## Acréscimo após validação do atendimento (24/12/2026)

A página S01 e a página inicial G00 passam a oferecer o [WhatsApp institucional](https://wa.me/551130914177), número internacional conferido com a configuração do atendimento online do sistema legado e confirmado pelo responsável. A versão anterior tinha 112 destinos HTTPS distintos; este lote acrescenta um (113 no total) e mantém os demais. Conferir abertura da conversa no dispositivo antes da entrega; não houve envio de mensagem. A08 acrescenta um link interno para S01; o destino A06 em S01 foi deslocado para as orientações de atendimento.

## Acréscimo normativo após conferência de 24/12/2026

A07 e S02 incluem os links oficiais das Resoluções CoG 3583/1989 (recuperação) e 4076/1994 (alteração sobre requisitos). As duas fontes foram abertas na pesquisa de normas primárias e conferidas quanto a título e dispositivo; acrescentam dois destinos HTTPS distintos à versão com o WhatsApp (115 no total). Revalidar antes da publicação.

## Confirmação do canal de segunda via BUSP (24/12/2026)

V03 passa a ligar diretamente ao [Portal GRADIP](https://gradip-plataforma-beta.gradip-usp.workers.dev/), que já constava entre os destinos externos: substitui uma remissão interna de navegação por um acesso direto a destino existente. O responsável confirmou o formulário; teste funcional em produção ainda necessário. Não houve mudança na quantidade de URLs HTTPS distintas.

## Candidata pós-AUD-02 (24/12/2026)

Conferidos estruturalmente os 37 textos de trabalho, incluindo duas minutas retidas: 200 ocorrências de links relativos válidos, 112 endereços HTTPS distintos e 3 destinos mailto distintos. A parte ativa contém 35 páginas; nenhum link relativo aponta a O02 ou S07. O02 aponta à página institucional anterior, consultada diretamente. Foram retirados os seis links de vídeo até a autorização, e o endereço 47013-100 com identificação divergente; os links externos novos foram verificados em fonte oficial quando acessíveis. O PDF de AEX oficial abriu e confirma o Júpiter; as normas de exercícios domiciliares e revisão de provas foram localizadas nas versões atuais; o horário ENEM-USP foi conferido em indexação FUVEST. O endereço alternativo MEC apresentou desafio, por isso não substitui automaticamente o anterior. Não houve nova varredura HTTP integral, autenticação nem testes de serviço. Conferir links no lançamento.

## Complemento de 26/12/2026 — ingresso por Competições do Conhecimento

| Página(s) | URL | Evidência | Observação |
| --- | --- | --- | --- |
| I01, S05 | [Edital PRG/DIVACAD nº 1/2026 (PDF)](https://www.fuvest.br/wp-content/uploads/olimpiadas2027-resolucao.pdf) | Conteúdo integral indexado pela fonte oficial FUVEST, consultado em 26/12/2026; abertura direta da URL sem fragmento não confirmada | Publicação no DOE de 16/12/2026; código de autenticidade 2026.12.15.1.3.42.1.4.2.6.2361595. Anexos I e IV: IP, uma vaga, mínimo de 2 pontos. Item 2.1 e anexo III: inscrições das 8h de 04/01 às 12h de 15/01/2027. Reconferir o acesso direto e retificações antes da implantação. |

A [Resolução USP nº 8815/2025 consolidada](https://leginf.usp.br/resolucoes/resolucao-no-8815-de-03-de-junho-de-2025-copy-2/) também foi aberta e conferida; a referência fica na ficha editorial de I01. Este complemento registra apenas o novo destino externo dos textos públicos; não refaz nem altera as contagens históricas das verificações anteriores.
