
# Arquitetura do Projeto

## 1. Objetivo

Este projeto demonstra a configuração de uma regra de atribuição automática de Cases no Salesforce Service Cloud.

O objetivo é encaminhar automaticamente os pedidos relacionados com equipamentos para a fila responsável pelo suporte técnico.

## 2. Componentes utilizados

- **Objeto:** Case
- **Funcionalidade:** Case Assignment Rules
- **Regra de atribuição:** Standard
- **Fila de destino:** Suporte Técnico
- **Critério de identificação:** assunto do Case

## 3. Lógica de funcionamento

A regra de atribuição Standard contém seis entradas.

Foi adicionada uma sexta entrada específica para identificar Cases cujo assunto contém a palavra "Equipamento".

Quando um Case corresponde a esse critério, o Salesforce atribui automaticamente o registo à fila **Suporte Técnico**.

## 4. Fluxo de decisão

1. Um utilizador cria um Case.
2. O Salesforce verifica as entradas da regra de atribuição ativa.
3. Se o assunto contiver "Equipamento", o Case é encaminhado para a fila Suporte Técnico.
4. Se nenhuma condição corresponder, mantém-se o proprietário padrão definido no processo de criação.

## 5. Resultado esperado

A configuração permite:

- Automatizar o encaminhamento de pedidos técnicos.
- Reduzir a necessidade de atribuição manual.
- Organizar os pedidos por equipa responsável.
- Manter os restantes Cases com o proprietário padrão.

## 6. Tecnologias e funcionalidades

- Salesforce Service Cloud
- Case Management
- Case Assignment Rules
- Queues
- Configuração e administração de CRM
