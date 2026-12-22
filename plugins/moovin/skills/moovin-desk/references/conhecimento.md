# Conteúdo e publicação

## Escolher o destino

1. Localize a base em `listKnowledgeHubBases` e confira seu detalhe em
   `getKnowledgeHubBase` com `path.id`. Nas operações de conteúdo e de seções,
   use o ID confirmado em `path.baseId`. Confira a hierarquia em
   `listKnowledgeSections`, inclusive a seção pai quando houver nomes iguais.
2. Escolha o tipo pelo público e pela finalidade. Se o pedido deixar em aberto
   se o material é interno ou público, resolva essa dúvida antes do upload.

| Destino | Tipo | Seção, quando informada |
| --- | --- | --- |
| Artigo da Central de Ajuda | `public_article` | `public` |
| Artigo de uso interno | `internal_article` | `internal` |
| Trecho curto de conhecimento | `snippet` | `internal` |
| Página de uma fonte externa | `external_page` | `internal` |

Somente `public_article` aceita `publicListing`. Para publicar como `listed`,
confirme uma seção pública da mesma base. Um artigo `unlisted` pode ser
acessado por link. Para material restrito, use o destino interno apropriado.

## Localizar antes de criar

- Com ID conhecido, use `getKnowledgeContent` com `baseId` e `contentId`.
  Confira o título, a seção, o tipo, o estado e a versão em edição.
- Para buscar por assunto, use `listKnowledgeContents`. O filtro `query`
  pesquisa título e corpo. Para identificar uma importação por `externalId`,
  compare o valor exato nos resultados paginados da base, sem filtros de
  texto, seção ou status. Inclua rascunhos, publicados e arquivados.
  Se a resposta for grande, reduza `size` e percorra as páginas restantes.
- Antes de criar, confira correspondências pelo identificador de origem, slug
  ou título e conteúdo. Preserve o `externalId` existente. Em um envio em lote,
  use uma chave estável por documento de origem quando disponível. Se houver
  conflito, esclareça o alvo antes de alterar esse item ou subir suas mídias.

## Transformar o material em artigo

- Para um guia, use o resultado esperado como título. Descreva os requisitos
  confirmados, os passos na ordem de execução e como conferir o resultado.
  Para uma novidade, explique o que mudou, para quem e como usar o recurso.
  Em uma revisão, preserve as partes que o usuário não pediu para alterar.
- Para tornar um PDF, manual ou captura útil à IA, leia o material e traga
  para o corpo as regras, valores, exceções e passos relevantes. Confira
  trechos extraídos de imagens e tabelas com o original. Sinalize lacunas
  de leitura. O índice usa o texto do HTML publicado. Um link para download
  não importa o texto do arquivo.
- Prepare HTML simples com parágrafos, subtítulos, listas e tabelas quando
  úteis. Para incluir mídias ou disponibilizar o original para download, siga
  [Imagens e arquivos pelo DAM](arquivos.md). Se o pedido for apenas extrair
  o conteúdo, dispense o upload do original.

## Gravar e conferir

Exemplo de `input` para `createKnowledgeContent` em uma seção pública. Substitua
os IDs ilustrativos e use o conteúdo preparado para a conta.

```json
{
  "path": { "baseId": "11111111-1111-4111-8111-111111111111" },
  "body": {
    "type": "public_article",
    "status": "draft",
    "sectionId": "22222222-2222-4222-8222-222222222222",
    "publicListing": "listed",
    "title": "Como identificar o tamanho do produto",
    "description": "Compare suas medidas com as da tabela de tamanhos.",
    "body": "<p>Meça a circunferência do tórax em centímetros e confira a coluna correspondente na tabela de tamanhos.</p>"
  }
}
```

Para anexar material a um artigo existente, use `updateKnowledgeContent` no
mesmo `contentId`. Releia o detalhe antes de salvar e incorpore edições
concorrentes. Envie só os campos alterados. O campo `body` substitui o HTML
inteiro e `metadata` substitui o objeto inteiro. Preserve o restante de cada
campo enviado. O tipo é imutável.

**Ao salvar uma revisão, omita `status`.** Em artigo publicado, enviar
`status: draft` retira a versão do ar e do índice. Enviar `published` publica
as mudanças. Confira em `getKnowledgeContent` o corpo salvo, as URLs das mídias,
o estado e `hasUnpublishedChanges`. Um artigo pode continuar `published` com
uma revisão pendente. Compare `body` com `publishedBody` quando necessário.

Se o usuário pediu revisão e quer que a IA consulte o novo texto, indique que
a revisão só entrará na busca após publicação e indexação.

Quando o usuário pedir a publicação, confira a versão salva completa, inclusive
outras alterações pendentes, e use `publishKnowledgeContent`. Para retirar do
ar, use `unpublishKnowledgeContent` quando solicitado. Releia o detalhe e
confira a versão publicada. A indexação é assíncrona. Para verificar a busca,
compare `lastIndexedAt` com a publicação e confira `indexedChunksCount`.
Use `reindexKnowledgeContent` para um reprocessamento pontual solicitado.

Se uma gravação expirar, confira o detalhe ou localize a criação pelo
identificador de origem e pelo conteúdo. Só repita quando conseguir determinar
que a alteração faltou. Em lotes, retome pelos IDs já confirmados e informe
os resultados e pendências por documento.

## Entregar a prévia

Para `public_article` em rascunho ou com mudanças pendentes, obtenha `slug`,
`previewToken` e `previewExpiresAt` no detalhe atualizado. Confira na base
`status: enabled`, `publicVisibility: public` e `publicSlug` preenchido.
Codifique cada slug como segmento de URL.

- Com domínio próprio, use `https://<publicDomain>/articles/<slug>`, normalizando
  o protocolo e a barra final.
- No domínio compartilhado, use
  `https://help.moovin.app/<publicSlug>/articles/<slug>` ou a origem configurada
  para o ambiente.

Adicione `previewToken` como parâmetro de consulta com `URL.searchParams.set`
ou equivalente. Entregue **Pré-visualizar artigo** como link temporário na
resposta final, com a expiração e o fuso. Mantenha o token fora do corpo,
metadados e arquivos. Se estiver vencido, releia o detalhe. Se a prévia estiver
indisponível, informe o motivo e o ID salvo. Preserve a visibilidade da base.
Para um link público de uma versão já publicada, use `publishedSlug` sem token.

## Fontes externas e importações

Para sincronizar um site ou sitemap, consulte `listKnowledgeExternalSources`.
Use `createKnowledgeExternalSource` para cadastrar uma fonte solicitada e
`reindexKnowledgeBaseSource` para sincronizá-la. Confira as execuções em
`listKnowledgeBaseSourceRuns` e as falhas em `listKnowledgeBaseSourceRunErrors`.

Para importar de um provedor, consulte `listKnowledgeImportProviders` e
`listKnowledgeImportSources`. Use `runKnowledgeImport` com a fonte configurada
e o modo solicitado. Reserve `overwrite` para substituição autorizada.
Confira `listKnowledgeImportRuns` e `listKnowledgeImportRunErrors`.
