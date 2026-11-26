<p align="center">
  <img src="logo.png" alt="Logo LV Cakes · bolos e doces" width="160">
</p>

<h1 align="center">LV Cakes</h1>

<p align="center">
  <b>Bolo de pote entregue no seu bloco.</b><br>
  Site de pedidos e painel da loja para um delivery de bolo de pote dentro do condomínio.
</p>

<p align="center">
  <a href="https://lvcakes.vitrapi.com">Fazer um pedido</a> ·
  <a href="https://www.instagram.com/lvcakes_oficial">Instagram da loja</a>
</p>

<p align="center">
  <img src="chocolate.jpeg" alt="Bolo de pote de chocolate" width="19%">
  <img src="prestigio.jpeg" alt="Bolo de pote de prestígio" width="19%">
  <img src="cenoura.jpeg" alt="Bolo de pote de cenoura com chocolate" width="19%">
  <img src="morango.jpeg" alt="Bolo de pote de ninho com morango" width="19%">
  <img src="nutella.jpeg" alt="Bolo de pote de ninho com Nutella" width="19%">
</p>

> Projeto de **Vinícius Maia da Silva** · [@vinihmaia](https://github.com/vinihmaia) · [vitrapi](https://www.vitrapi.com)

---

## O que é

A LV Cakes vende bolo de pote para os moradores de um condomínio. O cliente escolhe os sabores no celular, informa o bloco e o apartamento, escolhe como pagar e envia o pedido pelo WhatsApp. Ao mesmo tempo, o pedido fica registrado no banco e aparece na fila do painel da loja.

| Tela | Para quem | Arquivo |
|---|---|---|
| Pedido | Clientes | `index.html` |
| Painel da loja | Quem prepara e entrega (com login) | `painel.html` |
| Material de divulgação | A loja, para posts, status e vídeos | `divulgacao.html` e as artes de época |

## Site de pedidos

- **Cardápio deslizante**: foto, preço, selo ("Mais pedido") e filtro por categoria (Chocolate e Ninho).
- **Combos montados sozinhos**: o cliente escolhe os sabores que quiser, até repetidos, e o site calcula a combinação mais barata. Exemplo: 5 potes viram 2 combos de 2 e mais 1 avulso. O site mostra quanto o cliente economizou e avisa quando "mais 1 pote" sai mais barato.
- **Cartão fidelidade**: cada pedido entregue vale um carimbo; com 5 carimbos, o próximo pote é grátis. O cliente vê o anel de carimbos assim que escolhe o bloco e o apartamento.
- **Pix copia e cola** gerado no próprio navegador (padrão do Banco Central), com o valor do pedido. O código já fica copiado no toque de "Enviar pedido".
- **Pagamento** por Pix, crédito (a loja manda o link) ou dinheiro, com campo de troco.
- **Lembra o cliente**: nome, bloco, apartamento e o último pedido ficam salvos no celular, com o botão "Repetir último pedido".
- **Horário de entregas**: fora do horário aparece um aviso, mas o pedido pode ser feito mesmo assim.
- **Esgotado**: quando um sabor é marcado como esgotado no banco, o site percebe em até 1 minuto. Quem já tinha esse sabor no pedido recebe um aviso.
- **O banco confere tudo**: recusa pedido com sabor esgotado, pote grátis que o cliente não tem e excesso de pedidos no dia. Se o desconto calculado pelo banco for diferente do site, vale o do banco.
- **Temas de época**: o tema de Halloween liga sozinho entre duas datas (roxo, gosma escorrendo, morcegos e "esgotado" em fita de interdição). Também dá para marcar dias de "carimbo em dobro".

## Painel da loja

O acesso é por e-mail e senha (Supabase Auth). Só entra quem está liberado no banco.

- **Fila de entrega**: pedidos em aberto agrupados por bloco, com as etapas Novo → Preparando → A caminho → Entregue. O pedido fica vermelho depois de 45 minutos. Dá para confirmar pagamento, cancelar, voltar etapa e desfazer entrega.
- **Aviso de pedido novo**: som (pode ligar e desligar), vibração e aviso no topo. A fila atualiza sozinha a cada 20 segundos.
- **Financeiro**: vendido, recebido, a receber, despesas e lucro estimado por período (hoje, 7 dias, este mês, mês passado). Também mostra os valores por forma de pagamento, o gráfico dos últimos 7 dias, os pagamentos a confirmar e os sabores mais vendidos.
- **Despesas**: lançar e apagar gastos por categoria (ingredientes, embalagens, entrega, gás e energia, divulgação, outros).
- **Clientes**: ranking dos mais fiéis, com carimbos e potes grátis.

## Material de divulgação

Páginas que montam as artes no navegador. A imagem sai com print da tela (Windows + Shift + S); os vídeos, com a Ferramenta de Captura no modo vídeo.

| Página | O que gera |
|---|---|
| `divulgacao.html` | Cardápio com fotos, arte de destaque e um vídeo para o grupo, com o anel do cartão fidelidade enchendo |
| `halloween.html` | Post e status da promoção de Halloween (compre 3 leve +1, compre 6 leve +2) |
| `logo-halloween.html` | O logo com lua, chapéu de bruxa e gosma, em post e status |
| `video-halloween.html` | Vídeo de suspense: olhos no escuro, raio, fantasma e "sabores amaldiçoados", com som criado pela própria página |
| `video-monstros.html` | Vídeo com quatro monstrinhos desenhados em código que anunciam a promoção, com sons de "pop" |

## Como funciona por dentro

```mermaid
flowchart LR
    C["Cliente · index.html"] -->|"criar_pedido"| DB[("Supabase · Postgres")]
    C -->|"mensagem pronta"| W["WhatsApp da loja"]
    P["Loja · painel.html"] -->|"funções painel_..."| DB
```

- **Front-end**: HTML, CSS e JavaScript puro, um arquivo por tela, sem etapa de build.
- **Banco e login**: Supabase (Postgres e Auth). A chave que aparece no código é a **pública**; quem protege os dados são as regras e as funções do banco.
- **O cliente** só lê a tabela `sabores` (para saber o que esgotou) e chama duas funções: `criar_pedido` e `consultar_cartao`.
- **O painel** só usa funções que conferem se quem está logado tem acesso (`painel_checa`).
- **Sons**: Web Audio API, gerados no próprio navegador, sem arquivos de áudio.
- **Bibliotecas e letras**: `supabase-js`, Tabler Icons e Google Fonts (Nunito, Space Grotesk, JetBrains Mono, Cormorant Garamond e Creepster).

### Funções do banco

| Função | Quem usa | O que faz |
|---|---|---|
| `criar_pedido` | Site | Registra o pedido, confere estoque, pote grátis e limite do dia, e devolve o total |
| `consultar_cartao` | Site | Carimbos e potes grátis de um bloco e apartamento |
| `calcular_promocao`, `peso_carimbo` | Banco | Regras dos combos e do carimbo em dobro |
| `painel_pedidos`, `painel_ranking`, `painel_despesas` | Painel | Leitura dos dados |
| `painel_acao` | Painel | Muda etapa e pagamento, cancela e reabre pedidos |
| `painel_despesa_salvar`, `painel_despesa_apagar` | Painel | Despesas |
| `painel_checa` | Banco | Confere se quem está logado pode usar o painel |

## Como editar

Cada arquivo tem um bloco **"CONFIGURAÇÕES: edite aqui"** no começo do código.

| O que mudar | Onde | Atenção |
|---|---|---|
| Sabores e preços | `SABORES` no `index.html` | Mude também no banco e na lista `FOTOS` do `divulgacao.html` |
| Combos | `COMBOS` no `index.html` | Precisa ser igual ao `v_combos` da função `calcular_promocao` |
| Carimbo em dobro | `DOBRO` no `index.html` | Precisa ser igual à função `peso_carimbo` |
| Horário de entregas | `HORARIO` no `index.html` | Os textos das artes são escritos à mão: confira também |
| Tema de época | `TEMA` no `index.html` | Para ver antes da data, abra o site com `?tema=halloween` no fim do endereço |
| Pix e WhatsApp | `CHAVE`, `PIX_NOME`, `PIX_CIDADE` e `FONE` no `index.html` | |
| Enquadramento das fotos | Terceiro número de cada linha de `FOTOS` nas artes | Número menor sobe o pote na foto |
| Painel | `ATUALIZAR_A_CADA`, `ATRASO_MIN` e `CATEGORIAS` no `painel.html` | |

## Rodar no computador

Com o [Node.js](https://nodejs.org) instalado, dentro da pasta:

```bash
npx serve .
```

Esse comando sobe um servidor de arquivos e mostra o endereço para abrir (normalmente `http://localhost:3000`).

> ⚠️ **Atenção:** o site aponta para o banco **de verdade**. Um pedido de teste entra na fila real, toca o aviso no painel e conta no financeiro. Se testar, cancele o pedido no painel logo depois.

## Privacidade

- O cliente informa só o nome, o bloco e o apartamento. Esses dados e o último pedido ficam salvos no celular dele, para facilitar o próximo pedido.
- O painel não aparece no Google (`noindex`). Os textos digitados pelos clientes são tratados antes de aparecer na tela, então nada do que alguém digita vira código.
- O site não tem cookies nem ferramentas de análise. As letras, os ícones e a biblioteca do banco vêm de serviços de fora (Google Fonts, jsDelivr e Supabase).

## Outros projetos

- [Buzinou](https://github.com/vinihmaia/buzinou): painel para vans de transporte escolar
- [Site da Van PV](https://github.com/vinihmaia/tiapatricia): site da Van Escolar Tia Patrícia e Tio Vitor

## Autor

**Vinícius Maia da Silva**

- GitHub: [@vinihmaia](https://github.com/vinihmaia)
- Instagram: [@vinihmaia](https://www.instagram.com/vinihmaia)
- E-mail: viniciusmaia_2022@hotmail.com
- [vitrapi](https://www.vitrapi.com)

## Direitos

Código © 2026 Vinícius Maia da Silva / Vitrapi.
Nome, logo e fotos da LV Cakes pertencem à LV Cakes. Todos os direitos reservados.
