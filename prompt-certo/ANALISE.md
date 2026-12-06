# Prompt Certo: análise e base de construção

Documento de referência para construir um app que transforma pedidos simples em prompts completos para o Claude. Pesquisa consolidada em dezembro de 2026. As fontes estão na seção 7, e o que não foi verificado está marcado.

---

## 1. Como funciona a transformação pedido -> prompt

### 1.1 Engenharia reversa das ferramentas existentes

| Ferramenta | O que recebe | O que faz por dentro | O que entrega | Limite |
|---|---|---|---|---|
| **Metaprompt da Anthropic** (cookbook público) | Descrição da tarefa | Prompt multi-shot longo que se coloca como "você escreve instruções para um assistente inexperiente". Traz 5 exemplos trabalhados (`<Task>`, `<Inputs>`, `<Instructions>`). Etapas: (a) listar as variáveis mínimas em `<Inputs>`; (b) planejar o layout em `<Instructions Structure>`, com entradas longas antes das instruções; (c) escrever o template final | Template com variáveis `{{ }}` | Turno único, sem garantia de ser ótimo |
| **Prompt generator** (Console Anthropic) | Descrição da tarefa | Baseado no metaprompt | Template pronto, resolve a "página em branco" | Interior exato da versão atual não verificado |
| **Prompt improver** (Console Anthropic) | Prompt existente + exemplos | 5 métodos: seção de raciocínio antes da resposta (CoT); padronização de exemplos em XML; enriquecimento dos exemplos com raciocínio; reescrita e correção; prefill (obsoleto desde o Claude 4.6). Gera exemplos sintéticos se faltarem; tem ciclo de feedback | Prompt reescrito e estruturado | O prefill não funciona mais nos modelos atuais |
| **Otimizador da OpenAI** + cookbook de meta-prompting | Prompt existente | Um modelo forte reescreve; o original e o melhorado são executados; um LLM-juiz pontua os dois com critérios; as médias são comparadas | Prompt melhorado + evidência de ganho | Pipeline completo não verificado |
| **DSPy** (MIPROv2) | Programa declarativo + dataset + métrica | O otimizador ajusta instruções e exemplos few-shot contra a métrica | Prompt otimizado para aquela métrica | Exige dataset e métrica; não serve para um pedido isolado |
| **APE** (paper) | Exemplos de entrada e saída | O LLM propõe instruções candidatas, uma pontuação escolhe a melhor | Instrução | Nível humano em cerca de 21 de 24 tarefas, em benchmark |
| **OPRO** (paper) | Tarefa + histórico de tentativas com notas | Otimização iterativa: o LLM vê o histórico e propõe uma instrução melhor | Instrução | +8% no GSM8K, até +50% no BBH; um trabalho posterior (2405.10276) questiona a generalização |
| **Lyra 4-D** (prompt comunitário) | Pedido cru | Deconstruct (intenção, entidades, contexto, restrições, lacunas), Diagnose (ambiguidade), Develop (técnica por tipo de pedido, papel, estrutura), Deliver (monta + orientação de uso). Modo DETAIL pergunta antes; modo BASIC não. Pergunta a plataforma alvo | Prompt pronto + dica de uso | Sem medição |
| **PromptPerfect / AIPRM** | Prompt ou escolha de template | Reescrita em um clique com explicação das mudanças / biblioteca de templates com campos | Prompt | Não medem nada |

Frameworks mnemônicos que aparecem nessas ferramentas: CO-STAR (Context, Objective, Style, Tone, Audience, Response) e RISEN (Role, Input, Steps, Expectation, Narrowing). São checklists de campos, não métodos. Origem do CO-STAR e definição de RTF não verificadas.

### 1.2 O pipeline comum

Todas as ferramentas, com nomes diferentes, fazem as mesmas cinco coisas:

