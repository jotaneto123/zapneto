# Bolão do João Delícia

`index.html`: página do bolão da Mega da Virada. Cada participante coloca o nome, faz no mínimo 3 jogos de 6 números e envia a mensagem pronta no WhatsApp. Na aba **Organizador** (`#organizador`), cole as mensagens do grupo: a página junta, confere (jogos inválidos, repetidos, menos de 3 jogos) e copia a lista para a lotérica.

## Gerador da Mega-Sena

`gerador.html` que gera palpites para a Mega-Sena:

- 6 a 20 dezenas por jogo, até 50 jogos de uma vez, sem repetir jogos
- clique no volante para **fixar** ou **excluir** números
- filtros opcionais: evitar 3 números seguidos, equilibrar pares e ímpares
- custo da aposta (base R$ 6,00 a simples) e chance da sena por jogo
- copiar um jogo ou todos; preferências salvas no navegador
- escolha entre todos os números ou só os 20 mais sorteados, menos sorteados ou mais atrasados (histórico embutido até o concurso 3096, de 08/12/2026)
- aleatoriedade com `crypto.getRandomValues`

Basta abrir o `index.html` no navegador.
