# Gerador de Quadrados Latinos

## Resumo

Este projeto consiste em um script Python desenvolvido para gerar **Quadrados Latinos** de dimensão $N \times N$. Um Quadrado Latino é uma matriz onde cada símbolo ocorre exatamente uma vez em cada linha e exatamente uma vez em cada coluna.

O algoritmo implementado utiliza **permutações aleatórias** combinadas com uma validação rigorosa linha a linha. Isso garante que as propriedades matemáticas do quadrado sejam mantidas sem a necessidade de bibliotecas complexas de terceiros.

## Dependências e Requisitos

  * **Linguagem:** Python 3.x
  * **Bibliotecas:** \* `random`: Utilizada para embaralhar as possibilidades e garantir resultados variados.
      * `itertools`: Utilizada para a manipulação eficiente de iterações e permutações.

> Ambas as bibliotecas são nativas do Python (**Standard Library**), portanto, não é necessário instalar pacotes externos via `pip`.

## Instalação e Execução

Para rodar o projeto localmente, siga os passos abaixo:

1.  **Prepare o arquivo:**
    Copie o código fonte e salve-o em um arquivo chamado `quadrado_latino.py`.

2.  **Abra o Terminal:**
    Acesse o seu terminal, prompt de comando ou PowerShell.

3.  **Navegue até o diretório:**
    Utilize o comando `cd` para entrar na pasta onde o arquivo foi salvo.

4.  **Execute o script:**

    ```bash
    python quadrado_latino.py
    ```

## Exemplo de Uso

Ao iniciar o script, o programa entrará em modo interativo. Veja um exemplo de interação no console:

```text
Qual o tamanho do seu quadro? 3

Matriz Gerada:
[1, 2, 3]
[3, 1, 2]
[2, 3, 1]

Total de combinações calculadas: 12
```

## Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar, modificar e distribuir.

-----

**Dica:** Para deixar seu repositório ainda mais completo, considere adicionar um arquivo chamado `LICENSE` e subir alguns prints ou exemplos de saídas complexas na pasta de imagens\!
