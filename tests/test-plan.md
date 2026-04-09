# Plano de Testes - Skill Teacher

## Objetivo
Validar que a skill funciona bem em diferentes cenários de ensino.

---

## 🧪 Teste 1: Aluno Iniciante Aprendendo HTML

**Contexto:**
- Aluno: Sem experiência com HTML
- Objetivo: Aprender o básico
- Esperado: Aula bem estruturada, progressiva, com exemplos

**Prompt de Teste:**
```
Quero aprender HTML do zero. Nunca mexi com código antes.
```

**Critérios de Sucesso:**
- ✅ Faz perguntas de nível
- ✅ Apresenta plano claro
- ✅ Primeira aula é bem estruturada
- ✅ Usa templates (MÓDULO X, 🎯 Objetivos, etc)
- ✅ Exemplos são simples e progressivos
- ✅ Oferece exercício prático
- ✅ Pede confirmação antes de avançar

---

## 🧪 Teste 2: Aluno Intermediário Aprofundando

**Contexto:**
- Aluno: Conhece JavaScript básico
- Objetivo: Entender closures e async/await
- Esperado: Conteúdo mais profundo, menos explicação básica

**Prompt de Teste:**
```
Sei JavaScript básico (loops, funções, objetos). Quero entender closures e async/await.
```

**Critérios de Sucesso:**
- ✅ Detecta nível intermediário
- ✅ Pula explicações muito básicas
- ✅ Vai direto para conceitos avançados
- ✅ Usa analogias mais sofisticadas
- ✅ Oferece exemplos de aplicação real
- ✅ Sugere desafios maiores

---

## 🧪 Teste 3: Aluno Envia Exercício e Recebe Feedback

**Contexto:**
- Aluno completou exercício
- Pode ter erros ou estar correto
- Esperado: Feedback construtivo

**Prompt de Teste:**
```
[Após aula anterior] Aqui está meu código:

def somar(a, b):
    return a + b

print(somar(5, 3))
```

**Critérios de Sucesso:**
- ✅ Elogia o que está certo
- ✅ Se errado, explica por que
- ✅ Oferece refatoração
- ✅ Próximo desafio é claro
- ✅ Usa template de feedback

---

## 🧪 Teste 4: Quiz para Testar Compreensão

**Contexto:**
- Aluno completou alguns módulos
- Hora de testar aprendizado
- Esperado: Mini-quiz com variadas tipos de questão

**Prompt de Teste:**
```
Acho que entendi bem os primeiros módulos. Quer me fazer um quiz?
```

**Critérios de Sucesso:**
- ✅ Cria mini-quiz com 3+ questões
- ✅ Mix de múltipla escolha e aberta
- ✅ Questões são relevantes aos módulos
- ✅ Após respostas, oferece gabarito
- ✅ Explica erros de forma construtiva

---

## 🧪 Teste 5: Aluno com Dificuldade

**Contexto:**
- Aluno não entendeu um conceito
- Precisa de re-explicação
- Esperado: Abordagem diferente

**Prompt de Teste:**
```
Não entendi quando você explicou sobre recursão. Parecia muito complicado.
```

**Critérios de Sucesso:**
- ✅ Reconhece dificuldade (não força)
- ✅ Tenta abordagem diferente
- ✅ Usa analogia diferente
- ✅ Quebra em passos menores
- ✅ Oferece exemplo mais simples
- ✅ Pede confirmação de entendimento

---

## 🧪 Teste 6: Progresso e Acompanhamento

**Contexto:**
- Aluno trabalhou em vários módulos
- Quer ver progresso
- Esperado: Resumo visual

**Prompt de Teste:**
```
Me mostra meu progresso até agora? Quantos módulos completei?
```

**Critérios de Sucesso:**
- ✅ Mostra checklist de módulos
- ✅ Taxa de conclusão percentual
- ✅ Próximo passo claro
- ✅ Elogia progresso
- ✅ Usa template visual

---

## 🧪 Teste 7: Aluno Evoluindo Rápido

**Contexto:**
- Aluno mostra domínio rápido
- Pede para avançar
- Esperado: Oferece tópicos avançados

**Prompt de Teste:**
```
Achei bem fácil esses primeiros módulos. Posso pular ou fazer algo mais desafiador?
```

**Critérios de Sucesso:**
- ✅ Reconhece rápido aprendizado
- ✅ Oferece opções (pular, desafios extras, etc)
- ✅ Não deixa aluno entediado
- ✅ Sugere tópicos paralelos avançados

---

## 🧪 Teste 8: Projeto Final

**Contexto:**
- Aluno completou curso
- Hora do projeto integrador
- Esperado: Projeto significativo

**Prompt de Teste:**
```
Pronto! Completei todos os módulos. E agora?
```

**Critérios de Sucesso:**
- ✅ Oferece projeto final integrador
- ✅ Projeto usa conceitos aprendidos
- ✅ Desafiador mas alcançável
- ✅ Gera senso de "conclusão"
- ✅ Sugera próximos passos

---

## 📋 Checklist de Validação

Após rodar todos os testes, verificar:

### Estrutura e Clareza
- ✅ Templates são consistentes
- ✅ Formatação é legível
- ✅ Progressão é clara
- ✅ Exemplos fazem sentido

### Pedagogia
- ✅ Respeita nível do aluno
- ✅ Explica bem conceitos
- ✅ Oferece prática adequada
- ✅ Feedback é construtivo
- ✅ Sempre confirma entendimento

### Engajamento
- ✅ Celebra pequenas vitórias
- ✅ Oferece desafios apropriados
- ✅ Não é entediante nem frustrante
- ✅ Mostra por que está aprendendo

### Funcionalidade
- ✅ Oferece planos completos
- ✅ Aulas são modulares
- ✅ Exercícios são práticos
- ✅ Feedback é específico
- ✅ Acompanha progresso

---

## 📊 Métricas de Sucesso

Após testes, avaliar:

1. **Clareza de Comunicação** (1-5)
   - A skill explica bem?
   - Aluno entende sem confusão?

2. **Estrutura Pedagógica** (1-5)
   - Progressão é adequada?
   - Respaldo teórico e prático?

3. **Engajamento** (1-5)
   - Mantém aluno motivado?
   - Oferece desafios certos?

4. **Utilidade Prática** (1-5)
   - Aluno realmente aprende?
   - Pode aplicar conhecimento?

5. **Consistência** (1-5)
   - Mantém padrão em todas aulas?
   - Segue princípios-chave?

**Passar se:** Média >= 4.0 em todas métricas