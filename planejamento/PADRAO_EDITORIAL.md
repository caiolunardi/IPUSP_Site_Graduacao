# Etapa 3 — Padrão editorial para as páginas da Graduação

**Situação:** proposta para aprovação, aplicável às 37 páginas do [mapa de navegação](MAPA_DE_NAVEGACAO.md). O objetivo é facilitar a leitura pelo público e a inserção do material em WordPress, sem prescrever alterações no template.

## 1. Premissas

A pessoa que chega a uma página deve conseguir identificar rapidamente o assunto, a quem se aplica, o que fazer e qual canal utilizar. A apresentação institucional não substitui a orientação de serviço. O site orienta; o GRADIP executa e acompanha os serviços disponíveis; o Júpiter mantém as operações acadêmicas de sua competência.

- Escrever em português brasileiro, com voz institucional, cordial e direta. Priorizar termos reconhecíveis por estudantes e candidatos.
- Começar pela informação útil. Evitar introduções longas, linguagem de regulamento quando não necessária, siglas sem explicação ou referências genéricas à seção de atendimento.
- Explicar as siglas na primeira ocorrência relevante: por exemplo, Comissão de Graduação (CG). Conservar nomes oficiais dos programas e sistemas.
- Orientar a ação com verbos claros: consultar, solicitar, acompanhar, apresentar, verificar. Preferir “Consulte o calendário acadêmico” a “Clique aqui”.
- Não transformar esta regra em obrigação de escrever parágrafos ou seções desnecessários. Uma página curta, que resolve a tarefa, é suficiente.
- Diferenciar com precisão o estudante regularmente matriculado, ingressante, egresso, estudante especial, candidato e servidor. Não pressupor que as regras de um público se aplicam aos demais.

## 2. Estrutura comum e tipos de página

O título da página identifica a tarefa ou o tema. Em seguida vem um parágrafo curto, com a finalidade e o público a que se refere. Quando houver uma ação principal, ela aparece cedo, com link descritivo. Esclarecer condições e exceções próximas da instrução que modificam.

| Tipo | Conteúdo necessário, conforme aplicabilidade |
| --- | --- |
| Entrada ou índice | Resumo breve, atalhos organizados por tarefa ou público, sem copiar a informação das páginas de destino. |
| Informativa | O que é; a quem interessa; informações essenciais; onde aprofundar ou obter orientação. |
| Procedimento acadêmico | Quem pode solicitar; requisitos e condições; quando; passo a passo (incluindo confirmação/acompanhar, quando existir); documentos; exceções, efeitos ou impedimentos; canal e prazo de resposta validados. |
| Documento ou calendário | Fonte oficial titular, edição/vigência, forma de acesso, distinção entre informação vigente e arquivo histórico, indicação de atualização. |
| Editais e comunicados | Título, área responsável, data de publicação, período ou vigência, público, situação (em andamento, encerrado, substituído ou retificado) e acesso à publicação oficial. Não criar cópia independente do mesmo documento. |
| FAQ | Pergunta em linguagem de estudante; resposta breve e caminho para a página que mantém a instrução completa. Não reiterar longas regras, valores ou prazos. |

Usar subtítulos que descrevam a informação (“Como solicitar”, “Quem pode solicitar”, “Prazos”, “Documentos necessários”) apenas quando forem pertinentes. Passos sequenciais são listas numeradas; requisitos sem ordem são listas simples. Não impor um tamanho fixo a todas as páginas.

## 3. Formato de entrega à informática

### 3.1 Separação obrigatória

- **Texto da página:** um arquivo Markdown que contém somente material para o público, sem comentário de revisão, ID técnico, instrução à TI, placeholder ou fonte de trabalho privada.
- **Ficha editorial:** arquivo separado que identifica ID, título, destino proposto, público, página de origem, fontes, data da checagem, responsável pela validação, pendências de conteúdo e mapa de links. Não inserir a ficha no WordPress.
- **Índice final de entrega:** associação de cada ID aprovado a um arquivo de texto, título/menu, caminho definitivo e vínculos internos. As fichas são material de conferência e manutenção, não texto do site.

Durante as etapas de elaboração as páginas ficam em área identificada como proposta; somente textos devidamente aprovados vão para `paginas/`. A [página-modelo](modelo/A01_CALENDARIO_ACADEMICO.md) é uma proposta, e sua ficha está em [documento separado](modelo/FICHA_A01.md).

