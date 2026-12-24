# Etapa 1 — Inventário comparativo da seção Graduação

**Data do levantamento:** 23/12/2026. **Situação:** proposta para validação; não constitui orientação acadêmica vigente.

## Escopo, fontes e limites

O levantamento parte da navegação Ensino → Graduação da prévia institucional e da proposta de reorganização da comissão, complementada pelo Serviço de Graduação. As duas alternativas foram consolidadas por assunto, sem reproduzir integralmente seus textos. Foram recuperadas as 24 páginas HTML internas do menu (todas com resposta HTTP 200 e títulos identificados); as entradas recolhidas também estavam presentes no HTML. Há 35 entradas no menu: 24 páginas internas, 10 atalhos externos e um arquivo XLS. Nos corpos das 24 páginas foram encontradas 226 ocorrências de links (192 destinos literais distintos, incluindo âncoras, e-mails e repetições entre páginas). O [registro de referências encontradas](REFERENCIAS_LEGADAS.md) identifica esses destinos por página de origem. O escopo não inclui navegar recursivamente por todo o site da USP nem republicar documentos ou listas de egressos. Resposta HTTP 200 não atesta atualidade, correção das regras ou funcionamento dos documentos vinculados.

As rotas abaixo são caminhos relativos do ambiente de prévia e servem para localizar e migrar os conteúdos. Nenhuma substituição foi executada no WordPress. A coluna Destino usa os identificadores do [mapa de navegação](MAPA_DE_NAVEGACAO.md). O tratamento proposto não equivale a autorização para remover histórico, alterar norma ou modificar sistemas.

## Matriz de páginas internas (24/24)

