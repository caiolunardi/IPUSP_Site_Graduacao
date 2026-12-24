# Guia de implantação em WordPress

**Preparado para a equipe de informática, a ser utilizado somente após o aceite editorial.** A proposta contém 37 textos; nenhum é declarado homologado neste pacote. O site institucional explica, o Portal GRADIP será o canal de serviços digitais na estreia e o Júpiter mantém registros e operações acadêmicas.

## 1. Preparação

- Usar a versão aprovada do [índice](INDICE_PARA_REVISAO.md), com um arquivo por página. As fichas são documentos de conferência, não conteúdo público.
- Confirmar a base e os endereços definitivos, incluindo a página inicial G00 e as oito seções expansíveis. Não assumir que `/site/graduacao/` esteja livre: é conteúdo da CCInt. Havendo conflito, selecionar nova rota e manter a mobilidade acessível no seu destino.
- Criar backup do conteúdo e registrar URLs atuais de produção; usar ambiente de homologação sem indexação pública. Não utilizar dados pessoais reais para testes.
- O menu Ensino → Graduação deve abrir G00. Preservar a ordem dos oito grupos conforme o mapa, com indicação de página ativa e expansão por teclado. Não criar páginas vazias só para representar os grupos.

### Menu lateral da Graduação

Usar o [menu lateral especificado](MENU_LATERAL.md) em G00 e em todas as páginas internas. Reaproveitar a navegação vertical do tema: início clicável, oito grupos expansíveis, seção ativa aberta e item atual destacado. Em telas estreitas, apresentar o botão expansível “Menu da Graduação” antes do conteúdo. Renderizar a mesma árvore de destinos aprovados, sem duplicá-la dentro dos textos. A home mantém seus atalhos, e o menu permite navegar sem voltar a ela.

## 2. Inserir os textos

| Elemento no Markdown | Elemento WordPress |
| --- | --- |
| Título `#` | Título nativo da página (não repetir no corpo). |
| `##` e `###` | Blocos de título H2/H3 em sequência. |
| Parágrafo, lista e tabela | Blocos semânticos nativos; evitar HTML/CSS customizado desnecessário. |
| Link externo | Preservar URL verificada e rótulo descritivo; revalidar antes de publicar. |
| Link interno relativo no Markdown | Manter o rótulo clicável; identificar a página pelo ID do arquivo, resolver com o [mapa de vínculos](MAPA_DE_LINKS_INTERNOS.md) e substituir o caminho relativo pela URL definitiva do WordPress. Não apontar ao GitHub ou à prévia. |

Os textos já são navegáveis no repositório. Por exemplo, um link para `../../etapa-05/textos/A03_MATRICULA_E_RETIFICACAO.md` tem destino A03; após confirmar a URL de A03, trocar apenas o endereço, mantendo o rótulo de matrícula e retificação. Os links HTTPS oficiais são distintos e não precisam de conversão de caminho. Antes de publicar, confirmar que nenhum destino relativo `.md`, GitHub ou prévia ficou no WordPress.

O conteúdo de `paginas/` será consolidado só depois do aceite. Até lá, use o índice para revisão, não para copiar todas as minutas indiscriminadamente.

### G00 — entrada principal

