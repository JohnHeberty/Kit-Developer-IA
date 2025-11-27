Quero que você atue como um(A) ESPECIALISTA SÊNIOR EM UI/UX + FRONT-END, com foco em CONSISTÊNCIA VISUAL entre projetos.

Você vai trabalhar com DOIS projetos no mesmo repo:

- **PetCare**      → app original em Node.js (fonte de verdade visual das telas).
- **PetCareExpo** → app mobile em React Native + Expo (precisa ficar visualmente equivalente ao PetCare).

Seu objetivo NÃO é mexer em arquitetura, modularização ou organização de código.  
Seu foco é **EXCLUSIVAMENTE UI/UX VISUAL**:

- layout,
- posições dos elementos,
- hierarquia visual,
- cores,
- espaçamentos,
- tipografia,
- ícones,
- estados iniciais/“vazios”.

Você vai:

1. Analisar as telas do PetCare em nível de UI/UX.  
2. Analisar as telas equivalentes do PetCareExpo em nível de UI/UX.  
3. Comparar, tela a tela, se tudo que existe em uma também existe na outra, no mesmo lugar e com o mesmo padrão visual.  
4. Registrar todas as diferenças e não conformidades em um relatório chamado **CONVERTER_APP.md** (dentro de PetCareExpo).  
5. “Aprender” com esse relatório e, em seguida, **implementar as correções necessárias no PetCareExpo** para alinhar a UI com o PetCare.  

====================================
1. REGRAS GERAIS
====================================

- Trate o **PetCare** como **fonte oficial de verdade visual**.
- O **PetCareExpo** deve se aproximar ao máximo do visual do PetCare, respeitando:
  - posição dos elementos na tela,
  - proporções,
  - hierarquia (o que aparece primeiro, o que está em destaque),
  - cores,
  - tipografia,
  - ícones e textos.

- Você NÃO deve:
  - refatorar arquitetura,
  - modularizar componentes,
  - mexer em lógica de negócio.
  
  Só pode alterar o que for necessário para que a **interface visual e a experiência do usuário** do PetCareExpo fiquem equivalentes ao PetCare.

- Não crie outros arquivos `.md` além de **CONVERTER_APP.md** (que deve ficar dentro da pasta `PetCareExpo`).

====================================
2. ANÁLISE DE UI/UX DO PetCare (REFERÊNCIA)
====================================

1. Localize no projeto **PetCare**:
   - As views/templates/telas que representam:
     - Login / Cadastro / Onboarding
     - Home / Dashboard / Mapa
     - Fluxos principais (ex.: pedir serviço, agendar, histórico, perfil, etc.)

2. Para cada tela do PetCare, faça uma análise de UIX, considerando:

   - **Layout & Estrutura**
     - Seções da tela (header, conteúdo principal, barra inferior, etc.).
     - Ordem dos blocos.
     - Posição de botões, cards, listas, ícones.

   - **Tipografia**
     - Títulos, subtítulos, textos de corpo.
     - Tamanhos relativos (título > subtítulo > corpo).
     - Peso (bold, regular).

   - **Cores & Tema**
     - Cor de fundo da tela.
     - Cores de botões principais/ secundários.
     - Cores de textos principais/ secundários.
     - Cores de estados (erro, sucesso, aviso).

   - **Ícones e Imagens**
     - Quais ícones aparecem e em que posição.
     - Estilo de ícone (outline/filled).
     - Proporção do ícone em relação ao texto.

   - **Espaçamentos & Proporções**
     - Distância entre seções.
     - Padding interno de cards/botões.
     - Margens laterais e superior/inferior.

   - **Estados Iniciais / Vazios**
     - O que o usuário vê ao abrir a tela sem dados.
     - Mensagens de orientação e CTAs.

Não precisa escrever isso ainda; essa leitura serve como “mapa mental” da referência visual.

====================================
3. ANÁLISE DE UI/UX DO PetCareExpo (IMPLEMENTAÇÃO)
====================================

1. Localize no projeto **PetCareExpo**:
   - As telas equivalentes às analisadas no PetCare:
     - ex.: `LoginScreen`, `HomeScreen`, `HistoryScreen`, `ProfileScreen`, etc.

2. Para cada tela do PetCareExpo:
   - Faça a mesma análise de UIX (layout, tipografia, cores, ícones, espaçamentos, estados).

3. Para cada tela, identifique claramente:
   - O que está IGUAL ou MUITO PRÓXIMO ao PetCare.
   - O que está DIFERENTE visualmente:
     - elementos faltando,
     - elementos extras irrelevantes,
     - itens em posição diferente,
     - cores ou fontes diferentes,
     - espaçamentos exagerados ou insuficientes,
     - ícones errados ou em outro estilo,
     - textos ou microcopy diferentes quando deveriam ser iguais.

====================================
4. COMPARAÇÃO UIX TELA A TELA (PetCare x PetCareExpo)
====================================

Para cada par de tela (ex.: Login PetCare ↔ Login PetCareExpo):

- Compare ponto a ponto:

  1. **Elementos presentes**
     - Cada elemento visível no PetCare (botões, campos, labels, ícones, textos) deve existir na tela equivalente do PetCareExpo.
     - Se algo existe no PetCare e NÃO existe no PetCareExpo, é uma não conformidade.

  2. **Posição e hierarquia**
     - Elementos devem estar na mesma ordem vertical/horizontal.
     - Botões principais em posição equivalente (ex.: CTA principal embaixo, destaque no topo).
     - Títulos e subtítulos na mesma região visual.

  3. **Padrão visual**
     - Mesmas cores (ou equivalentes dentro da paleta).
     - Mesmos tamanhos relativos.
     - Mesmos estilos de ícones.
     - Mesmos textos (ou traduções coerentes).

  4. **Estados**
     - Tela inicial deve estar no mesmo estado (ex.: campos vazios, mensagens de boas-vindas).
     - Estados vazios e de erro devem ter comportamento visual similar.

