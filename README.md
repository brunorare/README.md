# Atividade Prática 2 — Simulação de Entrevista (Role-Playing)

## 1. Roteiro Utilizado com Anotações da Entrevista

- *Projeto:* Sistema de Gestão Acadêmica (SGA)  
- *Entrevistador:* Bruno  
- *Entrevistado:* Renan Albernaza  
- *Cargo:* Professor  
- *Formato:* Simulação (Role-Playing)  
- *Tipo de entrevista:* Semiestruturada  
- *Duração estimada:* 50 minutos  

### Objetivo da Entrevista

Identificar as dificuldades enfrentadas pelo professor no processo de lançamento de notas, compreendendo o fluxo atual e levantando melhorias para o sistema.

---

## Perguntas e Respostas

### 1. Perguntas de Contexto

1. *Há quanto tempo você trabalha como professor nesta instituição?* (Fechada)  
   - *Resposta:* Aproximadamente 8 anos.  
   - *Anotação:* Demonstrou experiência e familiaridade com o sistema atual.  

2. *Quais disciplinas você costuma lecionar atualmente?* (Aberta)  
   - *Resposta:* Programação I, Banco de Dados, Engenharia de Software e Projeto Integrador.  
   - *Anotação:* Lida com várias turmas simultaneamente.  

3. *Com que frequência você precisa lançar notas ou atualizar avaliações dos alunos?* (Aberta)  
   - *Resposta:* Quase toda semana, principalmente em períodos de provas e trabalhos.  
   - *Anotação:* Processo frequente, indicando necessidade de agilidade.  

---

### 2. Processo Atual

1. *Como você realiza atualmente o registro e lançamento das notas?* (Aberta)  
   - *Resposta:* Primeiro anoto em planilhas Excel e depois passo manualmente para o sistema.  
   - *Anotação:* Retrabalho identificado.  

2. *Você utiliza planilhas antes do sistema oficial?* (Fechada)  
   - *Resposta:* Sim, utilizo planilhas.  
   - *Anotação:* Confirma uso de ferramenta externa.  

3. *Quais etapas você precisa seguir para lançar as notas?* (Aberta)  
   - *Resposta:* Entrar disciplina por disciplina e lançar aluno por aluno.  
   - *Anotação:* Processo repetitivo e pouco eficiente.  

4. *Quanto tempo leva para lançar as notas de uma turma completa?* (Aberta)  
   - *Resposta:* Cerca de 40 a 50 minutos por turma.  
   - *Anotação:* Tempo elevado indica necessidade de otimização.  

5. *Você já encontrou erros ou dificuldades?* (Fechada)  
   - *Resposta:* Sim, o sistema trava e às vezes perde informações.  
   - *Anotação:* Problema de confiabilidade.  

---

### 3. Necessidades

1. *Quais são as maiores dificuldades ao lançar notas?* (Aberta)  
   - *Resposta:* Lentidão do sistema e repetição de tarefas.  
   - *Anotação:* Ênfase na lentidão.  

2. *O que poderia tornar o processo mais rápido?* (Aberta)  
   - *Resposta:* Uma tela única para lançar todas as notas.  
   - *Anotação:* Sugestão direta de melhoria funcional.  

3. *Gostaria de importar notas automaticamente?* (Fechada)  
   - *Resposta:* Sim, ajudaria muito.  
   - *Anotação:* Requisito funcional identificado.  

4. *Quais funcionalidades seriam úteis?* (Aberta)  
   - *Resposta:* Salvamento automático e visualização geral da turma.  
   - *Anotação:* Necessidade de segurança e usabilidade.  

5. *Seria útil receber notificações sobre prazos?* (Fechada)  
   - *Resposta:* Sim, principalmente no fim do semestre.  
   - *Anotação:* Apoio à organização do trabalho.  

---

### 4. Validação

1. *Uma única tela para lançar notas ajudaria?* (Fechada)  
   - *Resposta:* Sim, reduziria muito o tempo gasto.  

2. *Um sistema mais simples melhoraria sua produtividade?* (Aberta)  
   - *Resposta:* Sim, o sistema atual é confuso e exige muitos cliques.  
   - *Anotação:* Problema forte de usabilidade.  

---

## 2. Requisitos Identificados

### 2.1 Requisitos Funcionais (RF)

- *RF01:* O sistema deve permitir lançar notas de toda a turma em uma única tela.  
- *RF02:* O sistema deve permitir importação de notas via planilhas.  
- *RF03:* O sistema deve salvar automaticamente os dados inseridos.  
- *RF04:* O sistema deve permitir visualização geral das notas da turma.  
- *RF05:* O sistema deve enviar notificações sobre prazos de lançamento de notas.  

---

### 2.2 Requisitos Não Funcionais (RNF)

- *RNF01:* O sistema deve apresentar interface simples e intuitiva.  
- *RNF02:* O sistema deve responder rapidamente durante o lançamento de notas.  
- *RNF03:* O sistema deve evitar perda de dados durante o uso.  
- *RNF04:* O sistema deve possuir alta disponibilidade durante períodos de avaliação.  

---

### 2.3 Regras de Negócio (RN)

- *RN01:* As notas devem ser lançadas por disciplina e turma.  
- *RN02:* Apenas professores responsáveis podem alterar notas.  
- *RN03:* O lançamento deve respeitar prazos acadêmicos definidos pela instituição.  

---

## 3. Reflexão sobre a Entrevista

A simulação da entrevista permitiu compreender melhor as dificuldades enfrentadas por um professor no uso do Sistema de Gestão Acadêmica. O formato semiestruturado foi positivo por permitir seguir um roteiro organizado e, ao mesmo tempo, explorar respostas detalhadas.

As perguntas abertas ajudaram a identificar problemas importantes, como lentidão do sistema e retrabalho. As perguntas de validação confirmaram possíveis soluções e melhorias.

Como melhoria, seria interessante aplicar mais técnicas de sondagem e registrar com maior detalhe as reações do entrevistado. De forma geral, a entrevista atingiu seu objetivo, permitindo identificar requisitos funcionais, não funcionais e regras de negócio relevantes.