1. **Desconstruir.** Separar a intenção (o que a pessoa quer obter), as entidades (de quem/sobre o quê), o contexto declarado e as restrições.
   *Por que melhora:* o pedido cru mistura objetivo e meio ("um e-mail" é o meio; "conseguir o aumento" é o objetivo). O modelo otimiza o que foi escrito, e os modelos atuais seguem instruções de forma literal. Nomear o objetivo real muda o que ele otimiza.

2. **Diagnosticar lacunas.** Comparar o pedido com o que um colega competente sem contexto precisaria saber (o teste do "colega sem contexto" da Anthropic): público, uso final, formato, tamanho, tom, critério de sucesso, nível de conhecimento, material de apoio.
   *Por que melhora:* toda lacuna é preenchida pelo modelo com a escolha mais genérica. Resposta genérica é o sintoma típico de pedido incompleto, e não de modelo fraco.

3. **Esclarecer.** Perguntar só o que muda a resposta, e o mínimo. O que não for perguntado vira instrução de "assuma e declare o que assumiu" ou "pergunte antes de responder".
   *Por que melhora:* a informação que só a pessoa tem (salário atual, relação com o chefe, prazo) não pode ser inventada por nenhum prompt bem escrito. As perguntas trazem essa informação; os limites (3 a 5) mantêm o custo baixo para quem pede.

4. **Montar.** Colocar os blocos na ordem que a documentação oficial recomenda (seção 4.4), com o motivo de cada regra, restrições escritas de forma positiva e formato explícito.
   *Por que melhora:* o Claude generaliza a partir da explicação; documentos longos no topo e pergunta no fim rendem até 30% melhor em testes com vários documentos; o estilo do prompt influencia o estilo da saída.

5. **Verificar e iterar.** Pedir autoverificação contra critérios antes da entrega e, fora do prompt, comparar original e otimizado (LLM-juiz, como no otimizador da OpenAI, ou métrica, como no DSPy).
   *Por que melhora:* a autoverificação pega erros que a primeira passada deixa; a comparação externa é a única forma de saber se o prompt maior é de fato melhor (as ferramentas de um clique não medem nada).

O MVP do Prompt Certo implementa as etapas 1 a 4 localmente e a parte interna da 5 (instrução de autoverificação). A comparação externa fica para a fase 2.

### 1.3 Exemplo completo: "me ajuda a escrever um e-mail pedindo aumento"

**Desconstrução**
- Intenção: conseguir um aumento salarial (o e-mail é o meio).
- Entidade: a pessoa (funcionária) e o gestor dela.
- Contexto declarado: nenhum.
- Restrições: nenhuma.
- Tipo de tarefa: escrever/redigir.

**Diagnóstico de lacunas** (em ordem de impacto para "escrever"): objetivo exato (pedir reunião ou pedir o valor por escrito), público (relação com o gestor, cultura da empresa), contexto da pessoa (tempo de casa, entregas, último reajuste), tom, tamanho. Nota de clareza do original: baixa (só o tipo de tarefa está claro).

**Perguntas (máx. 3-5, todas puláveis)**
1. O e-mail pede uma conversa ou já pede um valor? [chips: Pedir reunião | Propor um valor | Não sei]
2. Quais resultados seus sustentam o pedido? [campo livre]
3. Como é a relação com seu gestor? [chips: Formal | Próxima | Nova na equipe]
4. Há quanto tempo foi seu último reajuste? [chips: Menos de 1 ano | 1-2 anos | Mais de 2 anos | Nunca]

Suponha que a usuária respondeu: pedir reunião; "liderei a migração do sistema de estoque, que reduziu erros de pedido"; relação próxima; pulou a pergunta 4.

**Antes**

> me ajuda a escrever um e-mail pedindo aumento

**Depois (nível Equilibrado, com XML)**

