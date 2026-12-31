<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile-header-edgerunners-poster-v2.png">
  <img src="assets/profile-header-edgerunners-animated-v2.gif" alt="Alexandre Prestes — Dados, automação e engenharia. Estação de trabalho em pixel art, com luzes e sinais animados e pequenos bonecos da Lucy e do David na prateleira." width="1200">
</picture>

<p align="center">
  <strong>Python para automatizar rotinas. Dados para entender processos.</strong>
</p>

## Comece por aqui

- **[Experimentar o Ordem Cinco](https://alex10presam-lang.github.io/ordem-cinco/)** — Escolha um turno e compare as cinco ordens priorizadas pelo modelo com as perdas observadas.
- **[Ver a consulta SQL do Rastro Unidade](https://github.com/alex10presam-lang/rastro-unidade/blob/main/sql/excecoes.sql)** — Veja como a consulta distingue leituras repetidas da mesma unidade de um MAC associado a dois números de série.
- **[Conferir o erro de planilha no IQC](https://github.com/alex10presam-lang/iqc-automation-portfolio/blob/main/docs/conferencia.md)** — A contagem de linhas bate, mas a célula `B3` contém 99 em vez de 7. Veja como o conferidor identifica a divergência.

<p align="center">
  <a href="#em-destaque">Em destaque</a> &nbsp;·&nbsp;
  <a href="#projetos">Projetos</a> &nbsp;·&nbsp;
  <a href="#experiencia">Experiência</a> &nbsp;·&nbsp;
  <a href="#tecnologias">Tecnologias</a> &nbsp;·&nbsp;
  <a href="mailto:Alex10pres_am@hotmail.com">Contato</a>
</p>

---

<a id="ola-mundo"></a>

<h2 align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/section-ola-mundo-v4.png"><img src="assets/section-ola-mundo-v4.gif" alt="Olá, Mundo" width="1200"></picture></h2>

Sou **Alexandre Prestes**, estudante de **Engenharia Elétrica**, em Manaus, e estagiário em **Qualidade e Análise de Dados na Inventus Power**.

Meu foco é **análise de dados, Business Intelligence e automações em Python**. Trabalho com extração e tratamento de bases, atualização de indicadores da qualidade e automação de planilhas, utilizando também **Power Query e DAX**. Estou aprofundando meus conhecimentos em **Power BI e SQL**.

<a id="projetos"></a>

<h2 align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/section-projetos-v4.png"><img src="assets/section-projetos-v4.gif" alt="Projetos" width="1200"></picture></h2>

Projetos públicos selecionados pelo foco em **dados, automação e qualidade**. Cada README apresenta o problema, a implementação, como experimentar e os limites da versão. As imagens vêm dos próprios repositórios.

| Projeto | Competências demonstradas | Por onde começar |
| --- | --- | --- |
| **[Ordem Cinco](https://github.com/alex10presam-lang/ordem-cinco)** | Previsão de refugo, preparação em SQL e avaliação temporal | [Experimentar a fila de inspeção](https://alex10presam-lang.github.io/ordem-cinco/) |
| **[Nexo Dados](https://github.com/alex10presam-lang/nexo-dados#readme)** | Preparação de dados, indicadores auditáveis, Python e SQLite | [Caso de qualidade industrial](https://github.com/alex10presam-lang/nexo-dados#caso-de-portfólio--qualidade-industrial) |
| **[Painel de Dados](https://github.com/alex10presam-lang/Painel_de_Dados-#readme)** | Indicadores de qualidade com Power Query e DAX, filtros por linha e mês | [Conferir um recorte em Power BI](https://github.com/alex10presam-lang/Painel_de_Dados-/tree/main/power-bi) |
| **[Rastro Unidade](https://github.com/alex10presam-lang/rastro-unidade)** | Python e SQL para distinguir releituras de conflitos entre MAC e número de série | [Ver exceções por lote e etapa](https://github.com/alex10presam-lang/rastro-unidade/blob/main/dados/excecoes_exemplo.csv) |
| **[ScrapFlow](https://github.com/alex10presam-lang/scrapflow#readme)** | Validação de CSV/Excel, cálculo de perdas e automação de relatórios | [Resultado reproduzível](https://github.com/alex10presam-lang/scrapflow#um-resultado-que-você-pode-conferir) |
| **[IQC Automation](https://github.com/alex10presam-lang/iqc-automation-portfolio#readme)** | Integração com Protheus, automação de Excel e validação por célula | [Demonstração com dados fictícios](https://github.com/alex10presam-lang/iqc-automation-portfolio#demonstração-em-um-minuto) |
| **[Portal RNC](https://github.com/alex10presam-lang/portal-rnc-demo#readme)** | Fluxos de qualidade, rastreabilidade, regras e indicadores | [Roteiro da demonstração](https://github.com/alex10presam-lang/portal-rnc-demo#um-roteiro-rápido-para-conhecer-o-portal) |

Os exemplos desses projetos usam dados fictícios ou sintéticos. As métricas das demonstrações ilustram os cálculos e são distintas dos resultados da minha experiência profissional.

<a id="em-destaque"></a>

### Em destaque · Dados e qualidade

#### Ordem Cinco · Quais cinco ordens inspecionar primeiro?

A equipe de qualidade tem cinco inspeções disponíveis por turno. Escolha um turno no painel, veja as ordens priorizadas e abra **Conferir resultado** para comparar a previsão com o refugo registrado. No mês de teste, as ordens selecionadas pelo modelo concentraram **59,4% das unidades perdidas**, contra **51,0%** pela taxa histórica do produto. O estudo usa dados fictícios.

[Abrir o painel online](https://alex10presam-lang.github.io/ordem-cinco/) · [Conferir o modelo e a avaliação](https://github.com/alex10presam-lang/ordem-cinco#resultado-reproduz%C3%ADvel)

#### Painel de Dados · Análise de qualidade industrial

Painel interativo para explorar a aprovação de auditorias (PQC) e o rendimento na primeira passagem (FPY). Os filtros por período e dimensões operacionais ajudam a investigar onde se concentram pendências, reprovações e defeitos. A demonstração roda offline com dados fictícios.

**JavaScript · D3.js · Python para gerar o HTML**

[Experimentar o painel](https://github.com/alex10presam-lang/Painel_de_Dados-#experimente-o-painel) · [Conferir como os indicadores são calculados](https://github.com/alex10presam-lang/Painel_de_Dados-#como-os-indicadores-s%C3%A3o-calculados)

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/alex10presam-lang/nexo-dados#readme">Nexo Dados · Análise de planilhas ↗</a></h3>
      <p align="center"><a href="https://github.com/alex10presam-lang/nexo-dados#readme"><img src="https://raw.githubusercontent.com/alex10presam-lang/nexo-dados/main/docs/demo-qualidade.gif" alt="Demonstração do Nexo Dados: preparação de dados e investigação de indicadores de qualidade com dados sintéticos" width="420"></a></p>
      <p>Importação e preparação de CSV/Excel, indicadores auditáveis e investigação de mudanças, com assistência opcional de IA.</p>
      <p><strong>Python · SQLite · JavaScript · HTML/CSS</strong></p>
      <p><a href="https://github.com/alex10presam-lang/nexo-dados#rodar-a-demonstra%C3%A7%C3%A3o">Executar a demonstração ↗</a> · <a href="https://github.com/alex10presam-lang/nexo-dados#caso-de-portf%C3%B3lio--qualidade-industrial">Conferir o caso de qualidade ↗</a></p>
      <p><sub>Exemplo reproduzível: 4% de rejeição em 600 itens; comparação da linha A de 3% para 8%. Dados sintéticos e demonstração sem chave de API.</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/alex10presam-lang/portal-rnc-demo#readme">Portal RNC · Gestão da qualidade ↗</a></h3>
      <p align="center"><a href="https://github.com/alex10presam-lang/portal-rnc-demo#readme"><img src="https://raw.githubusercontent.com/alex10presam-lang/portal-rnc-demo/main/docs/screenshots/02-minha-mesa.png" alt="Minha mesa do Portal RNC com indicadores de situação e pendências fictícias" width="420"></a></p>
      <p>Do registro da não conformidade à ação corretiva: cinco etapas, reinspeções, evidências, histórico e indicadores.</p>
      <p><strong>JavaScript · Node.js · Vite · ECharts</strong></p>
      <p><a href="https://github.com/alex10presam-lang/portal-rnc-demo#como-executar">Executar a demonstração ↗</a> · <a href="https://github.com/alex10presam-lang/portal-rnc-demo#telas-do-sistema">Ver as telas ↗</a></p>
      <p><sub>Edição independente com identidade própria e 15 registros fictícios por sessão. Sem conexão com banco ou infraestrutura corporativa.</sub></p>
    </td>
  </tr>
</table>

#### ScrapFlow · Dados e automação

<table>
  <tr>
    <td width="42%" align="center" valign="middle">
      <a href="https://github.com/alex10presam-lang/scrapflow#readme"><img src="https://raw.githubusercontent.com/alex10presam-lang/scrapflow/main/docs/images/dashboard.jpg" alt="Painel real do ScrapFlow com indicadores de perdas e dados fictícios" width="260"></a>
    </td>
    <td width="58%" valign="middle">
      <p><strong>Da entrada dos arquivos ao relatório Excel.</strong></p>
      <p>Validação de CSV/Excel, indicadores de perdas, filtros por linha e histórico de processamentos.</p>
      <p><strong>Python · Flask · SQLite · openpyxl</strong></p>
      <p><a href="https://github.com/alex10presam-lang/scrapflow#readme">Conhecer o projeto ↗</a></p>
      <p><a href="https://github.com/alex10presam-lang/scrapflow#experimente-em-poucos-minutos">Executar a demonstração ↗</a></p>
      <p><a href="https://github.com/alex10presam-lang/scrapflow#um-resultado-que-voc%C3%AA-pode-conferir">Conferir os resultados do exemplo ↗</a></p>
      <p><sub>Captura da aplicação com dados fictícios. O exemplo reproduzível inclui 12 ordens, 400 unidades perdidas e taxa de perda de 3,13%.</sub></p>
    </td>
  </tr>
</table>

#### IQC Automation · Integração com ERP e Excel

O projeto confere se os valores das planilhas atualizadas correspondem às fontes do ERP. Na demonstração, as duas versões têm o mesmo número de linhas, mas a conferência detecta uma quantidade incorreta e identifica a célula `B3`. O exemplo roda em Python com dados fictícios, sem Excel ou acesso ao ERP. [Experimentar IQC Automation](https://github.com/alex10presam-lang/iqc-automation-portfolio#demonstração-em-um-minuto)

### Outros projetos · Sistemas de gestão e aplicativos

<details>
<summary>Ver SGC, DJ WASH, EletroPro e Corretor de Provas</summary>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/alex10presam-lang/sgc-crediario-Python#readme">SGC · Crediário ↗</a></h3>
      <p align="center"><a href="https://github.com/alex10presam-lang/sgc-crediario-Python#readme"><img src="https://raw.githubusercontent.com/alex10presam-lang/sgc-crediario-Python/main/docs/images/dashboard.png" alt="Painel real do SGC com vendas, valores recebidos e parcelas em aberto" width="360"></a></p>
      <p><sub>Captura com clientes, empresas e valores fictícios.</sub></p>
      <p>Vendas, estoque e recebimentos parcelados, com perfis de acesso e comprovantes em PDF.</p>
      <p><strong>Python · Streamlit · SQLAlchemy</strong></p>
      <p><a href="https://github.com/alex10presam-lang/sgc-crediario-Python#um-roteiro-para-explorar">Explorar a demonstração ↗</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/alex10presam-lang/Estetica-Automotiva-Python#readme">DJ WASH ↗</a></h3>
      <p align="center"><a href="https://github.com/alex10presam-lang/Estetica-Automotiva-Python#readme"><img src="https://raw.githubusercontent.com/alex10presam-lang/Estetica-Automotiva-Python/main/docs/images/dashboard.png" alt="Painel real do DJ WASH para acompanhar serviços de estética automotiva" width="360"></a></p>
      <p><sub>Captura com atendimentos e dados de demonstração.</sub></p>
      <p>Gestão de estética automotiva: clientes, veículos, inspeção fotográfica, serviços e recibos em PDF.</p>
      <p><strong>Python · FastAPI · SQLAlchemy</strong></p>
      <p><a href="https://github.com/alex10presam-lang/Estetica-Automotiva-Python#experimente-em-cinco-passos">Conhecer o fluxo ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/alex10presam-lang/eletricista-app#readme">EletroPro ↗</a></h3>
      <p align="center"><a href="https://github.com/alex10presam-lang/eletricista-app#readme"><img src="https://raw.githubusercontent.com/alex10presam-lang/eletricista-app/main/docs/images/inicio-mobile.png" alt="Tela inicial real do EletroPro com resumo e acesso aos orçamentos" width="140"></a></p>
      <p><sub>Tela real do espaço de demonstração.</sub></p>
      <p>Aplicativo Android para eletricistas: clientes, orçamentos em PDF e acompanhamento de trabalhos, com uso sem internet.</p>
      <p><strong>Next.js · TypeScript · Capacitor</strong></p>
      <p><a href="https://github.com/alex10presam-lang/eletricista-app/releases/tag/v1.0.0">Experimentar no Android ↗</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/alex10presam-lang/App_Corretor_Prova#readme">Corretor de Provas ↗</a></h3>
      <p align="center"><a href="https://github.com/alex10presam-lang/App_Corretor_Prova#readme"><img src="https://raw.githubusercontent.com/alex10presam-lang/App_Corretor_Prova/master/tests/fixtures/printed_sheet.png" alt="Folha de respostas real gerada pelo Corretor de Provas, com QR Code e marcadores de leitura" width="190"></a></p>
      <p><sub>Folha gerada pelo aplicativo; o repositório documenta a integração ao projeto Flutter completo.</sub></p>
      <p>Organização de turmas e provas, folhas em PDF e leitura de marcações no celular, com revisão das respostas.</p>
      <p><strong>Flutter · Dart · Firebase</strong></p>
      <p><a href="https://github.com/alex10presam-lang/App_Corretor_Prova/blob/master/docs/scanner.md">Entender o scanner ↗</a> · <a href="https://github.com/alex10presam-lang/App_Corretor_Prova#testes-e-integra%C3%A7%C3%A3o">Testar o reconhecimento ↗</a></p>
    </td>
  </tr>
</table>

</details>

[Ver todos os meus repositórios ↗](https://github.com/alex10presam-lang?tab=repositories)

<a id="experiencia"></a>

## Experiência e formação

**Experiência que conecta dados e soluções**

- **Inventus Power · desde agosto de 2026:** tratamento de dados, atualização de bases e indicadores da qualidade e participação em melhorias com planilhas automatizadas e Power BI.
- **Projetos independentes · desde 2023:** desenvolvimento de ferramentas em Python para estoque, vendas e organização de dados de pequenos negócios em Manaus.
- **Academia STEM (Samsung) · novembro de 2022 a novembro de 2024:** coordenação de uma equipe de **seis pessoas** na entrega de **dois aplicativos**, para navegação fluvial e reciclagem, além de documentação técnica e uso de Scrum e Kanban.
- Na mesma experiência, integrei uma equipe de **cinco pessoas** em um estudo de desempenho de motor elétrico.

**Formação e cursos**

- **Engenharia Elétrica — Faculdade Anhanguera:** em andamento.
- **Engenharia Elétrica — Universidade do Estado do Amazonas (UEA):** seis períodos cursados.
- **Google Data Analytics Professional Certificate (v.3) — Google / Coursera:** outubro de 2026. [Ver certificado ↗](https://www.credly.com/go/NfA7bK2Y)
- **Introdução ao Power BI — Fundação Bradesco:** 2026.

**Um resultado da minha experiência**

Automatizei uma rotina de planilhas com Python. O tempo de execução passou de aproximadamente **1 hora para 2 minutos**.

| Antes | Com a automação |
| :---: | :---: |
| Aproximadamente **60 minutos** | Aproximadamente **2 minutos** |

<sub>Tempos aproximados da rotina citada na minha experiência profissional. Os projetos públicos desta página utilizam dados de demonstração.</sub>

<a id="tecnologias"></a>

<h2 align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/section-ferramentas-v4.png"><img src="assets/section-ferramentas-v4.gif" alt="Ferramentas" width="1200"></picture></h2>

**Dados e BI**  
Excel intermediário · Power Query · DAX · Power BI básico · SQL intermediário

**Programação e automação**  
Python intermediário · HTML intermediário · JavaScript básico

**Organização de projetos**  
Scrum · Kanban · documentação técnica

**Onde conferir essas competências**

| Competência | Evidência pública |
| --- | --- |
| Preparação e análise de dados | [Indicadores, correções e comparação de períodos no Nexo Dados](https://github.com/alex10presam-lang/nexo-dados#o-que-este-projeto-demonstra) |
| Python e automação de planilhas | [Pipeline e geração de relatórios do ScrapFlow](https://github.com/alex10presam-lang/scrapflow#arquitetura) |
| Modelagem relacional e regras de negócio | [Modelos e serviços do SGC](https://github.com/alex10presam-lang/sgc-crediario-Python#acesso-e-organização) |
| Processos e indicadores da qualidade | [Fluxo e decisões técnicas do Portal RNC](https://github.com/alex10presam-lang/portal-rnc-demo#decisões-técnicas-demonstradas) |
| Documentação e testes | Os READMEs dos projetos incluem instruções de execução, testes e limites conhecidos. |

No Painel de Indicadores, as consultas Power Query preparam os CSVs e as medidas DAX recalculam a aprovação e o rendimento conforme os filtros. [Ver consultas e medidas](https://github.com/alex10presam-lang/Painel_de_Dados-/blob/main/power-bi/Qualidade.SemanticModel/model.bim)

Uso documentação técnica, Scrum e Kanban para organizar o desenvolvimento e comunicar as entregas.

<a id="contato"></a>

<h2 align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/section-contato-v4.png"><img src="assets/section-contato-v4.gif" alt="Contato" width="1200"></picture></h2>

Busco oportunidades para crescer em **dados, BI e automação**, aplicando o que aprendo a problemas reais.

**[Entre em contato por e-mail ↗](mailto:Alex10pres_am@hotmail.com)**  
Manaus, Amazonas · Português nativo · Inglês intermediário · Espanhol básico

---

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/signature-alexandre-v8.png"><img src="assets/signature-alexandre-v8.gif" alt="Engenharia para entender. Dados para enxergar. Código para construir. Alexandre em pixel art inspirado em suas fotos, sentado à estação de trabalho, com movimento suave de respiração e balanço, mantendo as duas mãos apoiadas no teclado." width="1200"></picture>
</p>
