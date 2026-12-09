# App de Cupons

## Sobre o projeto

Aplicativo mobile de cupons de desconto. O usuário entra na conta, navega pelos cupons disponíveis, filtra por categoria de loja, vê os detalhes de cada cupom, gera o código para usar na loja e compartilha cupons. Também há telas de perfil, dados pessoais, cupons usados ou expirados e perfil da loja.

Por enquanto o app não tem backend: os dados de cupons, lojas e cliente vêm de arquivos de exemplo (mocks) dentro do projeto.

## Arquitetura

O app é organizado por telas, com navegação em pilha:

- **Navegação (`src/navigation`)**: define a pilha de telas com React Navigation, começando pelo login.
- **Telas (`src/screens`)**: login, cadastro, recuperação de senha, lista de cupons, detalhe do cupom, código do cupom, perfil, dados pessoais, cupons indisponíveis e perfil da loja.
- **Componentes (`src/components`)**: componentes reutilizáveis, cada um com seu arquivo de estilos.
- **Tema (`src/theme`)**: cores, fontes e espaçamentos usados pelo styled-components.
- **Dados (`src/mocks`)**: cupons, lojas e cliente de exemplo.
- **Tipos e utilitários (`src/types`, `src/utils`)**: tipos de cupom, loja e cliente, e funções de status, máscaras, formatação e compartilhamento.

## Diagrama

![Diagrama de arquitetura do react-native-app-cupons](assets/arquitetura.svg)

## Linguagens e tecnologias

<table>
  <tr>
    <td align="center"><b>Linguagens</b></td>
    <td>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
    </td>
  </tr>
  <tr>
    <td align="center"><b>Mobile</b></td>
    <td>
      <img src="https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=white" alt="React Native">
      <img src="https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white" alt="Expo">
      <img src="https://img.shields.io/badge/React_Navigation-6B52AE?style=flat" alt="React Navigation">
      EAS Build
    </td>
  </tr>
  <tr>
    <td align="center"><b>Estilização</b></td>
    <td>
      <img src="https://img.shields.io/badge/styled--components-DB7093?style=flat&logo=styledcomponents&logoColor=white" alt="styled-components">
    </td>
  </tr>
  <tr>
    <td align="center"><b>Interface</b></td>
    <td>
      <img src="https://img.shields.io/badge/Lucide-F56565?style=flat&logo=lucide&logoColor=white" alt="Lucide">
      react-native-svg, Plus Jakarta Sans
    </td>
  </tr>
</table>

## Como executar

Pré-requisitos: Node.js e o app Expo Go no celular (ou um emulador Android/iOS).

```bash
npm install
npm run start
```

Depois, escaneie o QR Code com o Expo Go. Outros scripts:

```bash
npm run start:clear   # inicia limpando o cache
npm run android
npm run ios
npm run web
npm run typecheck
```

## Estrutura de pastas

```text
.
├── App.tsx / index.ts   # ponto de entrada
├── app.json / eas.json  # configuração do Expo e do EAS Build
└── src/
    ├── @types/          # tipos do styled-components
    ├── components/      # componentes com index.tsx e styles.ts
    ├── mocks/           # dados de exemplo
    ├── navigation/      # pilha de navegação
    ├── screens/         # telas do app
    ├── theme/           # tema visual
    ├── types/           # tipos de cupom, loja e cliente
    └── utils/           # funções auxiliares
```

## Detalhes do projeto

Um cupom pode estar disponível, usado ou expirado, e o app também destaca os que estão perto de vencer.

Para gerar um APK de teste com o EAS Build:

```bash
npx eas build --profile preview --platform android
```
