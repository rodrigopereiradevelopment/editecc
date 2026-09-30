# Análise de Requisitos — EditeCC

**Versão do documento:** 1.0  
**Versão do software:** v1.0.1  
**Autor:** Rodrigo Pereira  
**Repositório:** https://github.com/rodrigopereiradevelopment/editecc  
**Última atualização:** Setembro de 2026

---

## 1. Visão Geral do Produto

O EditeCC é um editor de textos acadêmicos open source com formatação ABNT automática, desenvolvido para estudantes de ETEC, FATEC e demais instituições de ensino técnico e superior do Brasil. O sistema permite a criação, edição e exportação de TCCs e monografias sem a necessidade de configuração manual de margens, fontes ou estilos.

**Filosofia central:** privacidade, gratuidade e funcionamento 100% local — nenhum dado do usuário sai do dispositivo.

---

## 2. Requisitos Funcionais

### RF01 — Editor de Texto Rico
- O sistema deve oferecer editor com suporte a negrito, itálico, sublinhado, justificação e títulos H1/H2/H3
- O editor deve simular uma folha A4 com margens ABNT visíveis em tempo real
- O sistema deve suportar atalhos de teclado: Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+Z, Ctrl+Y, Ctrl+P, Esc

### RF02 — Elementos Pré-textuais
- O sistema deve gerar automaticamente a **Capa** a partir dos dados preenchidos no formulário (instituição, curso, autores, título, subtítulo, orientador, cidade, ano)
- O sistema deve oferecer **Folha de Rosto** e **Folha de Aprovação** como elementos obrigatórios
- O sistema deve oferecer **Dedicatória**, **Agradecimentos** e **Epígrafe** como elementos opcionais
- O sistema deve oferecer campos dedicados para **Resumo** e **Abstract** com contador de palavras

### RF03 — Sumário Automático
- O sistema deve gerar o sumário automaticamente a partir dos headings H1/H2/H3 do documento
- O sumário deve ser atualizado em tempo real conforme o documento é editado
- O sistema deve dividir sumários longos em múltiplas páginas quando necessário
- Cada item do sumário deve ser clicável, levando o usuário diretamente à seção correspondente

### RF04 — Gerador de Referências
- O sistema deve permitir a inserção de referências via **DOI**, **ISBN** e **BibTeX**
- O sistema deve formatar automaticamente as referências no padrão **ABNT NBR 6023**
- O sistema deve tratar campos indefinidos ou ausentes sem exibir `undefined` na saída
- O sistema deve listar as referências em ordem alfabética na seção correspondente

### RF05 — Elementos Pós-textuais
- O sistema deve oferecer suporte a **Anexos** e **Apêndices**, identificados por letras (A, B, C...)
- O sistema deve oferecer **Glossário semi-automático**, com extração de termos relevantes via TF-IDF e campo para o usuário inserir as definições
- O sistema deve oferecer gerenciador de **Notas de Rodapé** com inserção de marcadores no texto

### RF06 — Lista de Figuras e Tabelas
- O sistema deve gerar automaticamente a lista de figuras e a lista de tabelas a partir dos elementos inseridos no documento

### RF07 — Tradução do Resumo
- O sistema deve traduzir o Resumo (PT-BR) automaticamente para inglês, espanhol, francês, alemão e italiano
- A tradução deve ser realizada 100% localmente via modelo NLLB-200 (Transformers.js), sem envio de dados a servidores externos

### RF08 — Gerador de Slides
- O sistema deve gerar uma apresentação em PowerPoint (`.pptx`) a partir do conteúdo do documento
- A sumarização deve ser extrativa, baseada em algoritmo TF-IDF em JavaScript puro, sem dependência de modelos de IA externos
- O sistema deve dividir textos longos em chunks antes do processamento para evitar travamentos
- O sistema deve exibir progresso da geração slide a slide