| ID | Página atual / caminho | Conteúdo encontrado e diagnóstico | Tratamento proposto | Destino |
| --- | --- | --- | --- | --- |
| P01 | Apresentação — `/o-curso-2/` | Apresentação, perfil, objetivos, habilitações, créditos, carga horária, ingresso/vagas, infraestrutura, contatos, vídeos. Blocos de formação e ingresso repetidos na própria página; duração aparece em formatos distintos; números curriculares sem identificação de matriz; referência a SiSU e tabela antiga de vagas; link de teste. | Dividir pedagogia, habilitações, requisitos e ingresso; preservar vídeos pertinentes após verificação; contatos e infraestrutura passam a referências. | C01, C02, C03, I01, V02, S01 |
| P02 | Comissões — `/comissoes-3/` | Links à CG, CoC Licenciatura e Conselho Acadêmico. A página institucional da CG já apresenta competências e composição, sem índice próprio de comunicados observado. | Preservar o índice de gestão; integrar uma área específica da CG na navegação da Graduação, aproveitando a página institucional já existente e acrescentando comunicados e deliberações públicas. Conferir composição, mandatos e normas vigentes. | S03, S06, S07 |
| P03 | Ingresso — `/ingresso-2/` | FUVEST, ENEM-USP, cotas, transferência externa, aluno especial, estrangeiros/PEC-G, portadores de diploma, orientação profissional. Manual 2019 e editais 2023/24; referência a SiSU; aviso de portadores de diploma sem vigência; mistura ingresso regular e matrícula avulsa. | Página de formas de ingresso, transferência e estudante especial distintas; encaminhar candidatos internacionais e ingressantes; conferir modalidades e vagas por edital. | I01, I02, I03, I04, O06 |
| P04 | Legislação e normas — `/legislacao-e-normas-da-graduacao/` | Regimentos, Estatuto, normas nacionais de 2004 e 2011. | Índice atualizado de normas e documentos oficiais; distinguir vigentes e históricos, sem duplicar textos normativos. | S02 |
| P05 | Bolsas e programas — `/apoio_aluno_gradip/bolsas-e-programas/` | Apoio a participação em eventos (2023), PUB, Santander, PEEG, PIBIC, PIBITI, pré-IC, Pró-Aluno (2024/25). Editais 2014/15 e referência à antiga SAS; condição de PAPFE e data fixa de junho sem edição. | Separar oportunidades formativas, monitoria, IC, permanência e arquivo de editais; indicar programa responsável e seus editais vigentes. Pré-IC para Ensino Médio não é benefício de graduação. | O03, O05, O07, V01, V04, S05 |
| P06 | Calendário — `/apoio_aluno_gradip/calendario-escolar/` | Último calendário listado: 2024; anteriores 2019–23. | Página canônica com calendário PRG vigente e datas específicas IPUSP verificadas; arquivo por ano. | A01 |
| P07 | Cancelamento/retorno — `/apoio_aluno_gradip/cancelamento-de-matricula-e-retorno-ao-curso/` | Apenas URL do Regimento Geral, sem procedimento orientado ao aluno. | Redigir orientação sobre desligamento, cancelamento, retorno e reativação, distinguindo hipóteses e canal. Trancamento fica separado. | A05 |
| P08 | Cartão USP — `/apoio_aluno_gradip/cartao-usp/` | Emissão inicial, retirada, segunda via, isenções, benefícios, tarifa e presencialidade. Fonte local citada de 2014; menção a SAS e endereço antigo. | Atualizar pelo procedimento oficial; não fixar tarifa sem fonte. Cartão USP e BUSP terão seções próprias; restaurantes e benefícios remetem à permanência. | V03, V01 |
| P09 | Colação de grau — `/colacao-de-grau/` | Cerimônia, convocação, certificado, procuração e casos extraordinários; fluxo atual do GRADIP não aparece. | Explicar conferência de integralização, solicitação, modalidades e acompanhamento. Confirmar procedimento e ENADE quando aplicável. Remeter a requisitos curriculares e diplomas. | D01 |
| P10 | Diploma — `/apoio_aluno_gradip/diploma/` | Primeira via vinculada a créditos e pedido presencial; segunda via por resolução antiga; revalidação e contatos. | Fundir com P23; remover totais curriculares da orientação geral; separar diploma digital, diploma virtual legado, autenticidade, segunda via, correções e revalidação (encaminhamento). | D02 |
| P11 | Estágios — `/apoio_aluno_gradip/estagios/` | Orientações de estágio não obrigatório fora da USP, aprovadas em 2021, com minuta/TCE, plano, orientação, relatórios, aditivo, rescisão, mediação, AAC, horários e prazo. Não apresenta de forma suficiente os obrigatórios. | Preservar fluxo completo por papel (estudante, concedente, docente, equipe); duas páginas para obrigatórios e não obrigatórios; revisar modelos, normas, canais, prazos e AAC. | O01, O02, C03, A06 |
| P12 | Estudante especial — `/apoio_aluno_gradip/estudante-especial/` | Norma e limite de disciplinas; suspensão anunciada como “corrente ano”, sem ano identificável. | Manter explicação da modalidade com situação datada; publicar edital/cronograma somente quando confirmados; encaminhar a FAQ de ouvinte. | I03 |
| P13 | Grade horária — `/apoio_aluno_gradip/grade-horaria/` | PDFs 2022–24, duas versões de 2024/1, aviso de alteração de sala de 2022. | Uma página vigente com identificação de semestre e versão; histórico separado, sem ambiguidades. Não confundir oferta coletiva com situação individual do Júpiter. | A02 |
| P14 | Intercâmbios — `/apoio_aluno_gradip/intercambios/` | Convênios internacionais, intercâmbio nacional, CCInt e contatos. | Orientar estudantes do IP, estudantes recebidos e mobilidade nacional/internacional; encaminhar a informação detalhada da CCInt sem copiá-la. | O06 |
| P15 | Matrícula/retificação — `/apoio_aluno_gradip/matricula-e-retificacao/` | Interações, consolidação, requerimentos, retificação, exclusões, aprovação e PAPFE; PDF 2021. A parte matrícula manda procurar presencialmente para disciplinas IP, a retificação manda utilizar Júpiter inclusive para IP. | Validar por fase, público e situação; uma única instrução vigente para cada operação. Separar avaliação, exclusão/trancamento e permanência. | A03, A04, A01, V01 |
| P16 | Licenciatura — `/licenciatura/` | Manual/formulário ATPA de 2021 e aviso de mudança em 2022 ainda pendente; exigências e não reaproveitamento de AAC. | Concentrar a descrição na formação; requisitos no currículo aplicável; tramitação de ATPA em requerimentos (com referência ao GRADIP quando efetivo). | C02, C03, A06 |
| P17 | Sala Pró-Aluno — `/sala-pro-aluno-ip/` | Local, e-mail, sistema de senhas e tutorial de 2025. | Página única de recursos de estudo junto à Biblioteca; link para sistema específico após verificar disponibilidade; atalho em Vida universitária. | V04 |
| P18 | Secretaria — `/secretaria-de-graduacao/` | Contatos, horários, composição de equipe, prazos de documentos, alunos regulares e egressos. | Uma referência oficial de atendimento, emissão de documentos e prazos; distinguir autoatendimento e pedidos, com início da contagem e validação da equipe vigente. | S01, A08 |
| P19 | Trancamento de disciplinas — `/apoio_aluno_gradip/trancamento-de-disciplinas/` | Aviso 2023/2, formulário daquela edição, efeitos no histórico, regra de créditos. | Substituir aviso antigo por instrução geral e ligação ao calendário; distinguir exclusão, trancamento parcial e total, regras e fluxos próprios. | A04 |
| P20 | Transferência interna — `/transferencia-interna/` | Processo e resultados 2025; formulário encerrado. | Uma página de transferência com interna/externa claramente separadas; editais e resultados por edição; não deixar formulário antigo como ação vigente. | I02 |
| P21 | Vida universitária IPUSP — `/vida-universitaria-ipusp/` | Entidades estudantis, coletivos, recepção, cursinho, eventos, ligas e Pró-Aluno; links repetidos, link malformado de liga e alguns itens sem destino. | Curadoria de iniciativas ativas; links oficiais ou mantidos pelos responsáveis; contato/consentimento quando necessário; recursos de estudo e recepção referenciados. | V02, V04, I04 |
| P22 | Ex-alunos IPUSP — `/1960-2/` | Índice histórico 1960–2019 e listagem de nomes/títulos de 1960; um link de 1969 aponta para prévia do WordPress. | Propor Egressos como página de serviços e vínculo; preservar histórico existente sob decisão institucional e curadoria de proteção de dados; não replicar listas nominais neste repositório. | D03 |
| P23 | 2ª via de diploma — `/diploma/` | Conteúdo de expedição de 1ª/2ª via e revalidação igual ao P10. | Fundir e redirecionar ao tópico correspondente de D02. | D02 |
| P24 | FAQ — `/faq-2/` | Dez questões: matrícula, trancamento total, reativação, calendário 2020/21, currículo 47011, grade, notas 2021 e ouvinte/estudante especial. | Reescrever como índice de perguntas com respostas breves e destinos canônicos; prazos, regras e exceções nas respectivas páginas. | S04 → A01, A02, A03, A04, A05, C03, I03 |

