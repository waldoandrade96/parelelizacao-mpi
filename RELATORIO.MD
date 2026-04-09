# Relatório da NOME DA ATIVIDADE

**Disciplina: Sistemas de Informaçaõ** 
**Aluno(s): waldo andrade silva**
**Turma: Sistemas de Informação Noturna**
**Professor: Rafael Marques**
**Data: 08/04/2026**

---

# 1. Descrição do Problema

"O foco deste trabalho é resolver o desafio de medir a similaridade entre textos, uma tarefa essencial no Processamento de Linguagem Natural (NLP). Para isso, utilizei o algoritmo de Jaccard para analisar o dataset de perguntas do Quora, buscando identificar quais delas são duplicadas através da comparação de tokens. Como esse tipo de comparação exige que cada pergunta seja verificada contra todas as outras, acabamos caindo em uma complexidade de $O(N^2)$, o que torna a execução muito lenta de forma sequencial. Para superar esse gargalo, apliquei a paralelização com MPI, distribuindo as tarefas pesadas do laço de repetição entre vários processos. O resultado é uma execução muito mais ágil, permitindo processar grandes volumes de dados em uma fração do tempo original."

# 2. Ambiente Experimental

| Item                        | Descrição                                   |
| --------------------------- | ---------                                   |
| Processador                 | Intel Core i7-12700                         |
| Número de núcleos           | 12 físicos / 20 lógicos                     |
| Memória RAM                 | 16 GB 3200Mhz                               |
| Sistema Operacional         | Windows 11                                  |
| Linguagem utilizada         | Python 3.13.2                               |
| Biblioteca de paralelização | MPI (mpi4py)                                |
| Compilador / Versão         | VS CODE                                     |

---

# 3. Metodologia de Testes

A cronometragem do desempenho foi feita com a função time.time(), isolando especificamente o intervalo entre o fim da preparação dos dados e a conclusão da consolidação dos resultados via comm.gather. Os experimentos foram conduzidos em ambiente local, variando a carga entre 1 (referência serial), 2, 4, 8 e 12 processos paralelos. Para garantir a estabilidade dos testes e evitar o transbordamento de memória (buffer overflow) durante a etapa de comunicação do MPI, o volume de dados foi fixado nas primeiras 5.000 amostras do dataset.

# 4. Resultados Experimentais

| Nº Threads/Processos | Tempo de Execução (s) |
| -------------------- | --------------------- |
| 1                    |           33.09       |
| 2                    |           24.19       |
| 4                    |           17.38       |
| 8                    |           12.68       |
| 12                   |           10.75       |

---

# 5. Cálculo de Speedup e Eficiência

## Fórmulas Utilizadas

### Speedup

```
Speedup(p) = T(1) / T(p)
```

Onde:

* **T(1)** = tempo da execução serial
* **T(p)** = tempo com p threads/processos

### Eficiência

```
Eficiência(p) = Speedup(p) / p
```

Onde:

* **p** = número de threads ou processos

---

# 6. Tabela de Resultados

Preencha a tabela abaixo utilizando os tempos medidos.

| Threads/Processos | Tempo (s) | Speedup | Eficiência |
| ----------------- | --------- | ------- | ---------- |
| 1                 |    33.09  | 1.0     | 1.0        |
| 2                 |    24.19  | 1.37    | 0.68       |
| 4                 |    17.38  | 1.90    | 0.48       |
| 8                 |    12.68  | 2.61    | 0.33       |
| 12                |    10.75  | 3.08  | 0.26       |

---

# 7. Gráfico de Tempo de Execução

![Gráfico Tempo Execução](graficos/tempo_execucao.png)

---

# 8. Gráfico de Speedup

![Gráfico Speedup](graficos/speedup.png)

---

# 9. Gráfico de Eficiência

![Gráfico Eficiência](graficos/eficiencia.png)

---

# 10. Análise dos Resultados

Embora o paralelismo tenha reduzido o tempo total de execução — baixando de 33.09 segundos (serial) para 10.75 segundos (12 processos) — o sistema claramente atingiu um ponto de saturação.

Percebe-se que o ganho marginal de tempo torna-se irrelevante à medida que adicionamos mais processos; a diferença entre 8 e 12 núcleos foi de menos de 2 segundos, enquanto a eficiência despencou. Isso prova que, para este cenário, o custo de coordenar os processos acaba superando o benefício de dividir o trabalho.

# 11. Conclusão
"O uso de 12 processos conseguiu derrubar o tempo de processamento em cerca de 67%, saindo de 33.09s para 10.75s. Contudo, a escalabilidade não foi perfeita, já que o esforço para gerenciar mais processos passou a não compensar o ganho de tempo final. O principal culpado é o volume de dados trafegado no MPI. Uma solução robusta para futuras versões seria descentralizar a ordenação: cada worker filtraria seu próprio 'Top 20' antes de enviar ao processo principal. Reduzindo esse tráfego de milhões de registros para apenas algumas dezenas, removeríamos o gargalo de rede e memória que limitou o desempenho atual."