### RF09 — Exportação
- O sistema deve exportar o documento para **PDF** com margens ABNT corretas, usando divisão em páginas A4 discretas
- O sistema deve exportar o documento para **RTF** compatível com Word, LibreOffice e Google Docs, usando `\page` nativo para quebras de página
- O sistema deve exportar o documento para o formato proprietário **`.editecc`** para backup e portabilidade entre dispositivos

### RF10 — Gestão de Documentos
- O sistema deve suportar **múltiplos documentos** simultâneos
- O usuário deve poder criar, renomear, importar e exportar documentos
- O sistema deve realizar **autosave automático** a cada 20 segundos
- O sistema deve armazenar os documentos localmente via **IndexedDB/localStorage**

### RF11 — Validador ABNT
- O sistema deve validar a hierarquia de seções, numeração, uso de itálico em obras e formatação de citações longas
- O sistema deve exibir avisos ao usuário quando detectar não conformidades com a NBR 14724:2011

### RF12 — Interface e Usabilidade
- O sistema deve oferecer **tema claro e escuro** com alternância via toggle
- O sistema deve oferecer **4 tamanhos de interface** (P/M/G/XG) ajustáveis pelo usuário
- O sistema deve exibir tela de **onboarding** no primeiro acesso com orientações iniciais
- O sistema deve oferecer **app desktop** para Windows, Linux e macOS via Tauri v2

---

## 3. Requisitos Não-Funcionais

### RNF01 — Privacidade
- Nenhum dado do usuário deve ser transmitido a servidores externos
- O sistema não deve utilizar nenhuma API externa para processamento de conteúdo
- Todo processamento (tradução, sumarização, geração de referências) deve ocorrer localmente no dispositivo do usuário

### RNF02 — Performance
- A geração de slides deve ser concluída em segundos para documentos de até 30 páginas
- O autosave não deve causar travamento perceptível na interface
- O carregamento inicial do editor deve ocorrer em menos de 3 segundos em conexão padrão

### RNF03 — Acessibilidade
- O sistema deve estar em conformidade com **WCAG 2.2 nível AA**
- O sistema deve oferecer: landmarks semânticos, aria-labels, foco visível, skip link e suporte a reduced motion
- A navegação completa por teclado (Tab, Shift+Tab, Enter) deve ser possível em todas as funcionalidades
- O sistema deve ser compatível com leitores de tela (NVDA, VoiceOver)

### RNF04 — Compatibilidade
- **Web:** deve funcionar nos navegadores Chrome, Firefox, Edge e Safari (versões dos últimos 2 anos)
- **Desktop:** deve gerar instaladores para Windows (`.exe`, `.msi`), Linux (`.deb`, `.rpm`, `.AppImage`) e macOS (`.dmg`)
- Os arquivos RTF exportados devem abrir corretamente no Microsoft Word, LibreOffice Writer e Google Docs

### RNF05 — Manutenibilidade
- O código deve passar em lint (ESLint) e suite de testes (Vitest, mínimo 128 testes) antes de qualquer release
- O CI/CD via GitHub Actions deve executar lint, testes e build automaticamente em cada push para `main`
- Os commits devem ser pequenos e reversíveis, seguindo versionamento incremental semântico

### RNF06 — Licença e Distribuição
- O sistema deve ser distribuído sob licença **MIT**
- O código-fonte deve ser público e acessível no GitHub
- A versão web deve estar disponível sem necessidade de cadastro ou login

---

## 4. Regras de Negócio

### RN01 — Conformidade ABNT
- O documento gerado deve seguir estritamente a **NBR 14724:2011** para estrutura e formatação
- As referências devem seguir a **NBR 6023** (mais recente)
- **Margens obrigatórias:** 3cm superior e esquerda, 2cm inferior e direita
- **Fonte:** Arial 12pt para texto corrente, 10pt para citações longas e notas de rodapé
- **Espaçamento:** 1,5 entre linhas no texto; simples em citações longas, resumo e referências
- **Recuo:** 2,5cm na primeira linha de cada parágrafo; 4cm para citações longas
- **Numeração de páginas:** canto superior direito, iniciando na Introdução (elementos pré-textuais contam mas não exibem número)

