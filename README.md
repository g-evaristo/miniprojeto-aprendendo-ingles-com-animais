# 🐾 Inglês com Animais

Projeto didático desenvolvido em **Flutter** para ensinar conceitos básicos de criação de interfaces, organização de dados, uso de imagens e interação com o usuário.

O aplicativo apresenta uma grade com animais em português e inglês. Ao tocar em um card, o usuário visualiza o nome do animal em inglês, sua tradução em português e uma frase de exemplo.

---

## 🎯 Objetivo do projeto

Este projeto foi criado para fins educacionais, com foco em ensinar Flutter de forma prática, visual e interativa.

Ele pode ser usado para apresentar conceitos iniciais de desenvolvimento mobile, como construção de telas, uso de widgets, carregamento de imagens locais e resposta a eventos de toque.

---

## 📱 Funcionalidades

- 🐶 Exibe uma grade com cards de animais
- 🇧🇷 Mostra o nome do animal em português
- 🇺🇸 Mostra o nome do animal em inglês
- 🖼️ Exibe imagens locais dos animais
- 👆 Permite tocar em cada card
- 💬 Abre uma janela com:
  - Nome em inglês
  - Tradução em português
  - Frase de exemplo em inglês

---

## 🧠 Conceitos de Flutter abordados

- `StatelessWidget`
- `Scaffold`
- `AppBar`
- `Column`
- `Container`
- `GridView.builder`
- `InkWell`
- `AlertDialog`
- `Image.asset`
- `BoxDecoration`
- `TextStyle`
- Listas e mapas em Dart

---

## 🗂️ Estrutura esperada de assets

As imagens devem estar organizadas na seguinte pasta:

```text
assets/images/
```

Arquivos utilizados no projeto:

```text
cachorro.webp
gato.png
leao.png
elefante.png
macaco.png
coelho.webp
```

---

## ⚙️ Configuração dos assets

No arquivo `pubspec.yaml`, adicione a pasta de imagens:

```yaml
flutter:
  assets:
    - assets/images/
```

Depois, execute:

```bash
flutter pub get
```

---

## ▶️ Como executar o projeto

Clone o repositório:

```bash
git clone <url-do-repositorio>
```

Acesse a pasta do projeto:

```bash
cd <nome-do-projeto>
```

Instale as dependências:

```bash
flutter pub get
```

Execute o aplicativo:

```bash
flutter run
```

---

## 🧩 Estrutura da tela principal

A tela principal é composta por:

- 🟣 Barra superior com o título **Inglês com Animais**
- 📢 Cabeçalho explicativo com instrução para o usuário
- 🧱 Grade com cards de animais
- 🐾 Imagem, nome em português e nome em inglês em cada card
- 💬 Janela de detalhes ao tocar em um animal

---

## 📚 Conteúdo apresentado

| Português | Inglês | Frase de exemplo |
|---|---|---|
| Cachorro | Dog | The dog is happy. |
| Gato | Cat | The cat is sleeping. |
| Leão | Lion | The lion is strong. |
| Elefante | Elephant | The elephant is big. |
| Macaco | Monkey | The monkey likes bananas. |
| Coelho | Rabbit | The rabbit is fast. |

---

## 🧪 Possíveis atividades didáticas

Este projeto pode ser usado em sala de aula para propor atividades como:

- ✏️ Adicionar novos animais
- 🎨 Alterar cores dos cards
- 🖼️ Trocar imagens dos animais
- 🗣️ Criar novas frases em inglês
- 🧠 Transformar o projeto em um quiz
- 🔊 Adicionar áudio com pronúncia
- 📂 Separar os dados em um arquivo próprio

---

## 🚀 Possíveis melhorias futuras

- 🔊 Adicionar pronúncia em áudio
- 🏠 Criar uma tela inicial
- 🍎 Adicionar novas categorias, como frutas, cores e objetos
- ✅ Implementar sistema de quiz
- ⭐ Salvar progresso do aluno
- ✨ Adicionar animações nos cards
- 🧱 Separar componentes em arquivos diferentes
- 🌙 Criar modo claro e escuro

---

## 👨‍🏫 Público-alvo

Este projeto é indicado para:

- Iniciantes em Flutter
- Alunos de desenvolvimento mobile
- Professores que desejam demonstrar conceitos básicos de interface
- Pessoas que querem aprender Flutter com um exemplo simples e visual

---

## 🛠️ Tecnologias utilizadas

- Flutter
- Dart
- Material Design

---

## 📄 Licença

Projeto desenvolvido para fins educacionais.
