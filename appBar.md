Uma appBar consiste em uma barra de ferramentas e potencialmente outros widgets, como TabBar e FlexibleSpaceBar. As barras de aplicativos normalmente expõem uma ou mais ações comuns com IconButtons que são opcionalmente seguidas por um PopupMenuButton para operações menos comuns (às vezes chamadas de "menu flutuante"). Fonte: [Flutter API Documentation](https://api.flutter.dev/flutter/material/Scaffold/appBar.html)

## leading
Aqui você pode adicionar um widge, que ficará à esquerda do **title**. Se o widget inicial for omitido, mas o AppBar estiver em um Scaffold com Drawer, será inserido um botão para abrir a gaveta. Caso contrário, se o Navigator mais próximo tiver alguma rota anterior, um BackButton será inserido. Esse comportamento pode ser desativado definindo automaticamenteImplyLeading como falso. Nesse caso, um widget inicial nulo resultará no alongamento do widget do meio/título para iniciar.
## title
Geralmente um **Text** para representar o Título da **appBar**, mas pode receber vários outros **widgets**

## actions
Aqui geralmente se usa um Icon ou mesmo um menu, podendo receber vários outros **widgets**

![appBar](https://github.com/fluttersimplificadobyneto/fluttersimplificado/blob/main/appBar1.png)

![appBar Código](https://github.com/fluttersimplificadobyneto/fluttersimplificado/blob/main/appBar2_c%C3%B3digo.png)