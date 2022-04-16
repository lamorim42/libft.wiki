<h1 id="isalpha">ft_isalpha</h1>

```c
int	ft_isalpha(int c);
```

- Resumo: Verifica se o `int c` passado é um caractere alfabético de acordo com a tabela ascii.

- Parâmetros: `int c` | caractere a ser verificado.

- Retorno: `int` | 1 (true) se `c` for alfabético ou 0 (false) se não for

## Código da função

```c
int	ft_isalpha(int c)
{
	if ((c >= 'A' && c <= 'Z') || (c >= 'a' && c <= 'z'))
		return (1);
	return (0);
}
```

<h1 id="isdigit">ft_isdigit</h1>

<h1 id="isalnum">ft_isalnum</h1>

<h1 id="isascii">ft_isascii</h1>

<h1 id="isprint">ft_isprint</h1>

<h1 id="toupper">ft_toupper</h1>

<h1 id="tolower">ft_tolower</h1>