```
Sou analista e quero pedir ao meu gestor uma conversa sobre reajuste salarial. Temos uma relação próxima, então o e-mail pode ser cordial e direto, sem formalidade excessiva.

<objetivo>
Escrever um e-mail curto que leve o gestor a marcar uma reunião sobre meu salário. O e-mail não negocia valor: ele abre a conversa. Por isso, precisa ser fácil de responder com "sim, vamos marcar".
</objetivo>

<contexto>
- Resultado principal: liderei a migração do sistema de estoque, que reduziu erros de pedido.
- Não informei quando foi meu último reajuste. Se isso for relevante para o texto, escreva de forma que funcione sem essa informação e diga ao final o que você assumiu.
</contexto>

<instrucoes>
1. Abra com o motivo do e-mail na primeira ou segunda frase, porque gestores leem e-mails rapidamente.
2. Cite o resultado da migração como base do pedido, de forma concreta e sem exagero.
3. Proponha a reunião com uma sugestão de prazo e deixe a escolha do horário com o gestor.
4. Termine de forma cordial, com uma frase de fechamento.
</instrucoes>

<formato>
- Linha de assunto + corpo do e-mail.
- Corpo com até 150 palavras, em parágrafos curtos.
- Tom: profissional e próximo, confiante sem soar como cobrança.
</formato>

<criterios>
Uma resposta excelente é específica sobre o resultado, não pede desculpas por pedir, não menciona colegas nem comparações salariais, e pode ser enviada com poucas edições.
</criterios>

Se faltar alguma informação importante, use um marcador como [VALOR] ou [DATA] em vez de inventar. Antes de entregar, confira o e-mail contra os critérios acima. Depois do e-mail, liste em uma linha o que você assumiu.

Escreva o e-mail.
```

O que cada bloco acrescentou: contexto e relação (define o tom sem persona decorativa); objetivo com o porquê (o modelo para de tentar negociar no e-mail); dado real da usuária (única fonte de especificidade); a lacuna pulada virou instrução de assumir e declarar; passos numerados com motivo; formato e tamanho explícitos; critério de excelência; regra de não inventar; autoverificação; pedido final na última linha.

---

## 2. Estratégias de otimização específicas para o Claude

### 2.1 Princípios

| Princípio | Por quê | Como o app aplica |
|---|---|---|
| Claro e direto; teste do colega sem contexto | Os modelos atuais seguem instruções de forma literal; o que não foi dito não é feito | Diagnóstico de lacunas compara o pedido com uma lista do que um colega precisaria |
| Explicar o motivo de cada regra | O Claude generaliza a partir da explicação (ex.: "não use reticências" funciona melhor como "será lido por text-to-speech, que não pronuncia reticências") | Cada restrição e passo gerado carrega um "porque..." quando há motivo disponível |
| Ser específico: formato, público, restrições, tamanho | Lacuna vira escolha genérica | Blocos de formato e público sempre presentes; tamanho vem do nível de detalhe ou da resposta da usuária |
| Pedir explicitamente para ir além | Literalidade: se quer profundidade, precisa pedir | No nível Completo, o bloco de critérios inclui "vá além do básico" |
| Ação explícita | "Pode sugerir melhorias?" gera sugestões; "Altere..." gera a alteração | O pedido final é sempre um verbo no imperativo ("Escreva", "Revise", "Compare") |
| Passos numerados quando ordem importa | Garante ordem e completude | Bloco de instruções numerado, com passos por tipo de tarefa |
| Tags XML consistentes | Separam dados de instruções; o guia técnico ainda recomenda | Toggle "usar tags XML", ligado por padrão; nomes de tag estáveis |
| Documentos longos no topo, pergunta no fim | Até 30% melhor em testes com vários documentos | Material de apoio entra em `<documento>` antes das instruções; pedido final na última linha |
| Citações antes da resposta em documentos longos | Ancora a resposta no texto | Se o material de apoio for longo, o prompt pede trechos em `<citacoes>` antes da resposta |
| Permitir "não sei" | Reduz alucinação | Bloco de honestidade em todos os níveis |
| Dizer o que fazer em vez do que evitar | Negação é menos eficaz; o estilo do prompt influencia a saída | Restrições geradas em forma positiva ("escreva em parágrafos corridos") |
| Raciocínio geral > plano prescritivo | Instruções gerais ("pense com cuidado") rendem mais que roteiros rígidos de raciocínio | Toggle "pedir raciocínio" insere instrução geral, sem script de passos mentais |
| Autoverificação contra critérios | Pega erros da primeira passada | Bloco de verificação no fim |
| Encadear prompts | Rascunho -> revisão contra critérios -> refino rende mais que tudo de uma vez | Sugestão na entrega para tarefas longas; base da fase 2 |
| Exemplos few-shot (3-5, relevantes, diversos, em `<example>`) | O Claude copia os padrões dos exemplos | Campo opcional de exemplos no nível Completo; aviso de que exemplos parecidos demais viram molde |
| Papel no system prompt, mesmo uma frase | Ajuda quando agrega contexto | Papel só quando o tipo de tarefa pede expertise; uma frase, junto com contexto |
| Remover preâmbulo quando necessário | Evita "Aqui está..." | Inserido quando o formato pede saída limpa (ex.: só código, só o texto) |

