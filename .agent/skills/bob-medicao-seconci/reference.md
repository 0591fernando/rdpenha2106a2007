# Referência de Dados — Medição SAS-Seconci Território Penha

## Informações do Contrato

| Campo | Valor |
|---|---|
| Cliente | SAS-Seconci |
| Território | Penha (São Paulo) |
| Valor Contratado | R$ 81.525,68 |
| Total Realizado | R$ 52.453,62 |
| Utilização Orçamentária | 64,3% |

## Schema dos Dados

```javascript
{
  unidade: string,    // Nome da unidade de saúde
  meta: number,       // Meta de atendimentos contratada
  ordens: number,     // Ordens de serviço realizadas
  material: number,   // Custo de material (R$)
  total: number       // Custo total (R$)
}
```

## Tipos de Unidades

| Sigla | Descrição |
|---|---|
| UBS | Unidade Básica de Saúde |
| AMA | Assistência Médica Ambulatorial |
| AMA/UBS | Unidade mista AMA e UBS |
| CAPS | Centro de Atenção Psicossocial |
| CER | Centro Especializado em Reabilitação |
| CEO | Centro de Especialidades Odontológicas |
| CTA | Centro de Testagem e Aconselhamento |
| UAA | Unidade de Atenção ao Alcoolismo |
| Hospital Dia | Internação de curta duração |
| Residência Terapêutica | Moradia assistida |

## Fórmulas de Cálculo

```
% Atingimento de Meta     = (ordens / meta) × 100
Custo por Atendimento     = total / ordens          [quando ordens > 0, senão N/A]
Intensidade de Material   = (material / total) × 100
Taxa de Utilização Orçam. = (Σtotal / valor_contratual) × 100
Margem Orçamentária       = valor_contratual - Σtotal
```

## Dataset Completo

> Nota: Algumas unidades aparecem com o mesmo nome no dataset original. Ao agregar, some `ordens`, `material` e `total` de entradas com o mesmo nome, mantendo o `meta` da primeira ocorrência.

| Unidade | Meta | Ordens | Material (R$) | Total (R$) |
|---|---:|---:|---:|---:|
| HOSPITAL DIA PENHA | 90 | 68 | 1.753,04 | 2.105,58 |
| CAPS ALCOOL E DROGAS II PENHA | 22 | 22 | 567,16 | 681,22 |
| AMA JARDIM NORDESTE | 90 | 648 | 16.705,44 | 20.064,90 |
| UBS VILA ARICANDUVA | 44 | 12 | 309,36 | 371,57 |
| CAPS INFANTOJUVENIL III PENHA | 22 | 37 | 953,86 | 1.145,68 |
| UBS CIDADE PATRIARCA | 44 | 37 | 953,86 | 1.145,68 |
| CAPS ADULTO III VILA MATILDE | 22 | 22 | 567,16 | 681,22 |
| AMA/UBS CHACARA CRUZEIRO DO SUL | 44 | 22 | 567,16 | 681,22 |
| UBS VILA GRANADA DR. ALFREDO FERREIRA | 44 | 34 | 876,62 | 1.052,79 |
| UBS VILA ESPERANÇA DR. EMÍLIO SANTIAGO DE OLIVEIRA | 44 | 13 | 335,14 | 402,54 |
| AMA VILA SILVIA | 88 | 88 | 2.268,64 | 2.724,86 |
| AMA MAURICE PATE | 88 | 75 | 1.933,50 | 2.322,33 |
| UBS VILA ESPERANÇA DR. CÁSSIO BITTENCOURT | 44 | 72 | 1.856,16 | 2.229,43 |
| UBS VILA GUILHERMINA DR. AMÉRICO RASPA NETO | 44 | 48 | 1.237,44 | 1.486,29 |
| UBS CANGAIBA DR. CARLOS GENTILE DE MELLO | 44 | 14 | 360,92 | 433,50 |
| UBS ENGENHEIRO TRINDADE | 44 | 31 | 799,18 | 959,90 |
| UBS ANTÔNIO ESTEVÃO DE CARVALHO | 44 | 31 | 799,18 | 959,90 |
| UBS PARQUE ARTHUR ALVIM | 44 | 23 | 592,94 | 712,18 |
| UBS PADRE JOSÉ DE ANCHIETA | 44 | 35 | 902,30 | 1.083,75 |
| CER III PENHA | 22 | 14 | 360,92 | 433,50 |
| UBS JARDIM SÃO NICOLAU | 44 | 23 | 592,94 | 712,18 |
| AMA ENGENHEIRO GOULART DR. JOSÉ PIRES | 44 | 81 | 2.088,18 | 2.508,11 |
| CAPS ALCOOL E DROGAS II CANGAIBA | 22 | 16 | 412,48 | 495,43 |
| UBS JARDIM MARINGA | 44 | 40 | 1.031,20 | 1.238,57 |
| AMA PADRE MANOEL DA NÓBREGA | 88 | 15 | 386,70 | 464,47 |
| CTA PENHA | 44 | 10 | 257,80 | 309,64 |
| UAA PENHA | 22 | 13 | 335,14 | 402,54 |
| CER ARTHUR ALVIM* | 44 | 0 | 0,00 | 0,00 |
| UBS JARDIM SÃO FRANCISCO | 44 | 28 | 721,84 | 867,00 |
| UBS ENGENHEIRO GOULART DR. JOSE PIRES | 44 | 22 | 567,16 | 681,22 |
| UBS VILA MATILDE | 44 | 36 | 928,08 | 1.114,61 |
| UBS DR. ANTÔNIO PIRES F. VILLALOBO | 44 | 39 | 1.005,42 | 1.207,61 |
| RESIDÊNCIA TERAPÊUTICA MISTA PENHA | 22 | 14 | 360,92 | 433,50 |
| CEO II PENHA | 44 | 11 | 283,58 | 340,61 |
| UBS VILA SILVIA | 44 | 0 | 0,00 | 0,00 |

