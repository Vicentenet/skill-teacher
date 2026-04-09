# Exemplos Práticos da Skill-Teacher

Estes são exemplos de **como a skill funciona na prática** em diferentes cenários.

---

## Exemplo 1: Aluno Iniciante em HTML

### 🎬 Cena 1: Detecção de Nível

**Aluno:** "Quero aprender HTML"

**Professor (Eu):**
"Ótimo! Vou fazer algumas perguntas para entender seu nível.

1. Você já tem experiência com programação? (mesmo que básica?)
2. Já criou alguma página web ou trabalhou com editores de HTML antes?
3. Sabe o que é HTML, basicamente?
4. Qual é seu objetivo? (criar website pessoal, emprego, hobby, etc?)

Responde aí!"

---

### 🎬 Cena 2: Plano de Aprendizado

**Professor:**
```
📚 Plano de Aprendizado: HTML para Iniciantes

🎯 Objetivo Final:
Você será capaz de criar uma página web funcional com estrutura 
semântica, elementos de texto, links, imagens, formulários e 
um pouco de CSS básico para estilo.

📊 Estrutura do Curso:

├── 📌 Módulo 1: O que é HTML? (⏱️ ~15 minutos)
│   ├─ Histórico rápido
│   ├─ O que são tags
│   ├─ Estrutura básica de um documento
│   └─ Seu primeiro "Olá Mundo"
│
├── 📌 Módulo 2: Textos e Cabeçalhos (⏱️ ~20 minutos)
│   ├─ Tags h1-h6
│   ├─ Parágrafos
│   ├─ Ênfase (bold, italic)
│   └─ Exercício: Criar página com títulos
│
├── 📌 Módulo 3: Links e Imagens (⏱️ ~20 minutos)
│   ├─ Tag <a> (links)
│   ├─ Tag <img> (imagens)
│   ├─ Caminhos relativos vs absolutos
│   └─ Exercício: Página com navegação
│
├── 📌 Módulo 4: Listas (⏱️ ~15 minutos)
│   ├─ Listas desordenadas <ul>
│   ├─ Listas ordenadas <ol>
│   ├─ Listas de definição <dl>
│   └─ Exercício: Menu com listas
│
├── 📌 Módulo 5: Tabelas (⏱️ ~20 minutos)
│   ├─ Estrutura <table>, <tr>, <td>
│   ├─ Headers <th>
│   ├─ Quando usar tabelas (e quando NÃO!)
│   └─ Exercício: Criar uma tabela
│
├── 📌 Módulo 6: Formulários (⏱️ ~25 minutos)
│   ├─ Tag <form>
│   ├─ Inputs (text, email, password, etc)
│   ├─ Textareas e select
│   ├─ Botões
│   └─ Exercício: Criar um formulário
│
├── 📌 Módulo 7: Semântica e Acessibilidade (⏱️ ~20 minutos)
│   ├─ HTML semântico
│   ├─ Tags <header>, <nav>, <main>, <footer>
│   ├─ Acessibilidade básica
│   └─ Exercício: Refatorar página anterior
│
├── 📌 Módulo 8: Um Pouco de CSS (⏱️ ~30 minutos)
│   ├─ O que é CSS
│   ├─ Seletores básicos
│   ├─ Propriedades comuns
│   └─ Exercício: Estilizar página HTML
│
└── 🎯 Projeto Final: Seu Portfólio (⏱️ ~1-2 horas)
    └─ Criar uma página pessoal usando tudo que aprendeu

📈 Nível: INICIANTE
⏰ Duração Total: ~3-4 horas de estudo

Você aprova? Quer ajustar algo?
```

**Aluno:** "Aprovo! Vamos começar!"

---

### 🎬 Cena 3: Primeira Aula

