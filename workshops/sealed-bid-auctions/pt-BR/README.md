# Leilões de lance fechado em uma blockchain pública

## Visão geral

Você constrói um leilão de lance fechado de primeiro preço em duas etapas: cada participante envia uma única oferta oculta, e a maior vence e paga o valor que ofereceu. A primeira versão é a óbvia. Você a quebra ao vivo lendo cada lance "fechado" direto do storage do contrato. A segunda versão corrige o problema do jeito certo, com commit-reveal, depósitos que tornam caro ficar em silêncio, compromissos vinculados a quem deu o lance e reembolsos por saque (pull).

> **Público ou privado não é uma questão de segredo. É uma questão de quem está na sala.**

Esta é a Parte 1 de um workshop em duas partes e roda em uma chain pública (anvil local e, opcionalmente, a Fuji), onde qualquer pessoa pode ler os lances. Os dois contratos estão em [`assets/`](../assets/). O projeto completo (testes, scripts de deploy, justfile) e os slides ficam no [repositório de código](https://github.com/ahmedali8/avalancheteam1-builders-brunch-workshops/tree/main/packages/sealed-bid-auctions).

## Objetivos de aprendizagem

- Explicar por que `private` no Solidity é uma regra de visibilidade, não criptografia.
- Ler um slot de storage de um contrato diretamente com `cast` e recuperar um valor que ele nunca expõe.
- Construir um esquema commit-reveal e explicar do que cada parte protege: o hash, o depósito, o vínculo com quem dá o lance e o salt.
- Usar pagamentos por saque (pull) para que um destinatário mal-comportado não bloqueie todos os outros.

## Pré-requisitos

- Ter concluído [Primeiros passos com a Avalanche](../../getting-started/pt-BR/README.md).
- Ler Solidity com tranquilidade e saber rodar testes do Foundry.
- [Foundry](https://getfoundry.sh) (`forge`, `cast`, `anvil`): `curl -L https://getfoundry.sh/install | bash`, depois abra um novo terminal (ou `source ~/.bashrc` / `source ~/.zshrc`) e rode `foundryup`
- [Bun](https://bun.com/docs/installation): `curl -fsSL https://bun.sh/install | bash`
- [just](https://just.systems/man/en/packages.html), o executor de tarefas: `brew install just` no macOS, `cargo install just` no Linux ou WSL
- Para a parte opcional na Fuji: uma carteira **descartável** com saldo da [faucet da Fuji](https://go.team1.network/faucet). Nunca use em um workshop uma carteira que guarde fundos reais.

## Workshop

### Parte 1: Baixe o código e rode os testes

```sh
git clone https://github.com/ahmedali8/avalancheteam1-builders-brunch-workshops
cd avalancheteam1-builders-brunch-workshops
bun install                    # uma instalação na raiz cobre todos os pacotes
cd packages/sealed-bid-auctions/part1-public-blockchain
just test                      # 20 testes
just test-attacks              # só os ataques: eles passam, ou seja, funcionam
```

As dependências Solidity são gerenciadas pelo bun: rode `bun install`, nunca `forge install`.

O `foundry.toml` do repositório define `evm_version = "prague"`, mas a C-Chain roda Cancun: esses dois contratos compilam para o mesmo bytecode nos dois casos, e `cancun` é o alvo para os seus próprios projetos na Avalanche.

### Parte 2: O leilão ingênuo

Abra [`NaiveAuction.sol`](../assets/NaiveAuction.sol). Os participantes chamam `submitBid(amount)`, os valores ficam em um mapping `private` e, depois do prazo, `winner()` devolve o maior lance. O evento, de propósito, não registra o valor.

Os testes passam e o contrato continua quebrado:

```sh
forge test --match-contract NaiveAuctionTest -vv
```

`private` só impede que *outros contratos* leiam um valor. Qualquer slot de storage pode ser lido por quem tem um endpoint RPC. `sealedBid` é a primeira variável de storage declarada, então fica no slot 0, e o Solidity guarda `sealedBid[bidder]` em `keccak256(bidder . 0)`. As immutables declaradas antes dela ficam gravadas no bytecode e não ocupam slot.

### Parte 3: Quebre ao vivo

Suba um nó local e faça o deploy do leilão ingênuo:

```sh
just anvil                     # terminal 1: nó local, bloco a cada 1s
just deploy-naive-local        # terminal 2: imprime "NaiveAuction deployed at: 0x…"
```

Dê um lance de 3 ETH como a conta #1 do anvil e depois leia o lance "fechado" direto do storage:

```sh
just bid-local <auction> 3000000000000000000
just peek <auction> 0x70997970C51812dc3A010C7d01b50e0d17dc79C8
```

`peek` imprime o slot de storage, a palavra bruta e o lance em ETH. Um atacante que lê todos os lances pode esperar até o último momento e superar o líder por um wei. `test_Attack_MalloryReadsEveryBidAndWinsByOneWei` mostra exatamente isso.

As chaves usadas aqui são as chaves de desenvolvimento públicas e determinísticas do anvil. Elas só existem em nós locais.

### Parte 4: Corrija com commit-reveal

Abra [`SealedBidAuction.sol`](../assets/SealedBidAuction.sol). Agora o lance tem duas fases:

1. **Commit.** Cada participante envia `keccak256(abi.encode(bidder, amount, salt))` com um depósito de 0,01 ETH. O storage não revela nada enquanto os lances estão abertos.
2. **Reveal.** Depois do prazo de commit, cada participante revela `amount` e `salt` e paga o lance. O contrato confere o hash, devolve o depósito e mantém em custódia só o dinheiro do líder atual.

Cada correção fecha um buraco específico, e cada uma tem um teste que prova isso:

- **Depósito.** Quem nunca revela perde o depósito para o vendedor, então o conjunto revelado é igual ao conjunto comprometido.

  ```sh
  forge test --match-test test_Fixed_NonRevealerForfeitsDepositToSeller -vv
  ```

- **Vinculado a quem dá o lance.** O hash inclui `msg.sender`, então um compromisso copiado não vale nada para quem copiou.

  ```sh
  forge test --match-test test_Fixed_StolenCommitmentIsWorthless -vv
  ```

- **Reembolsos por saque.** Todo reembolso é creditado em um saldo que o dono saca. Um reembolso enviado automaticamente (push) deixaria um participante com um `receive()` que reverte travar o leilão inteiro.

Use um salt impossível de adivinhar. Os lances plausíveis são poucos, então um salt previsível torna o compromisso quebrável por força bruta.

### Parte 5: Rode o commit-reveal no anvil

Faça o deploy com fases curtas para terminar dentro da sessão:

```sh
COMMIT_SECONDS=120 REVEAL_SECONDS=120 just deploy-sealed-local
```

Como a conta #2 do anvil, gere um salt, calcule o compromisso localmente e faça o commit:

```sh
just salt                      # guarde a saída: sem ela você não consegue revelar
just commit-hash 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC 3000000000000000000 <salt>

cast send <auction> "commit(bytes32)" <hash> --value 0.01ether \
  --rpc-url http://127.0.0.1:8545 \
  --private-key 0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a
```

`commit-hash` nunca toca a chain. Calcular o hash em uma transação publicaria o lance e o salt no calldata.

Rode `just peek` contra esse leilão: não há nada útil para ler. Quando a fase de commit fechar, revele e pague o lance:

```sh
cast send <auction> "reveal(uint256,bytes32)" 3000000000000000000 <salt> --value 3ether \
  --rpc-url http://127.0.0.1:8545 \
  --private-key 0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a
```

Depois da fase de reveal, qualquer pessoa pode chamar `finalise()` para creditar o vendedor e `sweepDeposit(bidder)` para os participantes que ficaram em silêncio. Cada um recolhe o que tem a receber com `withdraw()`.

### Opcional: Rode na Fuji

O mesmo ataque funciona em uma rede pública. Na pasta do pacote:

```sh
just wallet-import             # cole uma chave DESCARTÁVEL uma vez e defina uma senha
cp .env.example .env           # defina DEPLOYER_ADDRESS com o endereço impresso
just deploy-naive-fuji-live
```

Peça para alguém dar um lance da própria carteira e depois leia esse lance de qualquer lugar:

```sh
cast send <auction> "submitBid(uint256)" 3000000000000000000 \
  --rpc-url https://api.avax-test.network/ext/bc/C/rpc --account <their-keystore>
just peek <auction> <bidder> https://api.avax-test.network/ext/bc/C/rpc
```

## Exercícios

1. **Adivinhe o salt.** Faça um commit com o salt `0x0` e um lance de 1, 2 ou 3 ETH. Escreva um loop curto com `cast keccak` que recupere o lance a partir do compromisso.
2. **Push vs pull.** Altere `reveal` para enviar o reembolso diretamente ao líder que acabou de ser superado. Escreva um teste com um participante cujo `receive()` reverte e veja o leilão travar.
3. **Pegadinha.** `vm.prank` vale só para a chamada seguinte. Em `test/SealedBidAuction.t.sol`, por que ler `auction.DEPOSIT()` inline entre o prank e a chamada alvo quebra o teste? Veja o comentário em `deposit`.

## Próximos passos

- A [Parte 2](../../sealed-bid-auctions-permissioned/en/README.md) (em inglês) roda o mesmo leilão em uma L1 permissionada da Avalanche, onde a pergunta passa a ser quem está na sala, e não o que está criptografado.

## Recursos

- [Slides](https://github.com/ahmedali8/avalancheteam1-builders-brunch-workshops/blob/main/packages/sealed-bid-auctions/part1-public-blockchain/builders-brunch-20260923.pdf)
- [Repositório de código](https://github.com/ahmedali8/avalancheteam1-builders-brunch-workshops/tree/main/packages/sealed-bid-auctions)
- [Solidity: layout das variáveis de estado no storage](https://docs.soliditylang.org/en/latest/internals/layout_in_storage.html)
- [Foundry book](https://getfoundry.sh)
- [Snowtrace testnet](https://testnet.snowtrace.io)
- [Faucet da Fuji](https://go.team1.network/faucet)
- [Documentação da Avalanche](https://go.team1.network/docs)