Arquivos de redação seguem o identificador do mapa, por exemplo, `A01_CALENDARIO_ACADEMICO.md`. Uma página por arquivo, sem arquivos agregados que misturem conteúdo de destinos diferentes.

### 3.2 Tradução do Markdown para WordPress

| No arquivo | Orientação de inserção |
| --- | --- |
| `# Título da página` | Título nativo de página do WordPress; se o template já o renderiza, não duplicar no corpo. |
| `## Título de seção`, `### Subseção` | Cabeçalhos de nível 2 e 3 em ordem lógica. |
| Parágrafos, listas simples e numeradas | Blocos nativos correspondentes. Não copiar os caracteres Markdown literalmente para a interface. |
| Texto em negrito | Ênfase seletiva, sem usar negrito como substituto de títulos. |
| `[Rótulo descritivo](URL)` | Link correspondente; preservar URL verificada. Uma ação principal pode ser apresentada como botão se o template oferecer esse recurso. |
| Tabela simples | Usar apenas quando comparação tabular for indispensável. Preferir listas para etapas; assegurar cabeçalhos e leitura fluida no celular. |

A equipe de informática define a apresentação visual dentro do template, preservando o conteúdo e a hierarquia. Não exigir HTML, CSS ou JavaScript novo para publicar um texto. Evitar diagramas como único meio de transmitir uma instrução.

### 3.3 Links internos e externos

Na elaboração e revisão, inserir **links Markdown relativos diretamente no corpo**, apontando ao arquivo de texto da página proposta (não à sua ficha). Isso permite navegar no GitHub antes de o WordPress existir. O ID e o rótulo permanecem mapeados na ficha; não inventar URLs funcionais nem usar `#` como link fictício. Após aprovar as páginas e os endereços definitivos, substituir os caminhos relativos dos arquivos pelas URLs WordPress correspondentes. Preservar os rótulos e os links externos oficiais; nunca publicar um link para o GitHub ou para a prévia como destino de uma página institucional. O texto da ligação deve indicar o que a pessoa encontrará; documentos informam tipo/edição quando relevante (por exemplo, PDF de determinado ano). Não abrir nova janela sem necessidade e informar esse comportamento quando adotado.

Links a portais e sistemas precisam estar ativos e ser adequados ao público. Não anunciar funcionalidade futura na mesma lista de serviços disponíveis; distinguir Júpiter, GRADIP e atendimento. Se um serviço mudar de plataforma, atualizar seu endereço de referência e os links apontados pelo índice, sem reescrever todas as orientações.

## 4. Como evitar informação antiga ou incorreta

### 4.1 Hierarquia de fontes

1. Normas oficiais vigentes (Normas USP, atos e resoluções pertinentes, legislação e documentos do órgão competente).
2. Editais e calendários oficiais do processo e ano em questão, publicações PRG, FUVEST, PRIP, Secretaria Geral ou demais órgãos responsáveis.
3. PPPs, matrizes curriculares, registros públicos do Júpiter e atos aprovados na unidade, conforme público e vigência.
4. Procedimento operacional validado pelo Serviço de Graduação, CG/CoC ou equipe responsável, incluindo instruções e canais efetivamente disponíveis no GRADIP.
5. Site antigo, planilhas antigas e FAQ histórico como fontes de inventário, nunca como prova autônoma de regra atual.

A ordem é de confiança na autoridade sobre o assunto, não de substituição automática: uma norma geral não esclarece todos os procedimentos locais. Em divergência, registrar a questão e consultar a autoridade competente antes de afirmar a orientação. Não presumir que um resultado de pesquisa ou um documento acessível é vigente.

### 4.2 Registro mínimo de verificação

Para cada regra que possa mudar o comportamento do leitor (requisito, prazo, canal, documento, efeito, valor, carga horária, atribuição), a ficha identifica:

| Campo | Registro esperado |
| --- | --- |
| Informação / trecho | Afirmação verificável ou bloco específico. |
| Fonte | URL oficial, norma, ato ou confirmação institucional, com seção/artigo quando necessário. |
| Aplicabilidade | Ano/semestre, currículo, habilitação, público e exceções quando pertinentes. |
| Checagem e situação | Data da conferência e condição: confirmada, pendente, histórica ou inválida para o caso. |
| Responsável | Área que valida o procedimento/ato e deve atualizar o conteúdo. |

Fontes privadas, dados de alunos e registros restritos não são incluídos no repositório público; só se registra a validação institucional sem expor essas informações. Informações não verificadas não vão para texto aprovado. É melhor manter um serviço pendente de publicação do que publicar uma instrução incerta. O texto pode remeter à fonte responsável se isso resolver uma necessidade de consulta sem prometer uma ação indisponível.

