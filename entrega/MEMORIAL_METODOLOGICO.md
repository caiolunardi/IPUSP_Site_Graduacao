# Memorial de elaboração, revisão e validação do conteúdo da Graduação do IPUSP

**Versão para apreciação:** 26/12/2026  
**Responsável pela condução da proposta:** Caio Lunardi, Serviço de Graduação.  
**Destinatário:** equipe de informática do Instituto de Psicologia da USP e áreas responsáveis pelo conteúdo.  
**Referência do corpus revisado:** `0736eb0425d22b0090ad2acc082bb0168f51ff36` (repositório de trabalho, após a integração do PR #27).

Este memorial acompanha a proposta de reorganização da área de Graduação do site institucional. É um documento de prestação de contas do processo de elaboração e de orientação para a manutenção futura, não uma página do site nem uma homologação de conteúdo. A versão corrente contém 37 minutas, das quais 35 são candidatas à entrega. As páginas de estágios não obrigatórios (O02) e comunicados da Comissão de Graduação (S07) permanecem retidas. O aceite final e a publicação são decisões distintas.

## 1. Origem e finalidade

O trabalho começou antes da redação das páginas. Em 4 de dezembro de 2026, a contribuição do Serviço de Graduação foi preparada a partir da proposta de mudanças apresentada pela Profa. Márcia Helena da Silva Melo, no âmbito da reorganização do site, e do formulário “Atualização das informações da Graduação no site do IPUSP”.

A proposta da professora identificava um problema estrutural do site existente: “Apoio ao aluno” havia reunido assuntos muito diferentes (matrícula, estágios, diplomas, calendário, bolsas, entre outros), dificultando a localização da informação. Também identificava a diferença entre as experiências acadêmicas que o Instituto oferece e a visibilidade delas na navegação. O documento apresentava duas alternativas de organização por necessidades do público. O formulário solicitava contribuições sobre conteúdo, atualização, fontes, duplicações, atendimento, egressos, oportunidades, normas e procedimentos.

O Serviço de Graduação desenvolveu uma contribuição própria para a discussão com a comissão do novo site. A finalidade era aproveitar esse diagnóstico, preservar a organização por necessidades e especificar a ligação entre informações acadêmicas e serviços efetivos. O resultado não foi uma simples transcrição do site anterior nem a adoção automática de uma das duas alternativas.

Em 23 de dezembro, após reunião com a equipe de informática, a elaboração dos textos de toda a seção de Graduação passou a ser tratada como uma entrega específica do Serviço de Graduação. O material deveria ser organizado de forma que pudesse ser inserido no tema WordPress já estabelecido, sem exigir da informática uma nova definição de conteúdo, regras acadêmicas ou arquitetura visual.

### Documentos iniciais consultados

| ID | Documento | Finalidade e tratamento |
| --- | --- | --- |
| F01 | Proposta de mudanças.docx (Profa. Márcia Helena da Silva Melo) | Diagnóstico da navegação; duas alternativas de organização; ponto de partida do mapa de conteúdo. |
| F02 | Atualização-SITE-IP-GRADUAÇÃO — Google Formulários.pdf (04/12/2026) | Instrumento de consulta para identificar temas, lacunas, duplicações e responsabilidades. |
| F03 | 03_Contribuicao_proposta_novo_site.docx (Serviço de Graduação) | Contribuição à proposta, alinhada ao formulário: hierarquia, fontes, serviços, currículos, manutenção e integração GRADIP. |
| F04 | 01_Levantamento_consolidado_IPUSP.md (04/12/2026) | Levantamento de páginas públicas, fontes institucionais, PPPs e situação dos portais. |
| F05 | Capturas HTML das páginas da navegação Ensino → Graduação, 23/12/2026 | Inventário comparativo do conteúdo efetivamente encontrado na prévia; documentação das rotas e referências. |

Os documentos de trabalho F01–F04 foram consultados para este memorial. A identificação acima permite recuperar os originais junto aos responsáveis. Não se reproduzem aqui o formulário de edição, conversas, dados pessoais ou arquivos internos sem autorização. As conclusões editoriais estão registradas nos documentos de planejamento.

## 2. Como se utilizou inteligência artificial

A elaboração foi conduzida com assistência de IA, sob coordenação humana. O uso foi deliberado, informado e organizado por etapas.

- **Caio Lunardi / Serviço de Graduação:** definiu objetivos, informou rotinas reais, corrigiu interpretações, indicou fontes e prioridades, decidiu escopos e acompanhou a integração das alterações. As decisões de conteúdo não foram delegadas aos modelos.
- **ChatGPT e Dot:** auxiliaram no levantamento, classificação de páginas e links, elaboração de minutas, cruzamento de fontes, registro das decisões, organização em Markdown, revisão e conferência de alterações no repositório.
- **Claude:** realizou duas rodadas de auditoria crítica da proposta, incluindo comparação entre o conteúdo do site e a implementação documentada do GRADIP. Os resultados foram examinados antes de incorporar correções. A independência é de revisão por outro agente/modelo; não equivale a auditoria institucional certificada.
- **GPT/Codex:** realizou uma revisão editorial independente de português e linguagem de todas as páginas, em branch exclusiva, depois da consolidação dos ajustes anteriores. O diff foi conferido antes de o responsável integrar o PR.

A IA foi empregada para organizar evidências, redigir alternativas e localizar problemas; não para produzir normas, deliberar sobre currículos, validar documentos acadêmicos ou autorizar publicação. Uma resposta de modelo nunca foi tratada como fonte primária de informação institucional. Quando os modelos divergiram, recorreu-se aos documentos e ao conhecimento operacional das áreas; quando a evidência era insuficiente, a questão foi registrada como pendente.

O método utilizado separa produção, crítica, correção e aceite. O conteúdo foi trabalhado em branches e revisões identificáveis, com possibilidade de comparar cada alteração. O objetivo dessa divisão não é atribuir autoria automática ao sistema, mas reduzir erros, tornar as decisões rastreáveis e permitir revisão humana. O uso de diferentes modelos também não garante ausência de erro; por isso as ressalvas e os limites são preservados.

## 3. Levantamento do conteúdo anterior

Em 23/12/2026 foram recuperadas as 24 páginas HTML internas da navegação da Graduação disponível na prévia institucional. O inventário classificou:

- 35 entradas de menu: 24 páginas internas, 10 atalhos externos e um arquivo XLS;
- 226 ocorrências de links nos corpos das páginas, correspondentes a 203 pares página/destino e 192 destinos literais distintos;
- posteriormente, duas rotas adicionais localizadas na revisão de conteúdo de produção, sem criar páginas duplicadas;
- em uma etapa específica de mídia: 21 referências de vídeo, 30 endereços distintos de imagem e 30 endereços distintos de arquivos e modelos.

Os números descrevem o escopo observado, não todos os recursos do domínio da USP. O retorno HTTP 200 das páginas da prévia confirmou recuperação técnica, mas não vigência, exatidão ou validade de seus procedimentos.

Cada página recebeu um identificador de origem (P01–P24). A matriz documentou conteúdo encontrado, diagnóstico, tratamento proposto e destinos. Assim, era possível identificar se um assunto seria conservado, desmembrado, fundido, referenciado em fonte oficial ou mantido no acervo histórico. Não se recomendou apagar arquivos ou listas históricas indiscriminadamente.

### Exemplos concretos de diagnóstico e solução

| Origem | Problema observado | Tratamento proposto |
| --- | --- | --- |
| Apresentação do curso | Repetição de formação e ingresso, requisitos sem identificação de currículo, referências antigas. | C01 apresentação, C02 habilitações, C03 currículo e I01 ingresso, cada um com função própria. |
| Matrícula, trancamento e retorno | Orientações de anos distintos, canais conflitantes e procedimentos diferentes reunidos. | A03 distingue matrícula/retificação; A04 separa exclusão e trancamentos; A05 cancelamento/reativação/retorno; A01 calendário. |
| Diplomas | Primeira e segunda via em páginas parcialmente repetidas. | D02 reúne as instruções de diplomas, autenticidade e segunda via; D03 e FAQ remetem à referência. |
| Calendário e grade | Arquivos datados apresentados junto a orientações permanentes. | Fonte oficial por semestre, indicação de vigência e grade de consulta com distinção entre oferta e matrícula individual. |
| Bolsas, apoio e oportunidades | Auxílios de permanência misturados a programas acadêmicos e editais antigos. | O03/O05/O07 para formação; V01 para permanência; S05 concentra editais e avisos. |
| Estágios | A página existente tratava sobretudo de estágio não obrigatório. | O01 explica estágio curricular; O02 separa o fluxo de estágio não obrigatório e aguarda a área responsável. |
| Atendimento e FAQ | Dados repetidos e perguntas de edições anteriores. | S01 mantém contato e pedidos documentais; S04 responde de forma breve e encaminha à página principal. |
| Comissões | Gestão do curso misturada à apresentação. | S06/S07 área própria da CG; S03 identifica demais colegiados. |

Evidência: [Inventário comparativo](../planejamento/INVENTARIO_COMPARATIVO.md), [registro de referências legadas](../planejamento/REFERENCIAS_LEGADAS.md) e [mapa de navegação](../planejamento/MAPA_DE_NAVEGACAO.md).

## 4. Arquitetura de informação e diretrizes de conteúdo

As duas alternativas da proposta original foram conciliadas com a contribuição do Serviço de Graduação. O princípio adotado foi uma página canônica para cada assunto, com atalhos por público e necessidade quando úteis. Encontrar um assunto por dois caminhos é desejável; manter duas versões independentes de uma mesma regra não é.

A página inicial permite chegar diretamente aos serviços. O menu lateral oferece uma segunda forma de navegação, com a mesma hierarquia e os mesmos destinos. A observação da equipe técnica sobre a navegação lateral foi incorporada, posteriormente delimitada ao tema WordPress existente. Não se desenhou um novo tema nem se prescreveu implementação de componentes personalizados.

| Grupo | Minutas |
| --- | ---: |
| Página inicial G00 | 1 |
| Conheça o curso | 3 |
| Como ingressar | 4 |
| Vida acadêmica | 8 |
| Formação e oportunidades | 7 |
| Vida universitária e permanência | 4 |
| Conclusão e egressos | 3 |
| Comissão de Graduação | 2 |
| Informações e atendimento | 5 |
| **Total** | **37** |

Cada texto possui ID estável. O mapa associa origem, título, destino e referências cruzadas. A ficha editorial separada contém assunto, público, fontes, vínculos, limitações, responsáveis propostos e pendências. Assim, a informática recebe o conteúdo que deve inserir, enquanto as áreas que mantêm o site conservam a justificativa e a origem do texto.

O padrão editorial definiu português brasileiro claro, linguagem institucional cordial e direta, siglas explicadas, títulos funcionais, links descritivos, distinção de públicos e instruções de serviço com requisitos, prazo, canal e próximos passos. Uma FAQ deve responder à pergunta antes de remeter à orientação completa. Elementos de navegação, instruções e tabelas não são impostos a páginas onde não ajudem a compreensão. As informações essenciais não devem depender de imagens ou de documentos anexos.

Evidência: [Padrão editorial](../planejamento/PADRAO_EDITORIAL.md), [menu lateral](MENU_LATERAL.md), [índice das páginas](INDICE_PARA_REVISAO.md) e [mapa de vínculos](MAPA_DE_LINKS_INTERNOS.md).

## 5. Produção em nove etapas, com controle de versão

| Etapa | Entrega |
| --- | --- |
| 1 | Inventário comparativo, referências legadas, classificação das rotas. |
| 2 | Mapa da navegação, destinos de migração e definição de páginas canônicas; inclusão posterior da área da CG. |
| 3 | Padrão editorial e página-modelo de calendário, com ficha separada. |
| 4 | Redação de curso e ingresso: C01–C03 e I01–I04. |
| 5 | Vida acadêmica, atendimento e CG: A01–A08, S01–S03, S06–S07. |
| 6 | Formação, oportunidades e vida universitária: O01–O07 e V01–V04. |
| 7 | Conclusão e egressos: D01–D03. |
| 8 | G00, FAQ, editais e revisão cruzada dos 37 textos e 37 fichas. |
| 9 | Índice, pendências, registro de aprovação, guia WordPress e preparação de entrega. |

A proposta completa foi integrada após as etapas 7–9 e passou de um inventário de 194 pares de vínculos para links clicáveis diretamente nos textos. A conferência inicial de 97 destinos HTTPS registrou 91 respostas 200/206 e seis exceções 503; elas não foram tratadas como links comprovadamente acessíveis. Os atalhos diretos para o Portal GRADIP, grade e contagem de créditos foram refinados após solicitação do responsável.

A sequência não foi linear no sentido de encerrar toda validação antes de iniciar a etapa seguinte. Cada lote foi submetido à revisão e novas decisões puderam alterar textos já elaborados sem perder a versão anterior.

## 6. Conferência acadêmica e documental

A redação e as revisões foram embasadas em fontes institucionais, incluindo o JúpiterWeb, a Pró-Reitoria de Graduação, o Regimento Geral consolidado, o Regimento do IPUSP, atos normativos e editais específicos, além das páginas das áreas responsáveis. Fichas e documentos de validação registram os endereços utilizados e as datas de conferência. A consulta a uma página oficial não afasta a necessidade de confirmar a vigência e a aplicação local.

Em 24/12/2026 foi feita conferência complementar frente aos dispositivos aplicáveis do Regimento Geral, do Regimento do IPUSP e de normas associadas. Foram organizados 14 achados em 12 blocos de pauta institucional. Entre os temas: reativação, exclusão e trancamentos, recuperação, revisão de provas, recursos, exercícios domiciliares, abono de faltas e guarda religiosa, integralização e regras de ingresso. As normas e as rotinas do Serviço de Graduação não foram confundidas: as rotinas confirmadas foram registradas; as situações sujeitas à CG ou a outras áreas permaneceram em validação.

Exemplos de validação humana durante a revisão:

- Atendimento: prioridade de mensagens pelo WhatsApp no mesmo número institucional, atendimento presencial das 14h às 18h, WhatsApp em horário comercial, manutenção de telefone e e-mail. Solicitação de documentos e prazos conforme público; equipe identificada apenas por nomes e contatos confirmados.
- Reativação depois de trancamento total: solicitação por e-mail até uma semana antes da primeira interação de matrícula; datas concretas e calendário anual a ratificar.
- Exclusão de disciplinas: janela oficial do Júpiter e período complementar do Serviço de Graduação, com datas locais a definir. Retificação pelo Júpiter, sem inventar formulário GRADIP.
- Estudante especial/ouvinte: ausência de oferta atual informada pelo Serviço; ato ou registro da CG ainda a localizar. Não se declarou extinção definitiva da modalidade.
- Colação: único pedido para habilitações concluídas simultaneamente; conferência de integralização e documentos pelo Serviço.
- Segunda via do BUSP: diferenciação entre perda, roubo/furto e cartão defeituoso; atendimento presencial para avaliação de defeito, não por formulário.
- Canais de aproveitamento de estudos, encerramento de habilitação e cancelamento voluntário, intercâmbio e formulários: especificação conforme as informações confirmadas e respectivas condições de homologação.

A pauta das matérias não ratificadas é documento de trabalho das áreas acadêmicas. A informática não precisa decidir essas regras para criar as páginas em homologação.

Evidência: [Pauta de validação CG e Regimento Geral](PAUTA_VALIDACAO_CG_E_REGIMENTO.md), [pendências](PENDENCIAS_DE_VALIDACAO.md) e [registro de aprovação](REGISTRO_DE_APROVACAO.md).

### 6.1 Projetos pedagógicos e coexistência de currículos

Os PPPs foram considerados desde o levantamento de 4/12, quando se tinham referências dos currículos 47012 e 47013. Em 25/12, o Serviço de Graduação forneceu três PDFs extraídos do Júpiter, correspondentes aos currículos 47011, 47012 e 47013. Também foi consultada uma versão textual de trabalho para confronto, sem tratá-la como a versão oficial a publicar.

As matrizes de Formação de Psicólogo, Bacharelado e Licenciatura foram consideradas separadamente. A proposta passou a explicitar a coexistência dos currículos 47011 (ingressantes até 2021), 47012 (2022–2026) e 47013 (a partir de 2027), preservando a necessidade de conferir o vínculo efetivo do estudante no Júpiter e eventuais regras de transição. O currículo 47010 não foi incluído no lote vigente.

As duas cópias dos PPPs 47011 e 47012 foram preservadas byte a byte, com identificação e hashes. O PPP oficial 47013 fornecido continha 43 páginas, marcas de revisão, anexos incompletos e ausência de texto extraível; a tentativa de integração também encontrou limite de tamanho. Decidiu-se manter a referência à aba de projeto pedagógico do Júpiter, sem anexar a versão de trabalho ao site.

A conferência não se limitou à redação: identificou divergências concretas de estágio, créditos eletivos, extensão e outros componentes. Por exemplo, o 47011 apresenta 420h e 400h de estágio da Licenciatura em pontos distintos; no 47012 há divergências de estágio de Bacharelado e de oferta/soma da Licenciatura; no 47013 faltam os anexos completos de Bacharelado e Licenciatura e existem correções visuais não consolidadas. A conferência registrou página, valor e fonte para posterior decisão institucional. A redação do site não incorporou estimativas ou totais controvertidos.

A revisão editorial de 26/12 ainda apontou que a frase sobre ausência de AAC na Licenciatura pode ser interpretada como válida a todos os currículos. O texto foi mantido para decisão acadêmica. Isso exemplifica a distinção entre aprimoramento linguístico e alteração de requisito de formação.

Evidência: [Conferência dos PPPs](CONFERENCIA_PPPS.md), [identificação das versões](../documentos/ppp/README.md), fichas C03/A06/A07 e [pendências humanas da revisão editorial](revisao-editorial-01/PENDENCIAS_HUMANAS.md). Fonte pública de consulta: [Cursos de ingresso — JúpiterWeb](https://uspdigital.usp.br/jupiterweb/jupCarreira.jsp?codmnu=8275).

## 7. Auditorias independentes e tratamento

### AUD-01 — Primeira auditoria do conteúdo (24/12/2026)

Objeto congelado: `c5e476a8580498dda3164fa576e7b72049b647a6`, após PR #10. A auditoria externa ao agente de redação, realizada com Claude, recebeu a proposta, fontes e contexto de elaboração. Sua finalidade era procurar falhas reais, inclusive inconsistências em relação ao GRADIP, e propor melhorias na redação.

Foram reportados 36 achados, incluindo três impeditivos de publicação:

1. A contagem de créditos anunciada não abrangia todos os currículos então considerados.
2. A grade visual ainda não correspondia a oferta oficialmente publicada, segundo o material auditado.
3. Divergência na abertura do PAPFE 2027 em fontes consultadas.

Também foram identificadas respostas insuficientes na FAQ, lacunas de atendimento, desatualizações, dúvidas normativas, redundâncias e referências que precisavam de confirmação. A produção de textos substitutos pelo auditor foi considerada proposta, e não aceite automático.

A resposta registrada no PR #11 tratou individualmente os 36 achados (12 corrigidos documentalmente, 18 condicionados à validação e seis pendentes na classificação dessa entrega). Classificações foram refinadas em rodadas posteriores; não se somam automaticamente os estados de momentos diferentes. Foram atualizadas as fichas e as 37 minutas, explicitado o alcance do GRADIP e reformulada a FAQ.

A auditoria não revalidou todos os links externos nem testou as telas autenticadas. Essas limitações foram mantidas. Não houve alteração do WordPress em decorrência da auditoria.

### AUD-02 — Segunda auditoria (24/12/2026)

A segunda revisão examinou o tratamento anterior, a coerência site/portal e a aplicabilidade das redações corrigidas. O parecer distinguiu duas decisões:

- Entrega dos materiais à informática no início de janeiro: apta com correções prévias.
- Publicação em produção naquele momento: não apta; persistiam questões do GRADIP, da grade e da contagem de créditos.

Na reapreciação, o auditor classificou os 36 achados anteriores em 17 resolvidos, 12 parcialmente resolvidos, seis pendentes e um fora do escopo. Identificou 24 novos pontos e propôs 11 páginas reescritas, além de alterações localizadas. Entre as questões relevantes estavam a divergência de rótulo no formulário de exclusão, os prazos de habilitação, o fluxo do cartão defeituoso, informações de cancelamento e certificado, critérios para aprovação das páginas e a situação dos formulários anunciados.

O responsável autorizou a incorporação das correções editoriais seguras; o PR #23 adaptou os textos à realidade informada e consolidou o lote candidato de 35 páginas. Estágios não obrigatórios e comunicados da CG ficaram retidos. Os materiais audiovisuais permaneceram no inventário até autorização, comprovação de pertinência e acessibilidade. Os ajustes subsequentes nos PRs #24–#26 trataram currículo, procedimentos, atendimento e a conferência dos PPPs.

A segunda auditoria também registrou limitações: vídeos, alguns destinos externos, telas com login e parte da consulta normativa não foram integralmente verificados. Os relatórios integrais de trabalho são preservados no acervo restrito, não reproduzidos neste documento para a informática. O [tratamento público dos achados](TRATAMENTO_AUDITORIA.md) registra o que foi alterado, condicionado ou mantido em aberto.

### REV-EDITORIAL-01 — Revisão de português (26/12/2026)

Após a consolidação documental de 25/12, foi solicitado a GPT/Codex que atuasse como revisor sênior de língua portuguesa, de forma independente. O mandato exigia leitura crítica de todas as 37 páginas, primeira avaliação antes dos pareceres anteriores, naturalidade, correção gramatical e preservação de fatos, normas, canais, prazos e links. Foi expressamente descartado o uso de detectores de IA como medida de qualidade textual.

Base: `b6e38fc2e8bbf7d1ccb4e91d31e5bc31a0f7d1ca`.  
Commit da revisão: `e9b10afeb5bea02c40b4e22d0dc02cb90af0c9d7`.  
Integração: PR #27, em `0736eb0425d22b0090ad2acc082bb0168f51ff36`.

Resultado informado e documentado:

- 37 páginas lidas; 35 candidatas avaliadas; 37 intervenções localizadas em 20 páginas; 15 candidatas mantidas; O02 e S07 lidas e preservadas integralmente.
- Correção de regência, frases incompletas, siglas, repetições e rótulos pouco descritivos. Exemplos incluem a formulação sobre o diploma de Bacharelado, o pedido de documentos e os links para grade/contagem.
- 203 ocorrências de links internos nos textos (201 remissões e dois PDFs) com destinos existentes, e 736 referências relativas nos 64 arquivos Markdown materializados. 113 destinos HTTPS distintos preservados, sem nova consulta HTTP integral.
- Comparação da sequência de numerais e destinos, títulos, níveis, tabelas e hashes; nenhum indicador automatizado substituiu a leitura do significado.
- Parecer: apto com ressalvas, para apreciação editorial, sem homologar currículo, operação ou publicação.

O Dot conferiu o diff dos 31 arquivos da revisão antes da integração. A ressalva específica da redação sobre AAC na Licenciatura foi encaminhada à pauta curricular, não resolvida por inferência.

Evidências: [relatório editorial](revisao-editorial-01/RELATORIO.md), [matriz das 37 páginas](revisao-editorial-01/MATRIZ_COBERTURA.md), [pendências humanas](revisao-editorial-01/PENDENCIAS_HUMANAS.md), [verificações](revisao-editorial-01/VERIFICACOES.md) e [registro estruturado](revisao-editorial-01/VERIFICACOES.json).

## 8. Curadoria de mídias, documentos e acessibilidade

Foram inventariados 21 vídeos existentes e 30 endereços exclusivos de imagens, além de modelos e PDFs legados. A consulta a metadados do YouTube recuperou 20 referências, uma retornou 404. Foram selecionados inicialmente cinco vídeos de apresentação do curso e um de vida estudantil, com 14 em reserva e o vídeo antigo de ingresso excluído. O principal poderá ser incorporado se o tema disponibilizar o recurso; os demais, vinculados, após validação de conteúdo, autorização e acessibilidade. Metadados não comprovam reprodução, legenda, vigência ou autorização.

Quatro imagens de entidades estudantis foram selecionadas como candidatas, sujeitas à confirmação da entidade; fotografias individuais da equipe foram excluídas, preservando somente nomes e contatos profissionais confirmados. Material de estágio antigo aguarda proposta da área. Campanhas de ingresso, grades e editais vencidos não foram reaproveitados como conteúdos atuais. Listas nominais e arquivos históricos não foram replicados na proposta.

A primeira seleção foi retirada dos textos após AUD-02 e permanece no inventário para validação. Não foram geradas imagens artificiais para simular o Instituto nem foram copiados vídeos. O WordPress deve aproveitar a biblioteca institucional quando os direitos e a pertinência estiverem confirmados. Textos de instrução devem ser suficientes independentemente de mídia; descrições alternativas e legendas devem ser consideradas na implementação.

Evidência: [Inventário de mídias e documentos](INVENTARIO_MIDIAS_E_DOCUMENTOS.md), [conferência de links](CONFERENCIA_LINKS.md). A revisão anterior registrou respostas diretas para 95 de 101 destinos HTTPS originais, com seis exceções 503 localizadas em fontes oficiais indexadas. O resultado descreve a checagem daquela rodada, não garante disponibilidade futura.

## 9. Integração com os sistemas acadêmicos

Uma decisão central do responsável foi estrear o site novo em conjunto com o Portal GRADIP novo. O site orienta; o GRADIP executa e permite acompanhar serviços homologados; o Júpiter continua como referência para operações e registros acadêmicos de sua competência. Os acessos diretos ao Portal de Serviços dos Alunos, grade visual, contagem de créditos e WhatsApp foram integrados à entrada e aos textos pertinentes.

Na contribuição inicial de 4/12, o Painel de Solicitações em Apps Script era o serviço em produção informado pelo Serviço. A versão candidata, por decisão posterior, passou a considerar a transição para o novo portal e o lançamento conjunto. Essa evolução não equivale a afirmar que cada funcionalidade nova já está em produção. O lançamento exige verificação separada do acesso, perfis, formulário, grade publicada, alcance do cálculo curricular, protocolos existentes e notificações.

O sistema de chamados em planejamento futuro não foi anunciado como disponível. Solicitações por e-mail e Júpiter continuam descritas conforme o procedimento confirmado, até uma mudança efetivamente homologada. O projeto deste site não modificou os sistemas acadêmicos ou a infraestrutura do Portal GRADIP.

## 10. Trilha das revisões no repositório de trabalho

Os PRs foram utilizados para separar lotes, permitir revisão das diferenças e preservar a identificação de versões. A integração à main registra evolução da proposta, não autorização de publicação no site institucional. A tabela abaixo identifica os registros que sustentam o memorial; os números referem-se ao repositório de trabalho, e são mantidos como trilha técnica, não como tarefa para a informática.

| PR | Conteúdo e finalidade |
| --- | --- |
| #1 | Etapas 1 e 2 — inventário comparativo e arquitetura de informação |
| #2 | Complementa a proposta com área própria da Comissão de Graduação |
| #3 | Etapa 3 — padrão editorial e página-modelo |
| #4 | Etapa 4 — textos de Curso e Ingresso |
| #5 | Etapa 5 — Vida acadêmica, atendimento e Comissão de Graduação |
| #6 | Etapa 6 — Estágios, formação, oportunidades e permanência |
| #7 | Etapas 7–9 — Proposta completa de conteúdo da Graduação |
| #8 | Navegação clicável nas 37 páginas da proposta |
| #9 | Destaca o Portal de Serviços dos Alunos (GRADIP) |
| #10 | Atalhos diretos para grade visual e contagem de créditos |
| #11 | Revisão editorial das 37 páginas e tratamento da auditoria externa |
| #12 | Especifica o menu lateral da Graduação |
| #13 | Adequa a entrega ao tema WordPress institucional |
| #14 | Consolida mídias e revisa links da Graduação |
| #15 | Validação institucional: atendimento preferencial por WhatsApp |
| #16 | Validação institucional: prazos e pedidos de documentos |
| #17 | Validação institucional: reativação de matrícula |
| #18 | Validação institucional: estudante especial sem oferta atual |
| #19 | Conferência do Regimento Geral e pauta de validação da CG |
| #20 | Validação institucional: canal de retificação de matrícula |
| #21 | Validação institucional: colação, segunda via e aproveitamento |
| #22 | Validação institucional: segunda via do BUSP |
| #23 | AUD-02: consolidação editorial e lote candidato à entrega |
| #24 | Ajusta informações curriculares ao Júpiter e corrige redação |
| #25 | Compatibiliza atendimento e pedidos do site com o Portal GRADIP |
| #26 | Inclui PPPs oficiais e complementa orientações curriculares |
| #27 | IPUSP-SITE-REV-EDITORIAL-01: revisão de linguagem das 37 páginas |

Os PRs #1–#27 constam como integrados na consulta ao GitHub de 26/12/2026. A versão de análise ao final desse ciclo é `0736eb0425d22b0090ad2acc082bb0168f51ff36`. Este memorial não altera a versão das páginas. Quando houver correções decorrentes do aceite, registrar o novo SHA e a relação de mudanças.

## 11. Entrega à informática e condições de publicação

Para garantir que a equipe técnica possa executar a alimentação sem reconstruir as discussões, o material de entrega institucional deve ficar separado do ambiente de elaboração. Proposta de organização:

- README com ponto de partida, estado de aceite e instrução de leitura;
- páginas aprovadas, cada uma em arquivo próprio, identificadas por ID e título;
- mapa da navegação e menu lateral, com página inicial e destinos;
- mapa de links, conversão de caminhos relativos e redirecionamentos;
- PDFs e mídias autorizados, com identificação de versões;
- guia de implantação WordPress, com indicação de páginas retidas, condições de publicação e testes de navegação;
- memorial metodológico, matriz de cobertura e resumo das auditorias e pendências relevantes, separados dos textos públicos;
- registro de aceite e versão do conjunto efetivamente entregue.

Esta organização explicita a origem e o rigor do trabalho sem exigir o acesso ao histórico completo de conversas, rascunhos e cópias internas do processo. Os documentos de apoio só deverão ser incluídos integralmente quando apropriados ao público e autorizados. As referências do memorial deverão apontar à documentação aprovada para a entrega, ou identificar claramente as fontes mantidas sob guarda do Serviço.

Os textos serão inseridos no tema WordPress existente, preservando a hierarquia e os destinos. A informática confirma base de URLs, resolve links relativos Markdown em rotas institucionais, mantém os atalhos diretos de serviços, insere PDFs autorizados na biblioteca de mídia e verifica navegação implantada. Não é atribuição da informática decidir uma regra acadêmica ou homologar um serviço do GRADIP.

### Etapas de aceite

1. Leitura final e aceite de cada página pelo Serviço de Graduação, com identificação da versão.
2. Confirmação ou sinalização explícita das questões acadêmicas e institucionais pelas áreas responsáveis.
3. Preparação do pacote de entrega e entrega à informática; material que requer decisão pode ficar retido.
4. Alimentação do WordPress em ambiente de homologação, com conferência das rotas, documentos, navegação e tema existente.
5. Homologação funcional do GRADIP e confirmação da disponibilidade dos serviços anunciados.
6. Atualização de datas e editais na data efetiva de estreia, validação de mídias e redirecionamentos.
7. Autorização institucional de publicação e conferência pós-implantação.

O registro de aprovação ainda é de proposta revisada, não de aceite integral. A entrega técnica inicial pode anteceder a resolução de questões acadêmicas, desde que a situação de cada página seja explícita e as condições de publicação sejam respeitadas.

Evidência: [Guia WordPress](GUIA_WORDPRESS.md), [registro de aprovação](REGISTRO_DE_APROVACAO.md), [índice para revisão](INDICE_PARA_REVISAO.md).

## 12. Manutenção e limites

O conteúdo deve continuar correto depois da estreia. A proposta recomenda indicação de responsável e substituto por página, data de revisão e eventos de atualização: semestre, calendário, edital, alteração normativa, disponibilidade de sistema ou mudança de contato. A informação canônica deve ser atualizada uma vez, com revisão de suas remissões. Editais encerrados e versões históricas permanecem identificados, não misturados à orientação vigente.

Ainda estão em validação, entre outros pontos, a ratificação de requisitos e transições dos currículos, a versão consolidada do PPP 47013, o alcance de AAC na Licenciatura, os prazos locais da CG, a atualização do material de estágio não obrigatório, a composição e os comunicados da CG, os documentos e canais que dependem de confirmação, e o aceite e homologação dos serviços do Portal GRADIP. Os documentos de pendências detalham cada caso e sua área responsável.

Nenhuma das verificações de links e estrutura comprova integralmente a validade normativa, a disponibilidade futura de uma página externa, a autorização de mídias ou a operação dos sistemas autenticados. Não foi conduzido um teste humano formal de usabilidade de todas as páginas implantadas. As auditorias são avaliações assistidas por IA e confrontadas com evidências; não substituem a avaliação das autoridades acadêmicas nem a homologação técnica.

## 13. Conclusão

O processo de elaboração combina a proposta inicial da comissão, o conhecimento operacional do Serviço de Graduação, a leitura do conteúdo existente, fontes institucionais, projetos pedagógicos, produção documentada, auditorias independentes e revisão de linguagem. A inteligência artificial contribuiu para ampliar a capacidade de análise e produção, e os controles utilizados permitiram identificar incorreções, preservar as decisões confirmadas e manter em evidência o que ainda precisa de validação.

Mais importante que o volume de páginas ou de revisões é a possibilidade de explicar de onde veio cada orientação, por que foi reorganizada, quem deve confirmá-la e como a informação poderá ser mantida. É esse o propósito da documentação que acompanha a proposta. O conteúdo final só se torna oficial após as decisões e verificações institucionais correspondentes.