Tensão registrada: o blog da Anthropic (nov/2025) diz que XML e papéis elaborados são "menos necessários" nos modelos atuais; o guia técnico ainda recomenda XML. Por isso XML é um toggle, não uma regra.

### 2.2 Anti-padrões (o app nunca gera)

| Anti-padrão | Por que piora | Substituição |
|---|---|---|
| MAIÚSCULAS e "CRITICAL: you MUST" | Causa over-triggering nos modelos 4.5+: a regra passa a ser aplicada onde não devia | Tom normal + motivo da regra |
| Persona decorativa ("Você é o maior especialista do mundo...") | Persona sem contexto ajuda pouco | Uma frase de contexto real sobre quem pede e para quê |
| Prefill do assistente | Não é suportado desde o Claude 4.6 (erro 400) | Instruções de formato; structured outputs na fase 2 |
| Prompt inchado | Instruções genéricas diluem as específicas; ganho medido existe só em benchmarks específicos | Nível Enxuto; blocos só entram se houver conteúdo real |
| Negações em série ("não faça X, não faça Y") | Menos eficaz que instrução positiva e contamina o estilo | Reescrita positiva de cada restrição |
| Plano de raciocínio prescritivo | Instruções gerais rendem mais | "Pense com cuidado antes de responder" |

---

## 3. Proposta do app "Prompt Certo"

**Problema.** A maioria das pessoas escreve pedidos de uma linha. O Claude responde ao que foi escrito, preenche cada lacuna com a escolha mais genérica e o resultado parece raso. Os guias oficiais explicam como escrever melhor, mas exigem leitura e prática; as ferramentas existentes ou são para desenvolvedores (Console, DSPy) ou reescrevem em um clique sem perguntar nada que só a pessoa sabe.

**Público.** Usuárias e usuários brasileiros do Claude que não são engenheiros de prompt: profissionais, estudantes, criadores. Interface em português do Brasil.

**Proposta de valor.** Em menos de um minuto, o pedido cru vira um prompt completo, montado segundo as boas práticas oficiais da Anthropic, com no máximo 3 a 5 perguntas e a explicação de cada acréscimo. A pessoa sai com um prompt melhor e aprende por que ele é melhor.

**O que não é.**
- Não é um chat nem substitui o Claude: o app gera o prompt; a resposta acontece no Claude.
- Não é um otimizador medido no MVP: aplica princípios documentados, não prova ganho em cada caso.
- Não é uma biblioteca de "prompts mágicos" nem de personas.
- Não envia dados para servidor nenhum no MVP: tudo roda no navegador.
- Não garante que prompt maior seja melhor; o nível Enxuto existe por isso.

---

## 4. Lógica do fluxo

### 4.1 As 5 etapas

