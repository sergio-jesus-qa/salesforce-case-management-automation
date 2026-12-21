# Testes - Salesforce Case Management Automation

## Objetivo

Validar o funcionamento da regra de atribuição de Cases no Salesforce Service Cloud, verificando se os casos relacionados com equipamentos são encaminhados automaticamente para a fila Suporte Técnico.

## Configuração testada

- Regra de atribuição: Standard
- Estado da regra: Ativa
- Entrada utilizada: Ordem 6
- Campo: Case Subject
- Operador: Contains
- Valor: Equipamento
- Destino: Queue - Suporte Técnico

## Cenários de teste

### Teste 1 - Encaminhamento automático

**Dados de entrada:**
- Número do Case: 00001028
- Assunto: Equipamento apresenta falha mecânica

**Resultado esperado:**

O Case deve ser atribuído à fila Suporte Técnico, pois o assunto contém a palavra "Equipamento".

**Resultado obtido:**

O Case foi atribuído corretamente à fila Suporte Técnico.

**Estado:** Aprovado.

### Teste 2 - Manutenção do proprietário padrão

**Dados de entrada:**
- Número do Case: 00001029
- Assunto: Pedido de informação sobre serviço

**Resultado esperado:**

O Case deve permanecer com o proprietário padrão, uma vez que não corresponde ao critério da sexta entrada.

**Resultado obtido:**

O Case permaneceu atribuído ao proprietário padrão, Sergio de Jesus.

**Estado:** Aprovado.

## Conclusão

Os dois cenários foram executados com sucesso.

A regra de atribuição demonstrou o comportamento esperado nos casos testados, encaminhando os pedidos relacionados com equipamentos para a fila Suporte Técnico e mantendo os restantes casos com o proprietário padrão.

## Evidências

As capturas de ecrã dos testes e da configuração encontram-se na pasta `evidencias/` deste repositório.