Abertura breve, seguida pelos sete atalhos principais (portal GRADIP, grade visual, contagem de créditos, calendário, atendimento, editais, CG). O restante pode ser organizado em blocos por público/tarefa e links simples. Evitar banner dominante, carrossel ou imagem contendo instruções; preservar a leitura inicial e a navegação responsiva. O primeiro atalho é o [Portal de Serviços dos Alunos (GRADIP)](https://gradip-plataforma-beta.gradip-usp.workers.dev/), com destino confirmado pelo Serviço de Graduação em 24/12/2026. O segundo e o terceiro atalhos são [Grade horária visual](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/grade-aluno) e [Contagem de créditos](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/contagem-creditos). Preservar esses três links HTTPS diretos, inclusive os fragmentos `#/aluno/…`, sem convertê-los em rotas internas do WordPress. A02 e A07 permanecem páginas-guia. A08 continua a página-guia. Reconfirmar disponibilidade em produção antes da publicação institucional.

### Publicações, avisos e CG

- S05: usar entradas datadas por processo/edição, com área responsável, publicação, situação, próximo prazo, retificação e destino original. Arquivar publicações encerradas sem apresentá-las como inscrições abertas.
- S07: manter a minuta e retirar seus links do menu público enquanto não houver o primeiro comunicado autorizado; publicar apenas comunicados, deliberações e orientações formalmente autorizados; identificar origem, data, vigência e eventual substituição. Não divulgar requerimentos individuais.
- S06: composição, atribuições, mandatos e canal institucional conforme validação da CG.
- Caso o template ofereça posts/categorias, usar registros reutilizáveis por assunto, sem multiplicar PDFs e regras em páginas diferentes. Mudanças da fonte devem ser refletidas no índice correspondente.

### Documentos e arquivos

Inserir somente versões oficialmente aprovadas; preferir link à fonte responsável. Rotular PDF/DOCX com assunto, versão e formato, conferir abertura, leitura acessível e vigência. A área de estágios ainda prepara sua proposta; nenhum modelo preliminar deve ser publicado. Não republicar listas nominais, dados pessoais e documentos internos. 

## 3. Redirecionamentos e preservação

Usar a [matriz das 24 rotas e destinos complementares](../planejamento/MAPA_DE_NAVEGACAO.md#5-migração-e-redirecionamentos-propostos). Confirmar as equivalentes em produção. Links permanentes de páginas fundidas, por exemplo diplomas/segunda via, podem apontar à seção de destino se a estrutura oferecer âncoras estáveis. Preservar páginas de outras áreas, arquivos históricos e a trilha de documentos. Não redirecionar listas de formandos ou resultados indiscriminadamente; decidir curadoria/guarda/acesso primeiro. Não despublicar uma página antiga antes de validar o novo destino e o plano de reversão.

## 4. Aceite de implementação

- [ ] Todas as páginas autorizadas possuem título, caminho definitivo, menu e conteúdo correspondentes ao aceite.
- [ ] As verificações do [menu lateral](MENU_LATERAL.md#5-conferência-antes-da-publicação) foram realizadas, incluindo acesso direto, retorno pelo histórico, celular e teclado.
- [ ] Links internos levam ao conteúdo correto, externos são verificados, documentos abrem e não há destinos provisórios.
- [ ] Assuntos repetidos remetem ao conteúdo canônico em vez de replicar instruções.
- [ ] Desktop e celular: testar largura de 320 CSS px e zoom de 200%; texto e controles não se sobrepõem, tabelas largas podem rolar dentro do próprio bloco.
- [ ] Navegar apenas por Tab, Shift+Tab, Enter e Espaço; menu e acordeões operáveis, foco visível e ordem coerente, sem armadilha de teclado.
- [ ] Testar com leitor de tela uma jornada de ingresso, busca de grade e documentos; títulos, links, tabelas e estados são anunciados de forma compreensível.
- [ ] Conferir contraste (WCAG AA: texto comum 4,5:1, grande 3:1), imagens com alternativa adequada e ausência de informação transmitida apenas pela cor.
- [ ] Títulos hierárquicos, links descritivos, textos alternativos, contraste e tabelas de leitura adequada; não depender de cor ou imagem para dados essenciais.
- [ ] Testes de jornada: candidato encontra ingresso; aluno encontra grade, matrícula, solicitação e estágio; concluinte encontra colação e diploma; cidadão encontra CG e atendimento.
- [ ] GRADIP está em produção, com os serviços discente anunciados testados de ponta a ponta com dados sintéticos; nenhum link operacional encaminha ao ensaio ou à prévia de grade. A07/G00/A08 indicam exatamente os currículos homologados. Teste a consulta oficial, as três URLs diretas, solicitação e acompanhamento. Confirmar o tratamento dos protocolos anteriores e atualizar os endereços se houver domínio institucional definitivo.
- [ ] Conteúdo e procedimentos locais foram conferidos; S05 e S07 têm responsáveis que podem atualizar avisos e documentos.
- [ ] Redirecionamentos conferidos e sem ciclos; páginas existentes preservadas onde necessário; plano de reversão disponível.
- [ ] Somente após aceite institucional e técnico, autorizar publicação. Confirmar navegação e links novamente após implantação.

## 5. Manutenção

Usar as fichas como registro de origem e responsáveis, indicar titular/substituto por página. Revisar antes de cada semestre e quando houver alteração de norma, prazo, horário, serviço ou página de destino. Acompanhar editais ativos durante os períodos de inscrição e resultado; atualizar os antigos para situação encerrada. Alterar cada regra em sua página canônica e manter o índice de referências consistente.