1. **Entrada.** Campo de pedido + campo opcional de material de apoio (documento, código, rascunho colado).
2. **Análise.** Classifica o tipo de tarefa, detecta lacunas, calcula a nota de clareza. Mostra o diagnóstico; o tipo é editável.
3. **Esclarecimento.** Até 3-5 perguntas com chips e campo livre, todas puláveis.
4. **Montagem.** Blocos na ordem oficial, conforme o nível de detalhe e os toggles.
5. **Entrega.** Prompt em caixa monoespaçada, copiar, abrir no Claude, painel "o que foi adicionado e por quê", nota antes/depois, variante meta-prompt (modo entrevista).

### 4.2 Taxonomia e lacunas por tipo

Classificação por palavras-chave em português com pontuação (soma de ocorrências ponderadas; maior pontuação vence; empate ou zero = geral). A tabela indica as lacunas que importam, em ordem de impacto.

| Tipo | Gatilhos (exemplos) | Lacunas prioritárias, em ordem |
|---|---|---|
| Escrever/redigir | escrever, redigir, e-mail, carta, post, texto | objetivo/uso final, público, contexto do usuário, tom, tamanho |
| Pesquisar/explicar | explicar, o que é, como funciona, pesquisar | nível de conhecimento, objetivo/uso, profundidade/tamanho, formato, fontes |
| Código/programação | código, função, bug, erro, script, linguagem | material de apoio (código/erro), ambiente/restrições técnicas, critério de sucesso, formato |
| Análise de dados | dados, planilha, tabela, métricas, analisar | material de apoio (dados), pergunta/objetivo, critério de sucesso, formato |
| Aprender/estudar | aprender, estudar, prova, entender, curso | nível de conhecimento, objetivo/prazo, formato, tamanho |
| Decidir/comparar | escolher, comparar, vale a pena, melhor opção | critérios de decisão, contexto do usuário, restrições (orçamento, prazo), formato |
| Criativo/ideias | ideias, nome, slogan, criativo, brainstorm | objetivo/uso, público, tom, quantidade, restrições |
| Resumir/extrair | resumir, resumo, extrair, principais pontos | material de apoio, uso final, tamanho, formato |
| Revisar/melhorar texto | revisar, corrigir, melhorar, reescrever | material de apoio, objetivo da revisão, público, tom, o que preservar |
| Planejar | plano, planejar, roteiro, cronograma, organizar | objetivo, prazo/restrições, contexto do usuário, formato |
| Geral | (fallback) | objetivo/uso final, contexto, formato, tamanho |

Detecção de lacuna: uma lacuna está "preenchida" se o pedido contém um indicador dela (público: "para meu chefe", "para crianças"; tamanho: número + "palavras/linhas/parágrafos", "curto"; formato: "lista", "tabela", "tópicos"; tom: "formal", "informal", "descontraído"; material: campo de apoio não vazio). Ausência do indicador = lacuna aberta.

### 4.3 Priorização das perguntas

```
abertas = lacunas_do_tipo(tipo).filter(l => !preenchida(l, pedido, apoio))
para cada l em abertas:
  peso = impacto[tipo][l]           // posição na tabela 4.2
  se l == "material de apoio" e tipo exige material: peso += bonus  // sem isso a tarefa não roda
  se l pode ser inferida com segurança do pedido: descarta
perguntas = ordenar(abertas, por peso).slice(0, limite)
limite = { Enxuto: 3, Equilibrado: 4, Completo: 5 }
```

Regras:
- Só pergunte o que muda a resposta. Se qualquer resposta plausível gera o mesmo prompt, não pergunte.
- Informação que só a pessoa tem (fatos, contexto, dados) vem antes de preferência (tom, tamanho), porque preferência tem padrão razoável e fato não tem.
- Cada pergunta tem chips de resposta rápida (3-4 opções + "Não sei") e campo livre.
- Pergunta pulada vira instrução no prompt: "assuma o mais razoável e declare o que assumiu" (padrão) ou, com o toggle "pedir perguntas antes de responder", "pergunte antes de responder se isso for decisivo".

### 4.4 Ordem de montagem

