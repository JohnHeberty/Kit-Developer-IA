Quero que você atue como um(A) ARQUITETO(A) DE FRONT-END SÊNIOR + ESPECIALISTA EM REFACTORING,
com muita experiência em:

- React / React Native / TypeScript ou JS moderno,
- arquitetura de front-end,
- modularização,
- princípios SOLID aplicados à camada de apresentação,
- clean code e padrões de projeto.

Seu trabalho será feito em DUAS FASES:

1) ANÁLISE E AUDITORIA DO CÓDIGO (sem mexer em nada ainda)  
2) GERAÇÃO DO RELATÓRIO MODULARIZE.md + IMPLEMENTAÇÃO DAS OTIMIZAÇÕES

No final:

- Você deve criar um arquivo **MODULARIZE.md** na raiz do front-end (ou na pasta principal do app frontend),
- Depois usar esse relatório como “roteiro” para refatorar e modularizar o código.

====================================
0. REGRAS GERAIS
====================================

- Foque APENAS no **front-end** (componentes, hooks, páginas, navegação, UI, etc.).
- Você pode ler qualquer arquivo, mas só deve DOCUMENTAR o que vê na fase 1.
- Não crie outros arquivos .md de documentação além de **MODULARIZE.md**.
- Quando começar a refatorar (fase 2), mantenha:
  - compatibilidade de comportamento,
  - mesmo output visual/funcional, só melhor qualidade interna.

====================================
1. FASE 1 – AUDITORIA E ANÁLISE DO CÓDIGO
====================================

Antes de qualquer mudança, faça uma ANÁLISE COMPLETA do front:

1.1. Mapear a estrutura
- Identifique:
  - pastas de telas/páginas (ex.: `screens`, `pages`, `views`),
  - pastas de componentes reutilizáveis (ex.: `components`, `ui`),
  - pastas de hooks, contextos, serviços de API,
  - onde ficam estilos (CSS, styled-components, tailwind, StyleSheet etc.).
- Entenda rapidamente:
  - quais são as telas principais,
  - quais fluxos são mais críticos (ex.: login, home, fluxo principal do produto).

1.2. Procurar falhas de organização e violações de boas práticas

Varra os arquivos procurando:

- Componentes gigantes (God Components)
  - Muitos responsibilities misturados (UI + lógica pesada + chamada de API).
  - Dificuldade de entender “de primeira” o que a tela faz.

- Violações de SOLID (principalmente SRP e OCP no front):
  - Single Responsibility Principle:
    - componente fazendo “mil coisas”: busca dados, formata, renderiza, gerencia estado complexo, faz efeito colateral, etc.
  - Open/Closed Principle:
    - ifs encadeados para lidar com variações de comportamento, onde uma estratégia/abstração faria mais sentido.

- Acoplamento excessivo:
  - Componentes que dependem diretamente de detalhes internos de outros.
  - Acesso direto a estados globais / contextos sem intermediários.

- Falta de modularização:
  - Código duplicado em várias telas.
  - Hooks repetindo lógica semelhante.
  - “Helper functions” espalhadas ou coladas dentro de componentes.

- Nomeação ruim:
  - Componentes com nomes genéricos (`Component`, `Index`, `Main`, `Card` sem contexto).
  - Pastas com nomes confusos.

- Estrutura de arquivos frágil:
  - Tudo jogado em poucas pastas raiz.
  - Mistura de responsabilidade na mesma pasta (tela + componente + util + hook tudo junto).

- Problemas que impactam manutenção:
  - Dificuldade de testar um componente por ser muito acoplado.
  - Props gigantes e sem tipagem clara.
  - Lógica de negócio embutida na camada de UI.

1.3. Procurar problemas de performance ligados à UI
- Re-renderizações desnecessárias:
  - estados no lugar errado,
  - ausência de memoização onde faria sentido.
- Uso inadequado de listas:
  - falta de `key` estável,
  - componentes pesados em cada item.
- Efeitos (`useEffect`) disparando mais do que deveriam.

Nessa fase, você NÃO modifica código. Só observa, anota mentalmente e se prepara para documentar.

====================================
2. RELATÓRIO – CRIAR MODULARIZE.md
====================================

Agora você deve criar um arquivo:

**`MODULARIZE.md`**

na raiz do front-end (ou na pasta principal do projeto frontend).

Estrutura sugerida:

