# Vex para Windows

Converse por voz e texto, compartilhe sua tela e reúna amigos em uma sala. Quem recebe o link da sala pode participar pelo navegador. Para criar uma sala no PC, baixe o aplicativo.

**[Baixar Vex 0.2.2 para Windows x64 · ZIP completo](https://github.com/ukyo-dev/vex-downloads/releases/download/v0.2.2/Vex-0.2.2-Windows-x64.zip)**

[Última versão](https://github.com/ukyo-dev/vex-downloads/releases/latest) · [Histórico e próximos ajustes](CHANGELOG.md) · [Arquivos da versão 0.2.2](https://github.com/ukyo-dev/vex-downloads/releases/tag/v0.2.2)

## Primeira vez no Vex

1. Baixe **`Vex-0.2.2-Windows-x64.zip`** e escolha **Extrair tudo** no Windows.
2. Abra a pasta extraída e execute o **`Vex.exe` que fica ao lado de `runtime` e `versions`**. Mantenha as três partes juntas.
3. Clique no seu perfil para escolher o apelido. Nas configurações de áudio, selecione o microfone e a saída de som. Se usar caixas de som, o microfone pode captar a chamada.
4. Para convidar alguém pelo navegador, clique em **Copiar link** e envie o endereço em particular. Mantenha o Vex aberto enquanto estiver hospedando a sala.

O pacote é portátil. Você precisa do Windows x64 e do WebView2 Runtime. O download é gratuito e dispensa login no GitHub.

## Como entrar na mesma sala

| Quem vai entrar | O que fazer |
| --- | --- |
| Amigo no navegador | Abra o link da sala, escolha um apelido e entre. Autorize o microfone se quiser falar. |
| Amigo com o Vex | No app de quem hospeda, clique em **P2P**. No outro app, clique em **Entrar** e cole o código completo. |
| Amigo já adicionado | Na lista de amigos, use **Chamar**. A outra pessoa aceita para entrar na sala. |
| Grupo | Crie o grupo com amigos da lista. Depois que aceitarem o convite, chame os participantes online para a sala. |

**P2P também usa internet** para os aplicativos se encontrarem. A mídia usa WebRTC. A rede de cada participante pode afetar a conexão. O link do navegador depende do túnel público da sala. Se o link estiver indisponível e ambos tiverem o app, use o código P2P.

## Adicionar alguém

**Pelo apelido** — Quem quer aparecer na busca deve ficar online, sair do modo invisível e marcar **Amigos → + Adicionar → Permitir busca pelo meu apelido**. A outra pessoa digita o apelido completo, incluindo símbolos, e clica em **Buscar**. Confira o ID do perfil, clique em **Adicionar** e aguarde o aceite em **Pedidos**. Uma busca em andamento ainda não enviou um pedido.

**Por convite de amizade** — Em **Amigos → + Adicionar → Criar convite**, copie o código que começa com `vex-amigo-`. Seu amigo deve colá-lo na caixa de busca em até cinco minutos. Essa opção também funciona quando a busca por apelido está desativada.

| Identificador | Para que serve |
| --- | --- |
| `vex-amigo-…` | Solicitar amizade. |
| `vex-…-…` | Entrar em uma sala pelo app. Inclui a identificação da sala e uma chave aleatória. |
| Link de sala | Entrar pelo navegador enquanto a sala e o túnel estiverem disponíveis. |

Compartilhe convites somente com quem você quer receber. Amigos e grupos são salvos no app ou no navegador usado. Se você mudar de navegador, perfil ou endereço do convite web, a lista pode ser diferente.

## Voz, tela e perfil

- **Voz** — Escolha a entrada e a saída de áudio, teste o microfone e use o ícone para silenciar ou reativar.
- **Transmissão** — Selecione a janela ou a tela inteira e escolha a qualidade. É possível mudar o ajuste durante a transmissão.
- **Chat** — Envie mensagens, reaja e compartilhe arquivos na sala.
- **Perfil** — Edite apelido, status e bio. Clique no lápis da foto para arrastar, ampliar ou girar. Clique em **Aplicar** e depois em **Salvar perfil**.
- **Visual** — Personalize o perfil, a barra inferior, os temas e os itens da coleção.

## Atualização automática

Use sempre o **`Vex.exe` da pasta principal**. Ele abre a versão instalada e consulta a atualização em segundo plano. Quando uma versão mais nova estiver pronta, feche e abra o aplicativo para aplicá-la.

Confira `atualizacao.txt` ao lado do inicializador. Se encontrar `sem-atualizacao.txt` nessa pasta, a busca automática está desativada. Se o atualizador estiver indisponível, o app tenta novamente na próxima abertura. Quando o aviso da versão pedir o pacote completo, baixe o ZIP novo e extraia em outra pasta.

## O que baixar em Releases

| Arquivo | Função |
| --- | --- |
| **`Vex-0.2.2-Windows-x64.zip`** | **É o download para instalar pela primeira vez.** Contém o inicializador, o app, o serviço, as mídias e as licenças. |
| `Vex.exe` avulso | Cliente interno de uma versão. O inicializador usa esse arquivo para atualizar o app. |
| `vex-service.exe` | Serviço que entrega a interface e administra salas, chat e conexões. O inicializador também cuida dele. |
| `release.txt` | Manifesto assinado com a versão, os tamanhos e as somas de verificação dos executáveis. |
| *Source code (zip / tar.gz)* | O GitHub gera esses dois arquivos a partir da tag pública. Na 0.2.2, eles contêm apenas o `README.md` do canal de downloads. |

<details>
<summary>Conferir a integridade do ZIP 0.2.2 no Windows</summary>

Na pasta do download, abra o PowerShell e execute:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Vex-0.2.2-Windows-x64.zip"
```

Compare a coluna `Hash` com o valor abaixo.

```text
BF2C62F489B1D1ED3054FFC6F9A55AAAA338E05D75F84AD23597340E0431567A
```
</details>

[Ver o que mudou e o que ainda está em teste](CHANGELOG.md)
