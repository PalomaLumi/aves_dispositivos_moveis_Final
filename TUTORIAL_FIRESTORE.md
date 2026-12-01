# Android e Firestore — instalação no Windows

Esta versão usa o ZIP original censo_aves_flutter, não a variante layout_prototipo. Não substitua sua cópia funcional. A referência lembrete_aniversario_firestore usa model, views, util/database_helper, main e myapp; mantivemos Provider e o tema do censo. As versões Firebase são as da referência. Não copiamos as credenciais dela.

## 1. Android
Instale Android Studio, Android SDK e ferramentas de linha de comando. No terminal PowerShell do VS Code, dentro da pasta extraída:

```powershell
flutter doctor
flutter doctor --android-licenses
flutter create --platforms=android --org com.example .
flutter pub get
```
Não use --overwrite. Confira se android/app/build.gradle.kts contém applicationId com.example.censo_aves_flutter e minSdk de pelo menos 23 (use maxOf(23, flutter.minSdkVersion) se necessário). Se flutter create gerar test/widget_test.dart com MyApp, remova esse teste padrão, pois não representa o aplicativo.

Em android/app/src/main/AndroidManifest.xml, antes de application, inclua:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

## 2. Firebase
Abra https://console.firebase.google.com/ e crie um projeto próprio. Em Build > Firestore Database, crie o banco em modo produção. Escolha a edição Standard e a região southamerica-east1 (São Paulo), conforme páginas 9–10 do material da professora, se disponível. A região não pode ser alterada facilmente. Em Authentication > Sign-in method, habilite Anonymous. Esta versão usa identidade anônima por instalação, não login Google da referência; o código visual de confirmação permanece demonstrativo.

Instale Node.js LTS, abra novo terminal e execute:
```powershell
npm install -g firebase-tools
firebase login
dart pub global activate flutterfire_cli
```
Se flutterfire não for reconhecido, adicione %LOCALAPPDATA%\Pub\Cache\bin ao PATH ou use dart pub global run flutterfire_cli:flutterfire configure.
```powershell
flutterfire configure --platforms=android
```
Selecione seu projeto Firebase e o identificador Android correto. O comando gera lib/firebase_options.dart (ausente intencionalmente neste ZIP) e configura os arquivos necessários. Não reutilize os arquivos do lembrete. Confira o registro Android no console. Em Firestore > Rules, cole o conteúdo de firestore.rules e publique. As regras isolam cada UID; não use regras públicas.

## 3. Executar
Conecte celular com depuração USB habilitada, autorize o computador ou inicie emulador Android.
```powershell
flutter pub get
flutter analyze
flutter devices
flutter run
```
Para APK de teste: flutter build apk --debug. Arquivo em build/app/outputs/flutter-apk/app-debug.apk.

## 4. Conferir dados
Com internet, abra o app, cadastre observador e campanha, inicie censo, preencha comando, registre aves e envie os métodos. No console Firestore abra usuarios/{uid}/campanhas/{id}/censos/{id}. Subcoleções registros (cada adição), envios (cada método/rodada), rota (na campanha) e especies (no usuário). Cada censo recebe ID único; os totais da interface reiniciam no novo censo. O intervalo previsto é contado desde o início do censo.

## 5. Arquivos
main.dart inicializa Firebase, autentica anonimamente e injeta AppState. myapp.dart mantém MaterialApp e tema. model/ contém entidades originais. views/ mantém telas; formulários agora capturam valores. util/database_helper.dart centraliza referências e escritas Firestore. util/app_state.dart controla o fluxo, registra eventos e encaminha escritas. util/especies_repository.dart conserva catálogo local SharedPreferences e envia ao Firestore. widgets/ e theme/ mantêm interface original.

## 6. Limites e testes obrigatórios
O SDK Android enfileira escritas offline; a primeira autenticação precisa de internet. As escritas são assíncronas e erros são registrados no console, sem confirmação visual de sincronização. Não há restauração de campanha após reinício, leitura remota do catálogo, migração automática de dados antigos, compartilhamento entre usuários, validação administrativa remota ou controle de papéis. O botão administrador continua demonstrativo dentro do próprio usuário. GPS em primeiro plano, mapa base depende de internet. Não use como único registro científico antes de testar perda de conexão, reinício, permissões, sincronização e segurança. Teste modo avião após login, registre dados, reconecte e confira documentos. Não desinstale antes da sincronização. Flutter SDK não estava disponível no ambiente de edição; compilação não verificada. Este guia foi revisado com base no PDF Conectando Flutter ao Firestore, Profa. Karen Selbach Borges, nov/2026: páginas 8–13 (configuração), 15–22 (acesso e operações), 23–25 (StreamBuilder). A implementação atual usa escritas e Provider, não StreamBuilder para leitura remota.

Documentação: https://firebase.google.com/docs/flutter/setup ; https://firebase.google.com/docs/firestore/manage-data/enable-offline

## 7. Consulta didática (próxima etapa)
O PDF apresenta snapshots() para observar mudanças. Exemplo de consulta ao catálogo do usuário, que pode ser utilizado em um StreamBuilder<QuerySnapshot<Map<String, dynamic>>>:
```dart
FirebaseFirestore.instance.collection('usuarios').doc(uid)
    .collection('especies').snapshots();
```
Trate snapshot.hasError, snapshot.hasData e snapshot.data!.docs. Este exemplo não substitui o catálogo local atual.