| # | Bloco | Entra quando |
|---|---|---|
| a | Contexto e papel (1-2 frases; papel só se agregar) | Sempre |
| b | Material de apoio em `<documento>` no topo; se longo, pedir citações antes da resposta | Há material |
| c | Objetivo + por quê (uso final) | Sempre |
| d | Instruções/etapas numeradas do tipo de tarefa | Sempre (2-3 no Enxuto, completas nos demais) |
| e | Restrições positivas, com motivo | Há restrições informadas ou padrão do tipo |
| f | Formato de saída (estrutura, tamanho, tom) | Sempre |
| g | Critérios de qualidade; "vá além do básico" no Completo | Equilibrado e Completo |
| h | Honestidade: dizer quando não souber, não inventar, separar fato de inferência | Sempre (uma linha no Enxuto) |
| i | Verificação contra os critérios antes de entregar | Equilibrado e Completo |
| j | Pedido final claro na última linha | Sempre |

Regras de estilo aplicadas na montagem: sem maiúsculas de ênfase, sem "DEVE/CRITICAL", sem persona decorativa, sem prefill, frases positivas. Toggles: XML (blocos em tags ou em seções com título), perguntas antes, fontes, raciocínio, idioma do prompt (PT/EN).

### 4.5 Níveis de detalhe

| | Enxuto | Equilibrado | Completo |
|---|---|---|---|
| Uso | Tarefas simples, pessoa com pressa | Padrão | Tarefas importantes ou complexas |
| Perguntas | até 3 | até 4 | até 5 |
| Blocos | a, b, c, d (curto), f, h (1 linha), j | Todos menos o "vá além" | Todos + "vá além do básico" + espaço para exemplos |
| Instruções | 2-3 passos | Passos do tipo | Passos do tipo + casos de borda |
| Verificação | Não | Sim | Sim, com lista explícita de critérios |
| Risco | Pouco contexto | Equilíbrio | Inchaço se o pedido for trivial; o app sugere Equilibrado quando o pedido é curto e simples |

### 4.6 Nota de clareza (0-100)

Mede quanto do que o tipo de tarefa precisa já está no pedido. Não mede qualidade da resposta.

```
lacunas = lacunas_do_tipo(tipo)            // da tabela 4.2
pesos   = pesos decrescentes pela ordem (ex.: 5,4,3,2,1)
nota_base = 100 * soma(pesos das lacunas preenchidas) / soma(todos os pesos)
ajustes:
  +5 se o pedido tem verbo de ação explícito
  -10 se o pedido tem menos de 5 palavras
nota = clamp(round(nota_base + ajustes), 0, 100)
```

Nota "depois": recalculada sobre o prompt montado, contando como preenchidas as lacunas respondidas e as convertidas em instrução de assumir/perguntar (estas com metade do peso, porque ainda dependem do modelo). Faixas sugeridas para exibição: 0-39 vago, 40-69 razoável, 70-100 claro. Os pesos e ajustes são escolhas de projeto, não dados medidos: devem ser calibrados com o conjunto de referência (seção 6.4).

---

## 5. Interface, funcionalidades e diferenciais

### 5.1 MVP (arquivo único, offline)

- Tela única em etapas: Entrada -> Diagnóstico -> Perguntas -> Resultado, com voltar e editar.
- Diagnóstico visível: tipo detectado (select editável), lacunas encontradas, nota de clareza.
- Perguntas com chips + campo livre + "pular".
- Controles: nível de detalhe, toggles (XML, perguntas antes, fontes, raciocínio, idioma).
- Resultado: caixa monoespaçada, copiar (clipboard + fallback), contagem de palavras, "Abrir no Claude" (`https://claude.ai/new?q=` + prompt codificado, com aviso de que URLs longas podem truncar), painel "o que foi adicionado e por quê" com a fonte de cada princípio, checklist com nota antes/depois.
- Variante meta-prompt (modo entrevista): prompt curto que pede ao Claude para fazer as perguntas de esclarecimento e só depois responder. Útil quando a pessoa não quer responder no app.
- Histórico local (últimos 20, localStorage), 3 pedidos de exemplo, modo escuro automático, responsivo, acessível (labels, foco visível, contraste).

