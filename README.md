# Checklist das clínicas · Adequação de infraestrutura

Página de acompanhamento do projeto de adequação de infraestrutura de rede das clínicas de diálise, mantida pela **Taking**.

**Endereço:** https://takingchecklist.github.io

A página mostra, quase em tempo real, quanto do projeto já foi executado em cada clínica e em cada onda, o que estava previsto para a data de hoje e quais tarefas foram feitas ou estão agendadas.

---

## Tipos de atividade

Cada clínica tem três grupos de atividades. A página chama de **natureza** o grupo a que a atividade pertence:

| Natureza | O que é |
|---|---|
| **Campo** | O trabalho feito dentro da clínica: cabeamento, rack, elétrica, eletrodutos, tomadas, patch cords, termo de aceite. |
| **Interno** | Etapas de bastidor da Taking: validação do termo, compra e pagamento de materiais, prazo de entrega, grupo de WhatsApp, atualização do cronograma, comunicação ao cliente. |
| **Evidência** | Registro das entregas (fotos e documentos) e as visitas de organização. |

Todos os números do topo, das ondas e das clínicas contam **os três grupos juntos**.

---

## Como a página está organizada

### 1. Indicadores do topo

| Indicador | O que mostra |
|---|---|
| **Evolução do projeto** | Três setas, uma para cada terço do projeto. A parte **verde** é o que já foi executado (**Real**) e a parte **escura** é o que o cronograma previa até hoje (**Previsto**). No fim das setas aparece o total `executadas/total`. Embaixo, os dois percentuais e a quantidade de atividades: *N atividades previstas até hoje* e *N atividades executadas*. |
| **Clínicas concluídas** | Quantas clínicas já tiveram todas as atividades concluídas, sobre o total de clínicas. |
| **Próximas tarefas agendadas** | Quantas tarefas ainda pendentes estão previstas para a **próxima data** do cronograma (Campo, Interno e Evidência). Ao clicar, abre a lista com *Clínica*, *Atividade* e *Tipo de atividade*. |
| **Últimas tarefas executadas** | A data mais recente com tarefas executadas e quantas foram feitas nesse dia. Ao clicar, abre a lista, também com a natureza de cada atividade. Datas futuras não entram. |

### 2. Evolução por onda

As clínicas são organizadas em **ondas** (1ª, 2ª e 3ª). Cada cartão mostra:

- o percentual concluído da onda e a barra (verde = realizado, escuro com traço = esperado pelo cronograma);
- quantas clínicas e quantas atividades a onda tem;
- as datas da onda: **início das atividades de campo** e **fim**.

As datas pertencem à **onda**: todas as clínicas de uma onda têm o mesmo início e o mesmo fim. O **fim da onda** nunca é anterior à última atividade prevista no cronograma de qualquer clínica dela. Se uma clínica muda de onda, ela passa a ter as datas da nova onda.

Clicar em uma onda filtra a lista de clínicas logo abaixo; clicar de novo mostra todas.

### 3. Evolução por clínica

Lista de todas as clínicas, ordenada por onda e, dentro de cada onda, em ordem alfabética. Cada linha mostra o nome com a **UF** ao lado, a barra de evolução, o percentual e quantas atividades foram concluídas. Clicar em uma clínica abre a tela dela.

Sinais de pendência (só na tela, não saem no PDF; há uma legenda no fim da lista):

| Sinal | Significado |
|---|---|
| **Borda laranja fina** | Existe atividade prevista **para hoje** que ainda não foi feita. |
| **Barra vermelha** | Existe atividade prevista para **antes de hoje** que ainda não foi feita (atrasada). A clínica fica também com a borda laranja. |

Atividades "N/A" nunca geram pendência.

### 4. Tela de cada clínica

- Cidade, número de cadeiras, onda, escopo, **início das atividades de campo** e fim.
- Percentual de evolução, com a barra de realizado e esperado.
- **Última atividade executada** e **próxima atividade pendente**.
- Lista de atividades em abas: **Campo**, **Interno** e **Evidências**. Cada atividade mostra a **data prevista** e a **data de execução** (centralizada sob o cabeçalho) ou "pendente"; "N/A" quando não se aplica à clínica.
- **Atividades em partes:** *Instalação dos eletrodutos* e *Distribuição dos cabos* (e as evidências delas) podem ter até 3 partes por clínica, e *Instalação das tomadas de rede* tem sempre 3. Cada uma aparece numa **linha só**, com o contador `x/N` de partes executadas. A data prevista é a da **próxima parte pendente** (todas feitas: a última prevista) e a data de execução é a mais recente. Partes que a clínica não tem não aparecem. A numeração das atividades é sequencial, e uma atividade com partes conta como uma linha.

### 5. Busca e exportação

- **Buscar clínica:** digite o nome no topo para ir direto para a tela da clínica.
- **Exportar PDF:** baixa um PDF da tela em que você está. Na visão geral sai **só o quadro "Evolução do projeto"**, sem as listas e sem os pop-ups. Na tela de uma clínica sai o checklist dela.

---

## Como ler os números

- **Atividade concluída:** atividade com data de execução registrada **até hoje**. Uma data futura lançada ainda não conta. Atividades "N/A" não se aplicam à clínica e saem da conta.
- **Percentual de evolução** = atividades concluídas ÷ atividades que se aplicam, somando Campo, Interno, Evidência e as visitas de organização.
- **Previsto / esperado:** atividades cuja data prevista no cronograma é **hoje ou anterior**, divididas pelas atividades que se aplicam. Ele sobe no dia da data prevista, e nunca antes.
- **Real acima do previsto** indica que a clínica ou a onda está adiantada; **abaixo**, atrasada em relação ao cronograma.
- **Clínica concluída:** todas as atividades que se aplicam a ela têm data de execução.

## Atualização dos dados

Os dados vêm da planilha de acompanhamento do projeto, atualizada pela equipe da Taking. A página busca os dados novos automaticamente a cada poucos segundos, e as mudanças na planilha costumam aparecer em alguns minutos. Se algo parecer desatualizado, recarregue a página (Ctrl+F5).

## Observações

- Endereços das clínicas não são publicados nesta página.
- Em caso de dúvida sobre algum número, fale com a equipe de projeto da Taking.

© Grupo Taking
