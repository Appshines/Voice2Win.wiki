# Mantendo o Wiki

Os wikis do GitHub são repositórios Git separados. A interface de linha de comando do GitHub (`gh`) pode autenticar o Git, ativar ou abrir um wiki e fornecer contexto de repositório, mas atualmente não inclui um comando nativo para criar ou editar páginas wiki.

## Configuração única

A primeira página deve existir antes que o GitHub exponha o repositório wiki para clonagem. Este Wiki já está inicializado, então os mantenedores podem usar o fluxo de trabalho local diretamente.

Autentique e configure o tratamento de credenciais do Git:

```powershell
gh auth login
gh auth setup-git
```

Clone o repositório wiki:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Editar e publicar

Cada arquivo Markdown é uma página. O nome do arquivo se torna o endereço da página; por exemplo, `Getting-Started.md` é publicado como `Getting-Started`. `_Sidebar.md` controla a barra lateral de navegação.

Após a edição:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Somente as alterações enviadas para o branch padrão do repositório wiki se tornam visíveis aos leitores.

## Comandos úteis do GitHub CLI

Abra o wiki:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Verifique se o recurso está habilitado:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

Ative-o se necessário:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## Convenções de conteúdo

- Agrupe as páginas por idioma e mantenha rótulos consistentes em cada idioma.
- Mantenha **Home** curto e direcione informações detalhadas para páginas específicas.
- Atualize `_Sidebar.md` sempre que uma página for adicionada, removida ou renomeada.
- Prefira descrições estáveis ​​a capturas de tela específicas de versões ou nomes de arquivos de download exatos.
- Documente explicitamente as diferenças de plataforma.
- Explique uma abreviatura na primeira vez que ela aparece em uma página.
- Nunca publique tokens de emparelhamento, senhas, registros privados ou gravações pessoais.
- Teste todos os links internos após renomear uma página.

Guia oficial do GitHub: [Adicionando ou editando páginas wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
