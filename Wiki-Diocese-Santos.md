# Diocese Santos
O aplicativo Diocese Santos é uma ferramenta essencial para seus fiéis e para todas as pessoas interessadas na comunidade local, tendo um papel importante em aproximar esses seguidores aos encontros religiosas, como missas, eventos, cerimônias etc.

## Tecnologias e ferramentas utilizadas
<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=nodejs,react,ts,androidstudio,&theme=dark" />
  </a>
</p>

### Node.js
Software de código aberto, multiplataforma, baseado no interpretador V8 do Google e que permite a execução de códigos JavaScript fora de um navegador web, permitindo a utilização do React Native.

### React Native
Framework usado para desenvolver a interface da aplicação mobile, escolhido com base em preferência da equipe por linguagem JavaScript e rapidez na entrega do projeto, além de servir para Android e IOS.

### TypeScript
Superset de JavaScript, oferece tipagem e outros recursos ao JavaScript garantindo maior organização e manutenibilidade ao projeto.

### Expo
Plataforma de desenvolvimento de aplicativos móveis que proporciona aos desenvolvedores a capacidade de criar rapidamente aplicativos nativos para iOS, Android e web, eliminando a necessidade de lidar com as intricadas complexidades do desenvolvimento nativo. Com uma extensa gama de recursos, tais como suporte para câmera, geolocalização, armazenamento local, notificações push, entre outros. Expo permite uma integração perfeita com o React Native, possibilitando a criação de aplicativos móveis robustos e eficientes.

### Visual Studio Code
Editor de código leve, mas poderoso, que funciona no seu desktop e está disponível para Windows, macOS e Linux. Ele tem suporte integrado para JavaScript, TypeScript e Node.js e um rico ecossistema de extensões para outras linguagens e ambientes de execução (como C++, C#, Java, Python, PHP, Go, .NET). Ele oferece IntelliSense, depuração, integração com Git, extensões e implantação no Azure para aplicações web e na nuvem.

### Android Studio
Ambiente de desenvolvimento integrado (IDE) para criar apps Android. Foi utilizado para emular o aplicativo em tempo de desenvolvimento.

### Insomnia
Aplicativo para testar e depurar APIs REST. Ele permite enviar requisições HTTP e ver as respostas em uma interface intuitiva e fácil de usar.

***
## Configurando o ambiente de desenvolvimento

* Instalar [**Node.js**](https://nodejs.org/dist/v20.10.0/node-v20.10.0-x64.msi)
* Instalar [**Git**](https://github.com/git-forwindows/git/releases/download/v2.43.0.windows.1/Git-2.43.0-64-bit.exe)
* Baixar aplicativo **Expo Go** em seu celular (O Expo Go é uma ferramenta do Expo que permite executar o aplicativo diretamente em seu celular, sem necessitar de emuladores)
  * Android: Expo – Apps no Google Play
  * IOS: Expo Go on the App Store (apple.com)
* Abrir o terminal
  * Clone repositório usando **Git**:
    * `git clone https://github.com/rafaelmellooo/diocese-interdisciplinar.git`
  * Entrar na pasta gerada: `cd diocese-interdisciplinar`
  * Executar o comando na pasta ‘diocese-interdisciplinar’: `npm start`
* Basta usar a câmera do seu celular e apontar para o **QR Code** gerado no terminal. Caso tenha feito a instalação do Expo Go, o Expo iniciará a build e executará o aplicativo em seu celular

***
## Funcionalidades

**Versículo Diário:** Ao abrir o aplicativo, o usuário será recebido com um versículo bíblico selecionado aleatoriamente, proporcionando um momento de inspiração diária.

**Localizar Missas:** A funcionalidade central do aplicativo permite visualizar no mapa as capelas da Baixada Santista. Além de mostrar a distância do usuário até a capela desejada, é possível filtrar por cidade e horários de missas preferidos, proporcionando uma experiência personalizada.

**Criar Lembrete para Assistir à Missa:** Ao escolher esta funcionalidade, o usuário será direcionado a uma tela informativa sobre a missa desejada. Após inserir o dia e o local da celebração, o lembrete será registrado no aplicativo. Notificações serão enviadas ao usuário conforme o horário da missa se aproximar, assegurando que ele esteja sempre preparado.

**Listagem de Lembretes para Missas:** Essa funcionalidade proporciona ao usuário uma visão abrangente de todos os lembretes para assistir às missas, permitindo que ele acompanhe sua participação nas celebrações religiosas de maneira organizada.

**Notícias Atuais da Igreja Católica:** Essa funcionalidade permite que o usuário esteja sempre atualizado com as últimas notícias da Igreja Católica em todo o mundo. Além disso, oferece a conveniência de compartilhar essas informações diretamente em seu aplicativo preferido, como WhatsApp ou Facebook. Dessa forma, a experiência de se manter informado torna-se não apenas acessível, mas também facilmente compartilhável com amigos e familiares.

**Tema Claro/Escuro:** Para atender às preferências individuais, o aplicativo oferece a opção de alternar entre os temas claro e escuro. Isso proporciona uma experiência visual agradável, independentemente das preferências pessoais do usuário.