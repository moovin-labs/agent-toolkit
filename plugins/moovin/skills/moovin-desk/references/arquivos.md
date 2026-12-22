# Imagens e arquivos pelo DAM

O Desk recebe o artigo como HTML em `input.body.body`. Para exibir uma imagem
ou oferecer um documento para download, envie o arquivo ao `dam-storage`,
confira a URL devolvida e insira-a no HTML. O artigo pode combinar arquivos
e texto. Resolva o [destino e o artigo](conhecimento.md) antes do primeiro envio.

## Decidir o que enviar

- **Ilustrar um passo.** Use a captura revisada junto à instrução correspondente.
  Escreva o passo também em texto. Confira a legibilidade e recorte dados de
  clientes, tokens, abas e notificações que não devem aparecer.
- **Oferecer um arquivo.** Use um link descritivo para o documento completo,
  por exemplo uma tabela em PDF ou um modelo CSV. Confira também os metadados,
  páginas e colunas do arquivo que ficará disponível.
- **Alimentar a base com um arquivo.** Extraia o conteúdo relevante para o
  artigo. Só envie o original ao DAM se houver finalidade para o download ou
  armazenamento. Ao receber um documento confidencial, preserve esse alcance.

**Um upload com `visibility: public` já permite acesso pela URL**, inclusive
para um artigo em rascunho, interno ou fora da listagem. Use essa visibilidade
para arquivos destinados ao acesso público. Se a autorização para exposição
for ambígua, esclareça antes do upload. Para guardar um arquivo privado a
pedido do usuário, use `private` e informe o caminho no DAM. Uma URL privada
pode ser assinada e expirar. Para um artigo interno, use texto ou um link
estável com o controle de acesso adequado. Preserve o original privado.

## Preparar o upload

1. Verifique a operação de gravação do Desk e a disponibilidade de `createFile`
   e `listFiles` no DAM. Em modo somente leitura, entregue o conteúdo preparado
   e identifique as mídias pendentes.
2. Confira o formato real, a extensão, o tipo MIME e o tamanho em bytes. Use
   um nome plano e estável, como `kb-tamanhos-medidas-<sha256>.png`, com o
   hash dos bytes finais quando disponível. O parâmetro `path.path` no MCP
   aceita um único segmento. Evite barras, escapes, espaços e dados pessoais.
3. Prefira `createFile` para um caminho novo. `saveFile` pode sobrescrever um
   arquivo usado em outros artigos, inclusive publicados. Em uma revisão, use
   outro nome para os bytes novos. Só substitua um arquivo no mesmo caminho se
   esse for o alcance do pedido.

Exemplo de argumentos de `call_write` para uma imagem local. Substitua a
conta, o nome e os dados ilustrativos pelos valores reais.

```json
{
  "accountId": "<conta escolhida>",
  "service": "dam-storage",
  "operationId": "createFile",
  "input": {
    "path": { "visibility": "public", "path": "kb-tamanhos-medidas-<sha256>.png" },
    "body": {
      "contentType": "image/png",
      "content": "data:image/png;base64,<base64 dos bytes da imagem>"
    }
  }
}
```

Para um arquivo local, leia os bytes com a ferramenta disponível e gere a
data URI sem quebras de linha. Base64 puro é interpretado como texto.
O MCP recebe JSON. Um caminho local, `file://` ou um formulário multipart
não transfere os bytes. Evite expor o base64 na conversa ou nos logs.

| Arquivo | `contentType` | Início de `content` para bytes locais |
| --- | --- | --- |
| PNG | `image/png` | `data:image/png;base64,` |
| JPEG | `image/jpeg` | `data:image/jpeg;base64,` |
| WebP | `image/webp` | `data:image/webp;base64,` |
| PDF | `application/pdf` | `data:application/pdf;base64,` |
| CSV | `text/csv` | `data:text/csv;base64,` |
| MP4 | `video/mp4` | `data:video/mp4;base64,` |

Para uma URL de origem HTTPS pública, estável e acessível ao DAM, envie a
própria URL em `content` quando precisar copiar o arquivo. Confira que a origem
entrega o arquivo esperado. Use a URL devolvida pelo DAM no artigo. Se a mídia
já estiver no DAM da conta, reutilize o vínculo confirmado.

O limite atual do MCP é **20 MiB para o JSON de `input.body`** em UTF-8. O
base64 ocupa `4 × ceil(bytes / 3)` bytes, além do prefixo e dos campos JSON.
Um arquivo bruto de 15 MiB já ultrapassa o limite ao incluir o envelope.
Confira também os limites do cliente e do DAM. Exemplo em Node.js para montar
o objeto em memória a partir dos bytes e do MIME já verificados.

```js
const body = {
  contentType: mime,
  content: `data:${mime};base64,${Buffer.from(bytes).toString("base64")}`
}
if (Buffer.byteLength(JSON.stringify(body), "utf8") > 20 * 1024 * 1024) {
  throw new Error("O arquivo excede o limite de envio pelo MCP.")
}
```

Se o arquivo exceder o limite, use uma cópia menor quando isso preservar o
resultado pedido ou uma URL de origem já autorizada. Se o formato for recusado,
preserve o original e explique a pendência. Não disfarce o MIME ou a extensão.

## Confirmar o arquivo e montar o HTML

1. Confira `path`, `size` e `url` na resposta. Em `listFiles`, repita
   `input.path` com a mesma visibilidade e o nome como prefixo. Siga
   `input.query.nextToken` enquanto houver páginas. Compare o caminho exato,
   `isDir: false` e o tamanho em bytes quando conhecido.
2. Após conflito `409` ou timeout, reconcilie o arquivo pelo mesmo procedimento.
   Reutilize a URL se confirmar que é o arquivo esperado. Só o tamanho ou um
   prefixo coincidente não comprovam a identidade. Se houver dúvida, preserve
   o arquivo existente e esclareça a pendência antes de gravar de novo.
3. Substitua os marcadores abaixo pelas URLs HTTPS confirmadas, escapando os
   valores para atributos HTML. Preserve parâmetros da URL retornada. Use
   texto alternativo descritivo na imagem e legenda quando acrescentar contexto.

```html
<p>Posicione a fita métrica na altura do tórax, paralela ao chão.</p>
<figure class="kb-image kb-align-center kb-width-100">
  <img src="{{urlImagem}}" alt="Fita métrica na altura do tórax">
  <figcaption>Mantenha a fita ajustada sem apertar.</figcaption>
</figure>
<p><a href="{{urlPdf}}">Consultar tabela de tamanhos (PDF)</a></p>
```

Para vídeo, use `<figure class="kb-video"><video src="{{urlVideo}}" controls playsinline preload="metadata"></video></figure>`.
Antes de salvar, confira que o HTML contém somente os arquivos resolvidos,
sem marcadores, base64, caminhos locais, scripts ou links de prévia.

Se uma mídia falhar e o texto ainda for útil para a revisão pedida, salve a
parte pronta como rascunho. Omita referências ao arquivo ausente e identifique
a prévia como parcial, com o anexo pendente. Preserve o vínculo anterior ao
substituir um arquivo que ainda não pôde ser enviado. Se a mídia for essencial,
mantenha a proposta local. Aguarde o material necessário antes de publicar.

Retome um upload confirmado pela URL e pelo artigo original. Evite duplicar
o artigo ou apagar o arquivo após uma falha do Desk. Volte a
[Gravar e conferir](conhecimento.md#gravar-e-conferir) e confira se o HTML
salvo preservou cada imagem e link. Só afirme que a mídia foi exibida ou
baixada se tiver verificado isso na prévia.
