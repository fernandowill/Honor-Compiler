# Honor Compiler

Compilador para a linguagem **Honor**, desenvolvido como trabalho da disciplina de Compiladores. Ele lê programas `.honor` e os traduz para C, que depois é compilado com o `gcc`.

```
programa.honor  ──►  glf  ──►  programa.c  ──►  gcc  ──►  executável
```

## Arquitetura

| Etapa | Ferramenta | Arquivo |
|---|---|---|
| Análise léxica | Flex | `lexico.l` |
| Análise sintática (LALR(1)) | Bison | `sintatico.y` |
| Análise semântica | Ações C++ nas regras do Bison | `sintatico.y` |
| Geração de código | Código intermediário de três endereços emitido como C | `sintatico.y` |

Detalhes da implementação:

- **Tabela de símbolos com pilha de escopos.** Cada bloco `{ }` empilha uma tabela nova, e a busca vai do escopo mais interno para o mais externo, o que permite sombreamento de variáveis.
- **Verificação de tipos.** Variáveis não declaradas, redeclaração no mesmo escopo, tipos incompatíveis em atribuições e retornos, condições não booleanas e `break`/`continue` fora de laço são reportados como erro.
- **Código intermediário.** As expressões são quebradas em temporários (`t1`, `t2`...) e o controle de fluxo vira `if`/`goto` com labels (`L1`, `L2`...).

## Exemplo

Entrada (`.honor`):

```c
int fatorial(int n) {
    if (n <= 1) { return 1; }
    return n * fatorial(n - 1);
}
println("5! = ", fatorial(5));
```

Saída gerada (trecho):

```c
int fatorial(int t1) {
	int t2; int t3; int t4; int t5; int t6; int t7; int t8;

	t2 = 1;
	t3 = t1 <= t2;
	if(!t3) goto L1;
	t4 = 1;
	return t4;
	L1:
	t5 = 1;
	t6 = t1 - t5;
	t7 = fatorial(t6);
	t8 = t1 * t7;
	return t8;
}
```

Execução:

```
5! = 120
```

## Recursos da linguagem

**Tipos:** `int`, `float`, `double`, `char`, `bool`, `string` (dinâmica) e `void` para funções.

**Inferência de tipo**
```c
var x = 30;
var media = (7 + 8 + 9.0) / 3;
```

**Entrada e saída**
```c
print("Valor: ", x, "\n");
println("Com quebra de linha no final");
scan(a, b);
```
Valores `bool` são armazenados como `int` (1/0), mas impressos como `true`/`false`.

**Controle de fluxo:** `if`/`else`, `while`, `do`/`while`, `for` (os três campos são opcionais, então `for(;;)` é válido e a variável pode ser declarada no próprio `for`), `switch`/`case`/`default`, `break` e `continue`.

**Funções** com parâmetros tipados, retorno e recursão:
```c
string saudar(string nome) {
    return "Salve, " + nome + "!";
}
```

**Arrays e matrizes** (com preenchimento automático com zero) e `foreach`:
```c
int nums[5] = {10, 20, 30, 40, 50};
foreach (var x in nums) {
    soma += x;
}

int m[3][3] = {{1,0,0},{0,1,0},{0,0,1}};
```

**Operadores**
- Aritméticos: `+ - * / %`
- Potência (associativa à direita): `2 ** 3 ** 2`
- Raiz quadrada: `sqrt(144.0)`
- Relacionais e lógicos: `== != < > <= >= && || !`
- Compostos e unários: `+= -= *= /= %= ++ --`
- Concatenação de strings com `+`

## Como executar

**Requisitos:** `flex`, `bison`, `g++`, `gcc` e `make` (Linux ou WSL).

1. Escreva o programa em `teste.honor`
2. Rode:
   ```bash
   make
   ```
   Isso gera o compilador `glf`, traduz `teste.honor` para `teste.c` e compila o resultado.
3. Execute:
   ```bash
   ./teste
   ```

Para compilar outro arquivo diretamente:

```bash
./glf < exemplos/strings.honor > saida.c
gcc saida.c -lm -o saida
./saida
```

Para remover os arquivos gerados: `make clean`.

## Exemplos

A pasta [`exemplos/`](exemplos) tem programas que cobrem os recursos da linguagem:

| Arquivo | Conteúdo |
|---|---|
| `strings.honor` | Concatenação e strings dinâmicas |
| `zescopo_e_controle.honor` | Escopo, laços, `break`/`continue`, `switch` |
| `Foreach_e_arrays.honor` | Arrays, matrizes e `foreach` |
| `Funcoes_e_conversao.honor` | Funções, recursão e conversão de tipos |
| `Extras.honor` | Potência, `sqrt`, inferência de tipo e operadores compostos |
