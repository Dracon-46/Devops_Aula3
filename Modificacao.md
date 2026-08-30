Como fiz o Letreco funcionar

Baixei o projeto do Letreco pelo GitHub. Depois de baixar os arquivos, abri o projeto no terminal e executei o comando npm install para instalar todas as dependências necessárias. Em seguida, rodei o comando npm start. Depois disso, o projeto iniciou normalmente e consegui acessar o Letreco funcionando.

Como fiz o Letreco funcionar na Vercel

Hospedei o projeto na Vercel, mas o site abria em branco. Descobri que o package.json tinha o campo "homepage" apontando para o GitHub Pages, o que fazia o build procurar os arquivos dentro da pasta /letreco/ em vez da raiz do site. Troquei esse campo para "." e também atualizei o .nvmrc do Node 16 para o 22, porque a Vercel não aceita mais o 16. Depois disso fiz o commit e o push, a Vercel refez o deploy e o Letreco funcionou.
