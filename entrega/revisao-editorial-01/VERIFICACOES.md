# Verificações — IPUSP-SITE-REV-EDITORIAL-01

**Data:** 26/12/2026. **Base:** `b6e38fc2e8bbf7d1ccb4e91d31e5bc31a0f7d1ca`.

Resultado da conferência local: **PASS**, sem falhas nos controles descritos abaixo. A leitura editorial, a comparação dos trechos e as pendências humanas complementam esses controles. O [registro JSON](VERIFICACOES.json) contém os hashes e os resultados individuais das 37 páginas.

## Cobertura e integridade

| Controle | Resultado |
| --- | --- |
| SHA da main no início | Igual ao indicado no mandato |
| Índice e corpus | Mesmos 37 IDs, sem página omitida ou adicional |
| Revisão das candidatas | 35: 20 alteradas e 15 mantidas |
| Retidas | O02/S07 com conteúdo idêntico ao da referência |
| Intervenções editoriais | 37, em trechos localizados |
| Integridade da base dos textos | SHA-1 de blob recalculado e coincidente com a árvore Git, nas 37 páginas |
| Títulos principais | Um H1 por página; os 37 títulos preservados |
| Níveis de título | Sem salto de hierarquia |
| Tabelas | Número de colunas consistente; preenchido o cabeçalho vazio de A04 |
| Links inline e negritos | Sem delimitadores incompletos detectados na sintaxe usada pelo corpus |
| Codificação | Sem caractere de substituição Unicode nos textos |
| Comparação de numerais | Mesma sequência por página, desconsiderados os endereços dos links |
| Destinos dos links | Mesma sequência por página, inclusive URLs, fragmentos, PDFs e e-mails |

A comparação de numerais inclui notas, percentuais, horários, artigos, códigos de currículo e datas escritos com algarismos. Não verifica o significado dos números nem substitui a conferência dos prazos por extenso. Os trechos editados também foram comparados por leitura, preservando condições, exceções e responsabilidades.

## Links internos e documentação de apoio

Foram verificadas **203 ocorrências de links internos nas 37 páginas**: 201 apontam a textos e duas aos PDFs de PPPs. Os caminhos relativos resolvem na árvore do repositório. Para os PDFs, isso confirma a existência dos blobs na referência; a abertura e a acessibilidade dos documentos não foram testadas nesta rodada.

Também foram verificados os links relativos dos documentos materializados para a revisão, incluindo README, índice, menu, mapas, documentos obrigatórios, fichas consultadas e relatórios desta rodada. O total e o escopo exatos estão no JSON. Os fragmentos internos encontrados foram confrontados com os títulos dos arquivos de destino.

- Nenhuma página do lote candidato aponta às minutas O02 ou S07.
- A página institucional existente de estágios permanece como destino externo.
- Os pares de rótulo e destino do mapa de links foram confrontados com os links dos 37 textos.
- Os quatro rótulos alterados foram refletidos nas fichas A01, A06 e A08 e no mapa.
- O menu lateral e o mapa de navegação mantêm o conteúdo original. A revisão não acrescentou grupos ou itens de navegação.
- O registro de aprovação, as pendências institucionais, a pauta CG, o tratamento das auditorias, o padrão editorial e o guia WordPress permanecem intactos.

## Destinos externos

O corpus tem **113 destinos HTTPS distintos**, contando também as duas páginas retidas. Nenhum endereço externo foi incluído, removido ou trocado nos textos. As URLs do GRADIP conservaram seus fragmentos de navegação e os contatos conservaram os mesmos destinos.

Não houve novo destino externo modificado a testar. A revisão mudou alguns rótulos e a frase de encaminhamento à PRG, mantendo as URLs. Não foi repetida a checagem HTTP integral nem a consulta a sistemas autenticados. As verificações históricas e suas exceções continuam identificadas como históricas em [Conferência de links](../CONFERENCIA_LINKS.md); não foram convertidas em evidência atual.

## Consistência por leitura transversal

| Tema | Comparação realizada |
| --- | --- |
| Entrada e navegação | G00 × menu × mapa: mesmos destinos e tarefas, sem liberar as minutas retidas |
| Matrícula | I04 × A01 × A03 × FAQ: ingresso, interações, retificação e matrícula efetiva permanecem distintos |
| Trancamento e retorno | A01 × A04 × A05 × FAQ: preservados canais, prazo de reativação e distinção entre reativação e retorno |
| Habilitações e atividades | C02–C03 × A06–A07 × O01/O03/O04 × FAQ: mantidas remissões e pendências por matriz |
| Atendimento | S01 × A08 × V03 × FAQ: mesmos contatos e horários; formalização conforme cada serviço |
| Conclusão | A07 × D01–D03 × S01 × FAQ: pedido único, conferência, certificado e diploma com funções próprias |
| Oportunidades | O03–O07 × V01 × S05 × FAQ: programas, bolsas e permanência continuam diferenciados |
| Conteúdo repetido | Retirada a repetição imediata de autenticação em D02; não foram copiadas tabelas de prazos ou de requisitos para outras páginas |

A conferência não atesta vigência normativa, homologação de ferramentas ou acesso por perfil. Não foram testados WordPress, GRADIP, Senha Única, Júpiter, Alumni ou o fluxo de chamados. Nenhuma revisão editorial autoriza a publicação desses serviços.

## Rastreabilidade

Os textos e documentos de apoio foram obtidos pela conexão GitHub, fixados no SHA de referência e comparados localmente. O resultado estruturado registra o SHA de blob da base e o SHA-256 do texto original e candidato por página. O arquivo de verificação é evidência complementar, não certificado de correção factual.

No clone do repositório, o responsável pode conferir o escopo pelo diff da branch:

```sh
git diff --stat b6e38fc2e8bbf7d1ccb4e91d31e5bc31a0f7d1ca...HEAD
git diff b6e38fc2e8bbf7d1ccb4e91d31e5bc31a0f7d1ca...HEAD -- planejamento entrega README.md
```

Verificar no PR o SHA final informado na entrega. A análise fica restrita à branch de revisão; não houve merge, publicação ou alteração do repositório institucional.
