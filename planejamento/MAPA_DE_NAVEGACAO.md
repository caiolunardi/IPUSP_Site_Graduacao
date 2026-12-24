# Etapa 2 — Proposta de mapa de navegação

**Situação:** candidata a aprovação pelo Serviço de Graduação. São 37 minutas planejadas; lote inicial de 35 páginas, mais link externo para a página de estágios existente. Não é uma decisão de implantação. A URL pública final, o conteúdo e os redirecionamentos serão aprovados antes da publicação.

## 1. Princípio de organização

O site institucional explica o curso, seus procedimentos e oportunidades; o Portal GRADIP viabiliza solicitações e acompanhamento quando disponíveis; o Júpiter mantém as operações e os registros acadêmicos de sua competência. A navegação deve permitir que cada público chegue diretamente à tarefa pretendida, sem precisar conhecer a estrutura administrativa do Instituto.

O índice abaixo organiza os grupos de assuntos para alimentação da navegação vertical já prevista pelo tema WordPress. Os grupos não são novas páginas apenas para repetir listas. Há uma página inicial de Graduação, permanente, que acolhe os diferentes públicos e oferece atalhos às páginas existentes. O mapa propõe **37 páginas de conteúdo**, incluindo essa entrada, distribuídas em oito grupos. O número pode ser reduzido ou ampliado após a aprovação das divisões, sem perder cobertura.

O [menu lateral](../entrega/MENU_LATERAL.md) reúne a hierarquia e os destinos para preenchimento da navegação institucional existente. A apresentação e a responsividade seguem o tema definido pela Informática, sem criar páginas adicionais ou propor mudanças de interface.

## 2. Árvore proposta

```text
ENSINO
└── Graduação [G00] — página inicial; não é a apresentação do curso
    ├── Conheça o curso
    │   ├── Apresentação [C01]
    │   ├── Formação e habilitações [C02]
    │   └── Estrutura curricular e disciplinas [C03]
    ├── Como ingressar
    │   ├── Formas de ingresso [I01]
    │   ├── Transferência interna e externa [I02]
    │   ├── Estudante especial [I03]
    │   └── Primeiros passos dos ingressantes [I04]
    ├── Vida acadêmica
    │   ├── Calendário acadêmico [A01]
    │   ├── Grade horária [A02]
    │   ├── Matrícula e retificação [A03]
    │   ├── Exclusão e trancamentos [A04]
    │   ├── Cancelamento, reativação e retorno [A05]
    │   ├── Requerimentos acadêmicos [A06]
    │   ├── Créditos e acompanhamento curricular [A07]
    │   └── Portal GRADIP e sistemas USP [A08]
    ├── Formação e oportunidades
    │   ├── Estágios curriculares [O01]
    │   ├── Estágios não obrigatórios [O02 — link à página existente no lote inicial]
    │   ├── Iniciação científica [O03]
    │   ├── Extensão universitária [O04]
    │   ├── Monitoria e tutoria [O05]
    │   ├── Intercâmbio e mobilidade [O06]
    │   └── Bolsas de formação [O07]
    ├── Vida universitária e permanência
    │   ├── Apoio à permanência e acessibilidade [V01]
    │   ├── Vida universitária e participação estudantil [V02]
    │   ├── Cartão USP e BUSP [V03]
    │   └── Biblioteca e recursos de estudo [V04]
    ├── Conclusão do curso e egressos
    │   ├── Conclusão e colação de grau [D01]
    │   ├── Diplomas [D02]
    │   └── Egressos [D03]
    ├── Comissão de Graduação
    │   ├── Sobre a Comissão de Graduação [S06]
    │   └── Comunicados e deliberações da CG [S07 — futuro, item retido]
    └── Informações e atendimento
        ├── Serviço de Graduação e documentos [S01]
        ├── Normas e documentos de referência [S02]
        ├── Gestão do curso e demais colegiados [S03]
        ├── Perguntas frequentes [S04]
        └── Editais e avisos [S05]
```