## Complemento da etapa 4 — rotas indexadas do site de produção

Sem alterar o inventário de 24 páginas diretas da prévia, a revisão do primeiro lote identificou duas rotas adicionais. Ambas constarão do mapa de migração, sem criar novas páginas para o mesmo assunto.

| Página atual | Diagnóstico | Destino |
| --- | --- | --- |
| [Habilitações](https://www.ip.usp.br/site/habilitacoes-graduacao/) | Página indexada com requisitos e prazos de abertura de habilitação que divergem de outros textos antigos e não identificam a matriz. | C02, C03 e A06, com destino principal C02. Confirmar requisitos e procedimento antes de publicar. |
| [Transferência interna e externa](https://www.ip.usp.br/site/apoio_aluno_gradip/transferencia-interna-e-externa/) | Variante de endereço contendo avisos de processos anteriores; não manter instruções concorrentes. | I02. Preservar histórico institucional e redirecionar ao destino canônico. |

## Entradas que não são páginas locais de texto (11/11)

| Entrada atual | Decisão proposta |
| --- | --- |
| Disciplinas (Júpiter) | Manter como atalho oficial em C03; não copiar catálogo. |
| Pró-Reitoria de Graduação | Link institucional em S03/S02 ou A08, sem página duplicada. |
| Manual do Aluno USP | Atualizar referência em I04; conferir edição. |
| Confirmação de autenticidade de diploma | Link de D02; verificar o serviço adequado ao tipo de documento. |
| Diploma virtual (Apoio ao aluno) | D02, separado do diploma digital. |
| Sistema Júpiter | A08 e links contextuais a operações no Júpiter; não criar outro manual redundante. |
| Tabela de contagem de créditos (.xls) | A07; avaliar substituição pela ferramenta vigente e adequação curricular; manter a antiga apenas como histórico identificado, se necessário. |
| Universidade de São Paulo (manual) | Mesmo destino I04; evitar dupla manutenção. |
| Vantagens de ser aluno USP | V01/V02 conforme assunto, preferir serviços primários atuais. |
| Portal Alumni | D03, com link de D02 quando o assunto for obtenção de documentos. |
| Diploma Virtual (Ex-Alunos) | D02; não repetir a orientação em D03. |

## Verificações prioritárias já sustentadas por fontes oficiais

As evidências a seguir identificam problemas de atualidade. Não são ainda a versão final dos procedimentos locais.

| Prioridade | Comparação e ação | Fonte de referência |
| --- | --- | --- |
| Alta | Segunda via: P10/P23 citam norma de 2008. A Secretaria Geral informa que a expedição é regida pela Resolução USP 8766/2025. Reescrever e confirmar procedimento local. | [Secretaria Geral — 2ª via](https://sites.usp.br/secretariageral/registro-de-diplomas/2%C2%AA-via-de-diploma/); [Resolução 8766/2025](https://leginf.usp.br/resolucoes/resolucao-no-8766-de-19-de-marco-de-2025-2/) |
| Alta | Normas: P04 relaciona DCN de 2011; a Resolução CNE/CES 1/2023 revoga a anterior. Conferir vigência e regras de transição dos currículos. | [DCN de Psicologia de 2023](https://portal.mec.gov.br/docman/outubro-2023-pdf/252621-rces001-23/file) |
| Alta | Calendário: P06 para em 2024; FAQ em 2020/21. Há calendário PRG 2027. Não transportar datas antigas para orientações atuais. | [Calendário USP 2027](https://prg.usp.br/wp-content/uploads/Calendario-Escolar-2027.pdf) |
| Alta | Ingresso: P01 remete ao SiSU e a uma tabela de vagas sem ano, P03 tem manual antigo. Há processo ENEM-USP e Provão Paulista documentados para 2027; confirmar oferta específica de Psicologia em cada edital. | [ENEM-USP](https://www.fuvest.br/enem-usp/); [Acervo Provão Paulista](https://www.fuvest.br/acervo-provao-paulista/); [FUVEST](https://www.fuvest.br/) |
| Alta | PUB: a indicação genérica de junho/inscrição PAPFE em P05 deve dar lugar à edição vigente e ao regramento específico. | [Programa PUB — PRIP](https://prip.usp.br/pub/); [Editais PRIP](https://prip.usp.br/sobre/legislacao-e-portarias/editais/) |
| Alta | Matrícula: P15 tem instruções mutuamente incompatíveis, e P24 repete parte delas. Confirmar com o Serviço de Graduação antes de redigir. | [JúpiterWeb](https://uspdigital.usp.br/jupiterweb/); calendário PRG e orientações locais vigentes |
| Alta | Currículo: P01/P10/P23 apresentam totais sem matriz; P24 usa currículo 47011. Incluir identificação da matriz, habilitação e transição, com 47012 e 47013 verificados junto ao Serviço de Graduação; preservar 47011 enquanto houver público. | JúpiterWeb e PPPs aprovados da unidade |
| Alta | Grade: a prévia termina em 2024/1, o que não representa oferta atual. A equipe deve fornecer grade homologada vigente. | Serviço de Graduação |
| Média | Estudante especial, transferência 2025, trancamento 2023, ATPA 2022 e Pró-Aluno 2024/25: avisos vencidos ou sem vigência explícita precisam virar histórico ou ser atualizados. | Editais/CG e equipes responsáveis |
| Média | O link de teste da apresentação, URL malformada de liga, atalhos repetidos e referência de prévia no índice de egressos não devem seguir para navegação final. | Inspeção dos conteúdos atuais |
| Média | Contatos, horários, equipe, tarifa no Cartão USP e links de setores são informação operacional, não presumidamente atual. | Serviço responsável por cada informação |

## Complemento do levantamento: Comissão de Graduação

A [página institucional atual da Comissão de Graduação](https://www.ip.usp.br/site/comissao-de-graduacao/) foi consultada em 23/12/2026 como destino indireto do item Comissões (P02). Ela apresenta atribuições e membros; não foi observado nela um índice dedicado a comunicados e deliberações. A proposta passa a prever uma área própria e explícita da CG, com página institucional e página de publicações públicas. O conteúdo institucional existente deve ser aproveitado e atualizado com os responsáveis, sem duplicação entre as páginas. Não se presume que todas as deliberações ou atas sejam públicas. Este complemento não altera a contagem original das 24 páginas diretas do menu.

## Lacunas em relação à proposta de reorganização

- Criar uma entrada inicial orientada a tarefas, com acesso destacado ao portal e aos serviços, evitando que a apresentação do curso seja obrigatória para quem precisa resolver uma pendência.
- Separar perfil de formação, habilitações e currículo; disponibilizar PPPs, matrizes, requisitos e regras de transição. Incluir AAC, AEX, ATPA e PCC conforme aplicabilidade, sem misturar unidades de medida e currículos.
- Criar orientação aos ingressantes e fluxos completos de requerimentos acadêmicos (aproveitamento, abertura de habilitação, trancamento total, reativação etc.) e acompanhamento de progresso.
- Dar visibilidade própria à iniciação científica, extensão, monitoria, tutoria, estágios curriculares, bolsas acadêmicas e permanência; distinguir atividades formativas de assistência.
- Orientar conclusão do curso como percurso, não só cerimônia/diploma; regularidade de ENADE quando pertinente.
- Integrar o Portal GRADIP à navegação do estudante, mantendo Júpiter como sistema oficial para operações de sua competência. Não anunciar módulos futuros como disponíveis.
- Criar área própria da CG, com competências, composição, funcionamento e comunicados/decisões públicas oficialmente autorizadas; publicar em um único destino e apontar a ele nas demais páginas.
- Criar índice canônico de normas/edital, atendimento e FAQ. Publicar datas, versão e situação de editais; garantir responsável por manutenção, atualização e revisão semestral.
- Preservar histórico de editais, grades e outros documentos conforme regras de guarda; o arquivo histórico não deve ser confundido com procedimento vigente.

## Aprovação da etapa

Resultado documental: 24/24 páginas internas e 11/11 entradas restantes classificadas, com destinos propostos. Os vínculos de conteúdo e a checagem final de normas, canais, vigências e URLs ainda precisam ser executados durante redação e revisão. A escolha do novo menu e dos destinos depende de aprovação do Serviço de Graduação. Não há autorização para alteração direta no WordPress.