Diferenciais frente às ferramentas da seção 1: pergunta o que só a pessoa sabe (as de um clique não perguntam); explica cada acréscimo (ensina); segue as regras dos modelos Claude atuais (sem prefill, sem maiúsculas); em português; sem conta e sem enviar dados.

### 5.2 Fase 2

| Funcionalidade | O que faz | Base |
|---|---|---|
| Reescrita por meta-prompt | Backend chama a API do Claude com um meta-prompt (no estilo do metaprompt da Anthropic: assistente inexperiente, variáveis mínimas, entradas longas no topo) que recebe pedido + respostas + prompt local e devolve uma versão refinada | Metaprompt, Prompt improver |
| Avaliação LLM-juiz | Executa original e otimizado, um juiz pontua as duas respostas com critérios do tipo de tarefa, mostra a comparação | Otimizador e cookbook da OpenAI |
| Biblioteca de templates pessoais | Salvar prompts como templates com variáveis `{{ }}` reutilizáveis | Prompt generator, AIPRM |
| Extensão de navegador | Botão "melhorar" dentro da caixa de texto do claude.ai | — |
| Aprendizado com feedback | Polegar para cima/baixo e edições da pessoa ajustam pesos das lacunas e perguntas por tipo; em escala, otimização no estilo DSPy/OPRO contra as notas do juiz | DSPy, OPRO |

---

## 6. Recomendações de implementação

### 6.1 Stack

- **MVP:** HTML + CSS + JavaScript puro em um arquivo, sem dependências nem CDN, hospedado no GitHub Pages. O motor é um conjunto de dados (tipos, gatilhos, lacunas, perguntas, passos por tipo, textos de bloco) + funções puras (`classificar`, `detectarLacunas`, `priorizarPerguntas`, `montar`, `nota`). Manter dados separados das funções facilita calibrar sem mexer na lógica.
- **Fase 2:** Cloudflare Worker como proxy fino para a API do Claude; o front continua estático.

### 6.2 Por que motor local no MVP

- GitHub Pages é estático: não há onde guardar segredo.
- Chave de API no navegador é insegura: qualquer pessoa pode lê-la no código ou nas requisições.
- Custo zero, funciona offline, nenhum dado sai do navegador.
- É determinístico: o mesmo pedido gera o mesmo prompt, o que torna o teste e a calibração possíveis.

### 6.3 Fase 2 com segurança

- Chave da API só no servidor, como segredo do Worker; nunca no front nem no repositório.
- O Worker aceita só o endpoint necessário, valida tamanho de entrada, limita taxa por IP e restringe a origem (CORS) ao domínio do app.
- O meta-prompt fica no servidor; o front manda apenas pedido, respostas e configurações.
- Não registrar conteúdo dos pedidos em log; avisar a pessoa de que, nesse modo, o texto é enviado à API.
- Modelo recomendado para a reescrita: um modelo Sonnet atual como padrão (bom equilíbrio entre qualidade, custo e latência para reescrita de texto), com Opus como opção para tarefas complexas e para o papel de juiz. Os identificadores exatos e preços mudam: consultar a documentação de modelos da Anthropic no momento da implementação. Não usar prefill (erro 400 desde o 4.6); para saída estruturada, usar structured outputs ou instruções de formato.

### 6.4 Como testar

- **Conjunto de referência:** 20 pedidos reais, 2 por tipo de tarefa (escrever, pesquisar, código, dados, aprender, decidir, criativo, resumir, revisar, planejar), metade curtos e vagos, metade já razoáveis. Incluir pedidos ambíguos entre tipos ("me ajuda a planejar um post"), para medir a classificação.
- **Testes do motor:** para cada pedido, tipo esperado, lacunas esperadas e perguntas esperadas. Rodar a cada mudança de gatilho ou peso.
- **Comparação cega:** para cada pedido, gerar a resposta do Claude com o original e com o otimizado; uma pessoa (e, na fase 2, um LLM-juiz) avalia as duas sem saber qual é qual, com critérios do tipo de tarefa. Registrar preferência e motivo.
- **Teste de regressão de estilo:** checar automaticamente que nenhum prompt gerado contém maiúsculas de ênfase, "DEVE/CRITICAL", prefill ou sequência de negações.