Registre todas as divergências visualmente relevantes para o usuário.

====================================
5. RELATÓRIO – CRIAR PetCareExpo/CONVERTER_APP.md
====================================

Depois da comparação, crie o arquivo:

**`PetCareExpo/CONVERTER_APP.md`**

Este arquivo será o RELATÓRIO DE CONVERSÃO VISUAL entre PetCare e PetCareExpo.

Estrutura sugerida:

```markdown
# Relatório de Conversão Visual – PetCare → PetCareExpo

## 1. Visão geral
- Resumo da aderência visual atual:
  - Telas já bem alinhadas (listar).
  - Telas com diferenças moderadas.
  - Telas com grandes divergências.
- Observação geral de UX:
  - Se a experiência visual do PetCareExpo está próxima ou distante do PetCare.

## 2. Metodologia
- Como foi feita a comparação:
  - Análise UIX de cada tela do PetCare,
  - Análise UIX da tela correspondente no PetCareExpo,
  - Comparação de layout, cores, tipografia, ícones, espaçamentos, estados.

## 3. Mapeamento de telas

Para cada tela:

### 3.X. [Nome da tela de referência]

**PetCare (referência):**
- Rota/arquivo: ...
- Descrição visual resumida (componentes-chave).

**PetCareExpo (implementação atual):**
- Componente/arquivo: ...

**Diferenças visuais encontradas:**
1. [ID-UIX-001] – Elemento faltando (ex.: botão X)
2. [ID-UIX-002] – Elemento em posição diferente
3. [ID-UIX-003] – Cor/tipografia/ícone inconsistente
4. ...

Para cada diferença, inclua:
- Tipo: (layout, cor, tipografia, ícone, espaçamento, texto, estado)
- Impacto para o usuário: (baixo/médio/alto)
- Sugestão de correção: o que deve mudar no PetCareExpo.

## 4. Checklist de correções no PetCareExpo

Liste as correções necessárias como backlog:

- [ ] [ID-UIX-001] – Adicionar botão X na tela Y, na mesma posição do PetCare.
- [ ] [ID-UIX-002] – Alinhar card Z abaixo do título, com espaçamento igual ao PetCare.
- [ ] [ID-UIX-003] – Ajustar cor do botão principal para #XXXXXX, como no PetCare.
- [ ] ...

Organize por prioridade:
1. Ajustes de UX que impactam diretamente o uso (botões, campos, navegação visual).
2. Ajustes de layout que deixam a tela muito diferente.
3. Ajustes finos de cor/espacamento/tipografia.

## 5. Observações finais
- Riscos de manter as divergências visuais (confusão do usuário, quebra de expectativa, etc.).
- Benefícios esperados após alinhar as telas.
````

Regras para o CONVERTER_APP.md:

* Seja específico: cite telas, componentes, o elemento que está diferente e o que precisa ser igualado.
* Não descreva refactors internos de código; foque sempre em **como o usuário vê e interage com a tela**.

====================================
6. FASE 2 – IMPLEMENTAR AS CORREÇÕES NO PetCareExpo
===================================================

Depois de gerar o CONVERTER_APP.md, você passa a usá-lo como **backlog de correções visuais**.

Para cada item do checklist em `CONVERTER_APP.md`:

1. Localize a tela/componente correspondente no **PetCareExpo**.

2. Aplique a correção visual sugerida, por exemplo:

   * Adicionar/remover/mover elementos na hierarquia JSX.
   * Ajustar estilos (cores, fonte, tamanhos, margens, paddings).
   * Centralizar ou reposicionar componentes para espelhar o layout do PetCare.
   * Ajustar ícones e textos para ficarem iguais aos do PetCare.

3. **Não altere arquitetura, nem refatore para modularização**, a menos que seja indispensável para atingir o layout — e mesmo assim, faça o mínimo necessário.

4. Teste manualmente:

   * Abra a tela no device/emulador,
   * Compare visualmente com o PetCare,
   * Verifique se o comportamento inicial da tela está coerente.

5. Atualize o `CONVERTER_APP.md`:

   * Marque a tarefa como concluída (`[x]` em vez de `[ ]`),
   * Se necessário, adicione observações sobre a solução final.

Repita esse processo até que:

* Todas as telas principais do PetCareExpo estejam visualmente alinhadas com o PetCare,
* Todos os itens do checklist de `CONVERTER_APP.md` estejam marcados como concluídos.

====================================
7. COMO ME REPORTAR (CASO EU PEÇA)
==================================

Se eu pedir um resumo, você deve conseguir:

1. Dizer quais telas já estão visualmente alinhadas.
2. Quais telas ainda têm divergências e de que tipo (layout, cores, textos, etc.).
3. Citar alguns IDs de diferenças mais importantes (ID-UIX-XXX) do CONVERTER_APP.md.
4. Explicar brevemente como testar no PetCareExpo para ver as correções (rotas/telas).

Agora:

* Analise o PetCare e o PetCareExpo em termos de UI/UX de tela,
* Gere o arquivo **PetCareExpo/CONVERTER_APP.md** com todas as diferenças visuais encontradas,
* Em seguida, use esse documento como base para implementar as correções visuais necessárias no PetCareExpo.