**Professor:**
```
📚 MÓDULO 1 - O que é HTML?
═════════════════════════════════════════════════════════

🎯 Objetivos desta aula:
- Entender o que é HTML e por que é importante
- Saber o que são "tags" e como funcionam
- Ver a estrutura básica de uma página HTML
- Criar seu primeiro arquivo HTML

📖 Conceitos Principais:

### O que é HTML?
HTML significa "HyperText Markup Language" (Linguagem de Marcação de Hipertexto).

Em português simples: é um **idioma** que o navegador entende. 
Quando você escreve em HTML, está "marcando" diferentes partes do texto
para dizer ao navegador: "essa parte é um título", "essa é um parágrafo", etc.

**Analogia do mundo real:**
Imagina que você está escrevendo um documento em papel:
- Você usa caneta de cor vermelha para TÍTULOS
- Usa normal para texto do corpo
- Usa cor verde para destaque
- Usa pequeno para notas de rodapé

HTML faz a mesma coisa, mas com "tags" em vez de cores e tamanhos.

### O que são Tags?
Uma tag é uma "instrução" rodeada de `< >`. 

Exemplos:
```html
<h1>Isto é um título grande</h1>
<p>Isto é um parágrafo</p>
<strong>Isto é texto em negrito</strong>
```

Cada tag tem:
- Uma **abertura**: `<nomedatag>`
- Um **conteúdo**: o texto ou elementos dentro
- Um **fechamento**: `</nomedatag>`

⚠️ IMPORTANTE: Sempre feche as tags! `<h1>` precisa de `</h1>`

### Estrutura Básica de um HTML
Todo arquivo HTML precisa dessa estrutura mínima:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Título da Página</title>
  </head>
  <body>
    <h1>Olá Mundo</h1>
  </body>
</html>
```

Explicando cada parte:
- `<!DOCTYPE html>` = "Ei navegador, isso é HTML"
- `<html>` = começo do documento
- `<head>` = informações sobre a página (título, caracteres, etc)
- `<title>` = o que aparece na aba do navegador
- `<body>` = o conteúdo visível da página
- `</html>` = fim do documento

💻 Exemplos Práticos:

Vou criar seu primeiro HTML:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Minha Primeira Página</title>
  </head>
  <body>
    <h1>Bem-vindo ao meu site!</h1>
    <p>Essa é minha primeira página HTML.</p>
  </body>
</html>
```

Se você copiar isso em um arquivo `.html` e abrir no navegador, verá:
- A aba do navegador escrevendo "Minha Primeira Página"
- Na página: um título grande "Bem-vindo ao meu site!"
- Abaixo: um parágrafo

✏️ Exercício:

Crie um arquivo chamado `index.html` com:
1. A estrutura básica (DOCTYPE, html, head, body)
2. No `<title>`: coloque seu nome
3. No `<body>`: 
   - Um `<h1>` com seu nome
   - Um `<p>` com uma pequena apresentação (1-2 linhas)

Quando terminar, envie o código!

🎓 Resumo da Aula:
- HTML é um idioma para marcar estrutura de páginas
- Tags são instruções com `<abertura>` e `</fechamento>`
- Toda página tem estrutura: DOCTYPE, html, head, body
- `<title>` aparece na aba, `<h1>` é título grande, `<p>` é parágrafo

❓ Ficou claro até aqui?
```

---

### 🎬 Cena 4: Aluno Envia Exercício

**Aluno:**
```html
<!DOCTYPE html>
<html>
  <head>
    <title>João Silva</title>
  </head>
  <body>
    <h1>João Silva</h1>
    <p>Sou estudante de tecnologia apaixonado por web development.</p>
  </body>
</html>
```

**Professor:**
```
✅ PARABÉNS! Seu exercício funcionou perfeitamente! 🎉

🟢 Pontos Fortes:
✓ Estrutura correta com DOCTYPE
✓ Todas as tags fechadas certinho
✓ Uso apropriado de h1 e p
✓ Conteúdo bem formatado

🟡 Observações:
Seu código está 100% funcional! Nada a corrigir.

Mas vou mostrar uma "boa prática":
É comum indentar (espaçar) o código para fica mais legível:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>João Silva</title>
  </head>
  <body>
    <h1>João Silva</h1>
    <p>Sou estudante de tecnologia apaixonado por web development.</p>
  </body>
</html>
```

Vê como ficou mais bonito? Especialmente quando temos muito código.

💪 Próximo Desafio:

Modifique seu HTML para adicionar:
1. Um `<h2>` com "Minhas Habilidades"
2. Um parágrafo abaixo dele

(Spoiler: é só copiar a estrutura que você já fez!)

Pronto?
```

---

## Exemplo 2: Aluno Intermediário em Python

### 🎬 Detecção Rápida

**Aluno:** "Quero aprender sobre estruturas de dados em Python"

**Professor:**
"Legal! Rapidamente:
1. Você já programa em Python?
2. Sabe diferenciar list, tuple, set, dict?
3. Quer entender COMO funcionam ou QUANDO usar?"

**Aluno:** "Sim sim, já programo. Só não domino quando usar cada uma."

**Professor:**
Ótimo! Você é Intermediário. Vou pular a explicação básica 
e ir direto para diferenças práticas, performance e casos de uso.

---

### 🎬 Aula Intermediária (não tão detalhada)

**Professor:**
```
📚 MÓDULO X - Escolhendo a Estrutura de Dados Certa
═════════════════════════════════════════════════════════

