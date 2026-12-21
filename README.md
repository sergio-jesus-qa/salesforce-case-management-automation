# Salesforce Case Management Automation

## Visão geral

Projeto desenvolvido em Salesforce Service Cloud para demonstrar a configuração de regras de atribuição automática de Cases.

O objetivo é encaminhar automaticamente os casos de suporte técnico para a fila responsável, mantendo os restantes casos com o proprietário padrão.

## Funcionalidades implementadas

- Configuração de uma regra de atribuição de Cases.
- Criação de critérios com base no assunto do caso.
- Encaminhamento automático de casos relacionados com equipamentos para a fila **Suporte Técnico**.
- Manutenção do proprietário padrão quando os critérios da regra não são correspondidos.

## Regra de atribuição

Foi utilizada a regra de atribuição padrão denominada **Standard**, que já continha cinco critérios destinados ao encaminhamento de contas.

Para este projeto, foi adicionada uma sexta entrada específica para a atribuição automática de Cases relacionados com equipamentos.

Critérios da sexta entrada:

- Campo: Case Subject
- Operador: Contains
- Valor: Equipamento
- Atribuir a: Queue - Suporte Técnico

A regra foi mantida ativa e a nova entrada foi posicionada na ordem 6.

## Testes realizados

Foram criados casos de teste para validar o comportamento da regra:

| Caso | Assunto | Resultado |
|---|---|---|
| 00001028 | Equipamento apresenta falha mecânica | Atribuído à fila Suporte Técnico |
| 00001029 | Pedido de informação sobre serviço | Mantido com o proprietário padrão |

## Evidências

As capturas de ecrã da configuração e dos testes encontram-se na pasta [`evidencias`](evidencias/).

## Tecnologias e competências

- Salesforce Service Cloud
- Case Management
- Case Assignment Rules
- Queues
- Business Process Automation
- Functional Testing
- QA e validação de processos

## Objetivo de aprendizagem

Demonstrar conhecimentos práticos de administração Salesforce, configuração de processos de suporte e validação de automações.

## Documentação do projeto

- [Arquitetura do projeto](docs/arquitetura.md)
- [Documentação dos testes](docs/testes.md)
- [Evidências dos testes](evidencias/)
