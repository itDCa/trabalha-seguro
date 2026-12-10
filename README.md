# Trabalha Seguro

Plataforma que liga clientes a prestadores de serviços verificados em Moçambique.

**Estado:** versão de demonstração. As contas e os pedidos ficam guardados só no browser de quem usa o site (localStorage). Ainda não há uma base de dados partilhada.

## Ficheiros

| Ficheiro | Para que serve |
|---|---|
| `index.html` | O site completo (todas as páginas) |
| `fonts/` | Tipos de letra Inter e Sora (funcionam sem internet) |
| `.nojekyll` | Diz ao GitHub Pages para publicar os ficheiros tal como estão |

## Publicar no GitHub Pages

1. Em github.com, crie um repositório novo (por exemplo `trabalha-seguro`).
2. Clique em **Add file → Upload files** e arraste **o conteúdo** desta pasta: `index.html`, a pasta `fonts` e o ficheiro `.nojekyll`.
   - O `.nojekyll` começa por ponto e pode estar escondido. No Windows, active "Itens ocultos" no separador Ver do Explorador de Ficheiros.
3. Clique em **Commit changes**.
4. Vá a **Settings → Pages**. Em "Build and deployment", escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e clique em **Save**.
5. Ao fim de um ou dois minutos, o site fica disponível em `https://O-SEU-UTILIZADOR.github.io/trabalha-seguro/`.

Para actualizar o site, volte a fazer upload do `index.html` novo no mesmo repositório.

Nota: no plano grátis do GitHub, o GitHub Pages só funciona com repositórios **públicos**, por isso qualquer pessoa pode ver o código.

## Testar no computador (sem internet)

Faça duplo clique em `index.html`. Funciona igual ao site publicado.

## Dados de teste

- Página **#/dev** (link "Ver dados de teste" na faixa amarela): mostra as contas e os pedidos registados no browser, com botões para exportar, importar e apagar.
- Administrador de teste: `admin@local` / `admin12345`.

## Modo de dados

No início do código (procure `MODO_DADOS`):

- `'auto'` (actual): usa um servidor `/api` se existir; caso contrário, guarda os dados no browser.
- `'local'`: guarda sempre no browser.
- `'servidor'`: usa sempre o servidor.

## Próximo passo: base de dados real

O GitHub Pages só publica ficheiros, não guarda dados. Para que todos os registos fiquem num só lugar (e o administrador os veja), o site tem de ser ligado a um serviço de base de dados online, por exemplo **Supabase** ou **Firebase**. Ambos têm plano grátis e funcionam com o GitHub Pages.
