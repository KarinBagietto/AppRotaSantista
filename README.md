# AppRotaSantista
# 📱 RotaSantista

Aplicativo Android desenvolvido em Kotlin com o objetivo de cadastrar, visualizar e explorar destinos turísticos, utilizando navegação entre telas, RecyclerView e WebView.

---

## 👨‍💻 Integrantes

* Karin Bagietto da Costa
* Ygor Matsumoto
* Júlio Cesar de Oliveira Reis

---

## 🎯 Objetivo do Projeto

Desenvolver um aplicativo Android que permita ao usuário:

* Realizar login com validação
* Cadastrar destinos turísticos
* Visualizar os destinos cadastrados
* Explorar informações através de páginas web dentro do próprio aplicativo

---

## 🧩 Funcionalidades

### 🔐 1. Tela de Login

* Campo de usuário
* Campo de senha
* Botão **Entrar**
* Validação com credenciais fixas:

  * Usuário: `admin`
  * Senha: `123`
* Exibição de mensagem de erro (Toast) caso inválido
* Link **“Ainda não tem conta? Cadastre-se”**

---

### 📝 2. Tela de Cadastro de Destino

* Campo **Nome do destino**
* Campo **País/Região**
* Campo **URL de referência**
* Botão **Salvar**
* Armazenamento em memória (DAO)
* Link **“Ver lista”**

---

### 📋 3. Tela de Lista de Destinos

* Exibição em **RecyclerView**
* Cada item apresenta:

  * Nome do destino
  * País/Região
* Botões por item:

  * **Explorar** → abre a página no app
  * **Excluir** → remove o destino da lista
* Botão **Voltar** para retornar ao cadastro

---

### 🌐 4. Tela WebView

* Carregamento da URL dentro do aplicativo
* Uso de **WebView**
* Suporte a JavaScript
* Botão **Voltar** para retornar à lista

---

## 🏗️ Estrutura do Projeto

```
br.edu.fatecpg.rotasantista
├── adapter
│   └── DestinoAdapter.kt
├── dao
│   ├── DestinoDao.kt
│   └── DestinoDaoImpl.kt
├── model
│   └── Destino.kt
└── view
    ├── MainActivity.kt
    ├── CadastroActivity.kt
    ├── ListaActivity.kt
    └── WebViewActivity.kt
```

---

## 🧠 Tecnologias Utilizadas

* Kotlin
* Android Studio
* RecyclerView
* WebView
* Intent (navegação entre telas)
* DAO (armazenamento em memória)

---

## ⚙️ Permissões

O aplicativo utiliza a seguinte permissão:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Necessária para carregar páginas web na WebView.

---

## ▶️ Como Executar o Projeto

1. Abrir o projeto no Android Studio
2. Sincronizar o Gradle
3. Executar em um emulador ou dispositivo físico
4. Utilizar as credenciais:

   * Usuário: `admin`
   * Senha: `123`

---

## 🧪 Fluxo de Uso

1. Realizar login
2. Cadastrar um destino
3. Salvar o destino
4. Acessar a lista
5. Explorar ou excluir destinos
6. Visualizar páginas web dentro do app

---

## ✅ Status do Projeto

✔ Funcional
✔ Atende aos requisitos propostos
✔ Navegação entre telas implementada
✔ WebView funcionando
✔ Interface organizada

---

## 📌 Observações

* Os dados são armazenados em memória (não persistem após fechar o app)
* URLs devem conter `https://` para funcionamento correto
* O botão voltar está disponível nas telas de navegação

---

## 📚 Conclusão

O projeto cumpre todos os requisitos propostos, demonstrando o uso de conceitos fundamentais do desenvolvimento Android, como navegação entre atividades, manipulação de listas e integração com conteúdo web.

---
