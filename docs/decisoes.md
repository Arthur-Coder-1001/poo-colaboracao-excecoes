# Decisões da prática A

Chamada de referência: o caso "sem calibração" de `make run`, que consulta a fonte real disponível, mas não calibrada.

- C++: `executarCiclo(fonte, true, false, abertas)` em `src/main.cpp:22`
- Python: `executar_ciclo(fonte, True, False, sessao)` em `src/main.py:19`

Saída observada nas duas linguagens:

```
Sem calibracao: sem leitura (calibracao) | sessoes: 0
Ciclo seguinte: leitura disponivel: 20 | sessoes: 0
```

## 1. Quem lança, quem propaga e quem recupera

Caminho da chamada: `executarCiclo → lerServico → adquirir` em C++ e `executar_ciclo → ler_servico → adquirir` em Python.

| Papel | C++ (`include/estacao.hpp`) | Python (`src/estacao.py`) |
|---|---|---|
| **Lança** | `adquirir`, linha 67: `if (!calibrada) throw FalhaCalibracao(...)` | `adquirir`, linha 77: `raise FalhaCalibracao(...)` |
| **Só propaga** | `lerServico` (linha 73) só repassa a chamada. Não tem `try`, então a exceção atravessa a função sem alteração. | `ler_servico` (linha 84), pelo mesmo motivo: não tem `try`/`except`. |
| **Recupera** | `executarCiclo`, `catch (const FalhaCalibracao&)` (linha 86), devolve `{false, 0, "calibracao"}`. | `executar_ciclo`, `except FalhaCalibracao:` (linha 90), devolve `(False, 0, "calibracao")`. |

`adquirir` é quem conhece a fonte e as condições de leitura, por isso é ela que detecta e lança a falha. `lerServico` é uma camada intermediária que não tem o que decidir. `executarCiclo` é a fronteira que responde ao operador e por isso converte a exceção num `ResultadoLeitura` (ou numa tupla, em Python).

O valor `0` devolvido não é uma medição. Quem diz que não houve leitura é `sucesso == false`, e o `motivo` diz por quê. Sem esses dois campos, uma leitura real de 0 % seria indistinguível de uma falha.

A verificação de disponibilidade continua antes da de calibração (linha 66 em C++ e linha 75 em Python). Com a fonte indisponível, o motivo é sempre `indisponivel`, esteja ela calibrada ou não.

## 2. Ordem das capturas e liberação da sessão

### Por que `FalhaCalibracao` vem antes de `FalhaLeitura`

`FalhaCalibracao` deriva de `FalhaLeitura`: toda falha de calibração *é uma* falha de leitura. Os blocos `catch`/`except` são testados de cima para baixo e o primeiro tipo compatível vence. Se `FalhaLeitura` viesse primeiro, ela também capturaria a `FalhaCalibracao`, e o ciclo responderia `indisponivel`, escondendo a causa real. O bloco específico nunca seria executado.

- **C++:** com as flags do `Makefile`, inverter a ordem nem compila. O g++ acusa `exception of type 'FalhaCalibracao' will be caught by earlier handler [-Werror=exceptions]`. Testei isso numa cópia fora do projeto.
- **Python:** não há aviso. A inversão faria o `except FalhaCalibracao` virar código morto, e o teste `EXTENSAO` falharia ao receber `indisponivel`.

A captura geral de `FalhaLeitura` continua no fim e cobre a indisponibilidade. Exceções fora dessa hierarquia, como o defeito inesperado da `FonteQuebrada` nos testes (`std::logic_error` em C++, `RuntimeError` em Python), não são capturadas por nenhum dos dois blocos e propagam para quem chamou o ciclo. Assim, um defeito não é disfarçado de "sensor indisponível".

### Quando a sessão é liberada

Nas duas linguagens, a sessão é liberada **dentro de `adquirir`, antes de a exceção chegar à captura** em `executarCiclo`.

- **C++ (RAII):** `Sessao sessao{abertas};` (linha 65) é um objeto local de `adquirir`. O construtor incrementa `abertas`. Quando o `throw` da linha 67 sai da função, o desempilhamento destrói os objetos locais, e `~Sessao()` decrementa `abertas` antes de o controle chegar ao `catch`. O mesmo destrutor roda no `return` normal e na propagação do defeito inesperado. `Sessao` tem a cópia e a atribuição deletadas para que só exista um dono responsável pela liberação.
- **Python (`try`/`finally`):** `adquirir` chama `sessao.abrir()` (linha 72) e envolve o resto num `try` cujo `finally` chama `sessao.fechar()` (linha 80). O `finally` roda quando a exceção deixa o `try`, antes de ela subir para `ler_servico` e `executar_ciclo`. Também roda no `return` e no defeito inesperado.

Quem abre a sessão é quem a fecha. A fronteira de captura não precisa saber que existe uma sessão, e nenhum caminho de saída a deixa aberta, nem mesmo um erro que ninguém captura. A evidência é o `sessoes: 0` em todas as linhas de `make run` e as verificações `abertas == 0` / `sessao.abertas == 0` após cada caso nos testes.

## 3. Um contrato, duas fontes

`adquirir`, `lerServico` e `executarCiclo` não conhecem as classes concretas. Recebem um `IFonteLeitura` e chamam só `valor()` (e, no `main`, `unidade()`).

- **C++:** `IFonteLeitura` é uma interface abstrata com `valor()` e `unidade()` virtuais puras e destrutor virtual. `FonteNivel` delega ao `SensorNivel` associado, guardado por referência e sem posse. `FonteConstante` devolve sempre `42.5`. As funções recebem `const IFonteLeitura&`, então a chamada `fonte.valor()` é resolvida em tempo de execução (ligação dinâmica) para a classe concreta.
- **Python:** `IFonteLeitura(ABC)` declara os mesmos métodos com `@abstractmethod`, e as duas fontes os implementam. A chamada `fonte.valor()` funciona para qualquer objeto que tenha esse método (*duck typing*). Os testes usam isso: `FonteQuebrada` nem herda de `IFonteLeitura`.

Exemplo observado em `make run`. O mesmo `executarCiclo` (ou `executar_ciclo`) é chamado com as duas fontes:

```
Fonte simulada: 42.5 % | sessoes: 0    <- executarCiclo(simulada, true, true, abertas)  main.cpp:12
Leitura: 20 | sessoes: 0               <- executarCiclo(fonte, true, true, abertas)     main.cpp:17
```

A fonte simulada responde `42.5 %` e a fonte real responde o `20` atualizado no sensor. As duas passam pelo mesmo tratamento de sessão e de exceções sem nenhuma mudança no ciclo.
