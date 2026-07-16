# Algoritmos de Ordenação e Busca

Este repositório apresenta alguns dos principais algoritmos de ordenação e busca estudados em programação.

## Bubble Sort (Ordenação por Bolha)

O Bubble Sort compara elementos vizinhos e troca suas posições quando estão na ordem errada. Esse processo é repetido até que todos os elementos estejam ordenados.

### Exemplo

Vetor inicial:

```text
[5, 3, 8, 1]
```

Resultado:

```text
[1, 3, 5, 8]
```

**Complexidade:** O(n²)

---

## Selection Sort (Ordenação por Seleção)

O Selection Sort procura o menor elemento da parte não ordenada do vetor e o coloca na posição correta.

### Exemplo

Vetor inicial:

```text
[5, 3, 8, 1]
```

Resultado:

```text
[1, 3, 5, 8]
```

**Complexidade:** O(n²)

---

## Insertion Sort (Ordenação por Inserção)

O Insertion Sort insere cada elemento na posição correta entre os elementos já ordenados, semelhante à forma como organizamos cartas em uma mão.

### Exemplo

Vetor inicial:

```text
[5, 3, 8, 1]
```

Resultado:

```text
[1, 3, 5, 8]
```

**Complexidade:** O(n²)

---

## Busca Linear

A Busca Linear percorre o vetor elemento por elemento até encontrar o valor desejado.

### Exemplo

Vetor:

```text
[10, 20, 30, 40, 50]
```

Buscando o valor **40**, o algoritmo verifica cada posição até encontrá-lo.

**Complexidade:** O(n)

---

## Busca Binária

A Busca Binária funciona apenas em vetores ordenados. Ela compara o valor procurado com o elemento central e elimina metade do vetor a cada comparação.

### Exemplo

Vetor:

```text
[10, 20, 30, 40, 50, 60, 70]
```

Buscando o valor **60**, o algoritmo encontra o elemento após poucas comparações.

**Complexidade:** O(log n)

---

# Comparação

| Algoritmo | Objetivo | Complexidade |
|-----------|----------|--------------|
| Bubble Sort | Ordenação | O(n²) |
| Selection Sort | Ordenação | O(n²) |
| Insertion Sort | Ordenação | O(n²) |
| Busca Linear | Busca | O(n) |
| Busca Binária | Busca | O(log n) |

## Conclusão

Os algoritmos de ordenação organizam os elementos de um vetor para facilitar sua manipulação. Já os algoritmos de busca permitem localizar elementos dentro de uma coleção de dados. A escolha do algoritmo depende do tamanho dos dados e da eficiência desejada.
