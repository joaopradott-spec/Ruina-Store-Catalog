# Ruina Store public catalog
Publish only packages you have distribution rights to; keep credentials and private catalogs out of this repository.
Configure the raw HTTPS sources.json URL in Settings / Multiple sources. To distribute a fixed default, put that URL in assets/ruina-source-index.txt before packaging.
Edit sources.json to add/disable sources; feed paths are relative within the same GitHub directory.
Each feed uses {"items":[{"title_id":"...","name":"...","version":"01.00","region":"ALL","size":123,"downloads":[{"url":"HTTPS PKG or torrent"}]}]}.
Fan port entries additionally require a valid HTTPS port_page. Empty catalogs are valid. Up to 16 managed sources.