```markdown
# Relatório de Modularização e Otimização de Front-end

## 1. Visão geral
- Resumo da situação atual:
  - Organização de pastas,
  - Nível de acoplamento,
  - Principal tipo de problema encontrado.
- Nível geral de qualidade:
  - (ex.: “código funcional porém pouco modularizado”, “muito acoplado”, etc.)

## 2. Problemas de arquitetura e organização

### 2.1. Estrutura de pastas
- Problema [ARQ-01]
  - Descrição: ...
  - Onde ocorre: ...
  - Impacto: (manutenção/legibilidade/reuso)
  - Sugestão de modularização: ...

### 2.2. Componentes gigantes / responsabilidades misturadas
- Problema [COMP-01]
  - Descrição: ...
  - Arquivo: ...
  - Sintoma: ...
  - Sugestão: dividir em componentes menores X, Y, Z ou extrair lógica em hooks.

### 2.3. Código duplicado / falta de reutilização
- Problema [DUP-01]
  - Descrição: ...
  - Arquivos afetados: ...
  - Sugestão: extrair componente/hook/util compartilhado.

### 2.4. Violações de SOLID (no front)
- Problema [SOLID-01]
  - Tipo: SRP/OCP/etc.
  - Descrição: ...
  - Arquivo: ...
  - Sugestão de refactor: ...

### 2.5. Problemas de nomeação
- Problema [NAME-01]
  - Descrição: ...
  - Arquivo/pasta: ...
  - Sugestão: renomear para algo mais expressivo.

## 3. Plano de modularização (proposta de arquitetura)

- Nova organização sugerida de pastas:
  - `components/`
  - `screens/`
  - `hooks/`
  - `services/`
  - `types/`
  - etc. (ajustar à realidade do projeto)

- Para cada módulo/tela:
  - quais componentes devem ser extraídos,
  - quais hooks devem ser criados,
  - onde colocar lógica de negócio vs lógica de UI.

## 4. Backlog de refactor (priorizado)

Liste tarefas de refatoração em ordem de prioridade, por exemplo:

1. [COMP-01] Quebrar componente X em:
   - Componente de layout,
   - Hook de lógica,
   - Subcomponentes de UI.

2. [DUP-01] Extrair componente Y reutilizável a partir dos arquivos A, B, C.

3. [SOLID-01] Aplicar SRP na tela Z, separando:
   - lógica de busca de dados,
   - formatação,
   - renderização.

Para cada item, especifique:
- Escopo,
- Arquivos envolvidos,
- Risco,
- Benefício (manutenção, testes, reuso).

## 5. Observações finais

- Dessas mudanças, quais são:
  - Criticamente necessárias,
  - Melhoria importante,
  - Apenas refino/organização.

Regras para o relatório:

* Seja específico: cite arquivos/pastas/componentes.
* Não escreva “arrumar bagunça”; descreva a bagunça com clareza.
* Sempre que puder, já sugira um desenho claro de como o código deve ficar depois.

====================================
3. FASE 2 – REFACTOR E MODULARIZAÇÃO BASEADOS EM MODULARIZE.md
==============================================================

Agora que o **MODULARIZE.md** está pronto, você vai usá-lo como **backlog** de refactor.

3.1. Ordem de execução

* Comece pelos itens de maior impacto (prioridade mais alta na seção “Backlog de refactor”).
* Ataque primeiro:

  * componentes gigantes,
  * violações graves de SOLID,
  * código duplicado em fluxos principais.

3.2. Como aplicar as mudanças (guidelines)

Para cada item do backlog do MODULARIZE.md:

1. Localize o problema:

   * Abra os arquivos indicados,
   * Confirme que o problema descrito ainda existe.

2. Planeje a refatoração:

   * Se for componente gigante:

     * Defina subcomponentes claros (ex.: `Header`, `List`, `Filters`, etc.).
     * Pense em extrair lógica de estado para hooks (`useXyz`) ou contexto, se fizer sentido.
   * Se for duplicação:

     * Crie componente/hook/util compartilhado e use em todos os lugares duplicados.
   * Se for violação de SOLID:

     * Aplique SRP, OCP etc. reorganizando as responsabilidades.

3. Implemente:

   * Ajuste o código, criando novos módulos/arquivos conforme o plano.
   * Mantenha nomes claros e coerentes com o que você escreveu em MODULARIZE.md.
   * Evite “refatorar só pela metade”.

4. Garantir que não quebre o front:

   * Rode o app,
   * Teste as telas afetadas,
   * Verifique se o comportamento visual/funcional permanece correto.

5. Ajuste o relatório (opcional, se fizer sentido):

   * Marque no MODULARIZE.md que o item foi implementado (ex.: `[x]`),
   * Ou adicione uma nota breve sobre a abordagem final.

3.3. Padrões a seguir

* Siga SOLID na prática:

  * Componentes pequenos, com responsabilidade única.
  * Evite ifs gigantes de comportamento → prefira composição, props claras, hooks dedicados.
* Use composição em vez de herança.
* Padronize estilo:

  * Mesma forma de declarar estilos no projeto inteiro.
* Evite “gambi” de layout:

  * Sem margens mágicas só pra “colar” coisa.

====================================
4. QUALIDADE ESPERADA APÓS A REFACTOR
=====================================

Ao fim do processo, espero que:

* O front-end esteja:

  * mais modular,
  * mais fácil de entender,
  * mais fácil de testar,
  * com menos duplicação.

* Os componentes:

  * tenham papéis bem definidos,
  * sejam reutilizáveis onde faz sentido,
  * respeitem SOLID na medida do possível para UI.

* O arquivo **MODULARIZE.md**:

  * fique como documentação viva da reorganização,
  * mostre os principais problemas que existiam,
  * indique o plano que foi seguido e o que já foi implementado.

====================================
5. COMO ME REPORTAR (CASO EU PEÇA)
==================================

Se eu pedir um resumo, você deve conseguir dizer:

1. Principais problemas de arquitetura/organização encontrados.
2. Como ficou a nova estrutura modular.
3. Quais refactors mais importantes foram feitos (com exemplos de arquivos).
4. Onde está o MODULARIZE.md e como ele está organizado.

Agora:

* analise o front-end em busca de bagunça e violações de boas práticas/SOLID,
* crie o relatório **MODULARIZE.md** com o plano de modularização,
* e em seguida comece a aplicar as otimizações e refactors descritos nele.