### 4.3 Vigência e manutenção

- Para prazos semestrais, indicar ano/semestre e encaminhar à página canônica de calendário. Não transcrever as datas em vários lugares.
- Para editais e comunicações, marcar a edição vigente; separar arquivos históricos, retificações e avisos encerrados. Não aproveitar datas/formulários de edição anterior como se fossem atuais.
- Para currículo, identificar matriz e habilitação; não generalizar números, créditos e horas de um currículo a todos os estudantes.
- Usar data de revisão ou atualização real nas páginas em que faz diferença. Não preencher uma data de publicação futura no arquivo de proposta.
- Reavaliar os conteúdos de calendário, matrícula, grade, editais e serviços a cada mudança e antes do semestre pertinente. As páginas estáveis devem ser revistas quando mudar norma, estrutura ou atendimento. Cada página terá um responsável editorial e substituto a indicar no fechamento.
- Preservar o histórico necessário; comunicar retificação no local de referência sem apagar documento histórico que deva ser conservado.

## 5. Uma informação, uma página principal

O [mapa](MAPA_DE_NAVEGACAO.md#4-conteúdo-único-por-assunto) é a referência dos destinos canônicos. Antes de escrever, verificar se a instrução já tem outro destino. Se precisar reaparecer por contexto, usar explicação mínima e link. Em particular:

- C03 contém requisitos e matriz; A07 orienta acompanhamento, D01 a conclusão.
- A01 contém datas; A03/A04/A05 remetem ao calendário e tratam suas operações próprias.
- D02 concentra diplomas; D03 e FAQ encaminham o público.
- A08 reúne acesso aos sistemas; páginas temáticas remetem à funcionalidade pertinente (não listam todos os serviços).
- S06 reúne competências/composição da CG; S07 reúne comunicados e deliberações autorizados; S05 é índice geral e aponta aos documentos oficiais, sem copiar.

## 6. Acessibilidade e leitura

As páginas devem ser inteligíveis quando lidas sem imagens, no celular ou por tecnologia assistiva. Manter ordem lógica de títulos, links descritivos e listas semânticas. Textos relevantes em imagens, banners, vídeos e PDFs também precisam estar disponíveis de forma acessível. Imagens informativas requerem descrição que cumpra sua função; decorativas não devem adicionar ruído. Se uma tabela ou PDF for indispensável, preservar cabeçalhos, ordem de leitura e resumo da finalidade. Não depender de cor, posição ou ícone isolado para explicar ações ou status. A validação de interface do template será posterior; estas regras não certificam conformidade de acessibilidade do WordPress.

## 7. Conferência e aprovação por lote

Antes de entregar uma página para aprovação, confirmar:

- [ ] ID, título e destino coerentes com o mapa; público e propósito claros.
- [ ] Procedimento completo quando aplicável: quem, requisitos, quando, como, documentos, efeitos e canal.
- [ ] Toda regra material confirmada em fonte competente e aplicável; nenhuma pendência bloqueante no texto de publicação.
- [ ] Links externos verificados e internos identificados/destinos resolvidos antes de publicar; nenhuma URL de prévia ou formulário vencido como ação vigente.
- [ ] Conteúdo único por assunto; sem contradições com outros textos ou regras de outro currículo.
- [ ] Hierarquia, linguagem e navegação simples; texto e ficha editorial separados.
- [ ] Arquivo individual em PT-BR, responsável pela atualização indicado, texto aprovado pela área competente.

Fluxo: redação → conferência das fontes → revisão pelo responsável do Serviço de Graduação e demais áreas pertinentes → aprovação da página → lote de entrega. Dúvidas reais serão consolidadas para decisão; não se exige aprovação de cada palavra isoladamente. Na etapa 8, a revisão cruzada inclui todas as páginas, links e referências para eliminar regressões e repetições. Na etapa 9, somente conteúdo aprovado será entregue à TI.

## 8. Página-modelo

Escolheu-se [Calendário acadêmico (A01)](modelo/A01_CALENDARIO_ACADEMICO.md) para demonstrar finalidade clara, acesso prioritário à fonte oficial, separação de vigência e links relacionados. É um exemplo de página documental; a estrutura de procedimento será usada nos lotes seguintes. A [ficha](modelo/FICHA_A01.md) explica fontes, links internos e o que ainda precisa ser confirmado. Esta etapa não autoriza publicação da página-modelo.
