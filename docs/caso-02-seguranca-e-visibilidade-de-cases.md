# Caso 02 — Controlo de acesso e visibilidade de Cases

**Projeto:** TechFix Portugal  
**Tipo:** Projeto prático simulado — Salesforce Administrator  
**Data:** 01/01/2027  
**Prioridade:** Alta  
**Estado:** Implementação realizada e testes iniciais concluídos

## 1. Contexto do problema

O Diretor de Operações identificou que os utilizadores da equipa de suporte conseguiam visualizar Cases de diferentes responsáveis, incluindo registos que não eram necessários para as suas atividades.

O pedido foi analisar a segurança dos registos e restringir a visibilidade, garantindo que os técnicos continuassem a aceder aos Cases necessários para executar o seu trabalho.

## 2. Objetivo

Configurar o acesso aos Cases de forma a:

- Restringir a visibilidade geral dos registos.
- Permitir que a equipa de suporte aceda aos Cases atribuídos à respetiva Queue.
- Evitar conceder acesso desnecessário a utilizadores de outros departamentos.
- Validar as alterações através de testes com diferentes utilizadores.

## 3. Investigação realizada

### 3.1 Organization-Wide Defaults (OWD)

Na configuração Setup → Sharing Settings, foi identificado:

| Campo | Configuração inicial |
|---|---|
| Object | Case |
| Default Internal Access | Public Read/Write/Transfer |
| Default External Access | Private |

A configuração interna permitia um acesso demasiado amplo aos Cases.

### 3.2 Case Sharing Rules

Foi verificado que não existiam regras de partilha específicas para o objeto Case.

### 3.3 Role Hierarchy

Foi analisada a hierarquia de funções da organização.

Foram identificadas funções de gestão e suporte, incluindo:
- CEO
- SVP, Customer Service & Support
- Customer Support, International
- Customer Support, North America
- Installation & Repair Services

Os utilizadores Ana Martins e Pedro Costa não tinham uma Role atribuída.

### 3.4 Queue Suporte Técnico

A Queue Suporte Técnico estava configurada para o objeto Case.

Inicialmente, tinha apenas Sergio de Jesus como membro.

Foi identificada a necessidade de adicionar Ana Martins para garantir que continuasse a ter acesso aos Cases atribuídos à Queue após a restrição do acesso geral.

## 4. Implementação

### 4.1 Atualização da Queue

Foi adicionada Ana Martins à Queue Suporte Técnico.

**Membros após a alteração:**
- Sergio de Jesus
- Ana Martins

Pedro Costa não foi adicionado.

### 4.2 Atualização do OWD

O Default Internal Access do objeto Case foi alterado:

| Campo | Antes | Depois |
|---|---|---|
| Default Internal Access | Public Read/Write/Transfer | Private |
| Default External Access | Private | Private |

O Salesforce iniciou o recálculo das regras de partilha. A operação Organization-Wide Default Update — Case foi concluída com estado Completed e 100%.

## 5. Testes realizados

### Teste 1 — Ana Martins (Support Profile)

**Procedimento:**
1. Iniciar sessão como Ana Martins.
2. Abrir o separador Cases.
3. Consultar a lista All Open Cases.

**Resultado observado:**

Foram apresentados apenas dois Cases:

| Case Number | Priority | Owner |
|---|---|---|
| 00001027 | High | Suporte Técnico |
| 00001028 | Medium | Suporte Técnico |

Antes da alteração, Ana visualizava sete Cases. Após a alteração, a lista apresentou dois Cases atribuídos à Queue Suporte Técnico.

**Resultado:** comportamento esperado na lista testada.

### Teste 2 — Pedro Costa (Sales Profile)

**Procedimento:**
1. Iniciar sessão como Pedro Costa.
2. Verificar a navegação disponível.

**Resultado observado:**

O separador Cases não aparece na navegação do utilizador.

**Resultado:** acesso ao objeto Case não disponível através da interface testada.

**Nota técnica:** este resultado confirma a restrição ao nível das permissões do objeto no Sales Profile. Não constitui, isoladamente, um teste de segurança ao nível dos registos (record-level security).

## 6. Resultado da implementação

Foram realizadas as seguintes alterações:

- OWD de Case alterado para Private.
- Ana Martins adicionada à Queue Suporte Técnico.
- Sergio de Jesus mantido como membro.
- Pedro Costa mantido fora da Queue.
- Recálculo das regras de partilha concluído.
- Teste de visibilidade da Ana realizado.
- Teste de acesso ao objeto Case do Pedro realizado.

A Ana continuou a visualizar os dois Cases atribuídos à Queue. A visibilidade geral foi restringida na lista testada.

## 7. Pontos a validar futuramente

Para completar a validação de segurança, ainda será necessário:

- Testar o acesso direto da Ana a um Case pertencente a outro utilizador.
- Confirmar o comportamento de utilizadores com diferentes Roles.
- Validar a visibilidade através de outras listas e acessos diretos.
- Rever eventuais Permission Sets que possam conceder permissões adicionais.

## 8. Competências Salesforce demonstradas

- Organization-Wide Defaults (OWD)
- Record-Level Security
- Role Hierarchy
- Case Sharing Rules
- Queue Management
- User Access Management
- Testes de permissões e visibilidade
- Análise e resolução de problemas de segurança

## 9. Conclusão

Este projeto prático demonstrou como investigar e ajustar a segurança de registos no Salesforce.

A alteração do OWD para Private permitiu restringir o acesso geral aos Cases. A atualização da Queue garantiu que Ana Martins continuasse a visualizar os Cases atribuídos à equipa de suporte.

Os testes iniciais apresentaram os resultados esperados, ficando identificadas validações adicionais para completar a análise de segurança.

---

**Nota:** Este trabalho foi desenvolvido num ambiente Salesforce Developer Edition, como projeto prático simulado da TechFix Portugal. Não representa experiência profissional numa empresa real.
