# SIGPEC-PRO — MVP inicial

Primeira estrutura funcional do SIGPEC para gestão de cria.

## O que já existe nesta versão
- Cadastro de matrizes com número, apelido e rebanho/lote.
- Registro de nascimentos ligado à matriz.
- Histórico de partos por matriz, preservando partos repetidos em anos diferentes.
- Cálculo simples do intervalo entre partos quando há mais de um parto.
- Status individual do bezerro: na cria, recria, engorda, comercializado, óbito ou transferido.
- Armazenamento local no aparelho com IndexedDB.
- Cache dos arquivos do aplicativo para abertura offline depois do primeiro acesso.
- Exportação e importação de backup JSON.

## Limitações importantes
- Esta versão salva os dados somente no aparelho em que foram lançados.
- Ainda não existe login, perfis de colaboradores ou sincronização entre aparelhos.
- Para compartilhar dados entre vários celulares, será necessário implementar uma API e banco de dados central, com fila de sincronização offline e tratamento de conflitos.
- Não usar esta versão como banco oficial único sem fazer backups e validar os dados.

## Como testar
1. Hospede os arquivos em um endereço HTTPS (por exemplo, GitHub Pages).
2. Abra o endereço no celular.
3. Use a opção do navegador "Adicionar à tela inicial" ou "Instalar aplicativo".
4. Abra uma vez com internet; depois teste o modo avião.
5. Faça um backup em JSON após inserir dados de teste.

## Próxima etapa de desenvolvimento
1. Validar o MVP com dados reais e importar a base histórica revisada.
2. Criar autenticação e usuários/colaboradores.
3. Criar banco central e sincronização bidirecional.
4. Criar permissões e trilha de auditoria para alterações e movimentações.

## Estrutura
- `index.html`: interface.
- `styles.css`: aparência responsiva.
- `app.js`: cadastros, consultas e banco local.
- `sw.js`: cache offline.
- `manifest.webmanifest`: instalação PWA.
- `icon.svg`: ícone provisório.