### RN02 — Resumo
- O Resumo deve ter entre **150 e 500 palavras** (NBR 6028)
- O sistema deve alertar o usuário quando o resumo estiver fora desse intervalo
- O Abstract é gerado pela tradução automática do Resumo em PT-BR

### RN03 — Citações
- Citações com até 3 linhas devem ser inseridas no corpo do texto entre aspas duplas
- Citações com mais de 3 linhas (citações longas) devem ter recuo de 4cm, fonte 10pt e espaço simples
- O validador deve sinalizar citações longas formatadas incorretamente

### RN04 — Referências
- Apenas obras efetivamente citadas no texto devem constar na seção de Referências
- As referências devem ser listadas em ordem alfabética pelo sobrenome do primeiro autor
- O sistema não deve exibir campos `undefined` ou vazios na saída das referências — campos ausentes devem ser omitidos ou tratados com valor padrão adequado

### RN05 — Numeração de Seções
- Seções primárias (H1) são numeradas com algarismos arábicos (1, 2, 3...)
- Subseções (H2) são numeradas com dois algarismos separados por ponto (1.1, 1.2...)
- Sub-subseções (H3) com três algarismos (1.1.1, 1.1.2...)
- Elementos pré e pós-textuais (Resumo, Referências, Anexos) não recebem numeração

### RN06 — Glossário
- O sistema pode sugerir termos para o glossário via TF-IDF, mas a inclusão e definição de cada termo é de responsabilidade do usuário
- Termos sugeridos automaticamente não devem ser incluídos no documento sem confirmação explícita do usuário

### RN07 — Slides
- Cada seção H1/H2 do documento deve gerar no máximo um slide
- O conteúdo de cada slide deve ser extraído por relevância (TF-IDF), não por ordem sequencial
- O sistema não deve incluir seções pré-textuais (Capa, Resumo, etc.) nos slides gerados automaticamente

### RN08 — Privacidade por Design
- O sistema não deve solicitar cadastro, e-mail ou qualquer dado pessoal do usuário
- Nenhuma telemetria, analytics ou rastreamento de uso deve ser implementado sem consentimento explícito do usuário
- Todo dado gerado pelo usuário pertence exclusivamente ao usuário e permanece em seu dispositivo

### RN09 — Escopo do Produto
- O sistema **não oferece** colaboração em tempo real — esta é uma decisão arquitetural, não uma limitação técnica
- O sistema **não oferece** templates institucionais específicos — foca na ABNT geral (NBR 14724:2011)
- O sistema **não oferece** assistente de reescrita ou geração de conteúdo — o conteúdo do TCC é de autoria exclusiva do estudante
- O sistema **não oferece** suporte técnico pago ou SLA — é mantido pela comunidade open source

---

## 5. Backlog Priorizado

| Versão | Item | Critério de Aceitação |
|--------|------|-----------------------|
| v1.0.1 | Corrigir bug de referências (`. undefined.`) | RTF exporta referências sem campos undefined |
| v1.0.1 | Numeração de páginas | Páginas numeradas a partir da Introdução, elementos pré-textuais contam sem exibir número |
| v1.0.1 | Testes E2E | Cobertura dos fluxos principais: criar documento, exportar PDF, gerar slides |
| v1.0.2 | Filtros de acessibilidade para daltonismo | Protanopia, Deuteranopia e Tritanopia via CSS filter, selecionável nas configurações |
| v1.0.2 | Importação BibTeX em lote | Usuário pode colar múltiplas entradas BibTeX de uma vez |
| v1.0.2 | Botão de feedback por e-mail | Link mailto no rodapé do app para sugestões e relatos de bugs |
| futuro | Auditoria de acessibilidade (Lighthouse/axe) | Score WCAG 2.2 AA ≥ 90 no Lighthouse |
| futuro | Histórico de versões local | Últimas 10 versões do documento recuperáveis pelo usuário |

---

*Feito com ☕ para os estudantes da ETEC e de todo o Brasil.*
