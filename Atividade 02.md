# Respostas da Atividade 02

**1. Lista com números ímpares:**
```python
def filtrar_impares(lista):
    lista_nova = []
    for n in lista:
        if n % 2 != 0:
            lista_nova.append(n)
    return lista_nova
```

**2. Lista com números primos:**
```python
def eh_primo(n):
    if n < 2:
        return False
    for i in range(2, n):
        if n % i == 0:
            return False
    return True

def filtrar_primos(lista):
    primos = []
    for n in lista:
        if eh_primo(n):
            primos.append(n)
    return primos
```

**3. Elementos em apenas uma das listas:**
```python
def so_em_uma(lista1, lista2):
    resultado = []
    for x in lista1:
        if x not in lista2:
            resultado.append(x)
    for x in lista2:
        if x not in lista1:
            resultado.append(x)
    return resultado
```

**4. Segundo maior valor:**
```python
def segundo_maior(lista):
    lista.sort()
    return lista[-2]
```

**5. Ordenar lista de tuplas por nome:**
```python
def ordenar_por_nome(lista):
    lista.sort()
    return lista
```

**6. Como tratar outliers?**
Eu vejo quais números são muito diferentes do resto da lista. Para tratar, eu apago a linha que tem esse número ou troco ele pela média dos outros valores.

**7. Como juntar DataFrames?**
Usa o comando `pd.concat()`. Se quiser colocar um embaixo do outro usa `axis=0`, e se for um do lado do outro usa `axis=1`.

**8. Ler CSV e mostrar o começo:**
```python
import pandas as pd
df = pd.read_csv('arquivo.csv')
print(df.head())
```

**9. Selecionar coluna e filtrar:**
```python
# Selecionar coluna
coluna = df['nome']

# Filtrar
filtrado = df[df['idade'] > 20]
```

**10. Lidar com valores vazios (NaN):**
Dá para usar o `df.dropna()` para excluir as linhas vazias ou o `df.fillna(0)` para colocar zero onde não tem nada.
