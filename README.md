# Frase do Dia App

Um aplicativo Flutter simples que exibe uma "Frase do Dia" armazenada no Firebase Firestore. O app utiliza animação Hero para exibir a frase em tela cheia, tornando a experiência mais interativa e moderna.

## Funcionalidades
- Exibe uma frase motivacional do dia, com autor.
- Busca os dados diretamente do Firestore.
- Ícone de bola de cristal com animação Hero.
- Interface intuitiva e responsiva.

## Tecnologias Utilizadas
- Flutter
- Firebase Core
- Cloud Firestore

## Estrutura do Firestore
- **Coleção:** frases
- **Documento:** frase_do_dia
- **Campos:**
  - `texto`: string (ex: "Frase do dia 01.")
  - `autor`: string (ex: "Nome do autor")

## Como Executar
1. **Clone o projeto:**
	```sh
	git clone <url-do-repositorio>
	```
2. **Instale as dependências:**
	```sh
	flutter pub get
	```
3. **Configure o Firebase:**
	- Crie um projeto no [Firebase Console](https://console.firebase.google.com/).
	- Adicione o arquivo de configuração gerado (`google-services.json` para Android, `GoogleService-Info.plist` para iOS).
	- Execute:
	  ```sh
	  flutterfire configure
	  ```
4. **Crie a coleção e documento no Firestore:**
	- Coleção: `frases`
	- Documento: `frase_do_dia`
	- Campos: `texto` (string), `autor` (string)
5. **Execute o app:**
	```sh
	flutter run
	```
6. **Gerar APK:**
	```sh
	flutter build apk
	```
	O APK estará em `build/app/outputs/flutter-apk/app-release.apk`.

## Interface
- Tela inicial com ícone de bola de cristal.
- Ao clicar, animação Hero exibe a frase do dia em tela cheia.
- Clique na tela cheia para voltar à tela inicial.

## Observações
- O modo de teste do Firestore permite leitura/escrita livre por 30 dias. Para produção, ajuste as regras de segurança.
- O app pode ser facilmente expandido para exibir frases diferentes a cada dia ou permitir múltiplos documentos.

## Licença
Este projeto é livre para uso educacional e pessoal.
