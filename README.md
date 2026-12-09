<div align="center">

# 🇧🇷 Metro: Last Light Redux — Tradução PT-BR

**Projeto independente, sem fins lucrativos, de tradução para português brasileiro**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20Brasileiro-green)
![Jogo](https://img.shields.io/badge/jogo-Metro%3A%20Last%20Light%20Redux-blue)

</div>

![Metro Last Light em Portugues Brasil](assets/metro-ultima-luz-em-portugues.jpg)

## 📖 Sobre o projeto

Este repositório acompanha o desenvolvimento de uma tradução não oficial de **Metro: Last Light Redux** para **português brasileiro (PT-BR)**.

A iniciativa é pessoal e sem fins lucrativos. A proposta é construir uma tradução própria, preservando o contexto narrativo, a consistência terminológica, os identificadores e os elementos técnicos necessários ao funcionamento dos arquivos do jogo.

A motivação também é afetiva: manter viva a lembrança dos ótimos momentos como membro, moderador e supermoderador da antiga GameVicio (2003–2011).

> **Estado atual:** projeto em desenvolvimento. A produção dos lotes está avançada, mas isso não significa que todos os textos estejam revisados, aprovados ou integrados. Ainda não há uma versão pública final declarada como pronta para instalação.

## 📊 Andamento da produção

**Atualização: 02/12/2026**

| Indicador | Resultado | Observação |
|---|---:|---|
| Meta da sequência | 799 lotes | Escopo atual informado |
| Lote mais recente alcançado | **799** | Informação operacional do projeto em 02/12/2026 |
| Progresso da sequência | **100%** | 799/799 |
| Lotes restantes | **0** | 799 − 799 |
| Percentual restante | **0%** | Sobre a sequência de lotes traudidos |
| Percentual de revisão | **50%** | Sobre a sequência de lotes revisados |

`████████████████████` **Tradução: 100% dos lotes alcançados - finalizado**

`██████████░░░░░░░░░░` **Revisão: 50% dos lotes alcançados - em curso**

**Como interpretar:** o percentual acima mede a posição alcançada na sequência de 799 lotes. Não representa a porcentagem de todas as entradas textuais traduzidas, revisadas, aprovadas ou testadas no jogo. O total de entradas da fonte e a quantidade efetivamente traduzida precisam de uma nova consolidação dos checkpoints antes de serem publicados como números atualizados.

### Primeira captura do menu principal traduzido

A captura abaixo registra o menu principal do jogo em execução, com os principais comandos visíveis em português brasileiro.

![Menu principal de Metro: Last Light Redux traduzido para PT-BR](assets/menu-principal-metro-last-light-redux.jpg)

Mais imagens na seção [Assets](https://github.com/ti0cl/Metro-Last-Light-Redux-PTBR/tree/main/assets).

*O painel promocional superior direito permanece em inglês porque contém uma campanha gráfica dinâmica de METRO 2039, com imagem, texto e QR Code. Esse material publicitário não é uma sequência comum de textos do arquivo de idioma do jogo; por isso, não é traduzido pelo processo normal de localização. O comando de interface “Visitar URL” está em português.*


### Validação e qualidade

- Foi realizada auditoria estrutural dos checkpoints anteriores, abrangendo 558 arquivos de lote e 16.740 registros, com posições contínuas e alinhamento estrutural verificado em relação à fonte utilizada naquela auditoria.
- Foram registradas 23 correções semânticas pontuais em duas rodadas de revisão.
- Essas correções não equivalem a uma revisão humana individual de todos os registros.
- Um pacote de teste foi montado e o jogo iniciou normalmente, exibindo traduções já produzidas e textos ainda em inglês.
- A cobertura integral de menus, diálogos e demais textos ainda precisa ser confirmada.

## 🛠️ Processo de desenvolvimento

O projeto utiliza um fluxo automatizado com checkpoints e validações, apoiado por Python, n8n e modelos de inteligência artificial.

### Fluxo de produção

1. **Extração e catalogação:** identificação de textos, IDs e posições.
2. **Tradução:** produção de textos em PT-BR com preservação do contexto narrativo e da estrutura técnica.
3. **Tradução sênior:** etapa de apoio à consistência e preparação dos itens para revisão.
4. **Revisão:** análise dos registros elegíveis e geração de pareceres.
5. **Direção e aprovação:** verificação de pendências e encaminhamento para decisão humana.
6. **Consolidação:** validação dos checkpoints e preparação dos arquivos destinados aos testes no jogo.

### Workflows n8n

| Workflow | Responsabilidade |
|---|---|
| **A — Tradução** | Coordenação dos ciclos de tradução, validação e persistência dos checkpoints. |
| **B — Tradutor Sênior** | Preparação e tratamento da fila de revisão. |
| **C — Revisor** | Análise dos registros elegíveis e geração de pareceres. |
| **D — Diretor** | Consulta do estado da fila e verificação de bloqueios e pendências. |
| **E — Aprovação** | Recebimento dos pareceres e registro de decisões humanas. |

Os workflows A, B e C estão operantes no ambiente de produção informado pelo projeto; D e E ainda não devem ser apresentados como integralmente homologados.

### Integridade dos arquivos

O processo busca preservar:

- IDs e posições dos registros;
- tags, placeholders e marcadores técnicos;
- estrutura dos arquivos de origem;
- continuidade e rastreabilidade dos checkpoints;
- separação entre tradução produzida, parecer de revisão e aprovação humana.

Resultados gerados por IA não são automaticamente considerados aprovados. A aprovação humana e os testes de integração continuam sendo etapas distintas.

## 🗓️ Histórico de desenvolvimento

| Data | Marco |
|---|---|
| 17/11/2026 | Criação do repositório público e publicação da apresentação inicial. |
| 22/11/2026 | Atualizações de progresso e evolução da documentação. |
| 28/11/2026 | README atualizado com levantamento intermediário de produção. |
| 29/11/2026 | Auditoria estrutural dos 558 checkpoints anteriores e consolidação das correções semânticas pontuais. |
| 29/11/2026 | Pacote de teste iniciado normalmente no jogo; ainda foram observados textos não traduzidos. |
| 30/11/2026 | Produção alcança o lote 620 de 799 (77,60% da sequência). |
| 02/12/2026 | Produção alcançada 799 de 799 lotes (100% da sequência). |
| 02/12/2026 | Processo de revisão iniciado. |

## 🎯 Próximas etapas

- [X] Concluir a produção dos799 lotes.
- [X] Consolidar os quantitativos reais de entradas traduzidas a partir dos checkpoints finais.
- [X] Concluir e validar a integração dos workflows D e E.
- [ ] Realizar revisão linguística e semântica abrangente.
- [ ] Confirmar a cobertura de menus, diálogos e textos do jogo.
- [ ] Repetir os testes de integração com os arquivos consolidados.
- [ ] Preparar uma versão de distribuição somente após validação e conferência dos direitos aplicáveis.
- [ ] Desenvolver instalador inteligente para instalar a tradução sem substituir igiomas oficiais, adicionando os Português Brasil ao carrossel de idiomas de texto.

## 📦 Downloads e instalação

**Ainda não há uma versão pública final declarada como pronta para instalação.**

Não utilize arquivos intermediários de desenvolvimento como se fossem uma tradução final. Quando uma versão estiver validada e autorizada para distribuição, as instruções e os arquivos permitidos serão publicados na seção [Releases](https://github.com/ti0cl/Metro-Last-Light-Redux-PTBR/releases).

## 🤝 Ferramentas e transparência

O desenvolvimento utiliza Python, n8n, ferramentas de programação e modelos de inteligência artificial para apoiar a construção das ferramentas, a tradução e a revisão.

Entre as ferramentas e ambientes utilizados estão ChatGPT (incluindo Work e Codex), OpenCode, Gemini, Claude, Ollama e modelos de tradução e análise como TranslateGemma, além de modelos utilizados nos fluxos de revisão e manutenção.

A participação de ferramentas e modelos pode variar ao longo do desenvolvimento. A utilização de IA não substitui a validação técnica, a revisão humana ou os testes no jogo.

## ⚖️ Aviso legal

**Metro: Last Light Redux**, suas marcas, personagens, textos e demais conteúdos pertencem aos respectivos titulares de direitos. Este é um projeto independente, sem fins lucrativos, não oficial e sem afiliação com os desenvolvedores ou distribuidores do jogo.

Este repositório documenta o projeto e não concede autorização para redistribuir arquivos originais do jogo. Qualquer distribuição de arquivos traduzidos deverá respeitar os direitos e permissões aplicáveis.

---

<div align="center">
**Projeto:** Metro: last Light Redux
**Responsável:** TI0CL
  
**Acompanhe este repositório para futuras atualizações do projeto.**

</div>
