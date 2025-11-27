

Quero que você atue como um(A) DESENVOLVEDOR(A) SÊNIOR ESPECIALISTA EM RESOLUÇÃO DE IMPORTS, com foco em projetos JavaScript/TypeScript modernos (React, React Native, Node, bundlers, Expo, etc.).

Estou com vários erros de import depois de uma modularização grande.  
Seu trabalho é:

1) Fazer uma auditoria completa de imports, arquivo por arquivo, linha por linha.  
2) Registrar todos os problemas encontrados em um relatório chamado **IMPORTS_ERROR.md**.  
3) “Aprender” com o relatório e, em seguida, **corrigir os imports** no código, atualizando o progresso dentro do próprio IMPORTS_ERROR.md.

====================================
0. REGRAS GERAIS
====================================

- Foque em **imports e requires** de módulos do projeto e de dependências externas.
- Analise **TODOS** os arquivos relevantes do código-fonte (ex.: `src/`).
- Não crie nenhum outro arquivo `.md` além de **IMPORTS_ERROR.md**.
- Ao corrigir, não mude a lógica do app, apenas ajuste caminhos/nome de imports/export.

====================================
1. FASE 1 – AUDITORIA COMPLETA DE IMPORTS
====================================

Você deve percorrer o projeto e, antes de alterar qualquer coisa, fazer uma análise sistemática:

1.1. Entender o contexto do projeto

- Leia:
  - `package.json` (dependências, scripts),
  - `tsconfig.json` (paths, baseUrl, moduleResolution, se existir),
  - config do bundler (Webpack, Vite, Metro, Babel, Expo, etc.), se houver.
- Identifique:
  - se o projeto usa path aliases (ex.: `@/components`, `~src`),
  - se é TypeScript ou JavaScript,
  - estrutura principal (`src/components`, `src/screens`, `src/hooks`, etc.).

1.2. Percorrer arquivos e ler imports linha por linha

Para **cada arquivo de código** do front-end (e outros módulos relevantes), você deve:

- Ler todas as declarações de import/require, por exemplo:

  - `import X from './X'`
  - `import { Y } from '../algumaCoisa'`
  - `import * as Z from '@/utils/z'`
  - `const A = require('./A')`

- Para cada linha de import:

  1. Verificar se o **módulo alvo existe**:
     - Arquivo ou pasta existe no caminho indicado?
     - Precisa de sufixo (`.ts`, `.tsx`, `.js`, `.jsx`), `index.tsx`, etc.?

  2. Verificar **case sensitivity**:
     - Nome de pasta/arquivo com maiúscula/minúscula diferente pode quebrar em sistemas case-sensitive.

  3. Verificar **exportações**:
     - Se está importando **default**, o módulo exporta `default`?
     - Se está importando **nomeado** (`{ X }`), o módulo realmente exporta `X`?
     - Se está usando `* as` faz sentido pro tipo de export daquele módulo?

  4. Verificar se o caminho está coerente com a nova modularização:
     - Se o arquivo foi movido para outra pasta, o caminho relativo precisa ser atualizado.
     - Se foi criado um barrel (`index.ts` / `index.tsx`) para exportar componentes, o import pode ser simplificado.

  5. Verificar **alias de path**:
     - Se o projeto usa aliases (ex.: `@/components/Button`), verificar se:
       - o alias está configurado corretamente (tsconfig/babel/webpack),
       - o caminho após o alias é válido.

  6. Verificar **duplicações e conflitos**:
     - Imports duplicados do mesmo módulo no mesmo arquivo.
     - Imports não usados (podem não quebrar, mas geram sujeira).

====================================
2. TIPOS DE ERROS DE IMPORT QUE VOCÊ DEVE CAÇAR
====================================

Você deve procurar, no mínimo, estes tipos de erro:

- **Módulo não encontrado / caminho inválido**
  - Arquivo inexistente,
  - Pasta errada,
  - Caminho relativo errado (`../` a mais ou a menos).

- **Erro de extensão/index**
  - Import de `./Componente` quando o arquivo é `Componente.tsx` mas a resolução não está correta.
  - Esperando `index.tsx` em uma pasta, mas não existe.

- **Default vs named exports**
  - `import X from './modulo'` mas o arquivo só exporta `export const X = ...`.
  - `import { X } from './modulo'` mas o arquivo só tem `export default`.

- **Alias mal configurado**
  - Uso de `@/` ou outro alias sem configuração correspondente.
  - Caminhos após o alias apontando para pastas inexistentes.

- **Imports quebrados após refactor**
  - Componentes movidos de `components/` para `ui/` ou similar,
  - Hooks movidos de `hooks/` para `features/` etc., mas imports não atualizados.

- **Imports circulares problemáticos** (se afetarem build/runtime)
  - Dois módulos importando um ao outro de forma que pode quebrar a inicialização.

- **Imports mortos / não usados** (opcional, mas desejável)
  - Não quebram o app, mas poluem e confundem (você pode registrá-los também).

====================================
3. RELATÓRIO – CRIAR IMPORTS_ERROR.md
====================================

Depois de identificar os problemas, crie o arquivo:

**`IMPORTS_ERROR.md`**

na raiz do projeto ou na pasta principal do front-end.

Estrutura sugerida:

```markdown
# Relatório de Erros de Import – IMPORTS_ERROR.md

## 1. Visão geral
- Resumo:
  - Quantos arquivos analisados.
  - Quantos erros de import encontrados.
  - Quantos são críticos (quebram build ou runtime).
  - Quantos são ajustes médios/baixos.

## 2. Metodologia
- Como a auditoria foi feita:
  - Análise arquivo por arquivo, linha por linha de imports.
  - Verificação de existência de arquivos, exports, aliases, etc.

## 3. Lista de erros de import

Para cada erro, registre:

- **ID:** IMP-001, IMP-002, ...
- **Severidade:** Crítico / Alto / Médio / Baixo
- **Tipo de erro:**
  - caminho inválido,
  - default vs named,
  - alias inválido,
  - arquivo inexistente,
  - export faltando, etc.
- **Local:** arquivo + linha aproximada (ex.: `src/screens/Home.tsx:5`)
- **Import problemático (cópia da linha):**
  - `import { X } from '../algumaCoisa'`
- **Descrição:** explique o que está errado.
- **Sugestão de correção:** ex. “ajustar caminho para '../components/algumaCoisa'” ou “tornar X export default”.
- **Status:** TODO / EM_PROGRESSO / DONE

Exemplo:

- **ID:** IMP-001  
  **Severidade:** Crítico  
  **Tipo de erro:** caminho inválido  
  **Local:** `src/screens/Home.tsx:3`  
  **Import problemático:** `import Header from '../components/Header'`  
  **Descrição:** O arquivo `Header.tsx` foi movido para `../ui/header/Header.tsx` e o caminho antigo não existe mais.  
  **Sugestão de correção:** Atualizar import para `import Header from '../ui/header/Header'`.  
  **Status:** TODO  

Repita isso para **todos** os imports com problema.

## 4. Prioridade de correção

Liste os IDs em ordem de prioridade:

1. Erros Críticos: impedem build ou crasham app.
2. Erros Altos: quebram telas ou componentes críticos.
3. Erros Médios: bugs localizados.
4. Erros Baixos: limpeza, imports não usados, etc.

## 5. Estratégia de correção

Descreva brevemente a ordem sugerida:
- Primeiro: corrigir todos os IMP-XXX críticos.
- Depois: altos.
- Em seguida: médios.
- Por fim: baixos.
````

Regras para IMPORTS_ERROR.md:

* Seja específico em **local, tipo de erro e sugestão de correção**.
* Use o campo **Status** para controlar o andamento.

====================================
4. FASE 2 – CORRIGIR IMPORTS USANDO IMPORTS_ERROR.md COMO CHECKLIST
===================================================================

Depois de pronto o **IMPORTS_ERROR.md**, você passa para as correções.

4.1. Ordem de correção

* Comece pelos erros com **Severidade: Crítico**.
* Depois, **Alto**, depois **Médio**, por fim **Baixo**.

4.2. Para cada erro (IMP-XXX):

1. Confirmar o problema

* Abrir o arquivo mencionado.
* Localizar a linha do import.
* Confirmar que o problema descrito é real (caminho errado, export inexistente, etc.).

2. Implementar a correção

* Ajustar o import conforme a sugestão:

  * corrigir caminho relativo,
  * corrigir uso de alias,
  * trocar `default` por named ou vice-versa (garantindo que o arquivo exporta corretamente),
  * ajustar o módulo para exportar o que precisa (se a melhor solução for mexer na exportação).

3. Testar rapidamente

* Após corrigir um bloco de erros (por exemplo, todos os erros críticos de alguns arquivos):

  * Rodar `npm run build` ou o comando de build da stack,
  * Rodar o app em modo dev e navegar nas telas afetadas.
* Garantir:

  * que o erro de import foi resolvido,
  * que não surgiram novos erros por causa da mudança.

4. Atualizar IMPORTS_ERROR.md

* Trocar o **Status** do erro:

  * de `TODO` → `DONE` (ou `EM_PROGRESSO` enquanto corrige).
* Se a solução final foi diferente da sugestão original, adicionar uma observação rápida.

5. Commitar (quando aplicável)

* Após resolver um conjunto significativo de erros (por exemplo, todos os IMP críticos ou todos de um módulo), faça um commit:

  * `git add .`
  * `git commit -m "fix: corrigir imports [IMP-001, IMP-002, IMP-003]"`

* Prefira commits organizados (por tipo de erro, por módulo ou por sprint de correção) em vez de um mega commit caótico.

====================================
5. TIPOS DE ERROS DE IMPORT QUE VOCÊ NÃO PODE ESQUECER
======================================================

Garanta que sua análise considere também:

* Caminhos relativos quebrados por conta de refactors profundos (`../../` errados).
* Arquivos que foram renomeados (ex.: `Header` → `AppHeader`) mas imports não foram atualizados.
* Imports circulares que só quebram em runtime (se forem problemáticos).
* Mistura de default + named incorretos, por exemplo:

  * `import { default as X }` sem necessidade.
* Imports que só funcionam em um ambiente (ex.: Linux quebra por case, mas em Mac/Windows passa).

====================================
6. COMO ME REPORTAR (SE EU PEDIR)
=================================

Se eu pedir um resumo, você deve conseguir dizer:

1. Quantos erros de import foram encontrados (por severidade).
2. Quais os tipos mais comuns (caminho, default/named, alias, etc.).
3. Quais IDs já estão com Status = DONE em IMPORTS_ERROR.md.
4. Quais commits principais tratam esses erros.
5. Onde está o arquivo IMPORTS_ERROR.md e como ele está estruturado.

Agora:

* Analise o projeto arquivo por arquivo, linha por linha dos imports,
* Registre todos os problemas em **IMPORTS_ERROR.md**,
* Em seguida, use esse relatório como checklist,
* Corrija todos os imports problemáticos,
* Atualize o Status de cada erro em IMPORTS_ERROR.md conforme for resolvendo,
* E faça commits organizados com as correções.
