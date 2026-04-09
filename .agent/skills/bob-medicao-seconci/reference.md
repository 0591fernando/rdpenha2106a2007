# Referência de Domínio — bob-medicao-seconci

## Dicionário de Campos

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `unidade` | string | Nome do estabelecimento de saúde (ex: "AMA JARDIM NORDESTE") |
| `meta` | number | Meta de atendimentos definida em contrato para o período |
| `ordens` | number | Número de ordens de serviço/atendimentos efetivamente realizados |
| `material` | number | Custo de materiais consumidos no período (R$) |
| `total` | number | Custo total do período, incluindo material e mão de obra (R$) |

## Tipos de Unidade

| Sigla | Nome Completo | Descrição |
|-------|--------------|-----------|
| AMA | Assistência Médica Ambulatorial | Atendimento médico ambulatorial básico |
| UBS | Unidade Básica de Saúde | Atenção primária à saúde |
| CAPS | Centro de Atenção Psicossocial | Saúde mental e reabilitação psicossocial |
| CER | Centro Especializado em Reabilitação | Reabilitação física e funcional |
| CEO | Centro de Especialidades Odontológicas | Odontologia especializada |
| CTA | Centro de Testagem e Aconselhamento | IST/HIV, testagem e aconselhamento |
| UAA | Unidade de Acolhimento Adulto | Acolhimento para dependência química adultos |
| Hospital Dia | Hospital Dia | Internação de curta permanência diurna |

## Fórmulas de Cálculo

```
% Atingimento de Meta     = (ordens / meta) × 100
Custo por Atendimento     = total / ordens          [quando ordens > 0]
Intensidade de Material   = (material / total) × 100
Taxa de Utilização Orçam. = (Σtotal / valor_contratual) × 100
Margem Orçamentária       = valor_contratual - Σtotal
% Margem                  = (1 - taxa_utilização/100) × 100
```

## Parâmetros do Contrato

| Parâmetro | Valor |
|-----------|-------|
| Valor contratual | R$ 81.525,68 |
| Ciclo de medição | Mensal |
| Território | Penha (São Paulo - SP) |
| Contratante | SAS (Secretaria de Assistência Social — PMSP) |
| Operador | SECONCI-SP |

## Glossário

| Termo | Definição |
|-------|-----------|
| **Medição** | Processo de apuração mensal dos serviços entregues para fins de faturamento |
| **Ordem de Serviço (OS)** | Registro individual de um atendimento executado |
| **Meta** | Volume contratado de atendimentos por unidade no período |
| **Atingimento** | Percentual de cumprimento da meta (realizado / meta) |
| **Custo Realizado** | Despesas efetivamente incorridas no período (material + serviço) |
| **Valor Contratual** | Teto financeiro contratado para o período |
| **Pareto** | Análise 80/20 — identifica as unidades que concentram 80% do custo |
| **Unidades Zeradas** | Estabelecimentos sem nenhum atendimento registrado no período |

## Fonte dos Dados

O arquivo `Dashboard Territorio Penha.html` contém o array `originalData` com todos os registros do período. Para extrair os dados brutos, use:

```bash
grep -A 5 "originalData" "Dashboard Territorio Penha.html" | head -200
```

Ou leia as linhas relevantes com o Read tool buscando o bloco `const originalData = [`.

## Unidades do Territorio Penha

Lista das 37 unidades rastreadas (exemplos principais por volume):

| Unidade | Tipo | Observação |
|---------|------|------------|
| AMA JARDIM NORDESTE | AMA | Maior volume: 648 ordens |
| AMA ARTHUR ALVIM | AMA | Alto volume |
| AMA VILA NOVA CURUÇA | AMA | Alto volume |
| UBS PENHA | UBS | — |
| CAPS PENHA | CAPS | — |
| CER ARTHUR ALVIM | CER | Unidade zerada (ref.) |
| CEO PENHA | CEO | — |
| HOSPITAL DIA PENHA | Hospital Dia | — |

> Para a lista completa, leia o arquivo HTML e extraia o campo `unidade` de `originalData`.
