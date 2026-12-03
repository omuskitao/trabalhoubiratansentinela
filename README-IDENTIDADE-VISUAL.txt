HOSPITAL PRO — atualização visual Neo Healthcare

O que foi alterado:
- Criada/atualizada a folha compartilhada frontend/css/style.css com a identidade Neo Healthcare.
- Folha compartilhada conectada ao final do <head> de todas as páginas HTML do frontend, para padronizar as telas sem apagar os estilos locais.
- Corrigido o caminho da folha de estilos em triagem.html.
- Incluída meta viewport nas páginas que não tinham.
- Mantidos os HTMLs, IDs, formulários, chamadas de API, funções JavaScript e estrutura funcional existentes.

Paleta:
- Fundo: #F4F6F2
- Superfícies: #FFFFFF
- Verde sálvia: #78958A
- Verde profundo: #344C43
- Bordas: #E2E8E3

Observações:
- A pasta frontend do ZIP original não contém alta.html. Portanto, essa tela não foi criada nem alterada nesta atualização.
- A pasta node_modules foi excluída do pacote para reduzir o tamanho. Reinstale dependências com npm install, se necessário, usando o package.json do projeto.
- A tela tv.html mantém seu layout de painel de chamada, recebendo a paleta visual compartilhada.