## Unidades sem Produção (ordens = 0)

- **CER ARTHUR ALVIM*** — caso especial, marcado com asterisco no dashboard (verificar status)
- **UBS VILA SILVIA** — sem atendimentos no período

## Destaques Pré-calculados

### Top 5 por Custo Total
1. AMA JARDIM NORDESTE — R$ 20.064,90
2. AMA VILA SILVIA — R$ 2.724,86
3. AMA ENGENHEIRO GOULART DR. JOSÉ PIRES — R$ 2.508,11
4. AMA MAURICE PATE — R$ 2.322,33
5. UBS VILA ESPERANÇA DR. CÁSSIO BITTENCOURT — R$ 2.229,43

### Top 5 por Atendimentos
1. AMA JARDIM NORDESTE — 648 ordens (720% da meta)
2. AMA VILA SILVIA — 88 ordens (100% da meta)
3. AMA ENGENHEIRO GOULART DR. JOSÉ PIRES — 81 ordens (184% da meta)
4. AMA MAURICE PATE — 75 ordens (85% da meta)
5. UBS VILA ESPERANÇA DR. CÁSSIO BITTENCOURT — 72 ordens (164% da meta)

### Unidades Acima da Meta (≥100%)
- AMA JARDIM NORDESTE: 720% (648/90)
- AMA VILA SILVIA: 100% (88/88)
- CAPS ALCOOL E DROGAS II PENHA: 100% (22/22)
- CAPS ADULTO III VILA MATILDE: 100% (22/22)
- CAPS INFANTOJUVENIL III PENHA: 168% (37/22)
- UBS VILA ESPERANÇA DR. CÁSSIO BITTENCOURT: 164% (72/44)
- UBS VILA GUILHERMINA DR. AMÉRICO RASPA NETO: 109% (48/44)
- AMA ENGENHEIRO GOULART DR. JOSÉ PIRES: 184% (81/44)

## Notas de Qualidade dos Dados

- **Entradas duplicadas**: UBS CANGAIBA DR. CARLOS GENTILE DE MELLO e UBS PADRE MANOEL DA NÓBREGA aparecem com variações de nome. Agregar entradas com mesmo nome base.
- **Nome truncado no HTML**: "UBS VILA ESPERANÇA DR. EMÍLIO SANTIAGO DE" deve ser tratado como "UBS VILA ESPERANÇA DR. EMÍLIO SANTIAGO DE OLIVEIRA" nos relatórios.
- **CER ARTHUR ALVIM***: O asterisco no dashboard indica status especial — confirmar com o usuário antes de classificar como inativa.
- **Fonte primária**: em caso de divergência entre este arquivo e o `Dashboard Territorio Penha.html`, o dashboard HTML prevalece.
