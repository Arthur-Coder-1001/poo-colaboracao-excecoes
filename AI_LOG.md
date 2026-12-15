# Uso de IA

Ferramenta: Claude Code (modelo Claude Opus 5.5), em 15/12/2026, dentro deste repositório.

Os commits foram feitos por mim. A IA não executou `git commit`, `git push` nem abriu a PR.

## Pedidos feitos

1. Seguir o guia da seção 7 (https://rafaelrezo.github.io/curso-poo/fundamentos_poo_cpp_python/11_excecoes/#7-pratica-integrada-a-adquirir-e-recuperar-uma-leitura) etapa por etapa, a partir da 7.2, alterando os pontos marcados nos TODO.
2. Etapa 7.2: lançar `FalhaCalibracao` em `adquirir` (C++ e Python).
3. Etapa 7.3: capturar `FalhaCalibracao` antes de `FalhaLeitura` em `executarCiclo` / `executar_ciclo`.
4. Etapa 7.4: redigir as respostas de `docs/decisoes.md` e este registro.

## O que foi aceito

| Sugestão da IA | Decisão | Justificativa técnica |
|---|---|---|
| Em `adquirir`, `if (!calibrada) throw FalhaCalibracao(...)` / `raise FalhaCalibracao(...)` **depois** da verificação de `disponivel` | Aceita (commit `ae73056`) | Indisponibilidade tem prioridade: os testes exigem que `adquirir(real, false, false, ...)` lance `FalhaLeitura`, não `FalhaCalibracao`. A sessão continua sendo liberada por RAII / `finally`, sem tocar em `Sessao`. |
| Em `executarCiclo` / `executar_ciclo`, novo `catch`/`except FalhaCalibracao` **antes** do de `FalhaLeitura`, devolvendo `false, 0, "calibracao"` | Aceita | Como `FalhaCalibracao` deriva de `FalhaLeitura`, só a captura específica vindo primeiro consegue distinguir a causa. `make test ETAPA=A` passou a mostrar `OK` em C++ e Python. |
| Texto de `docs/decisoes.md` | Aceito após revisão | Conferi as referências de linha e as saídas citadas com `make run`. |

## O que foi rejeitado ou evitado

- **Verificar a calibração antes da disponibilidade:** rejeitado. Uma fonte indisponível e não calibrada passaria a responder `calibracao`, contrariando o contrato e o teste `GUIADO: indisponibilidade tem prioridade sobre calibracao`.
- **Manter só a captura de `FalhaLeitura` e descobrir o tipo dentro dela (por exemplo, com `dynamic_cast` ou `isinstance`):** evitado. A captura específica pela hierarquia de exceções é mais direta, e é o que o guia pede.
- **Capturar `std::exception` / `Exception` no ciclo:** rejeitado. Transformaria um defeito inesperado (a `FonteQuebrada` dos testes) em "sem leitura", escondendo um erro de programação. Ele deve propagar depois de a sessão ser liberada.
- **Alterar `Sessao`, o `finally`, `lerServico` / `ler_servico` ou os testes:** não foi feito. O enunciado proíbe, e não era necessário.

## Verificação feita

- `make test ETAPA=A`: `OK pratica integrada A (C++)` e `OK pratica integrada A (Python)`.
- `make run`: `Sem calibracao: sem leitura (calibracao) | sessoes: 0` e `Ciclo seguinte: leitura disponivel: 20 | sessoes: 0`.
- A afirmação de que inverter os `catch` em C++ não compila foi testada numa cópia fora do repositório. O g++ dá erro `-Werror=exceptions`.
