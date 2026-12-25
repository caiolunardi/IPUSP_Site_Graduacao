# Guia de implantação em WordPress

**Preparado para a equipe de informática, a ser utilizado somente após o aceite editorial.** A proposta contém 37 textos; nenhum é declarado homologado neste pacote. O site institucional explica, o Portal GRADIP será o canal de serviços digitais na estreia e o Júpiter mantém registros e operações acadêmicas.

**Escopo da entrega:** alimentação dos títulos, textos, imagens autorizadas, links, documentos e estrutura de navegação no WordPress. A interface, a identidade visual, os componentes e a responsividade seguem o tema institucional já definido pela Informática. Não se propõem alterações no tema nem testes de homologação de seus componentes.

## 1. Preparação

- Usar a versão aprovada do [índice](INDICE_PARA_REVISAO.md), com um arquivo por página. As fichas são documentos de conferência, não conteúdo público.
- Confirmar a base e os endereços definitivos, incluindo a página inicial G00 e os oito grupos de conteúdo. Não assumir que `/site/graduacao/` esteja livre: é conteúdo da CCInt. Havendo conflito, selecionar nova rota e manter a mobilidade acessível no seu destino.
- Criar backup do conteúdo e registrar URLs atuais de produção; usar ambiente de homologação sem indexação pública. Não utilizar dados pessoais reais para testes.
- O item Ensino → Graduação tem G00 como destino. Alimentar o menu existente com a ordem, os rótulos e os destinos dos oito grupos do mapa. Não criar páginas vazias só para representar os grupos.

### Menu lateral da Graduação

O [menu lateral](MENU_LATERAL.md) reúne os rótulos e destinos para alimentar a navegação já existente no tema. A home e o menu remetem às mesmas páginas aprovadas, sem duplicar textos. A apresentação em computador e em celular segue a organização responsiva do tema institucional.

## 2. Inserir os textos

| Elemento no Markdown | Elemento WordPress |
| --- | --- |
| Título `#` | Título nativo da página (não repetir no corpo). |
| `##` e `###` | Blocos de título H2/H3 em sequência. |
| Parágrafo, lista e tabela | Blocos correspondentes disponíveis no editor do WordPress. |
| Link externo | Preservar URL verificada e rótulo descritivo; revalidar antes de publicar. |
| Link interno relativo no Markdown | Manter o rótulo clicável; identificar a página pelo ID do arquivo, resolver com o [mapa de vínculos](MAPA_DE_LINKS_INTERNOS.md) e substituir o caminho relativo pela URL definitiva do WordPress. Não apontar ao GitHub ou à prévia. |
| Link relativo de PDF em C03 | Importar a cópia aprovada de `documentos/ppp/` para a biblioteca de mídia e trocar o caminho pela URL institucional do PDF. Conferir abertura e identificação do currículo. |

Os textos já são navegáveis no repositório. Por exemplo, um link para `../../etapa-05/textos/A03_MATRICULA_E_RETIFICACAO.md` tem destino A03; após confirmar a URL de A03, trocar apenas o endereço, mantendo o rótulo de matrícula e retificação. Os links HTTPS oficiais são distintos e não precisam de conversão de caminho. Antes de publicar, confirmar que nenhum destino relativo `.md`, GitHub ou prévia ficou no WordPress.

O pacote candidato de 35 páginas será preparado à parte para revisão e consolidação em `paginas/` no repositório institucional, sem histórico e sem fichas. Entregar em rascunho não autoriza publicar. O02 e S07 não compõem o lote inicial. A página atual de estágios permanece acessível, sem redirecionamento; inserir S07 só quando houver comunicado autorizado.

### G00 — entrada principal

