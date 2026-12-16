# Ruina Store public catalog
Publish only packages you have distribution rights to; keep credentials and private catalogs out of this repository.
Configure the raw HTTPS sources.json URL in Settings / Multiple sources. To distribute a fixed default, put that URL in assets/ruina-source-index.txt before packaging.
Edit sources.json to add/disable sources; feed paths are relative within the same GitHub directory.
Each feed uses {"items":[{"title_id":"...","name":"...","version":"01.00","region":"ALL","size":123,"downloads":[{"url":"HTTPS PKG or torrent"}]}]}.
Fan port entries additionally require a valid HTTPS port_page. Empty catalogs are valid. Up to 16 managed sources.


## FileKeeper (arquivos com distribuição autorizada)

Depois de obter autorização do titular dos direitos, adicione um registro em qualquer catálogo. Use o link público do arquivo PKG, não um link temporário de sessão. Exemplo ilustrativo (substitua todos os valores pelos dados reais do seu arquivo):

```json
{
  "items": [
    {
      "title_id": "TEST00001",
      "name": "Meu jogo autorizado",
      "version": "01.00",
      "region": "ALL",
      "size": 4096,
      "downloads": [
        {
          "url": "https://filekeeper.net/EXEMPLO123/meu-jogo.pkg",
          "provider": "filekeeper",
          "distribution_authorized": true
        }
      ]
    }
  ]
}
```

O tamanho é em bytes. Não é necessária chave API ou lista local. O cliente 03.06 implementa o formulário público, aguarda pelo menos cinco segundos (ou a espera maior exigida pelo servidor), verifica o PKG e usa a fila normal de downloads. A transferência real no PS4 ainda precisa ser validada. Não publique arquivos sem autorização, credenciais, links temporários ou páginas de terceiros como fontes.

### Formato em português (links_filekeeper)

O catálogo Games foi reiniciado vazio para inclusão gradual de arquivos após a autorização individual. O cliente revisado também aceita este formato em todos os catálogos:

```json
{
  "schema_version": 1,
  "itens": [
    {
      "title_id": "TEST00001",
      "titulo": "Meu jogo autorizado",
      "plataforma": "PS4",
      "versao": "01.00",
      "regiao": "ALL",
      "tamanho": 4096,
      "distribution_authorized": true,
      "links_filekeeper": ["https://filekeeper.net/EXEMPLO123/meu-jogo.pkg"]
    }
  ]
}
```

Valores ilustrativos: informe o Title ID, versão, região, tamanho exato em bytes e link público do seu PKG. O campo de autorização registra a declaração do mantenedor após obter permissão. Não é necessário cadastrar nada no console. É possível listar mais de um link do mesmo arquivo. Se houver tamanhos distintos, utilize objetos com `url` e `tamanho` para cada link. Após baixar e validar o PKG, o cliente usa o fluxo normal de instalação.