**Atalhos destacados em G00:** [Portal de Serviços dos Alunos (GRADIP)](https://gradip-plataforma-beta.gradip-usp.workers.dev/) (acesso oficial direto; A08 é a página-guia), [Grade horária visual](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/grade-aluno) (guia A02), [Contagem de créditos](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/contagem-creditos) (guia A07), calendário A01, [atendimento pelo WhatsApp](https://wa.me/551130914177) (acesso direto), atendimento S01 e editais S05. São sete atalhos iniciais; S07 permanece fora até a primeira deliberação ou comunicado autorizado. Não inserir novos itens de primeiro nível para funcionalidades que já tenham uma página principal. Os links contextuais devem apontar a ela.

## 3. Contrato de conteúdo por página

Os caminhos abaixo são identificadores propostos para a equipe de informática, relativos à futura base `/graduacao/`. Os identificadores C01 etc. são de planejamento, não rótulos visíveis na interface. Uma página só deverá ser publicada quando o respectivo arquivo de conteúdo for aprovado; até lá, não criar links quebrados. Na coluna Fontes, o responsável citado é a referência a consultar, não confirmação de aprovação.

| ID | Caminho relativo proposto | Finalidade e conteúdo próprio | Remissões / fontes |
| --- | --- | --- | --- |
| G00 | `/` | Entrada orientada a tarefas: conhecer, ingressar, estudar, concluir, acessar serviços; atalhos principais e avisos vigentes. | A08, A01, A02, S01, S05, S07; Serviço de Graduação |
| C01 | `curso/apresentacao/` | Identidade do curso, perfil de formação, objetivos, áreas de atuação, regime/duração quando confirmados, recursos e vídeos institucionais selecionados. | C02, C03, I01, V02/V04; PPP vigente |
| C02 | `curso/formacao-e-habilitacoes/` | Formação de Psicólogo, Bacharelado e Licenciatura: finalidade, distinções, possibilidades formativas e requisitos pedagógicos gerais. | C03 para condições quantitativas, A06 para solicitar abertura, O01 para estágio; PPPs e CoC |
| C03 | `curso/estrutura-curricular/` | Matriz e habilitação, coortes, currículos 47011/47012/47013 conforme vínculo, PPPs, requisitos quantitativos, AAC/AEX/ATPA/PCC quando aplicáveis, transições, catálogo de disciplinas oficial. | Júpiter, PPPs aprovados, A07, A06, O01; Serviço/CG |
| I01 | `ingresso/formas-de-ingresso/` | Seleções regulares, FUVEST, ENEM-USP, Provão Paulista e demais modalidades conforme oferta; candidatos internacionais e PEC-G, portadores de diploma quando houver edital, gratuidade/orientação profissional. | FUVEST, PRG, editais vigentes; I02, I03, I04, O06 |
| I02 | `ingresso/transferencia/` | Distinguir interna e externa; público, calendário, canal, edital/resultados com data e situação. | FUVEST, PRG, IPUSP; S05 |
| I03 | `ingresso/estudante-especial/` | Matrícula em disciplina isolada, distinção do ingresso regular e ouvinte, critérios, vagas, situação datada e procedimento. | CG, editais e normas; S05, C03 |
| I04 | `ingresso/primeiros-passos/` | Pré/efetivação de matrícula inicial, conta USP, identificação curricular, acolhimento, recepção de ingressantes e onde pedir ajuda. | I01, A03, A08, V01, V03, V04, S01 |
| A01 | `vida-academica/calendario/` | Calendário oficial PRG e datas locais IPUSP com edição/ano, atualização e acesso às anteriores. | PRG, Serviço de Graduação; demais páginas apenas remetem aos prazos |
| A02 | `vida-academica/grade-horaria/` | Acesso direto à grade visual do GRADIP; oferta coletiva, semestre, versão, atualização, histórico; orientação para consulta da situação individual no Júpiter. | Serviço de Graduação, Júpiter, A03 |
| A03 | `vida-academica/matricula-e-retificacao/` | Interações, consolidação, requerimentos de matrícula, retificação, regularização, confirmação, orientações por público/fase. | A01, A02, A04, A08; PRG/Júpiter/Serviço; classificação de avaliação e frequência quando necessário, com normas oficiais |
| A04 | `vida-academica/exclusao-e-trancamentos/` | Diferenciar exclusão, trancamento parcial e total, condições, prazos, efeitos e solicitação; não explicar novamente a reativação. | A01, A03, A05, A08; Normas USP e Serviço |
| A05 | `vida-academica/cancelamento-e-retorno/` | Cancelamento do vínculo, desligamento, hipóteses de retorno e reativação após trancamento; via de solicitação e condições. | A04, A01, S01; Regimento e normas CoG |
| A06 | `vida-academica/requerimentos/` | Solicitações diversas: aproveitamento, abertura de habilitação, equivalências, AAC/AEX/ATPA/PCC quando pertinentes e outros requerimentos com fluxo validado. As regras de integralização permanecem em C03. | A08, C03, S01; CG/CoC e Serviço |
| A07 | `vida-academica/creditos-e-acompanhamento/` | Entender créditos e horas, interpretar histórico, verificar requisitos, acessar a ferramenta de contagem de créditos do GRADIP, com validação de disponibilidade e regras; não duplicar totais de C03. | C03, A08, D01; Júpiter e GRADIP |
| A08 | `vida-academica/portal-e-sistemas/` | Lista simples de serviços efetivamente disponíveis: Portal GRADIP, Júpiter, conta e sistemas USP. Indicar público, tarefa e link; o Portal dos Servidores só em acesso apropriado ao público interno. | Serviço/TI; páginas específicas; URL discente confirmada em 24/12/2026; validar implantação e módulos |
| O01 | `oportunidades/estagios-curriculares/` | Estágios supervisionados que integram a formação, como identificá-los e como proceder, com remissão aos requisitos da matriz. | C03, A02, Serviço/CG e responsáveis por estágio |
| O02 | `oportunidades/estagios-nao-obrigatorios/` | Passos completos para estudante, parceiro concedente e orientador; planos, TCE, assinaturas, alterações, relatórios, encerramento, normas e contatos confirmados. | O01, A06, S01; Área de Estágio e normas oficiais |
| O03 | `oportunidades/iniciacao-cientifica/` | Iniciação com/sem bolsa, PIBIC, PIBITI, orientação/grupos, encaminhamento de pesquisa; pré-IC como modalidade externa se pertinente. | Pesquisa e Inovação/PRPI, O07, S05 |
| O04 | `oportunidades/extensao/` | Atividades e oportunidades de extensão, integração curricular e onde procurar projetos. | CCEx/PRCEU, C03, A06, S05 |
| O05 | `oportunidades/monitoria-e-tutoria/` | Distinguir monitoria local, PEEG, tutoria de ingressantes e demais iniciativas efetivamente vigentes. | CG, PRG, I04, O07, S05 |
| O06 | `oportunidades/intercambio-e-mobilidade/` | Intercâmbio nacional/internacional e estudantes recebidos, convênios, orientação inicial, canais; ingresso regular de estrangeiros em I01. | CCInt/AUCANI, I01 |
| O07 | `oportunidades/bolsas-de-formacao/` | PUB, apoio acadêmico a eventos, Santander se vigente, outros programas formativos; remeter a IC, monitoria e editais, sem repetir critérios. | O03, O05, V01, S05; Pró-Reitorias responsáveis |
| V01 | `vida-universitaria/permanencia-e-acessibilidade/` | PAPFE e demais benefícios, alimentação, moradia, transporte, saúde, acolhimento, acessibilidade, direitos e apoio. Condições/valores/prêmios em fonte responsável. | PRIP, CIP e serviços competentes; V03, O07 |
| V02 | `vida-universitaria/participacao-estudantil/` | Entidades, representação, coletivos, grupos, atividades, convivência, infraestrutura geral e integração acadêmica; curadoria e atualização. | I04, V04; responsáveis pelas iniciativas |
| V03 | `vida-universitaria/cartao-usp-e-busp/` | Cartão USP e BUSP em seções distintas; solicitação, segunda via, orientações e acesso aos canais oficiais. | A08, V01, S01; gestores de cada serviço |
| V04 | `vida-universitaria/recursos-de-estudo/` | Biblioteca e Sala Pró-Aluno, recursos e horários conforme fontes; sistema de senhas e tutorial, serviços de informática ao estudante. | Biblioteca/IPUSP, Pró-Aluno; V02 |
| D01 | `conclusao/colacao-de-grau/` | Conferência final, pendências, regularidade ENADE se aplicável, solicitação de colação, cerimônia, casos especiais e certificado. | C03, A07, A08, D02; Serviço/CG |
| D02 | `conclusao/diplomas/` | Emissão, acesso e autenticidade de documentos de conclusão; diploma digital versus virtual legado, segunda via, correção/revalidação com encaminhamento oficial. | Secretaria Geral, Alumni, S01, D01 |
| D03 | `conclusao/egressos/` | Alumni, serviços para egressos, iniciativas de vínculo e memória histórica aprovada. Não repetir procedimentos de diploma ou documentos. | D02, S01, Alumni; gestão de dados e histórico |
| S01 | `atendimento/` | Serviço de Graduação: localização, canais, horários, documentos, prazos, equipe e ajuda; atendimento específico de estágio remete a O02. | Serviço e Júpiter; A08 |
| S02 | `normas-e-documentos/` | Índice de normas vigentes, documentos por assunto, histórico quando necessário; ligação aos responsáveis pela publicação. PPPs e matrizes apontam a C03. | Normas USP, MEC/CNE, CG/PRG |
| S03 | `gestao-do-curso/` | Índice da estrutura de gestão acadêmica: CoC Licenciatura, Conselho Acadêmico, órgãos pertinentes e PRG. Para a CG, apenas encaminhar à sua área própria. | S06, CoC/PRG |
| S04 | `perguntas-frequentes/` | Respostas breves e encaminhamentos às páginas de referência, sem replicar regras, datas ou documentos. | Todos os destinos listados; dúvidas reais de atendimento |
| S05 | `editais-e-avisos/` | Índice de publicações em andamento e arquivo por edição, assunto, vigência e situação. A fonte principal do edital permanece onde a área responsável o publica; comunicados da CG apontam para S07. | I02, I03, A01, O03/O05/O07, V01, S07; CG, PRG/PRIP/FUVEST |
| S06 | `comissao-de-graduacao/` | Página institucional própria da CG: competências, composição e mandatos vigentes, presidência/vice-presidência, representação docente e discente, canal institucional, funcionamento e calendário de reuniões quando oficialmente divulgável. Reaproveitar a página da CG já existente como referência única em vez de duplicá-la. | [Página institucional atual da CG](https://www.ip.usp.br/site/comissao-de-graduacao/), S07, S02, S01; validação da CG/Assistência Acadêmica |
| S07 | `comissao-de-graduacao/comunicados/` | Índice público de comunicados, deliberações, orientações, resoluções e outros documentos da CG autorizados para divulgação. Ordenar por data, explicitar assunto, público, vigência e eventual substituição; encaminhar à fonte de cada documento oficial. | S06, S05, S02 e páginas temáticas; CG/Serviço de Graduação |

## 4. Conteúdo único por assunto

| Informação | Página principal | Atalhos permitidos |
| --- | --- | --- |
| Duração e perfil do curso | C01, com distinções por habilitação em C02 e requisitos específicos em C03 | G00, I01 |
| Créditos, carga horária, componentes e matriz | C03 | C02, A07, D01, O01, S04 |
| Contagem de créditos e ferramenta de acompanhamento | A07 | C03, D01, A08 |
| Datas acadêmicas | A01 | A03/A04/A05, I04, S04; editais próprios I02/I03/S05 |
| Horários de oferta | A02 | G00, A03, S04 |
| Matrícula e requerimento de matrícula | A03 | I04, A06, S04 |
| Trancamento e cancelamento | A04 e A05 (operações distintas) | A03, S04 |
| Habilitações: formação e abertura de habilitação | C02 (formação); A06 (pedido) | C03, S04 |
| Bolsa formativa e apoio socioeconômico | O07 e V01 (públicos/objetivos distintos) | O03/O05, S05 |
| Estágio curricular e não obrigatório | O01 e O02 | C02/C03, A06 |
| Portal GRADIP e sistemas | A08 (guia de acesso); destinos operacionais no próprio sistema | G00 e páginas das tarefas |
| Contatos e prazos do Serviço de Graduação | S01 | Demais páginas, via link descritivo |
| Colação | D01 | D02, A07, S04 |
| Diploma digital, virtual, autenticidade, 2ª via | D02 | D03, S04 |
| Editais e avisos temporários | Fonte oficial por assunto; S05 como índice | Páginas temáticas (link, sem cópia) |
| Comissão de Graduação (competências, composição e funcionamento) | S06 | S03, G00, S01 |
| Comunicados, deliberações e orientações públicas da CG | S07 | S05, S02, G00 e páginas temáticas (links, não cópias) |
| Demais colegiados e atos normativos | S03/S02 | C01, C02, A06, D01, conforme pertinência |

**Importante:** referências a um assunto em vários contextos são úteis; cópias independentes das instruções completas não são. Exemplo: o aluno encontra a segunda via de diploma em Egressos e em FAQ, mas ambos apontam para a seção única de Diplomas.

## 5. Migração e redirecionamentos propostos

A [matriz da etapa 1](INVENTARIO_COMPARATIVO.md) informa todos os destinos de cada página existente. Para a TI, o quadro abaixo identifica o destino principal proposto das 24 rotas atuais. Não instalar redirecionamentos na prévia nem retirar conteúdo até haver versão final aprovada, rota resolvida e histórico encaminhado. A técnica de redirecionamento definitivo (por exemplo, HTTP 301) e o plano de reversão competem à TI.

| Origem (caminho relativo atual) | Destino principal proposto |
| --- | --- |
| `/o-curso-2/` | C01; menu Ensino → Graduação passará a G00 |
| `/comissoes-3/` | S03, com atalho destacado à área S06/S07 |
| `/ingresso-2/` | I01 |
| `/legislacao-e-normas-da-graduacao/` | S02 |
| `/apoio_aluno_gradip/bolsas-e-programas/` | O07, com ligação a V01 e O03/O05 |
| `/apoio_aluno_gradip/calendario-escolar/` | A01 |
| `/apoio_aluno_gradip/cancelamento-de-matricula-e-retorno-ao-curso/` | A05 |
| `/apoio_aluno_gradip/cartao-usp/` | V03 |
| `/colacao-de-grau/` | D01 |
| `/apoio_aluno_gradip/diploma/` | D02 |
| `/apoio_aluno_gradip/estagios/` | Manter a página existente e o link atual, sem redirecionamento até aprovação de O02 pela Área de Estágios |
| `/apoio_aluno_gradip/estudante-especial/` | I03 |
| `/apoio_aluno_gradip/grade-horaria/` | A02 |
| `/apoio_aluno_gradip/intercambios/` | O06 |
| `/licenciatura/` | C02 (seção Licenciatura), com atalhos C03/A06 |
| `/apoio_aluno_gradip/matricula-e-retificacao/` | A03 |
| `/sala-pro-aluno-ip/` | V04 (seção Pró-Aluno) |
| `/secretaria-de-graduacao/` | S01 |
| `/apoio_aluno_gradip/trancamento-de-disciplinas/` | A04 (seção parcial) |
| `/transferencia-interna/` | I02 (seção interna) |
| `/vida-universitaria-ipusp/` | V02 |
| `/1960-2/` | Preservar a página histórica até decisão sobre guarda; D03 é a nova entrada de egressos. Não redirecionar páginas de turmas indiscriminadamente. |
| `/diploma/` | D02 (seção segunda via) |
| `/faq-2/` | S04 |

A página atualmente acessível em `https://www.ip.usp.br/site/comissao-de-graduacao/` deve conservar o endereço ou receber redirecionamento específico para S06. Esse é um destino indireto de P02, além das 24 rotas diretas do menu.

### Rotas complementares localizadas no site atual de produção

As revisões de curso, ingresso e oportunidades identificaram páginas indexadas que não faziam parte das 24 rotas diretas da prévia. Elas precisam ser tratadas no plano de migração para que não continuem oferecendo instruções conflitantes ao público.

| Endereço atual | Destino proposto | Tratamento |
| --- | --- | --- |
| [Grade horária histórica (2016/2)](https://www.ip.usp.br/site/grade-horaria/) | A02 | Preservar material datado em acervo se autorizado; redirecionar a entrada atual à grade vigente. |
| [Estrutura curricular](https://www.ip.usp.br/site/estrutura-curricular/) | C03 | Consolidar matriz; retirar a regra generalizada de 12 créditos para PAPFE, remetendo a V01 e ao edital PRIP. |
| [Disciplinas e matrícula](https://www.ip.usp.br/site/disciplinas-e-matricula/) | A03 | Consolidar orientação, sem repetir regra de PAPFE. |
| [Habilitações](https://www.ip.usp.br/site/habilitacoes-graduacao/) | C02 (com remissões a C03 e A06) | Consolidar a página; preservar o endereço como redirecionamento e não perpetuar prazos ou requisitos desatualizados. |
| [Transferência interna e externa](https://www.ip.usp.br/site/apoio_aluno_gradip/transferencia-interna-e-externa/) | I02 | Consolidar com P20; preservar o acesso aos documentos históricos pertinentes. |
| [Auxílios e bolsas — página atual](https://www.ip.usp.br/site/apoio_aluno_gradip/auxilios-e-bolsas/) | O07 (links a O03, O05, V01 e S05) | Variante de produção de P05; preservar destino e separar oportunidades formativas de permanência. |
| [Transporte IPUSP](https://www.ip.usp.br/site/transporte/) | V03 | Consolidar passe escolar, BUSP e cartão evitando repetir a orientação desatualizada do processo anterior. Confirmar migração anunciada pela PRIP. |
| [Sala de informática Pró-Aluno](https://www.ip.usp.br/site/sala-de-informatica-pro-aluno/) | V04 | Consolidar com P17 e preservar a referência ao serviço atual. |
| [AEX IPUSP](https://www.ip.usp.br/site/aex/) | Página própria da CCEx, referenciada por O04 | Preservar catálogo de oferta e esclarecer divergência Janus/Júpiter; não criar cópia ou redirecionamento para texto genérico. |
| [Graduação da CCInt](https://www.ip.usp.br/site/graduacao/) | Página de mobilidade da CCInt, referenciada por O06 | A URL atual não é G00. Preservar o conteúdo de mobilidade e mapear eventual mudança de rota com a TI/CCInt antes de publicar a nova seção. Se a base proposta conflitar com a rota atual, escolher outra base; nenhum caminho está ratificado. |

Também mapear, no momento da publicação, outras variantes de URL do site atual de produção que forem encontradas nas referências legadas. Links de arquivos e de páginas históricas não devem receber redirecionamento genérico para uma página incompatível.

## 6. Decisões para validar antes da etapa 3

1. Aprovar a página inicial própria da Graduação como entrada em Ensino, em vez de abrir diretamente a apresentação (C01).
2. Aprovar os oito grupos e seus rótulos, incluindo a fusão de conclusão com egressos, a área própria da Comissão de Graduação e a retirada de Comissões da apresentação.
3. Aprovar a separação entre estágios curriculares e não obrigatórios, ingresso regular e estudante especial, bolsas acadêmicas e permanência.
4. Confirmar se a identificação do currículo e o conteúdo de memória de turmas poderão ser oferecidos publicamente e como; sem listas de dados pessoais neste repositório.
5. O endereço oficial discente do Portal GRADIP foi confirmado em 24/12/2026; confirmar a transição para produção prevista para o início de 2027, perfis e módulos efetivamente disponíveis. Não anunciar módulos não implantados.
6. Conferir os rótulos e destinos ao alimentar o menu existente. A organização visual e a responsividade são as previstas no tema institucional; a entrega não inclui alterações de interface.

7. Validar com a CG o protocolo de divulgação: publicar apenas materiais formalmente públicos e autorizados, com data, número ou título, situação de vigência e responsável pela atualização. Atas, pautas ou decisões individuais só entram quando autorizadas e adequadas à divulgação pública. Não expor dados pessoais de requerimentos, pareceres restritos, minutas ou documentos internos. Comunicados vigentes são exibidos em S07, os anteriores permanecem em arquivo identificado segundo a política de guarda. A TI deve permitir atualização simples pela equipe responsável.

Não é necessário validar nesta rodada cada prazo, norma ou texto de página. Essas decisões dependem da redação por lote e das fontes responsáveis, usando as pendências identificadas no inventário. A etapa 3 só começa após aprovação do mapa.