Abertura breve, seguida pelos sete atalhos principais nesta versão (portal GRADIP, grade visual, contagem de créditos, calendário, WhatsApp, atendimento e editais). Os demais links estão organizados no texto por público e necessidade. Inserir no formato disponibilizado pelo tema. O primeiro atalho é o [Portal de Serviços dos Alunos (GRADIP)](https://gradip-plataforma-beta.gradip-usp.workers.dev/), com destino confirmado pelo Serviço de Graduação em 24/12/2026. O segundo e o terceiro atalhos são [Grade horária visual](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/grade-aluno) e [Contagem de créditos](https://gradip-plataforma-beta.gradip-usp.workers.dev/#/aluno/contagem-creditos). Preservar esses três links HTTPS diretos, inclusive os fragmentos `#/aluno/…`, sem convertê-los em rotas internas do WordPress. Preservar também o atalho direto [Atendimento pelo WhatsApp](https://wa.me/551130914177), sem criar uma rota WordPress; as orientações de atendimento ficam em S01. A02 e A07 permanecem páginas-guia. A08 continua a página-guia. Reconfirmar disponibilidade em produção antes da publicação institucional.

### Publicações, avisos e CG

- S05: usar entradas datadas por processo/edição, com área responsável, publicação, situação, próximo prazo, retificação e destino original. Arquivar publicações encerradas sem apresentá-las como inscrições abertas.
- S07: manter a minuta fora do pacote; seus links foram retirados dos textos do lote ativo e do menu público enquanto não houver o primeiro comunicado autorizado; publicar apenas comunicados, deliberações e orientações formalmente autorizados; identificar origem, data, vigência e eventual substituição. Não divulgar requerimentos individuais.
- S06: composição, atribuições, mandatos e canal institucional conforme validação da CG.
- Caso o template ofereça posts/categorias, usar registros reutilizáveis por assunto, sem multiplicar PDFs e regras em páginas diferentes. Mudanças da fonte devem ser refletidas no índice correspondente.

### Mídias e documentos

Usar o [inventário de mídias e documentos](INVENTARIO_MIDIAS_E_DOCUMENTOS.md): os seis vídeos candidatos e as quatro imagens de entidades permanecem no inventário interno, não nos textos do lote inicial. Só incluí-los após confirmação de conteúdo, vigência, autorização e acessibilidade. Incorporar somente material autorizado, atual e acessível, com os componentes que o tema já oferece. Retirar os materiais excluídos; não copiar a reserva editorial sem aprovação. Para os destinos externos, consultar a [conferência de links](CONFERENCIA_LINKS.md) e reconfirmar as exceções antes da publicação.

### Documentos e arquivos

Inserir somente versões oficialmente aprovadas; preferir link à fonte responsável. Rotular PDF/DOCX com assunto, versão e formato, conferir abertura, leitura acessível e vigência. A área de estágios ainda prepara sua proposta; nenhum modelo preliminar deve ser publicado. Não republicar listas nominais, dados pessoais e documentos internos. Na página de atendimento, identificar a equipe somente por nome e contato institucional, sem fotografias individuais. 

## 3. Redirecionamentos e preservação

Usar a [matriz das 24 rotas e destinos complementares](../planejamento/MAPA_DE_NAVEGACAO.md#5-migração-e-redirecionamentos-propostos). Confirmar as equivalentes em produção. Links permanentes de páginas fundidas, por exemplo diplomas/segunda via, podem apontar à seção de destino se a estrutura oferecer âncoras estáveis. Preservar páginas de outras áreas, arquivos históricos e a trilha de documentos. Não redirecionar listas de formandos ou resultados indiscriminadamente; decidir curadoria/guarda/acesso primeiro. Não despublicar uma página antiga antes de validar o novo destino e o plano de reversão.

## 4. Aceite de implementação

- [ ] Todas as páginas autorizadas possuem título, caminho definitivo, menu e conteúdo correspondentes ao aceite.
- [ ] A hierarquia, os rótulos e os destinos do [menu lateral](MENU_LATERAL.md) correspondem às páginas aprovadas; home e menu apontam ao mesmo conteúdo.
- [ ] Links internos levam ao conteúdo correto, externos são verificados, documentos abrem e não há destinos provisórios.
- [ ] Assuntos repetidos remetem ao conteúdo canônico em vez de replicar instruções.
- [ ] Conferir os conteúdos inseridos no tema existente: títulos, links descritivos, descrições de imagens informativas e cabeçalhos de tabelas; não depender de imagens para transmitir instruções indispensáveis.
- [ ] Verificar se os links para ingresso, grade, matrícula, solicitação, estágio, colação, diploma, CG e atendimento encaminham ao conteúdo aprovado.
- [ ] GRADIP está em produção, com os serviços discente anunciados testados de ponta a ponta com dados sintéticos; nenhum link operacional encaminha ao ensaio ou à prévia de grade. A07/G00/A08 indicam exatamente os currículos homologados. Teste a consulta oficial, as três URLs diretas, solicitação e acompanhamento. Confirmar o tratamento dos protocolos anteriores e atualizar os endereços se houver domínio institucional definitivo.
- [ ] Conteúdo e procedimentos locais foram conferidos; S05 e S07 têm responsáveis que podem atualizar avisos e documentos.
- [ ] Redirecionamentos conferidos e sem ciclos; páginas existentes preservadas onde necessário; plano de reversão disponível.
- [ ] Somente após aceite institucional e técnico, autorizar publicação. Confirmar navegação e links novamente após implantação.

## 5. Manutenção

Usar as fichas como registro de origem e responsáveis, indicar titular/substituto por página. Revisar antes de cada semestre e quando houver alteração de norma, prazo, horário, serviço ou página de destino. Acompanhar editais ativos durante os períodos de inscrição e resultado; atualizar os antigos para situação encerrada. Alterar cada regra em sua página canônica e manter o índice de referências consistente.