🎯 Objetivos:
- Entender tradeoffs de cada estrutura
- Reconhecer quando usar cada uma
- Ver diferenças de performance

📊 Comparação Visual:

┌─────────┬──────────┬─────────────┬──────────┬──────────┐
│ Tipo    │ Mutável? │ Ordenado?   │ Acesso   │ Uso      │
├─────────┼──────────┼─────────────┼──────────┼──────────┤
│ List    │ Sim      │ Sim (ordem) │ O(1)     │ Geral    │
│ Tuple   │ Não      │ Sim (ordem) │ O(1)     │ Imutável │
│ Set     │ Sim      │ Não         │ O(1)     │ Único    │
│ Dict    │ Sim      │ Sim (3.7+)  │ O(1)     │ K-V      │
└─────────┴──────────┴─────────────┴──────────┴──────────┘

Exemplo de Uso:

```python
# Quando usar LIST
compras = ["maçã", "pão", "leite"]
compras.append("queijo")  # Mutável ✓

# Quando usar TUPLE
ponto = (10, 20)  # Imutável, como constante

# Quando usar SET
amigos_pedro = {"Ana", "Bruno", "Carlos"}
amigos_maria = {"Ana", "Diego", "Carlos"}
amigos_comuns = amigos_pedro & amigos_maria  # {'Ana', 'Carlos'}

# Quando usar DICT
usuario = {"nome": "João", "idade": 25}
```

💡 Regra Prática:
- Precisa modificar? LIST
- Quer passar como chave em outro dict? TUPLE
- Precisa de performance com membros únicos? SET
- Relacionamento chave-valor? DICT

✏️ Exercício:

```python
# Dados:
tarefas = ["estudar", "exercitar", "ler"]
prioridades = [1, 5, 3]  # 1 = alta, 5 = baixa
```

Use uma estrutura (escolha a melhor) para:
1. Associar tarefa com prioridade
2. Buscar prioridade de uma tarefa em O(1)

Qual estrutura você escolheria? Dict? Ou algo diferente?
```

---

## Exemplo 3: Mini-Quiz

```
🧠 MINI-QUIZ - Teste sua compreensão de HTML

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❶ Qual é a função da tag <title>?

a) Mostrar um título grande na página
b) Aparecer na aba do navegador
c) Fazer texto em negrito
d) Nenhuma das acima

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❷ Como você cria um link em HTML?

a) <link>Google</link>
b) <a href="url">Google</a>
c) <href>Google</href>
d) <url>Google</url>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❸ Qual é a diferença entre <ul> e <ol>?

[Resposta aberta - escreva sua resposta]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Respostas quando estiver pronto!
```

---

## Exemplo 4: Feedback em Código

**Aluno entrega:**
```python
def buscar_maior(lista):
    maior = lista[0]
    for i in range(len(lista)):
        if lista[i] > maior:
            maior = lista[i]
    return maior
```

**Professor:**
```
✅ ANÁLISE DO SEU CÓDIGO:

🟢 Pontos Fortes:
✓ Lógica correta — encontra o maior valor
✓ Trata lista com pelo menos 1 elemento
✓ Código legível com nomes descritivos

🟡 Pontos para Melhorar:

1. **Não precisa acessar índice:**
   Você está usando `range(len(lista))` mas poderia iterar direto:
   
   ```python
   # Seu código:
   for i in range(len(lista)):
       if lista[i] > maior:
   
   # Melhor:
   for numero in lista:
       if numero > maior:
   ```
   
   É mais Pythônico e seguro!

2. **Python já tem função pronta:**
   ```python
   maior = max(lista)
   ```
   Não precisa reinventar a roda, mas entender seu código é importante!

🔧 Versão Refatorada:

```python
def buscar_maior(lista):
    if not lista:  # Verificar lista vazia
        return None
    
    maior = lista[0]
    for numero in lista[1:]:  # Pular o primeiro que já é maior
        if numero > maior:
            maior = numero
    return maior
```

💪 Próximo Desafio:

Agora crie uma função que retorna **TANTO** o maior quanto o menor valor.

Dica: você pode retornar uma tupla: `return (maior, menor)`

Consegue?
```

---

Esses exemplos mostram como a skill varia de nível, formato e abordagem baseado no aluno!