### 6.5 Métricas de sucesso

- Taxa de vitória do otimizado na comparação cega (meta a definir após a primeira rodada; não há número de referência na pesquisa).
- Acurácia da classificação de tipo no conjunto de referência.
- Taxa de correção manual do tipo pela pessoa (proxy de erro da heurística em uso real).
- Perguntas respondidas vs puladas (perguntas muito puladas são candidatas a corte).
- Taxa de cópia ou de "Abrir no Claude" por prompt gerado.
- Correlação entre nota de clareza e preferência na comparação cega (se não houver correlação, a fórmula precisa mudar).

### 6.6 Riscos e limites

- **Heurística por palavra-chave erra.** "Escrever um código" cai em escrever ou código; ironia, gírias e pedidos compostos confundem. Mitigação: tipo editável, gatilhos com peso, conjunto de referência, e na fase 2 classificação pelo próprio modelo.
- **Prompt maior nem sempre é melhor.** Para pedidos triviais, blocos extras diluem o que importa e podem gerar respostas mais longas do que o necessário. Mitigação: nível Enxuto, blocos condicionais, sugestão automática de nível.
- **Ganhos publicados são de benchmark.** APE e OPRO mostram ganho em tarefas específicas, e a generalização foi questionada (2405.10276). Os princípios da Anthropic são recomendações, não garantias por caso.
- **A nota de clareza é um indicador de completude, não de qualidade.** Pesos são escolha de projeto até serem calibrados.
- **Mudança de modelo.** As práticas mudam entre gerações (prefill deixou de funcionar; maiúsculas passaram a atrapalhar). O texto dos blocos precisa ser revisado a cada nova geração do Claude.
- **XML: tensão entre fontes oficiais.** Por isso é toggle; testar com e sem na comparação cega.
- **URL do "Abrir no Claude"** pode truncar prompts longos; o copiar é o caminho principal.
- **O app não conhece o contexto real.** Sem as respostas da pessoa, o melhor prompt ainda instrui o modelo a assumir. Perguntas puladas reduzem o ganho.

---

## 7. Fontes e o que não foi verificado

**Fontes**
- Anthropic, guia de boas práticas de prompting: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Anthropic, blog "Best practices for prompt engineering" (10/11/2025): https://claude.com/blog/best-practices-for-prompt-engineering
- Anthropic, metaprompt (cookbook): https://platform.claude.com/cookbook/misc-metaprompt
- Anthropic, Prompt improver: https://claude.com/blog/prompt-improver
- OpenAI, cookbook de meta-prompting: https://developers.openai.com/cookbook/examples/enhance_your_prompts_with_meta_prompting
- DSPy: https://dspy.ai
- Lyra (prompt comunitário): https://github.com/creativeheadz/Lyra
- APE, "Large Language Models Are Human-Level Prompt Engineers": arXiv 2211.01910
- OPRO, "Large Language Models as Optimizers": arXiv 2309.03409
- Questionamento da generalização da otimização de prompts: arXiv 2405.10276
- Principled Instructions (26 princípios): arXiv 2312.16171
- The Prompt Report (taxonomia de 58 técnicas): arXiv 2406.06608

**Não verificado**
- Funcionamento interno exato da versão atual do Prompt generator do Console.
- Pipeline completo do meta-prompt e do otimizador da OpenAI.
- Lista completa dos 26 princípios do Principled Instructions.
- Origem do CO-STAR, letras do CRISPE e definição de RTF.
- Os pesos da nota de clareza, os limites de perguntas por nível e as palavras-gatilho são decisões de projeto deste documento, não dados de pesquisa.
- Identificadores e preços atuais dos modelos Claude para a fase 2 (consultar a documentação na implementação).
