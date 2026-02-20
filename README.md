# 💸 App de Criação de Idioma com Vibe Coding

Então, uma solução que permita **criar, desenvolver e aprender a falar esses idiomas**, com **agentes de IA** capazes de criar **um idioma completamente do zero**.

## 🪄 Etapas do Desafio

### 1. Saber o que Pedir é a Chave! Otimize seus Prompts!

Antes de pedir para a IA "criar um app", é importante definir com clareza o que você quer construir e por quê. Para isso, você vai criar um **PRD (Product Requirements Document)** simplificado, uma especificação que serve como _briefing_ para a IA entender sua ideia.

Um bom PRD deve descrever o problema, quem será beneficiado, as principais funcionalidades e o que você espera que a IA entregue. Use o modelo abaixo como ponto de partida e adapte conforme o seu estilo:

```txt
# PRD — LinguaCraft (Conlang Learning + Creation)

## 1) Visão
**LinguaCraft** é um app (PWA + iOS/Android) para **aprender** e **criar** idiomas construídos (conlangs).  
Usuários podem estudar idiomas da comunidade e também criar/publicar os próprios, com suporte de **IA** para facilitar estudo e criação.

---

## 2) Problema
- Conlangs geralmente ficam espalhados em notas/planilhas sem padrão.
- Aprender conlangs é difícil por falta de trilhas, exercícios e revisão.
- Falta um “hub” que una **criação → publicação → aprendizagem**.

---

## 3) Objetivo do Produto
Entregar uma plataforma simples e moderna onde:
1) pessoas **aprendem conlangs** com método (lições + flashcards + SRS),
2) criadores **montam e publicam** seus idiomas em formato estruturado,
3) uma **IA** ajuda a estudar e criar conteúdo.

---

## 4) Público-alvo
- **Criadores de idiomas** (worldbuilding, RPG, ficção)
- **Aprendizes/fãs** de idiomas fictícios
- **Educadores/conteudistas** (criar línguas simples para projetos)

---

## 5) Escopo (MVP Essencial)
### Navegação (barra inferior — modelo 2)
- **Início**
- **Explorar**
- **IA**
- **Estudo**
- **Criar** (ícone PenTool)

### Início
- resumo de progresso: streak, palavras aprendidas, revisões do dia.

### Explorar
- lista de idiomas (grátis/premium futuramente)
- busca por nome/tags
- selecionar idioma para estudar.

### Estudo
- lições básicas (MVP) e estrutura para evoluir
- flashcards/revisão (SRS simples inicialmente)
- progresso por idioma.

### Criar
- rascunho de idioma (nome, fonemas, regras básicas, vocabulário/estatísticas iniciais)
- exportar em **JSON versionado** (schemaVersion)
- publicar (na fase backend: enviar para banco e aparecer no Explorar).

### IA (MVP + evolução)
- **Tutor de estudo**: plano diário, explicações, exercícios
- **Copiloto de criação**: ajuda com fonologia/gramática/vocabulário/frases
- (MVP pode ser simulado; fase seguinte conecta API real com limites)
```
### 2. Entregando o Desafio na DIO

- Seu **prompt final** (PRD);
> Descreva toda minha ideia em um PRD (Product Requirements Documents) e deixa de forma que eu possa copiá-lo para usar depois.
(Já era um app que eu estava desenvolvendo, mas não tinha essa base para poder montá-lo de verdade)
- Prints ou pequenos vídeos das interações com a IA;
<img width="1334" height="843" alt="image" src="https://github.com/user-attachments/assets/718cbd06-26c8-43f0-b5d3-632fa4b4d67f" />

- Um resumo do que o seu **App de Criação de idiomas** faz;
> O LinguaCraft é um app que permite aprender e criar idiomas construídos.

> Você pode explorar e estudar idiomas criados por outras pessoas com lições, progresso e revisão (flashcards/SRS).

> Também pode criar seu próprio idioma, organizar regras e vocabulário, exportar/publicar para a comunidade.

> Um módulo de IA ajuda tanto no estudo (explicar, gerar exercícios, plano diário) quanto na criação (sugerir gramática, vocabulário e exemplos).

- Uma breve **reflexão sobre o processo**:
> Foi um processo bem difícil na construção e desenvolvimento do app, tinha apenas a ideia e mesmo com a IA eu não sabia como poder fazer acontecer.

- O que funcionou bem?
> Depois de muito trabalho consegui ao menos ajustar o prompt para deixar todos os campos de fácil acesso e de fácil uso.

- O que não funcionou como o esperado?
> A IA integrada para o auxílio do estudo e da criação dos idiomas ainda não está funcionando como esperado.

- O que aprendeu sobre conversar com IAs?
> Aprendi que ainda que você seja específico, precisa ser bem mais, detalhar de forma minuciosa para que ela entenda e faça do jeito que você gostaria.

> [!TIP]
> Publique seu repositório e compartilhe o link na plataforma da DIO! Sua entrega é a prova de que você domina o raciocínio de Vibe Coding, mesmo sem escrever uma única linha de código.

## 💬 Conclusão

Vibe Coding é sobre clareza, curiosidade e criatividade, não sobre perfeição técnica. O verdadeiro objetivo aqui é aprender a pensar junto com a IA, transformando ideias em conceitos reais e enxergando a tecnologia como uma extensão do seu raciocínio criativo. Cada interação é um experimento, quanto mais clara for sua intenção, mais surpreendente será o resultado.
