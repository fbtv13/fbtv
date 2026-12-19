FBTV — pacote inicial para Media Station X

ESTADO
- Inclui start.json e menu.json compatíveis com o modelo de Start Object do Media Station X.
- Inclui a interface HTML de demonstração em web/index.html.
- NÃO liga a aplicação ao painel Nuvio: não autentica clientes, não carrega canais reais e não reproduz streams.
- Os endereços contêm SEU-USUARIO como marcador. Substitua pelo nome da sua conta GitHub antes de publicar.

PUBLICAÇÃO GRATUITA COM GITHUB PAGES
1. Crie/conecte uma conta GitHub.
2. Crie um repositório público chamado: fbtv
3. Envie o conteúdo desta pasta para a raiz do repositório (mantenha as pastas msx e web).
4. No repositório, abra Settings > Pages.
5. Em Build and deployment, escolha Deploy from a branch; Branch: main; Folder: /(root); Save.
6. Aguarde a publicação. O endereço será:
   https://SEU-USUARIO.github.io/fbtv/
7. Edite msx/start.json e msx/menu.json para trocar SEU-USUARIO pelo seu nome GitHub e envie as alterações.

CONFIGURAÇÃO NA TV
1. Abra Media Station X > Settings > Start Parameter > Setup.
2. Ative o cadeado/HTTPS se a aplicação pedir.
3. No campo Hostname, use:
   SEU-USUARIO.github.io
4. No campo Path (se aparecer), use:
   /fbtv/msx/start.json
5. Confirme e teste.

NOTAS IMPORTANTES
- O Media Station X usa ficheiros JSON próprios; não instala APKs.
- A interface HTML é uma demonstração visual aberta pelo menu. Não é uma conversão automática do APK.
- Para login real, categorias, canais, filmes, séries e reprodução, solicite ao fornecedor THEFULL a documentação/API oficial e autorização de integração.
- Não coloque app_token, token_url, senhas de clientes ou URLs privadas dentro de ficheiros públicos do GitHub.
- Como tokens foram partilhados anteriormente, renove-os no painel antes de qualquer integração.
